# bimbimbambam
ketoannganhang
"""
Deposit Interest Calculator (Streamlit)
Run:  pip install streamlit pandas
      streamlit run deposit_calculator.py
"""
import math

import pandas as pd
import streamlit as st

st.set_page_config(page_title="Deposit Interest Calculator", page_icon="🏦", layout="wide")

# ----------------------------------------------------------------------------
# Configuration
# ----------------------------------------------------------------------------
CURRENCIES = {  # code: (decimals, default deposit, step)
    "VND": (0, 100_000_000, 1_000_000),
    "USD": (2, 10_000, 100),
    "EUR": (2, 10_000, 100),
}
COMPOUNDING = {  # label: payments/compounding per year (0 = simple interest)
    "Simple interest (paid at maturity)": 0,
    "Compound - annually (1x/year)": 1,
    "Compound - semi-annually (2x/year)": 2,
    "Compound - quarterly (4x/year)": 4,
    "Compound - monthly (12x/year)": 12,
}


# ----------------------------------------------------------------------------
# Core calculation
# ----------------------------------------------------------------------------
def balance_at(principal: float, rate: float, freq: int, months: int) -> float:
    """Balance (principal + accrued interest) after `months`."""
    t = months / 12
    if freq == 0:  # simple interest
        return principal * (1 + rate * t)
    return principal * (1 + rate / freq) ** (freq * t)


def build_schedule(principal: float, rate: float, freq: int, total_months: int) -> pd.DataFrame:
    """Year-by-year schedule (last row may be a partial year)."""
    checkpoints = list(range(12, total_months, 12)) + [total_months]
    rows, prev_bal, prev_m = [], principal, 0
    for m in checkpoints:
        bal = balance_at(principal, rate, freq, m)
        interest = bal - prev_bal
        span = m - prev_m
        year_no = math.ceil(m / 12)
        rows.append(
            {
                "Period": f"Year {year_no}" if span == 12 else f"Year {year_no} ({span} mo)",
                "Chart": f"Y{year_no:02d}",
                "Opening balance": prev_bal,
                "Interest earned": interest,
                "Closing balance": bal,
                "Interest on opening balance (%)": interest / prev_bal * 100,
                "Cumulative interest": bal - principal,
                "Cumulative return on deposit (%)": (bal - principal) / principal * 100,
            }
        )
        prev_bal, prev_m = bal, m
    return pd.DataFrame(rows)


# ----------------------------------------------------------------------------
# Sidebar - inputs
# ----------------------------------------------------------------------------
st.sidebar.header("Deposit information")
currency = st.sidebar.selectbox("Currency", list(CURRENCIES))
dec, default_amt, step = CURRENCIES[currency]


def money(x: float) -> str:
    return f"{x:,.{dec}f} {currency}"


principal = st.sidebar.number_input(
    f"Total deposit ({currency})",
    min_value=0.0,
    value=float(default_amt),
    step=float(step),
    format="%.0f" if dec == 0 else "%.2f",
    key=f"principal_{currency}",
)
rate_pct = st.sidebar.number_input(
    "Expected interest rate (% per year)", min_value=0.0, max_value=100.0, value=6.0, step=0.05, format="%.2f"
)
c1, c2 = st.sidebar.columns(2)
years = c1.number_input("Years", min_value=0, max_value=50, value=3, step=1)
months = c2.number_input("Months", min_value=0, max_value=11, value=0, step=1)
comp_label = st.sidebar.selectbox("Interest method", list(COMPOUNDING), index=1)
tax_pct = st.sidebar.number_input(
    "Tax on interest (%)", min_value=0.0, max_value=100.0, value=0.0, step=0.5,
    help="Optional withholding tax on interest income. Set 0 if not applicable.",
)

total_months = int(years * 12 + months)
freq = COMPOUNDING[comp_label]
rate = rate_pct / 100

# ----------------------------------------------------------------------------
# Header + validation
# ----------------------------------------------------------------------------
st.title("🏦 Deposit Interest Calculator")
st.caption("Estimate interest, maturity value and yearly growth of a term deposit.")

if principal <= 0 or total_months <= 0:
    st.warning("Please enter a deposit amount greater than 0 and a deposit period of at least 1 month.")
    st.stop()

