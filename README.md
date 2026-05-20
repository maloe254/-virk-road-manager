# -virk-road-manager
 VIRK 2.0 Road Construction Project Manager
import streamlit as st
import pandas as pd
import numpy as np
from dataclasses import dataclass, field
from typing import List, Dict, Optional
from enum import Enum
import json

# ============================================================
# VIRK 2.0 STREAMLIT WEB APP
# ============================================================
# Save this as app.py
# Run: streamlit run app.py

st.set_page_config(page_title="VIRK Road Manager", page_icon="🛣️", layout="wide")

# --- CSS for clean look ---
st.markdown("""
<style>
    .main-header { font-size: 36px; font-weight: bold; color: #1f4e79; }
    .sub-header { font-size: 20px; font-weight: 600; color: #2c3e50; margin-top: 20px; }
    .metric-box { background-color: #f0f2f6; border-radius: 10px; padding: 15px; }
    .warning { background-color: #fff3cd; border-left: 5px solid #ffc107; padding: 10px; }
    .success { background-color: #d4edda; border-left: 5px solid #28a745; padding: 10px; }
    .danger { background-color: #f8d7da; border-left: 5px solid #dc3545; padding: 10px; }
</style>
""", unsafe_allow_html=True)

# ============================================================
# CORE ENGINE (same as built before)
# ============================================================

class RiskCategory(Enum):
    GEOTECHNICAL = "Geotechnical"
    FINANCIAL = "Financial"
    WEATHER = "Weather"
    LOGISTICS = "Logistics"
    SOCIAL = "Social"

@dataclass
class ThreePointEstimate:
    optimistic: float
    most_likely: float
    pessimistic: float
    weather_factor: float = 0.85

    @property
    def weighted_mean(self) -> float:
        return (self.optimistic + 4 * self.most_likely + self.pessimistic) / 6

    @property
    def realistic_daily(self) -> float:
        return self.weighted_mean * self.weather_factor

@dataclass
class BillItem:
    bill_no: str
    description: str
    unit: str
    quantity: float
    teams: int = 1
    production: ThreePointEstimate = None
    time_frame_weeks: str = ""
    start_chainage_km: float = 0.0
    end_chainage_km: float = 0.0
    foreman: int = 0
    labourers: int = 0
    masons: int = 0
    operators: int = 0
    dozers: int = 0
    excavators: int = 0
    graders: int = 0
    rollers_12t: int = 0
    tippers_16t: int = 0
    diesel_litres: float = 0
    cement_bags: float = 0
    bitumen_litres: float = 0
    aggregate_tonnes: float = 0
    direct_cost_ksh: float = 0.0

    @property
    def days_required(self) -> float:
        if self.production and self.production.realistic_daily > 0:
            return np.ceil(self.quantity / (self.production.realistic_daily * self.teams))
        return 0.0

    @property
    def crew_speed_km_day(self) -> float:
        length_km = self.end_chainage_km - self.start_chainage_km
        if length_km > 0 and self.days_required > 0:
            return length_km / self.days_required
        return 0.0

@dataclass
class Machine:
    name: str
    quantity: int
    unit_cost_new: float
    age_years: int

    @property
    def utilization_factor(self) -> float:
        if self.age_years <= 1: return 1.00
        if self.age_years <= 3: return 0.90
        if self.age_years <= 5: return 0.75
        return 0.60

    @property
    def depreciated_value(self) -> float:
        return self.unit_cost_new * ((0.8) ** self.age_years)

    @property
    def total_capital_cost(self) -> float:
        return self.unit_cost_new * self.quantity

    @property
    def effective_output_factor(self) -> float:
        return self.utilization_factor * self.quantity

@dataclass
class RiskItem:
    risk_id: str
    description: str
    category: RiskCategory
    probability: float
    impact_ksh: float
    mitigation_cost_ksh: float = 0.0
    owner: str = ""

    @property
    def expected_value(self) -> float:
        return self.probability * self.impact_ksh

