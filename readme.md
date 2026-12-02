"""
Multi-Currency POS Billing & Receipt Generator — single-file version.

Run:   pip install streamlit pandas plotly reportlab openpyxl
       streamlit run app.py
"""
import base64
import html
import io
import json
import sqlite3
import textwrap
import unicodedata
import urllib.request
from contextlib import contextmanager
from datetime import date, datetime
from decimal import Decimal, InvalidOperation, ROUND_HALF_UP
from pathlib import Path

import pandas as pd
import plotly.express as px
import streamlit as st
import streamlit.components.v1 as components


# ======================================================================
# CSS
# ======================================================================
CSS = """
html, body, [class*="css"] { font-family: "Inter", "Segoe UI", system-ui, sans-serif; }
[data-testid="stSidebar"] { background: #1f2a44; }
[data-testid="stSidebar"] * { color: #f1f4fb !important; }
.stButton > button, .stDownloadButton > button { width: 100%; min-height: 2.8rem; font-weight: 600; border-radius: 10px; }
div[data-testid="stVerticalBlockBorderWrapper"] { border-radius: 14px; }
.totalbox { background:#1f2a44; color:#fff; border-radius:14px; padding:14px 18px; margin:8px 0; }
.totalbox .big { font-size:2rem; font-weight:800; text-align:right; }
.sumrow { display:flex; justify-content:space-between; padding:2px 0; color:#445; }
@media (max-width: 1100px) { .totalbox .big { font-size:1.6rem; } }
"""


# ======================================================================
# CURRENCY
# ======================================================================
# code: (symbol, decimal places, name)
CUR = {
    "VND": ("₫", 0, "Vietnamese Dong"), "USD": ("$", 2, "US Dollar"), "EUR": ("€", 2, "Euro"),
    "GBP": ("£", 2, "British Pound"), "JPY": ("¥", 0, "Japanese Yen"), "KRW": ("₩", 0, "South Korean Won"),
    "SGD": ("S$", 2, "Singapore Dollar"), "THB": ("฿", 2, "Thai Baht"),
    "AUD": ("A$", 2, "Australian Dollar"), "CAD": ("C$", 2, "Canadian Dollar"),
}
# Units of currency per 1 USD (approximate fallback values; edit in Settings).
DEFAULT_RATES = {"USD": "1", "VND": "25400", "EUR": "0.92", "GBP": "0.79", "JPY": "150", "KRW": "1350",
                 "SGD": "1.34", "THB": "35", "AUD": "1.52", "CAD": "1.36"}


def D(v):
    try:
        return Decimal(str(v).replace(",", "")) if v not in (None, "") else Decimal(0)
    except InvalidOperation:
        return Decimal(0)


def q(v, cur):
    """Round to the currency's decimal convention (0 for VND/JPY/KRW, 2 otherwise)."""
    return D(v).quantize(Decimal(1).scaleb(-CUR[cur][1]), ROUND_HALF_UP)


def fmt(v, cur, symbol=True):
    s = f"{q(v, cur):,.{CUR[cur][1]}f}"
    if not symbol:
        return s
    return f"{s} ₫" if cur == "VND" else f"{CUR[cur][0]}{s}"


def all_rates(settings):
    return {**DEFAULT_RATES, **{k: str(v) for k, v in settings.get("rates", {}).items()}}


def rate(rates, src, dst):
    """How many `dst` units equal one `src` unit."""
    return D(rates[dst]) / D(rates[src])


def convert(v, src, dst, rates):
    return q(D(v) * rate(rates, src, dst), dst)


def fetch_live():
    """Optional live rates (open.er-api.com, no key needed). Raises on failure."""
    with urllib.request.urlopen("https://open.er-api.com/v6/latest/USD", timeout=8) as r:
        data = json.load(r)["rates"]
    return {c: str(data[c]) for c in CUR if c in data}


# ======================================================================
# DATABASE
# ======================================================================
DB = Path(__file__).with_name("pos.db")
PAYMENTS = ["Cash", "Credit Card", "Debit Card", "Bank Transfer", "QR Payment", "E-wallet", "Other"]
DEFAULTS = {"shop_name": "Sweet Corner Café & Bakery", "address": "123 Nguyen Hue, District 1, Ho Chi Minh City",
            "phone": "+84 28 1234 5678", "email": "hello@sweetcorner.vn", "tax_id": "", "logo": "",
            "thanks": "Thank you! See you again.", "cashier": "Cashier 1", "default_currency": "VND",
            "tax_pct": "0", "service_pct": "0", "prefix": "R", "rates": {}}

SCHEMA = """
CREATE TABLE IF NOT EXISTS products(id INTEGER PRIMARY KEY, sku TEXT UNIQUE NOT NULL, name TEXT NOT NULL,
  category TEXT NOT NULL, price TEXT NOT NULL CHECK(CAST(price AS REAL)>=0),
  stock INTEGER NOT NULL DEFAULT 0 CHECK(stock>=0), image TEXT DEFAULT '', options TEXT DEFAULT '');
CREATE TABLE IF NOT EXISTS orders(id INTEGER PRIMARY KEY, receipt_no TEXT UNIQUE NOT NULL, created_at TEXT NOT NULL,
  cashier TEXT, customer TEXT, payment_method TEXT, currency TEXT, base_currency TEXT, rate TEXT, subtotal TEXT,
  discount TEXT, service TEXT, tax TEXT, other TEXT, total TEXT, received TEXT, change_due TEXT,
  status TEXT DEFAULT 'Paid', items TEXT, params TEXT, shop TEXT);
CREATE TABLE IF NOT EXISTS settings(k TEXT PRIMARY KEY, v TEXT);
"""