# ----------------------------------------------------------------------------
# Calculations
# ----------------------------------------------------------------------------
schedule = build_schedule(principal, rate, freq, total_months)
gross_balance = balance_at(principal, rate, freq, total_months)
gross_interest = gross_balance - principal
tax_amount = gross_interest * tax_pct / 100
net_interest = gross_interest - tax_amount
maturity_value = principal + net_interest
total_return_pct = net_interest / principal * 100
years_float = total_months / 12
avg_interest_year = net_interest / years_float
ear_pct = ((gross_balance / principal) ** (1 / years_float) - 1) * 100  # effective annual rate (pre-tax)

# ----------------------------------------------------------------------------
# 1) Key results
# ----------------------------------------------------------------------------
st.subheader("1. Key results")
a, b, c, d = st.columns(4)
a.metric("Total deposit", money(principal))
b.metric("Deposit period", f"{years} yr {months} mo" if months else f"{years} yr")
c.metric("Total interest (net)", money(net_interest))
d.metric("Maturity value", money(maturity_value))

e, f, g, h = st.columns(4)
e.metric("Nominal rate", f"{rate_pct:.2f}% / year")
f.metric("Effective annual rate (EAR)", f"{ear_pct:.3f}%")
g.metric("Avg. interest per year", money(avg_interest_year))
h.metric("Total return on deposit", f"{total_return_pct:.2f}%")

# ----------------------------------------------------------------------------
# 2) Interest per year (amount + percent)
# ----------------------------------------------------------------------------
st.subheader("2. Interest calculated per year")
show = schedule.drop(columns="Chart").copy()
for col in ["Opening balance", "Interest earned", "Closing balance", "Cumulative interest"]:
    show[col] = show[col].map(lambda v: f"{v:,.{dec}f}")
for col in ["Interest on opening balance (%)", "Cumulative return on deposit (%)"]:
    show[col] = show[col].map(lambda v: f"{v:.2f}%")
st.dataframe(show, use_container_width=True, hide_index=True)
st.caption(f"Amounts in {currency}. Schedule shows gross interest before tax.")

# ----------------------------------------------------------------------------
# 3) Charts
# ----------------------------------------------------------------------------
st.subheader("3. Growth overview")
left, right = st.columns(2)

growth = pd.concat(
    [
        pd.DataFrame({"Chart": ["Y00"], "Balance": [principal]}),
        schedule[["Chart", "Closing balance"]].rename(columns={"Closing balance": "Balance"}),
    ]
).set_index("Chart")
left.markdown("**Deposit balance over time**")
left.line_chart(growth)

right.markdown("**Interest earned per year**")
right.bar_chart(schedule.set_index("Chart")[["Interest earned"]])

# ----------------------------------------------------------------------------
# 4) Summary board
# ----------------------------------------------------------------------------
st.subheader("4. Summary board")
summary = pd.DataFrame(
    {
        "Item": [
            "Total deposit (principal)",
            "Expected interest rate",
            "Interest method",
            "Deposit period",
            "Gross interest",
            f"Tax on interest ({tax_pct:.1f}%)",
            "Net interest",
            "Maturity value (principal + net interest)",
            "Total return on deposit",
            "Effective annual rate (EAR, pre-tax)",
        ],
        "Value": [
            money(principal),
            f"{rate_pct:.2f}% per year",
            comp_label,
            f"{total_months} months ({years_float:.2f} years)",
            money(gross_interest),
            money(tax_amount),
            money(net_interest),
            money(maturity_value),
            f"{total_return_pct:.2f}%",
            f"{ear_pct:.3f}%",
        ],
    }
)
st.table(summary.set_index("Item"))

st.success(
    f"A deposit of **{money(principal)}** at **{rate_pct:.2f}%/year** for **{total_months} months** "
    f"earns **{money(net_interest)}** in interest ({total_return_pct:.2f}% of the deposit), "
    f"reaching **{money(maturity_value)}** at maturity."
)

st.download_button(
    "⬇️ Download schedule (CSV)",
    data=schedule.drop(columns="Chart").to_csv(index=False).encode("utf-8"),
    file_name="deposit_schedule.csv",
    mime="text/csv",
)

st.info(
    "Notes: Partial-period interest uses the same rate pro-rata (months/12). Actual bank products may use "
    "different day-count conventions (e.g. actual/365), early-withdrawal rules or rate changes. "
    "This tool provides estimates only, not financial advice."
)
streamlit