@dataclass
class LabourTrade:
    trade_name: str
    daily_rate: float
    total_days: int
    target_output_unit: str = "m3"
    target_output_qty: float = 0.0
    bonus_threshold_pct: float = 0.05
    bonus_rate_pct: float = 0.10

    @property
    def base_cost(self) -> float:
        return self.daily_rate * self.total_days

    def total_cost_with_bonus(self, actual_output_pct: float = 1.0) -> float:
        bonus = 0.0
        if actual_output_pct >= (1 + self.bonus_threshold_pct):
            bonus = self.base_cost * self.bonus_rate_pct
        return self.base_cost + bonus

@dataclass
class Project:
    name: str = "VIRK Road Project"
    length_km: float = 121.0
    duration_months: int = 42
    contract_sum_ksh: float = 4_975_000_000
    vat_rate: float = 0.16

    bill_items: List[BillItem] = field(default_factory=list)
    machines: List[Machine] = field(default_factory=list)
    risks: List[RiskItem] = field(default_factory=list)
    labour_trades: List[LabourTrade] = field(default_factory=list)

    head_office_monthly: float = 2_000_000
    maintenance_monthly: float = 3_000_000

    def add_bill_item(self, item: BillItem):
        self.bill_items.append(item)

    def total_direct_cost(self) -> float:
        return sum(i.direct_cost_ksh for i in self.bill_items)

    def total_risk_contingency(self) -> float:
        ev_total = sum(r.expected_value for r in self.risks)
        mitigation_total = sum(r.mitigation_cost_ksh for r in self.risks)
        return ev_total + (0.10 * mitigation_total)

    def total_labour_cost(self, actual_productivity: Dict[str, float] = None) -> float:
        actual_productivity = actual_productivity or {}
        total = 0.0
        for trade in self.labour_trades:
            pct = actual_productivity.get(trade.trade_name, 1.0)
            total += trade.total_cost_with_bonus(pct)
        return total

    def total_machine_capital(self) -> float:
        return sum(m.total_capital_cost for m in self.machines)

    def total_depreciated_machine_value(self) -> float:
        return sum(m.depreciated_value * m.quantity for m in self.machines)

    def projected_profit(self) -> float:
        direct = self.total_direct_cost()
        labour = self.total_labour_cost()
        plant = self.total_depreciated_machine_value()
        hoo = self.head_office_monthly * self.duration_months
        maint = self.maintenance_monthly * 36
        risk_reserve = self.total_risk_contingency()
        vo = direct * 0.10
        contingency = direct * 0.07
        total_exp = direct + labour + plant + hoo + maint + vo + contingency + risk_reserve
        return self.contract_sum_ksh - total_exp

    def schedule_by_chainage(self) -> pd.DataFrame:
        rows = []
        for item in self.bill_items:
            if item.start_chainage_km != item.end_chainage_km:
                rows.append({
                    "Bill": item.bill_no,
                    "Description": item.description,
                    "Start_km": item.start_chainage_km,
                    "End_km": item.end_chainage_km,
                    "Days": item.days_required,
                    "Crew_Speed_km_day": round(item.crew_speed_km_day, 3),
                    "Dozers": item.dozers,
                    "Excavators": item.excavators,
                    "Labourers": item.labourers,
                    "Realistic_Daily": item.production.realistic_daily if item.production else 0
                })
        return pd.DataFrame(rows)

# ============================================================
# DEMO DATA LOADER
# ============================================================