_TEA = "Size: M=0, L=8000\nTopping: None=0, Pearl=7000, Pudding=8000\nSugar: 100%=0, 70%=0, 50%=0, 0%=0"
_COF = "Size: M=0, L=8000\nSugar: Normal=0, Less=0, None=0"
SAMPLE = [  # sku, name, category, price (VND), stock, options
    ("MT-001", "Classic Milk Tea", "Milk Tea", 35000, 100, _TEA), ("MT-002", "Taro Milk Tea", "Milk Tea", 40000, 100, _TEA),
    ("MT-003", "Matcha Milk Tea", "Milk Tea", 42000, 100, _TEA),
    ("CF-001", "Black Coffee", "Coffee", 25000, 100, _COF), ("CF-002", "Vietnamese Milk Coffee", "Coffee", 30000, 100, _COF),
    ("CF-003", "Latte", "Coffee", 45000, 100, "Size: M=0, L=8000\nMilk: Dairy=0, Oat=10000"),
    ("DN-001", "Glazed Donut", "Donut", 22000, 40, ""), ("DN-002", "Chocolate Donut", "Donut", 25000, 40, ""),
    ("LF-001", "Ladyfinger Biscuits Box", "Ladyfinger Biscuits", 55000, 30, ""),
    ("LF-002", "Ladyfinger Tiramisu Cup", "Ladyfinger Biscuits", 65000, 25, ""),
    ("CK-001", "Cheesecake Slice", "Cakes & Pastries", 48000, 20, ""), ("CK-002", "Chocolate Cake Slice", "Cakes & Pastries", 45000, 20, ""),
    ("BK-001", "Butter Croissant", "Bakery", 30000, 35, ""), ("BK-002", "Baguette", "Bakery", 18000, 35, ""),
    ("SD-001", "Cola Can", "Soft Drinks", 15000, 80, ""), ("SD-002", "Sparkling Water", "Soft Drinks", 12000, 80, ""),
    ("DS-001", "Crème Caramel", "Desserts", 28000, 30, ""), ("DS-002", "Panna Cotta", "Desserts", 38000, 30, ""),
    ("OT-001", "Paper Gift Bag", "Other Products", 2000, 200, ""),
]


@contextmanager
def conn():
    c = sqlite3.connect(DB)
    c.row_factory = sqlite3.Row
    try:
        yield c
        c.commit()
    except Exception:
        c.rollback()
        raise
    finally:
        c.close()


def dbq(sql, args=()):
    with conn() as c:
        return [dict(r) for r in c.execute(sql, args).fetchall()]


def dbx(sql, args=()):
    with conn() as c:
        return c.execute(sql, args).lastrowid


def init_db():
    with conn() as c:
        c.executescript(SCHEMA)
        if not c.execute("SELECT 1 FROM products LIMIT 1").fetchone():
            c.executemany("INSERT INTO products(sku,name,category,price,stock,options) VALUES(?,?,?,?,?,?)",
                          [(a, b, cat, str(p), s, o) for a, b, cat, p, s, o in SAMPLE])


def get_settings():
    s = dict(DEFAULTS)
    for r in dbq("SELECT k,v FROM settings"):
        s[r["k"]] = json.loads(r["v"])
    return s


def save_settings(d):
    with conn() as c:
        for k, v in d.items():
            c.execute("INSERT INTO settings VALUES(?,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v", (k, json.dumps(v)))


def get_order(receipt_no):
    r = dbq("SELECT * FROM orders WHERE receipt_no=?", (receipt_no,))
    if not r:
        return None
    o = r[0]
    for k in ("items", "params", "shop"):
        o[k] = json.loads(o[k])
    return o


# ======================================================================
# PRODUCTS
# ======================================================================
CATEGORIES = ["Milk Tea", "Coffee", "Donut", "Ladyfinger Biscuits", "Cakes & Pastries", "Bakery",
              "Soft Drinks", "Desserts", "Other Products"]


def parse_options(text):
    """'Size: M=0, L=8000' (one group per line) -> {'Size': [('M', 0), ('L', 8000)]}; add-ons are in base currency."""
    out = {}
    for line in (text or "").splitlines():
        if ":" not in line:
            continue
        g, v = line.split(":", 1)
        ch = []
        for part in v.split(","):
            if part.strip():
                lab, _, add = part.partition("=")
                ch.append((lab.strip(), D(add or 0)))
        if ch:
            out[g.strip()] = ch
    return out


def search(text="", cat="All"):
    sql, a = "SELECT * FROM products WHERE 1=1", []
    if text:
        sql += " AND (name LIKE ? OR sku LIKE ?)"
        a += [f"%{text}%"] * 2
    if cat != "All":
        sql += " AND category=?"
        a.append(cat)
    return dbq(sql + " ORDER BY category,name", a)