def load_demo_project() -> Project:
    p = Project(
        name="121km Rural Road - Double Seal Tarmac",
        length_km=121.0,
        duration_months=42,
        contract_sum_ksh=4_975_000_000
    )

    items = [
        BillItem(
            bill_no="4.01", description="Site Clearance", unit="Ha", quantity=120,
            production=ThreePointEstimate(0.8, 0.5, 0.3, 0.90),
            start_chainage_km=0, end_chainage_km=121,
            foreman=1, labourers=6, dozers=1, direct_cost_ksh=45_000_000
        ),
        BillItem(
            bill_no="5.01", description="Fill in soft materials", unit="m3", quantity=429000,
            production=ThreePointEstimate(1000, 800, 400, 0.85),
            start_chainage_km=0, end_chainage_km=60,
            teams=2, foreman=2, labourers=20, dozers=2, tippers_16t=10, direct_cost_ksh=280_000_000
        ),
        BillItem(
            bill_no="5.04", description="Cut to spoil soft", unit="m3", quantity=480000,
            production=ThreePointEstimate(1200, 800, 400, 0.85),
            start_chainage_km=60, end_chainage_km=121,
            teams=2, foreman=2, labourers=20, excavators=4, tippers_16t=12, direct_cost_ksh=320_000_000
        ),
        BillItem(
            bill_no="12.01", description="Gravel sub-base", unit="m3", quantity=216500,
            production=ThreePointEstimate(400, 300, 150, 0.90),
            start_chainage_km=0, end_chainage_km=121,
            foreman=2, labourers=15, graders=2, rollers_12t=3, direct_cost_ksh=180_000_000
        ),
        BillItem(
            bill_no="12.02", description="Gravel base", unit="m3", quantity=148500,
            production=ThreePointEstimate(400, 300, 150, 0.90),
            start_chainage_km=0, end_chainage_km=121,
            foreman=2, labourers=12, graders=2, rollers_12t=2, direct_cost_ksh=140_000_000
        ),
        BillItem(
            bill_no="15.01", description="MC-30 Prime", unit="lt/m2", quantity=1108800,
            production=ThreePointEstimate(5000, 4000, 2000, 0.95),
            start_chainage_km=0, end_chainage_km=121,
            operators=2, labourers=4, direct_cost_ksh=120_000_000
        ),
        BillItem(
            bill_no="15.03", description="First seal 14/20 chips", unit="m3", quantity=15400,
            production=ThreePointEstimate(60, 45, 25, 0.95),
            start_chainage_km=0, end_chainage_km=121,
            operators=2, labourers=8, direct_cost_ksh=85_000_000
        ),
    ]
    for it in items:
        p.add_bill_item(it)

    p.machines = [
        Machine("Dozer", 2, 28_000_000, 0),
        Machine("Excavator", 4, 25_000_000, 2),
        Machine("Excavator/Breaker", 2, 30_000_000, 4),
        Machine("Wheel Loader", 3, 30_000_000, 2),
        Machine("12-ton Roller", 5, 15_000_000, 4),
        Machine("Grader", 4, 23_000_000, 4),
        Machine("16-ton Tipper", 14, 10_000_000, 2),
        Machine("Water Bowser", 6, 12_000_000, 4),
    ]

    p.risks = [
        RiskItem("R-01", "Fuel price +30%", RiskCategory.FINANCIAL, 0.40, 165_000_000, 20_000_000, "Procurement"),
        RiskItem("R-02", "Hard rock exceeds 10%", RiskCategory.GEOTECHNICAL, 0.25, 80_000_000, 5_000_000, "Geologist"),
        RiskItem("R-03", "Rain days > 15%", RiskCategory.WEATHER, 0.60, 45_000_000, 10_000_000, "Planning"),
        RiskItem("R-04", "Bitumen supply delay", RiskCategory.LOGISTICS, 0.30, 50_000_000, 8_000_000, "Logistics"),
        RiskItem("R-05", "Community disputes", RiskCategory.SOCIAL, 0.20, 40_000_000, 5_000_000, "CSR"),
    ]

    p.labour_trades = [
        LabourTrade("Foreman", 1500, 21000, "m3", 800, 0.05, 0.10),
        LabourTrade("Mason", 1500, 10300, "m2", 40, 0.05, 0.10),
        LabourTrade("Labourer", 550, 130000, "m3", 50, 0.05, 0.10),
        LabourTrade("Operator", 1500, 22000, "km", 2, 0.05, 0.10),
        LabourTrade("Steel Fixer", 1300, 7700, "kg", 500, 0.05, 0.10),
    ]

    return p

# ============================================================
# STREAMLIT UI
# ============================================================

st.markdown('<div class="main-header">🛣️ VIRK 2.0 Road Manager</div>', unsafe_allow_html=True)
st.markdown("*Built for rural road contractors. No expensive software license required.*")

# Initialize project in session state
if 'project' not in st.session_state:
    st.session_state.project = load_demo_project()

project = st.session_state.project

# --- SIDEBAR NAVIGATION ---
st.sidebar.title("📂 Menu")
screen = st.sidebar.radio(
    "Select Screen:",
    ["🏠 Dashboard", "🗺️ Chainage Map", "📋 BOQ & Resources", "⚠️ Risk Register", 
     "👷 Labour & Bonus", "💰 Finance & Cash Flow", "🔧 Machine Fleet"]
)

st.sidebar.markdown("---")
st.sidebar.markdown("**Project:**")
st.sidebar.markdown(f"{project.name}")
st.sidebar.markdown(f"Length: **{project.length_km} km**")
st.sidebar.markdown(f"Duration: **{project.duration_months} months**")
st.sidebar.markdown(f"Contract: **Ksh {project.contract_sum_ksh/1e9:.3f}B**")

# ============================================================
# SCREEN: DASHBOARD
# ============================================================
if screen == "🏠 Dashboard":
    st.markdown('<div class="sub-header">Executive Summary</div>', unsafe_allow_html=True)

    col1, col2, col3, col4 = st.columns(4)

    direct = project.total_direct_cost()
    labour = project.total_labour_cost()
    plant = project.total_depreciated_machine_value()
    risk = project.total_risk_contingency()
    profit = project.projected_profit()

    with col1:
        st.metric("Contract Sum", f"Ksh {project.contract_sum_ksh/1e9:.2f}B")
    with col2:
        st.metric("Direct Cost", f"Ksh {direct/1e9:.2f}B")
    with col3:
        st.metric("Plant Value", f"Ksh {plant/1e9:.2f}B")
    with col4:
        st.metric("Projected Profit", f"Ksh {profit/1e9:.2f}B", f"{profit/project.contract_sum_ksh:.0%}")

    st.markdown("---")

    c1, c2 = st.columns(2)
    with c1:
        st.markdown('<div class="sub-header">Bill Items Overview</div>', unsafe_allow_html=True)
        bill_df = pd.DataFrame([
            {"Bill": i.bill_no, "Description": i.description, "Qty": f"{i.quantity:,.0f}", 
             "Unit": i.unit, "Days": i.days_required, "Daily Output": f"{i.production.realistic_daily:,.0f}" if i.production else "N/A"}
            for i in project.bill_items
        ])
        st.dataframe(bill_df, use_container_width=True)

    with c2:
        st.markdown('<div class="sub-header">Risk Exposure</div>', unsafe_allow_html=True)
        risk_df = pd.DataFrame([
            {"ID": r.risk_id, "Risk": r.description[:30], "Prob": f"{r.probability:.0%}", 
             "Impact (M)": f"Ksh {r.impact_ksh/1e6:.1f}M", "Expected (M)": f"Ksh {r.expected_value/1e6:.1f}M"}
            for r in project.risks
        ])
        st.dataframe(risk_df, use_container_width=True)
        st.markdown(f"**Total Contingency Required: Ksh {risk/1e6:.1f}M**")

# ============================================================
# SCREEN: CHAINAGE MAP
# ============================================================
elif screen == "🗺️ Chainage Map":
    st.markdown('<div class="sub-header">Time-Location Schedule (Chainage View)</div>', unsafe_allow_html=True)
    st.info("Visualize where each crew is working along the 121km road. Detect spatial clashes automatically.")

    chainage_df = project.schedule_by_chainage()

    st.dataframe(chainage_df, use_container_width=True)

    # Simple clash detection
    st.markdown("---")
    st.markdown('<div class="sub-header">Spatial Clash Detection</div>', unsafe_allow_html=True)

    clashes = []
    items = [i for i in project.bill_items if i.start_chainage_km != i.end_chainage_km]
    for i in range(len(items)):
        for j in range(i+1, len(items)):
            a, b = items[i], items[j]
            if max(a.start_chainage_km, b.start_chainage_km) < min(a.end_chainage_km, b.end_chainage_km):
                overlap_start = max(a.start_chainage_km, b.start_chainage_km)
                overlap_end = min(a.end_chainage_km, b.end_chainage_km)
                clashes.append({
                    "Activity A": f"{a.bill_no} ({a.description[:20]})",
                    "Activity B": f"{b.bill_no} ({b.description[:20]})",
                    "Overlap_km": f"{overlap_start:.0f} - {overlap_end:.0f}",
                    "Action": "⚠️ Check crew availability"
                })

    if clashes:
        st.markdown('<div class="warning">Potential spatial overlaps detected:</div>', unsafe_allow_html=True)
        st.dataframe(pd.DataFrame(clashes), use_container_width=True)
    else:
        st.markdown('<div class="success">No spatial clashes detected.</div>', unsafe_allow_html=True)