def page_products():
    S = get_settings()
    base = S["default_currency"]
    st.title("📦 Products")
    c1, c2 = st.columns([3, 2])
    text = c1.text_input("Search by name or SKU")
    cat = c2.selectbox("Category", ["All"] + CATEGORIES)
    rows = search(text, cat)
    if rows:
        st.caption(f"Prices are stored in the shop currency ({base}). Edit price or stock in the table, then save.")
        df = pd.DataFrame(rows)[["sku", "name", "category", "price", "stock"]]
        df["price"] = df["price"].map(lambda v: float(D(v)))
        ed = st.data_editor(df, disabled=["sku", "name", "category"], hide_index=True, key=f"pq_{text}_{cat}",
                            column_config={"price": st.column_config.NumberColumn(min_value=0.0),
                                           "stock": st.column_config.NumberColumn(min_value=0, step=1)})
        if st.button("💾 Save price / stock changes"):
            for r in ed.itertuples():
                dbx("UPDATE products SET price=?, stock=? WHERE sku=?", (str(q(r.price, base)), int(r.stock), r.sku))
            st.toast("Changes saved", icon="✅")
            st.rerun()
    else:
        st.info("No products match your filters.")

    st.subheader("Add / edit product")
    allp = dbq("SELECT * FROM products ORDER BY name")
    labels = ["➕ New product"] + [f"{p['sku']} — {p['name']}" for p in allp]
    i = st.selectbox("Select product", range(len(labels)), format_func=lambda k: labels[k])
    p = allp[i - 1] if i else {}
    with st.form(f"pf{i}"):
        a, b = st.columns(2)
        name = a.text_input("Product name", p.get("name", ""))
        sku = b.text_input("SKU / code", p.get("sku", ""))
        cat_i = CATEGORIES.index(p["category"]) if p.get("category") in CATEGORIES else 0
        category = a.selectbox("Category", CATEGORIES, index=cat_i)
        price = b.number_input(f"Unit price ({base})", min_value=0.0, value=float(D(p.get("price", 0))), step=1.0)
        stock = a.number_input("Available quantity", min_value=0, value=int(p.get("stock", 0)), step=1)
        up = b.file_uploader("Image (optional)", type=["png", "jpg", "jpeg", "webp"])
        opts = st.text_area("Options (one group per line, add-on price in " + base + ")",
                            p.get("options", ""), placeholder="Size: M=0, L=8000\nTopping: None=0, Pearl=7000")
        if st.form_submit_button("💾 Save product", type="primary"):
            sku, name = sku.strip(), name.strip()
            dup = dbq("SELECT 1 FROM products WHERE sku=? AND id<>?", (sku, p.get("id", -1)))
            if not name or not sku:
                st.error("Name and SKU are required.")
            elif sku.upper() == "CUSTOM" or dup:
                st.error("This SKU is already used or reserved.")
            else:
                img = base64.b64encode(up.getvalue()).decode() if up else p.get("image", "")
                vals = (sku, name, category, str(q(price, base)), int(stock), img, opts)
                if p:
                    dbx("UPDATE products SET sku=?,name=?,category=?,price=?,stock=?,image=?,options=? WHERE id=?",
                         vals + (p["id"],))
                else:
                    dbx("INSERT INTO products(sku,name,category,price,stock,image,options) VALUES(?,?,?,?,?,?,?)", vals)
                st.toast("Product saved", icon="✅")
                st.rerun()
    if p:
        ok = st.checkbox(f"I confirm I want to delete “{p['name']}” (past orders are not affected)")
        if st.button("🗑 Delete product", disabled=not ok):
            dbx("DELETE FROM products WHERE id=?", (p["id"],))
            st.toast("Product deleted", icon="🗑")
            st.rerun()


# ======================================================================
# RECEIPT (screen / thermal HTML / PDF)
# ======================================================================
COLS = {58: 32, 80: 48}      # characters per line at the font size below
FS = {58: 7.5, 80: 7}        # monospace font size in pt


def _two(l, r, w):
    l = l[:max(0, w - len(r) - 1)]
    return l + " " * (w - len(l) - len(r)) + r