# ============================================================
# SCREEN: BOQ & RESOURCES
# ============================================================
elif screen == "📋 BOQ & Resources":
    st.markdown('<div class="sub-header">Bill of Quantities with 3-Point Estimates</div>', unsafe_allow_html=True)
    st.info("Adjust the Optimistic / Most Likely / Pessimistic sliders to see how realistic daily output changes.")

    selected_item = st.selectbox("Select Bill Item:", 
                                  [(f"{i.bill_no} - {i.description}", idx) for idx, i in enumerate(project.bill_items)])

    idx = selected_item[1]
    item = project.bill_items[idx]

    col1, col2 = st.columns([1, 2])

    with col1:
        st.markdown("**Item Details**")
        st.write(f"**Bill No:** {item.bill_no}")
        st.write(f"**Description:** {item.description}")
        st.write(f"**Quantity:** {item.quantity:,.0f} {item.unit}")
        st.write(f"**Teams:** {item.teams}")
        st.write(f"**Direct Cost:** Ksh {item.direct_cost_ksh:,.0f}")

    with col2:
        if item.production:
            st.markdown("**3-Point Production Estimate**")

            opt = st.slider("Optimistic (best day)", 0.0, item.production.optimistic*2, item.production.optimistic)
            ml = st.slider("Most Likely (normal day)", 0.0, item.production.most_likely*2, item.production.most_likely)
            pess = st.slider("Pessimistic (worst day)", 0.0, item.production.pessimistic*2, item.production.pessimistic)
            weather = st.slider("Weather Factor", 0.5, 1.0, item.production.weather_factor, 0.05)

            tpe = ThreePointEstimate(opt, ml, pess, weather)

            st.markdown("---")
            c1, c2, c3 = st.columns(3)
            with c1:
                st.metric("Weighted Mean", f"{tpe.weighted_mean:,.0f}")
            with c2:
                st.metric("Realistic Daily", f"{tpe.realistic_daily:,.0f}")
            with c3:
                days = np.ceil(item.quantity / (tpe.realistic_daily * item.teams))
                st.metric("Days Required", f"{days:,.0f}")

    st.markdown("---")
    st.markdown('<div class="sub-header">Resource Loading</div>', unsafe_allow_html=True)

    res_df = pd.DataFrame([
        {"Resource": "Foreman", "Count": item.foreman},
        {"Resource": "Labourers", "Count": item.labourers},
        {"Resource": "Masons", "Count": item.masons},
        {"Resource": "Operators", "Count": item.operators},
        {"Resource": "Dozers", "Count": item.dozers},
        {"Resource": "Excavators", "Count": item.excavators},
        {"Resource": "Graders", "Count": item.graders},
        {"Resource": "12-ton Rollers", "Count": item.rollers_12t},
        {"Resource": "16-ton Tippers", "Count": item.tippers_16t},
    ])
    res_df = res_df[res_df["Count"] > 0]
    st.dataframe(res_df, use_container_width=True)

# ============================================================
# SCREEN: RISK REGISTER
# ============================================================
elif screen == "⚠️ Risk Register":
    st.markdown('<div class="sub-header">Evidence-Based Contingency Calculator</div>', unsafe_allow_html=True)
    st.info("Adjust probability sliders to see how total contingency changes. No more flat 7% guesswork.")

    total_ev = 0
    risk_rows = []

    for r in project.risks:
        col1, col2, col3 = st.columns([2, 1, 1])
        with col1:
            st.markdown(f"**{r.risk_id}: {r.description}**")
            st.caption(f"Category: {r.category.value} | Owner: {r.owner}")
        with col2:
            prob = st.slider(f"Probability ({r.risk_id})", 0.0, 1.0, r.probability, 0.05, key=r.risk_id)
        with col3:
            st.write(f"Impact: Ksh {r.impact_ksh/1e6:.1f}M")
            ev = prob * r.impact_ksh
            st.write(f"Expected Value: **Ksh {ev/1e6:.1f}M**")
            total_ev += ev

        risk_rows.append({
            "ID": r.risk_id,
            "Description": r.description,
            "Probability": f"{prob:.0%}",
            "Impact_M": r.impact_ksh/1e6,
            "EV_M": ev/1e6,
            "Mitigation_M": r.mitigation_cost_ksh/1e6
        })
        st.markdown("---")

    mitigation_total = sum(r.mitigation_cost_ksh for r in project.risks)
    contingency = total_ev + (0.10 * mitigation_total)

    st.markdown(f"### Total Expected Value: Ksh {total_ev/1e6:.1f}M")
    st.markdown(f"### Mitigation Reserve (10%): Ksh {(0.10*mitigation_total)/1e6:.1f}M")
    st.markdown(f"### **RECOMMENDED CONTINGENCY: Ksh {contingency/1e6:.1f}M**")

    if contingency > project.total_direct_cost() * 0.10:
        st.markdown('<div class="danger">Contingency exceeds 10% of direct cost. Consider mitigation actions.</div>', unsafe_allow_html=True)
    else:
        st.markdown('<div class="success">Contingency within acceptable range.</div>', unsafe_allow_html=True)

# ============================================================
# SCREEN: LABOUR & BONUS
# ============================================================
elif screen == "👷 Labour & Bonus":
    st.markdown('<div class="sub-header">Productivity-Linked Labour Costing</div>', unsafe_allow_html=True)
    st.info("Enter actual output percentages to see how bonus payments affect total labour cost.")

    productivity = {}
    total_base = 0
    total_with_bonus = 0

    for trade in project.labour_trades:
        st.markdown(f"**{trade.trade_name}**")
        c1, c2, c3, c4 = st.columns(4)
        with c1:
            st.write(f"Daily Rate: Ksh {trade.daily_rate:,.0f}")
        with c2:
            st.write(f"Total Days: {trade.total_days:,.0f}")
        with c3:
            st.write(f"Base Cost: Ksh {trade.base_cost/1e6:.2f}M")
        with c4:
            actual = st.slider(f"Actual Output % ({trade.trade_name})", 80, 130, 100, 5, key=f"prod_{trade.trade_name}")
            productivity[trade.trade_name] = actual / 100

        cost = trade.total_cost_with_bonus(productivity[trade.trade_name])
        total_base += trade.base_cost
        total_with_bonus += cost

        if productivity[trade.trade_name] >= (1 + trade.bonus_threshold_pct):
            st.markdown(f'<div class="success">Bonus triggered! Total cost: Ksh {cost/1e6:.2f}M (+{trade.bonus_rate_pct:.0%})</div>', unsafe_allow_html=True)
        else:
            st.markdown(f"Total cost: Ksh {cost/1e6:.2f}M")

        st.markdown("---")

    st.markdown(f"### Base Labour Cost: Ksh {total_base/1e6:.2f}M")
    st.markdown(f"### With Productivity Bonus: Ksh {total_with_bonus/1e6:.2f}M")
    st.markdown(f"### Difference: Ksh {(total_with_bonus - total_base)/1e6:.2f}M")