def receipt_lines(o, w):
    """Plain-text thermal layout as [(text, level)]; level 0 normal, 1 bold, 2 double-size (prominent)."""
    cur, sh, P = o["currency"], o["shop"], o["params"]
    n = lambda a: fmt(a, cur, False)
    L = []

    def wrap(t, lv=0, center=False, ind=""):
        for s in textwrap.wrap(t, w - len(ind)) or [""]:
            L.append((s.center(w).rstrip() if center else ind + s, lv))

    wrap(sh["shop_name"].upper(), 1, True)
    for t in (sh["address"], f"Tel: {sh['phone']}" if sh["phone"] else "", sh["email"],
              f"Tax ID: {sh['tax_id']}" if sh["tax_id"] else ""):
        if t:
            wrap(t, 0, True)
    L.append(("=" * w, 0))
    dt = datetime.fromisoformat(o["created_at"])
    for k, v in (("Receipt", o["receipt_no"]), ("Date", f"{dt:%Y-%m-%d %H:%M}"), ("Cashier", o["cashier"]),
                 ("Customer", o["customer"]), ("Payment", o["payment_method"])):
        if v:
            L.append((_two(k + ":", str(v), w), 0))
    L += [("-" * w, 0), (_two("ITEM", "TOTAL", w), 1), ("-" * w, 0)]
    for i, it in enumerate(o["items"], 1):
        wrap(f"{i}. {it['name']}", 0)
        L.append((_two(f"   {it['qty']} x {n(it['price'])}", n(it["total"]), w), 0))
        if D(it["disc"]) > 0:
            L.append((_two("   Discount", "-" + n(it["disc"]), w), 0))
        if it.get("note"):
            wrap("* " + it["note"], 0, ind="   ")
    L.append(("-" * w, 0))
    L.append((_two("Subtotal", n(o["subtotal"]), w), 0))
    L.append((_two("Total discount", ("-" if D(o["discount"]) > 0 else "") + n(o["discount"]), w), 0))
    L.append((_two(f"Service ({P['service_pct']}%)", n(o["service"]), w), 0))
    L.append((_two(f"Tax ({P['tax_pct']}%)", n(o["tax"]), w), 0))
    L.append((_two("Other fees", n(o["other"]), w), 0))
    L.append(("=" * w, 0))
    L.append((_two("TOTAL", n(o["total"]), w // 2), 2))
    L.append((f"Currency: {cur}", 1))
    L.append((_two("Amount received", n(o["received"]), w), 0))
    L.append((_two("Change due", n(o["change_due"]), w), 0))
    if o["currency"] != o["base_currency"]:
        L.append((f"Rate: 1 {o['base_currency']} = {float(D(o['rate'])):g} {cur}", 0))
    L.append(("=" * w, 0))
    wrap(sh["thanks"], 1, True)
    if o["status"] != "Paid":
        wrap(f"*** {o['status'].upper()} ***", 1, True)
    return L


def thermal_html(o, w):
    L, fs, logo = receipt_lines(o, COLS[w]), FS[w], o["shop"].get("logo")
    body = "".join(f'<div class="l{lv}">{html.escape(t) or "&nbsp;"}</div>' for t, lv in L)
    img = (f'<div style="text-align:center"><img src="data:image/png;base64,{logo}" '
           f'style="max-width:50%;max-height:14mm;filter:grayscale(1) contrast(200%)"></div>') if logo else ""
    h = int(len(L) * fs * 1.25 * 1.34 + (80 if logo else 40) + 60)
    page = f"""<html><head><meta charset="utf-8"><style>
@page {{ size:{w}mm auto; margin:0; }}
body {{ margin:0; background:#fff; color:#000; font-family:'Courier New',Courier,monospace; }}
.r {{ width:{w - 4}mm; margin:0 auto; padding:2mm 0; font-size:{fs}pt; line-height:1.25; }}
.r div {{ white-space:pre; overflow:hidden; }} .l1 {{ font-weight:bold; }} .l2 {{ font-size:2em; font-weight:bold; }}
.bar {{ text-align:center; padding:8px; }} .bar button {{ font-size:16px; padding:10px 24px; cursor:pointer; }}
@media print {{ .bar {{ display:none; }} body {{ width:{w}mm; }} }}
@media screen {{ .r {{ border:1px dashed #999; margin-top:8px; }} }}
</style></head><body><div class="bar"><button onclick="window.print()">🖨 PRINT RECEIPT ({w} mm)</button></div>
<div class="r">{img}{body}</div></body></html>"""
    return page, h


def screen_html(o):
    cur, sh, e = o["currency"], o["shop"], html.escape
    n = lambda a: fmt(a, cur)
    rows = "".join(f"<tr><td>{i}</td><td>{e(it['name'])}</td><td class=r>{it['qty']}</td><td class=r>{n(it['price'])}</td>"
                   f"<td class=r>{n(it['disc'])}</td><td class=r>{n(it['total'])}</td><td>{e(it.get('note') or '')}</td></tr>"
                   for i, it in enumerate(o["items"], 1))
    logo = f'<img src="data:image/png;base64,{sh["logo"]}" style="max-height:60px"><br>' if sh.get("logo") else ""
    P = o["params"]
    sm = "".join(f"<tr><td>{k}</td><td class=r>{v}</td></tr>" for k, v in (
        ("Subtotal", n(o["subtotal"])), ("Total discount", ("-" if D(o["discount"]) > 0 else "") + n(o["discount"])),
        (f"Service charge ({P['service_pct']}%)", n(o["service"])), (f"Tax ({P['tax_pct']}%)", n(o["tax"])),
        ("Other fees", n(o["other"]))))
    rate = (f"<p class=m>Exchange rate used: 1 {o['base_currency']} = {float(D(o['rate'])):g} {cur}</p>"
            if cur != o["base_currency"] else "")
    page = f"""<html><head><meta charset="utf-8"><style>
body{{font-family:Inter,Segoe UI,Arial,sans-serif;color:#222;margin:0;background:#fff}}
.w{{max-width:680px;margin:auto;padding:18px}} h2{{margin:4px 0}} .c{{text-align:center}} .m{{color:#666;font-size:13px}}
table{{width:100%;border-collapse:collapse;font-size:14px;margin:10px 0}} th{{border-bottom:2px solid #222;text-align:left;padding:5px}}
td{{padding:5px;border-bottom:1px solid #ddd}} .r{{text-align:right}}
.tot{{background:#1f2a44;color:#fff;border-radius:10px;padding:12px 16px;display:flex;justify-content:space-between;font-size:24px;font-weight:800}}
.bar{{text-align:center;padding:8px}} button{{font-size:16px;padding:10px 24px;cursor:pointer}}
@media print{{.bar{{display:none}} .tot{{background:#fff;color:#000;border:2px solid #000}}}}
</style></head><body><div class="bar"><button onclick="window.print()">🖨 Print</button></div><div class="w">
<div class="c">{logo}<h2>{e(sh['shop_name'])}</h2><div class="m">{e(sh['address'])}<br>{e(sh['phone'])} · {e(sh['email'])}
{('<br>Tax ID: ' + e(sh['tax_id'])) if sh['tax_id'] else ''}</div></div><hr>
<div class="m">Receipt <b>{o['receipt_no']}</b> · {datetime.fromisoformat(o['created_at']):%Y-%m-%d %H:%M} · Cashier: {e(o['cashier'] or '')}
· Customer: {e(o['customer'] or '-')} · Payment: {e(o['payment_method'])} · Status: {o['status']}</div>
<table><tr><th>No.</th><th>Product</th><th class=r>Qty</th><th class=r>Unit price</th><th class=r>Discount</th><th class=r>Total</th><th>Note</th></tr>{rows}</table>
<table style="width:55%;margin-left:auto">{sm}</table>
<div class="tot"><span>TOTAL ({cur})</span><span>{n(o['total'])}</span></div>
<table style="width:55%;margin-left:auto"><tr><td>Amount received</td><td class=r>{n(o['received'])}</td></tr>
<tr><td>Change due</td><td class=r>{n(o['change_due'])}</td></tr></table>{rate}
<p class="c"><b>{e(sh['thanks'])}</b></p></div></body></html>"""
    return page, 760 + 34 * len(o["items"])


def _ascii(t):
    t = t.replace("đ", "d").replace("Đ", "D")
    return unicodedata.normalize("NFKD", t).encode("ascii", "ignore").decode()


def pdf_bytes(o, w):
    from reportlab.lib.units import mm
    from reportlab.lib.utils import ImageReader
    from reportlab.pdfgen import canvas
    L, fs = receipt_lines(o, COLS[w]), FS[w]
    lh = fs * 1.3
    logo = o["shop"].get("logo")
    H = sum(lh * (2 if lv == 2 else 1) for _, lv in L) + 24 + (44 if logo else 0)
    buf = io.BytesIO()
    c = canvas.Canvas(buf, pagesize=(w * mm, H))
    y = H - 10
    if logo:
        try:
            c.drawImage(ImageReader(io.BytesIO(base64.b64decode(logo))), w * mm / 2 - 30, y - 36, 60, 36,
                        preserveAspectRatio=True, mask="auto")
            y -= 42
        except Exception:
            pass
    for t, lv in L:
        size = fs * (2 if lv == 2 else 1)
        y -= lh * (2 if lv == 2 else 1)
        c.setFont("Courier-Bold" if lv else "Courier", size)
        c.drawString(8, y + lh * 0.25, _ascii(t))
    c.save()
    return buf.getvalue()


def receipt_panel(o, key="r"):
    """Preview + print + PDF download for one order."""
    mode = st.radio("Receipt layout", ["Screen", "58 mm thermal", "80 mm thermal"], horizontal=True, key=f"m_{key}")
    if mode == "Screen":
        page, h = screen_html(o)
    else:
        page, h = thermal_html(o, 58 if mode.startswith("58") else 80)
    components.html(page, height=min(h, 1400), scrolling=True)
    w = 58 if mode.startswith("58") else 80
    st.download_button(f"⬇ Download PDF ({w} mm)", pdf_bytes(o, w), f"{o['receipt_no']}_{w}mm.pdf",
                       "application/pdf", key=f"pdf_{key}")
    if mode != "Screen":
        st.caption("Tip: in the print dialog choose your thermal printer, set margins to *None* and scale to 100%.")


# ======================================================================
# BILLING
# ======================================================================
def calc(lines, cur, disc_type, disc_val, tax_pct, svc_pct, other):
    """Line discounts -> order discount -> service & tax on the net amount -> other fees. All Decimal."""
    gross = line_disc = Decimal(0)
    out = []
    for l in lines:
        qty, price = int(l["qty"]), q(l["price"], cur)
        if qty < 1 or price < 0:
            raise ValueError("Quantity must be at least 1 and prices cannot be negative.")
        g = q(price * qty, cur)
        d = q(g * D(l["disc_pct"]) / 100, cur)
        out.append({**l, "qty": qty, "price": price, "disc": d, "total": g - d})
        gross += g
        line_disc += d
    sub = gross - line_disc
    od = q(sub * D(disc_val) / 100, cur) if disc_type == "%" else q(disc_val, cur)
    od = min(od, sub)
    net = sub - od
    svc, tax, oth = q(net * D(svc_pct) / 100, cur), q(net * D(tax_pct) / 100, cur), q(other, cur)
    return dict(lines=out, gross=gross, line_discount=line_disc, order_discount=od, discount=line_disc + od,
                net=net, service=svc, tax=tax, other=oth, total=net + svc + tax + oth)


def checkout(S, cur, base, rates, res, meta):
    now = datetime.now()
    prefix = f"{S['prefix']}{now:%Y%m%d}"
    keys = ("sku", "name", "category", "qty", "price", "disc", "total", "note")
    items = [{k: (str(l[k]) if isinstance(l[k], Decimal) else l[k]) for k in keys} for l in res["lines"]]
    need = {}
    for it in items:
        if it["sku"] != "CUSTOM":
            need[it["sku"]] = need.get(it["sku"], 0) + it["qty"]
    with conn() as c:
        c.execute("BEGIN IMMEDIATE")
        for sku, n in need.items():
            r = c.execute("SELECT name, stock FROM products WHERE sku=?", (sku,)).fetchone()
            if r and n > r["stock"]:
                raise ValueError(f"Not enough stock for {r['name']} (available: {r['stock']}).")
        last = c.execute("SELECT receipt_no FROM orders WHERE receipt_no LIKE ? ORDER BY receipt_no DESC LIMIT 1",
                         (prefix + "-%",)).fetchone()
        rn = f"{prefix}-{(int(last[0].rsplit('-', 1)[1]) + 1) if last else 1:04d}"
        shop = {k: S[k] for k in ("shop_name", "address", "phone", "email", "tax_id", "logo", "thanks")}
        row = dict(receipt_no=rn, created_at=now.isoformat(timespec="seconds"), cashier=meta["cashier"],
                   customer=meta["customer"], payment_method=meta["method"], currency=cur, base_currency=base,
                   rate=str(rate(rates, base, cur)), subtotal=str(res["gross"]), discount=str(res["discount"]),
                   service=str(res["service"]), tax=str(res["tax"]), other=str(res["other"]), total=str(res["total"]),
                   received=str(meta["received"]), change_due=str(meta["change"]), status="Paid",
                   items=json.dumps(items), params=json.dumps(meta["params"]), shop=json.dumps(shop))
        c.execute(f"INSERT INTO orders({','.join(row)}) VALUES({','.join(':' + k for k in row)})", row)
        for sku, n in need.items():
            c.execute("UPDATE products SET stock=stock-? WHERE sku=?", (n, sku))
    return rn


# ---- cart helpers (widget keys hold the live values: q_/p_/d_/n_ + line id) ----
def add_line(sku, name, category, price, note=""):
    ss = st.session_state
    uid = f"{sku}|{name}|{price}"
    if any(l["uid"] == uid for l in ss.cart):
        ss[f"q_{uid}"] += 1
        return
    ss.cart.append(dict(uid=uid, sku=sku, name=name, category=category))
    ss[f"q_{uid}"], ss[f"p_{uid}"], ss[f"d_{uid}"], ss[f"n_{uid}"] = 1, float(price), 0.0, note


def add_product(p, cur, base, rates):
    price, labels = D(p["price"]), []
    for g, _ in parse_options(p["options"]).items():
        lab, add = st.session_state[f"o_{p['sku']}_{g}"]
        price += add
        labels.append(lab)
    add_line(p["sku"], p["name"] + (f" ({', '.join(labels)})" if labels else ""), p["category"],
             convert(price, base, cur, rates))


def remove_line(uid):
    ss = st.session_state
    ss.cart = [l for l in ss.cart if l["uid"] != uid]
    for k in "qpdn":
        ss.pop(f"{k}_{uid}", None)


def clear_cart():
    for l in list(st.session_state.cart):
        remove_line(l["uid"])
    for k in ("recv", "cust", "disc_val", "other_fee"):
        st.session_state.pop(k, None)


def set_recv(v):
    st.session_state["recv"] = float(v)


def page_billing():
    S = get_settings()
    base, rates = S["default_currency"], all_rates(S)
    ss = st.session_state
    ss.setdefault("cart", [])
    st.title("🛒 New order")
    t = st.columns([2, 4])
    cur = t[0].selectbox("Billing currency", list(CUR), index=list(CUR).index(base), key="bill_cur",
                         format_func=lambda c: f"{c} — {CUR[c][2]}", disabled=bool(ss.cart),
                         help="Locked while the cart has items, so the transaction currency never changes silently.")
    dec = CUR[cur][1]
    step, pf = (1.0, "%.0f") if dec == 0 else (0.01, "%.2f")
    if cur == base:
        t[1].info(f"Prices are in {cur} (shop currency).")
    else:
        t[1].warning(f"Converted from {base}: 1 {base} = {float(rate(rates, base, cur)):,.6g} {cur}. "
                     f"The order will be saved in {cur} with this rate.")
    left, right = st.columns([3, 2], gap="large")

    with left:
        c1, c2 = st.columns([3, 2])
        text = c1.text_input("🔍 Search products", key="bsearch")
        cat = c2.selectbox("Category", ["All"] + CATEGORIES, key="bcat")
        prods = search(text, cat)
        cols = st.columns(3)
        for i, p in enumerate(prods):
            with cols[i % 3], st.container(border=True):
                if p["image"]:
                    st.image(base64.b64decode(p["image"]))
                st.markdown(f"**{p['name']}**")
                st.caption(f"{p['sku']} · stock {p['stock']}")
                for g, ch in parse_options(p["options"]).items():
                    st.selectbox(g, ch, key=f"o_{p['sku']}_{g}", format_func=lambda c: c[0] + (
                        f" (+{fmt(convert(c[1], base, cur, rates), cur)})" if c[1] else ""))
                st.markdown(f"#### {fmt(convert(p['price'], base, cur, rates), cur)}")
                st.button("➕ Add", key=f"a_{p['sku']}", on_click=add_product, args=(p, cur, base, rates),
                          disabled=p["stock"] <= 0)
        if not prods:
            st.info("No products found.")

    with right:
        st.subheader("Current order")
        with st.expander("➕ Custom item / manual price"):
            with st.form("custom", clear_on_submit=True):
                cn = st.text_input("Item name")
                cp = st.number_input(f"Price ({cur})", min_value=0.0, step=step, format=pf)
                if st.form_submit_button("Add custom item") and cn.strip():
                    add_line("CUSTOM", cn.strip(), "Other Products", q(cp, cur))
                    st.rerun()
        if not ss.cart:
            st.info("Cart is empty — tap ➕ Add on a product.")
        lines = []
        for l in list(ss.cart):
            u = l["uid"]
            with st.container(border=True):
                a, b = st.columns([5, 1])
                a.markdown(f"**{l['name']}**")
                b.button("🗑", key=f"x_{u}", on_click=remove_line, args=(u,))
                c = st.columns([1.2, 1.6, 1.2])
                c[0].number_input("Qty", min_value=1, step=1, key=f"q_{u}")
                c[1].number_input("Price", min_value=0.0, step=step, format=pf, key=f"p_{u}")
                c[2].number_input("Disc %", min_value=0.0, max_value=100.0, step=5.0, key=f"d_{u}")
                st.text_input("Note", key=f"n_{u}", placeholder="Special note (optional)", label_visibility="collapsed")
                lines.append(dict(l, qty=ss[f"q_{u}"], price=ss[f"p_{u}"], disc_pct=ss[f"d_{u}"], note=ss[f"n_{u}"]))

        c = st.columns(2)
        dt = c[0].radio("Order discount", ["%", "Fixed"], horizontal=True, key="disc_type")
        dv = c[1].number_input("Discount value", min_value=0.0, step=1.0 if dt == "%" or dec == 0 else 0.01, key="disc_val")
        c = st.columns(3)
        tax = c[0].number_input("Tax %", 0.0, 100.0, float(D(S["tax_pct"])), 0.5, key="tax")
        svc = c[1].number_input("Service %", 0.0, 100.0, float(D(S["service_pct"])), 0.5, key="svc")
        oth = c[2].number_input("Other fee", min_value=0.0, step=step, format=pf, key="other_fee")
        try:
            res = calc(lines, cur, dt, dv, tax, svc, oth)
        except ValueError as e:
            st.error(str(e))
            return
        n = lambda a: fmt(a, cur)
        rows = [("Subtotal", res["gross"]), ("Total discount", res["discount"]), (f"Service ({svc:g}%)", res["service"]),
                (f"Tax ({tax:g}%)", res["tax"]), ("Other fees", res["other"])]
        st.markdown('<div class="totalbox">' + "".join(
            f'<div class="sumrow" style="color:#c9d3ea"><span>{k}</span><span>{n(v)}</span></div>' for k, v in rows)
            + f'<div class="big">{n(res["total"])}</div></div>', unsafe_allow_html=True)

        cust = st.text_input("Customer name (optional)", key="cust")
        cashier = st.text_input("Cashier", S["cashier"], key="cashier")
        method = st.selectbox("Payment method", PAYMENTS, key="pay")
        if method == "Cash":
            r1, r2 = st.columns([3, 2])
            recv = r1.number_input("Amount received", min_value=0.0, step=step, format=pf, key="recv")
            r2.button("Exact", on_click=set_recv, args=(res["total"],))
            received = q(recv, cur)
        else:
            received = res["total"]
        change = max(received - res["total"], Decimal(0))
        st.metric("Change due", n(change))
        if st.button("✅ CHARGE & CREATE RECEIPT", type="primary"):
            try:
                if not lines:
                    raise ValueError("Add at least one item.")
                if received < res["total"]:
                    raise ValueError("Amount received is less than the total.")
                rn = checkout(S, cur, base, rates, res, dict(
                    cashier=cashier, customer=cust.strip(), method=method, received=received, change=change,
                    params=dict(tax_pct=f"{tax:g}", service_pct=f"{svc:g}", discount=f"{dv:g}{'%' if dt == '%' else ''}")))
            except ValueError as e:
                st.error(str(e))
            except Exception as e:  # database errors
                st.error(f"Could not save the order: {e}")
            else:
                clear_cart()
                ss.last = rn
                st.toast(f"Order {rn} saved", icon="✅")
                st.rerun()

    if ss.get("last"):
        o = get_order(ss.last)
        if o:
            st.divider()
            st.success(f"Order {o['receipt_no']} completed")
            receipt_panel(o, "last")


# ======================================================================
# DASHBOARD
# ======================================================================
def page_dashboard():
    st.title("📊 Dashboard")
    rows = dbq("SELECT * FROM orders WHERE status='Paid'")
    if not rows:
        st.info("No paid orders yet. Create your first order in Billing.")
        return
    rates = all_rates(get_settings())
    df = pd.DataFrame(rows)
    df["created_at"] = pd.to_datetime(df["created_at"])
    today = df[df["created_at"].dt.date == date.today()]

    st.subheader("Today (by currency)")
    if today.empty:
        st.caption("No sales today yet.")
    for cur, g in today.groupby("currency"):
        tot = sum((D(v) for v in g["total"]), Decimal(0))
        a, b, c = st.columns(3)
        a.metric(f"Total sales ({cur})", fmt(tot, cur))
        b.metric("Orders", len(g))
        c.metric("Average order value", fmt(tot / len(g), cur))

    st.subheader("Charts")
    present = sorted(df["currency"].unique())
    mode = st.radio("Currency handling", ["Single currency", "Convert all to one currency"], horizontal=True)
    if mode == "Single currency":
        target = st.selectbox("Currency", present)
        df = df[df["currency"] == target]
        df["f"] = 1.0
    else:
        target = st.selectbox("Convert to", list(CUR))
        df["f"] = df["currency"].map(lambda c: float(D(rates[target]) / D(rates[c])))
        st.warning("Converted using the exchange rates saved in Settings: " +
                   ", ".join(f"1 {c} = {float(D(rates[target]) / D(rates[c])):,.6g} {target}" for c in present if c != target))
    df["amt"] = df["total"].map(lambda v: float(D(v))) * df["f"]

    per = st.radio("Period", ["Daily", "Weekly", "Monthly"], horizontal=True)
    rule = {"Daily": "D", "Weekly": "W", "Monthly": "MS"}[per]
    ts = df.set_index("created_at")["amt"].resample(rule).sum().reset_index()
    st.plotly_chart(px.bar(ts, x="created_at", y="amt", labels={"created_at": "", "amt": f"Sales ({target})"},
                           title=f"{per} sales ({target})"))

    items = pd.DataFrame([dict(name=i["name"].split(" (")[0], category=i.get("category", "Other Products"),
                               qty=i["qty"], amt=float(D(i["total"])) * f)
                          for it, f in zip(df["items"], df["f"]) for i in json.loads(it)])
    if not items.empty:
        a, b = st.columns(2)
        best = items.groupby("name")["qty"].sum().nlargest(10).reset_index()
        a.plotly_chart(px.bar(best, x="qty", y="name", orientation="h", title="Best-selling products (units)",
                              labels={"qty": "Units", "name": ""}).update_yaxes(autorange="reversed"))
        cat = items.groupby("category")["amt"].sum().reset_index()
        b.plotly_chart(px.pie(cat, names="category", values="amt", title=f"Sales by category ({target})"))

    st.subheader("Sales by currency (native amounts, not combined)")
    full = pd.DataFrame(rows)
    out = [dict(Currency=c, Orders=len(g), Sales=fmt(sum((D(v) for v in g["total"]), Decimal(0)), c))
           for c, g in full.groupby("currency")]
    st.dataframe(pd.DataFrame(out), hide_index=True)


# ======================================================================
# ORDERS, SETTINGS, MAIN
# ======================================================================


def page_orders():
    st.title("🧾 Order history")
    rows = dbq("SELECT * FROM orders ORDER BY id DESC")
    if not rows:
        st.info("No orders yet.")
        return
    df = pd.DataFrame(rows)
    df["date"] = pd.to_datetime(df["created_at"]).dt.date
    c = st.columns(4)
    text = c[0].text_input("Search receipt / customer")
    d1 = c[1].date_input("From", df["date"].min())
    d2 = c[2].date_input("To", df["date"].max())
    pm = c[3].multiselect("Payment method", PAYMENTS)
    f = df[(df["date"] >= d1) & (df["date"] <= d2)]
    if pm:
        f = f[f["payment_method"].isin(pm)]
    if text:
        f = f[f["receipt_no"].str.contains(text, case=False) | f["customer"].fillna("").str.contains(text, case=False)]
    show = f[["receipt_no", "created_at", "customer", "total", "currency", "payment_method", "status"]]
    st.dataframe(show, hide_index=True)
    a, b = st.columns(2)
    a.download_button("⬇ Export CSV", show.to_csv(index=False).encode("utf-8-sig"), "orders.csv", "text/csv")
    import json
    items = pd.DataFrame([dict(receipt_no=r["receipt_no"], currency=r["currency"], **i)
                          for _, r in f.iterrows() for i in json.loads(r["items"])])
    buf = io.BytesIO()
    with pd.ExcelWriter(buf, engine="openpyxl") as xw:
        show.to_excel(xw, "Orders", index=False)
        items.to_excel(xw, "Items", index=False)
    b.download_button("⬇ Export Excel", buf.getvalue(), "orders.xlsx",
                      "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet")
    if f.empty:
        return
    sel = st.selectbox("Open receipt (view / reprint)", f["receipt_no"].tolist())
    o = get_order(sel)
    receipt_panel(o, "h")
    if o["status"] == "Paid":
        ok = st.checkbox("I confirm I want to void this order (stock will be restored)")
        if st.button("🚫 Void order", disabled=not ok):
            with conn() as cx:
                cx.execute("UPDATE orders SET status='Void' WHERE receipt_no=?", (sel,))
                for it in o["items"]:
                    if it["sku"] != "CUSTOM":
                        cx.execute("UPDATE products SET stock=stock+? WHERE sku=?", (it["qty"], it["sku"]))
            st.toast("Order voided", icon="🚫")
            st.rerun()


def page_settings():
    ss = st.session_state
    st.title("⚙️ Settings")
    S = get_settings()
    with st.form("shop"):
        a, b = st.columns(2)
        v = dict(
            shop_name=a.text_input("Shop name", S["shop_name"]), address=b.text_input("Address", S["address"]),
            phone=a.text_input("Phone", S["phone"]), email=b.text_input("Email", S["email"]),
            tax_id=a.text_input("Tax ID (optional)", S["tax_id"]), cashier=b.text_input("Default cashier", S["cashier"]),
            thanks=a.text_input("Thank-you message", S["thanks"]), prefix=b.text_input("Receipt prefix", S["prefix"]),
            default_currency=a.selectbox("Default currency", list(CUR), index=list(CUR).index(S["default_currency"])),
            tax_pct=str(b.number_input("Default tax %", 0.0, 100.0, float(D(S["tax_pct"])), 0.5)),
            service_pct=str(a.number_input("Default service charge %", 0.0, 100.0, float(D(S["service_pct"])), 0.5)))
        up = b.file_uploader("Shop logo (PNG/JPG)", type=["png", "jpg", "jpeg"])
        rm = st.checkbox("Remove current logo")
        if st.form_submit_button("💾 Save shop settings", type="primary"):
            v["logo"] = "" if rm else (base64.b64encode(up.getvalue()).decode() if up else S["logo"])
            v["prefix"] = "".join(ch for ch in v["prefix"] if ch.isalnum()) or "R"
            save_settings(v)
            st.toast("Settings saved", icon="✅")
            st.rerun()

    st.subheader("Exchange rates (units per 1 USD)")
    st.caption("Manual rates are used for conversion. Live rates come from open.er-api.com and need internet access; "
               "if the request fails your manual rates stay in use.")
    rv = ss.setdefault("rv", 0)
    if st.button("🌐 Fetch live rates"):
        try:
            save_settings({"rates": fetch_live()})
            ss.rv += 1
            st.success("Live rates saved.")
        except Exception as e:
            st.error(f"Could not fetch live rates ({e}). Manual rates remain in use.")
    r = all_rates(get_settings())
    ed = st.data_editor(pd.DataFrame({"currency": list(CUR), "per_1_USD": [float(D(r[c])) for c in CUR]}),
                        disabled=["currency"], hide_index=True, key=f"rates_{ss.rv}",
                        column_config={"per_1_USD": st.column_config.NumberColumn(min_value=0.000001, format="%.6f")})
    if st.button("💾 Save manual rates"):
        new = {row.currency: str(row.per_1_USD) for row in ed.itertuples()}
        new["USD"] = "1"
        if any(D(x) <= 0 for x in new.values()):
            st.error("Rates must be positive.")
        else:
            save_settings({"rates": new})
            ss.rv += 1
            st.toast("Rates saved", icon="✅")
            st.rerun()


PAGES = {"🛒 Billing": page_billing, "🧾 Orders": page_orders, "📦 Products": page_products,
         "📊 Dashboard": page_dashboard, "⚙️ Settings": page_settings}


def main():
    st.set_page_config("POS Billing", "🧾", layout="wide")
    init_db()
    st.markdown(f"<style>{CSS}</style>", unsafe_allow_html=True)
    st.sidebar.markdown("## 🧾 POS Billing")
    PAGES[st.sidebar.radio("Menu", list(PAGES), label_visibility="collapsed")]()


if __name__ == "__main__":
    main()