# ============================================================
# SCREEN: FINANCE & CASH FLOW
# ============================================================
elif screen == "💰 Finance & Cash Flow":
    st.markdown('<div class="sub-header">Financial Projection & EVM Dashboard</div>', unsafe_allow_html=True)

    direct = project.total_direct_cost()
    labour = project.total_labour_cost()
    plant = project.total_depreciated_machine_value()
    risk_reserve = project.total_risk_contingency()
    hoo = project.head_office_monthly * project.duration_months
    maint = project.maintenance_monthly * 36
    vo = direct * 0.10
    contingency = direct * 0.07

    total_exp = direct + labour + plant + hoo + maint + vo + contingency + risk_reserve
    profit = project.contract_sum_ksh - total_exp

    st.markdown("### Cost Breakdown")

    cost_data = pd.DataFrame({
        "Category": ["Direct Cost", "Labour", "Plant (Depreciated)", "Head Office", 
                     "Maintenance", "VO (10%)", "Contingency (7%)", "Risk Reserve", "TOTAL"],
        "Amount (Ksh M)": [direct/1e6, labour/1e6, plant/1e6, hoo/1e6, maint/1e6, 
                            vo/1e6, contingency/1e6, risk_reserve/1e6, total_exp/1e6]
    })

    st.dataframe(cost_data, use_container_width=True)

    col1, col2, col3 = st.columns(3)
    with col1:
        st.metric("Total Expenditure", f"Ksh {total_exp/1e9:.2f}B")
    with col2:
        st.metric("Projected Profit", f"Ksh {profit/1e9:.2f}B")
    with col3:
        margin = profit / project.contract_sum_ksh
        st.metric("Profit Margin", f"{margin:.1%}")

    if margin < 0.15:
        st.markdown('<div class="danger">Warning: Profit margin below 15%. Review costs or negotiate contract.</div>', unsafe_allow_html=True)
    elif margin > 0.25:
        st.markdown('<div class="success">Strong margin. Consider performance bonds or early completion bonus.</div>', unsafe_allow_html=True)

    st.markdown("---")
    st.markdown("### Monthly Cash Flow S-Curve (Simplified)")

    months = list(range(1, project.duration_months + 1))
    # S-curve approximation: cumulative cost follows logistic curve
    x = np.array(months)
    k = 0.15  # steepness
    x0 = project.duration_months / 2  # midpoint
    cumulative_pct = 1 / (1 + np.exp(-k * (x - x0)))
    cumulative_cost = total_exp * cumulative_pct

    # Assume linear payment receipts with 1-month lag
    payment_pct = np.clip((x - 1) / project.duration_months, 0, 1)
    cumulative_revenue = project.contract_sum_ksh * payment_pct * 0.95  # 5% retention

    cash_df = pd.DataFrame({
        "Month": months,
        "Cumulative Cost": cumulative_cost / 1e6,
        "Cumulative Revenue": cumulative_revenue / 1e6,
        "Cash Position": (cumulative_revenue - cumulative_cost) / 1e6
    })

    st.line_chart(cash_df.set_index("Month")[["Cumulative Cost", "Cumulative Revenue"]])

    st.markdown("### Cash Position (Ksh M)")
    st.bar_chart(cash_df.set_index("Month")["Cash Position"])

    min_cash = cash_df["Cash Position"].min()
    min_month = cash_df.loc[cash_df["Cash Position"].idxmin(), "Month"]
    st.markdown(f"**Worst cash position: Ksh {min_cash:.1f}M at Month {int(min_month)}. Plan financing accordingly.**")

# ============================================================
# SCREEN: MACHINE FLEET
# ============================================================
elif screen == "🔧 Machine Fleet":
    st.markdown('<div class="sub-header">Reliability-Weighted Fleet Planner</div>', unsafe_allow_html=True)
    st.info("Older machines have lower utilization factors. Effective output shows true capacity.")

    mach_df = pd.DataFrame([
        {
            "Machine": m.name,
            "Qty": m.quantity,
            "Age (yrs)": m.age_years,
            "New Cost (M)": m.unit_cost_new / 1e6,
            "Depreciated (M)": round(m.depreciated_value / 1e6, 1),
            "Util Factor": m.utilization_factor,
            "Effective Output": m.effective_output_factor,
            "Status": "✅ New" if m.age_years <= 1 else ("⚠️ Monitor" if m.age_years <= 3 else "🔴 Service")
        }
        for m in project.machines
    ])

    st.dataframe(mach_df, use_container_width=True)

    total_capital = project.total_machine_capital()
    total_dep = project.total_depreciated_machine_value()

    col1, col2, col3 = st.columns(3)
    with col1:
        st.metric("Total Capital", f"Ksh {total_capital/1e6:.0f}M")
    with col2:
        st.metric("Depreciated Value", f"Ksh {total_dep/1e6:.0f}M")
    with col3:
        st.metric("Depreciation Loss", f"Ksh {(total_capital - total_dep)/1e6:.0f}M")

    # Effective vs nominal capacity
    st.markdown("---")
    st.markdown("### Effective vs Nominal Capacity")

    for m in project.machines:
        nominal = m.quantity
        effective = m.effective_output_factor

        col1, col2 = st.columns([1, 3])
        with col1:
            st.write(f"**{m.name}**")
        with col2:
            st.progress(min(effective / (nominal * 1.2), 1.0))
            st.caption(f"Nominal: {nominal} units | Effective: {effective:.1f} units ({effective/nominal:.0%} capacity)")

st.sidebar.markdown("---")
st.sidebar.caption("VIRK 2.0 | Offline-first | Export to Excel anytime")
requirements.txt
streamlit pandas numpy matplotlib openpyxl
