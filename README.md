# Logistics Delivery Performance Analysis

End-to-end analysis of 3,582 road-freight bookings, from raw data to root cause to an impact simulator. The pipeline goes **Python** (cleaning, feature engineering, EDA) → **Power BI** (star schema, DAX, 6-page dashboard) → **PDF report** for decision makers.

> **Headline:** 61.6% of bookings arrive late, and most of it is not caused by slow trucks. **74% of long-haul trips are given an ETA that is physically impossible to meet.** Fixing the ETA rule alone is estimated to cut the delay rate from **61.6% to 51.4%**.

---

## 1. Business problem

A logistics operator running domestic road transport in India (mainly for automotive and industrial plants such as Larsen & Toubro, Ford, Daimler and Ashok Leyland) has a delivery problem: **more than 6 in 10 bookings are delivered after the planned ETA**. A late delivery typically runs almost 5 days behind.

The project answers one question:

> **Where do the delays come from, and where should the business intervene first to reduce them the most?**

Supporting questions:

| # | Question | Answered in |
|---|---|---|
| 1 | How bad is delivery performance today, and how severe are the delays? | Overview page |
| 2 | Are delays caused by slow execution or by unrealistic planned ETAs? | ETA Planning page |
| 3 | Are delays concentrated in specific customers or routes? | Customer & Route page |
| 4 | Which carriers are actually underperforming once trip difficulty is accounted for? | Carrier page |
| 5 | Is the recent improvement real, or driven by a change in customer mix? | Trend & Mix page |
| 6 | If we act, how much does the overall KPI move, and what should we do first? | Impact & Action page |

## 2. Dataset

| Attribute | Value |
|---|---|
| Source | Transportation & Logistics Tracking Dataset (`data/raw/`) |
| Size | 3,585 rows × 28 columns, 3,582 unique bookings |
| Grain | 1 row = 1 booking (one shipment) |
| Period | 04/2019 to 12/2020; about 80% of bookings fall in 06 to 08/2020 |
| Key fields | Booking date, trip start, Planned ETA, Actual ETA, origin, destination, distance, carrier, customer, vehicle type |

**Data preparation highlights**

- Deduplicated to 1 row per booking; detail rows (customer / material) kept in `bridge_booking_detail.csv` so nothing is lost.
- Normalised hidden missing values (`"NULL"` strings), location spellings (152 → 124 origins), and mixed-type datetime columns.
- Flagged invalid timelines (year-1899 timestamps, Actual ETA before booking date) instead of deleting them.
- **3,548 bookings (99.1%) are eligible for KPI calculation**: they have a valid Planned and Actual ETA.
- The raw `Ontime` flag matches `Actual ETA ≤ Planned ETA` 100% on valid records, so ETA difference is used as the source of truth.
- Distance turned out to be lane-level master data, not a measured trip distance. Distance-based analysis is therefore restricted to genuine **Line Haul** trips (2,725 eligible bookings).

## 3. Key KPIs

| KPI | Definition | Value |
|---|---|---|
| Delay Rate | Bookings with Actual ETA > Planned ETA ÷ eligible bookings | **61.6%** |
| Line Haul Delay Rate | Delay rate on long-haul trips only | **73.3%** |
| Severe Delay Rate | Delayed by more than 72 hours ÷ eligible bookings | **38.4%** |
| Median Delay | Median hours late, delayed bookings only | **116 h (4.9 days)** |
| Infeasible ETA Share | Line Haul trips whose allowed time < distance ÷ 250 km/day | **74.3%** |
| Carrier Performance Index | Actual delays ÷ expected delays for the same distance band and ETA feasibility | 1.00 = network average |


## 4. Dashboard views

The Power BI report ([dashboard/logistic-delivery-dashboard.pbip](dashboard/logistic-delivery-dashboard.pbip)) has 6 pages that tell one story: **what is happening → why → where → who → is it really improving → what to do**. Period, shipment type, route type and customer slicers are synced across pages.

| # | Page | Question it answers |
|---|---|---|
| 1 | [Overview](#41-overview) | How is delivery performance overall? |
| 2 | [ETA Planning](#42-eta-planning) | Is the delay caused by the ETA plan? |
| 3 | [Customer & Route](#43-customer--route) | Where are delays concentrated? |
| 4 | [Carrier](#44-carrier) | Which carriers truly underperform? |
| 5 | [Trend & Mix](#45-trend--mix) | Is the August 2020 improvement real? |
| 6 | [Impact & Action](#46-impact--action) | What happens if we act, and who does what? |

### 4.1 Overview

![Overview page](images/01_Overview.png)

**Purpose:** give management the state of delivery performance in a single screen before drilling into causes.

**Main visuals**
- KPI cards: delay rate, Line Haul delay rate, severe delay rate, median delay
- Bookings and delay rate by month
- Distribution of bookings by delay level
- Top 8 customers and top 5 carriers by number of delayed bookings

**What it shows:** 61.6% of bookings are late and 38.4% are more than 3 days late. Line Haul trips perform worse than the network average (73.3%).

### 4.2 ETA Planning

![ETA Planning page](images/02_ETA-Planning.png)

**Purpose:** test whether delays come from slow execution or from planned ETAs that cannot be met. This is the core root-cause page.

**Main visuals**
- KPI cards: share of trips with infeasible ETA, delay rate when the ETA is infeasible vs feasible, share of delays coming from infeasible ETAs
- Heatmap of delay rate by distance band × ETA feasibility
- Bookings and delay rate by allowed lead time
- Median planned lead time by month

**What it shows:** 74.3% of long-haul trips get an ETA shorter than the minimum transit time. These trips are late 88.5% of the time, compared with 29.2% when the ETA is feasible. From 06/2020 the planned lead time is a fixed 100 hours on every lane.

### 4.3 Customer & Route

![Customer & Route page](images/03_Customers-Route.png)

**Purpose:** find where delays are concentrated, so that action can be targeted instead of applied network-wide.

**Main visuals**
- KPI cards: delay share of the top 5 customers, delay share of the top 10 routes, delay rate, delayed bookings
- Pareto chart of delayed bookings by customer (top 12)
- Matrix of delay rate by customer × ETA feasibility
- Top 10 routes by delayed bookings

**What it shows:** the top 5 customers hold 78.5% of all delays, while the top 10 routes hold only 24.8%. The customer × ETA matrix separates ETA problems (L&T) from execution problems (Ford, Ericsson).

### 4.4 Carrier

![Carrier page](images/04_Vendors.png)

**Purpose:** rate carriers fairly by comparing each carrier with the expected delay for the same kind of trip, instead of using the raw delay rate.

**Main visuals**
- KPI cards: number of underperforming carriers, their excess delays, number of rated carriers, bookings without a carrier name
- Scatter of raw delay rate vs Performance Index, with reference lines at 1.0 and 1.2
- Top 8 carriers by Performance Index and by excess delays
- Carrier scorecard table

**What it shows:** only 3 of 24 rated carriers are clearly worse than expected (index ≥ 1.2). Carriers with high raw delay rates, such as Trans Cargo India at 87.6%, sit at an index of 1.00 because most of their trips had infeasible ETAs.

### 4.5 Trend & Mix

![Trend & Mix page](images/05_Trend.png)

**Purpose:** check whether the drop in the delay rate in 06 to 08/2020 is a real operational improvement or the effect of a changing customer mix.

**Main visuals**
- KPI cards: latest-month delay rate, change vs the previous month, latest-month bookings, latest-month infeasible ETA share
- Bookings and delay rate for the last 3 months
- Delay rate by month × ETA feasibility
- Booking mix by customer and month
- Delay rate by customer and month

**What it shows:** with June's customer mix held constant, August would still be at 66.4% instead of 32.6%. Most of the drop comes from new low-delay customers, while the four largest customers got worse.

### 4.6 Impact & Action

![Impact & Action page](images/06_Impact-Action.png)

**Purpose:** turn the findings into decisions. Users pick a target group and a reduction percentage, and the overall KPI recalculates instantly.

**Main visuals**
- What-if simulator: target group slicer and a % reduction parameter
- KPI cards: projected delay rate, current delay rate, improvement in pp, avoided delays
- Current vs projected delay rate
- Comparison table of 4 scenarios at a 20% reduction
- Action plan with owner, deadline and status

**What it shows:** fixing the ETA rule is the largest single lever. It cuts the delay rate from 61.6% to 51.4%, or about 359 fewer late trips.

## 5. Insight report (PDF)

![Report preview](images/07_report_preview.png)

**File:** [report/Bao_cao_hieu_suat_giao_hang.pdf](report/Bao_cao_hieu_suat_giao_hang.pdf) (7 pages, Vietnamese)

**Purpose:** a short, standalone document for managers and recruiters who will not open Power BI. It follows the flow **problem → insight → impact → recommendation**, and each insight fits on one page.

| Page | Content |
|---|---|
| 1 | One-page summary: 4 KPIs, 4 insights with their impact, and the priority recommendation |
| 2 | The problem: delay rate trend and how severe the delays are |
| 3 | Insight 1: delays come from infeasible ETAs |
| 4 | Insight 2: five customers hold 78.5% of delays |
| 5 | Insight 3: only 3 carriers truly underperform |
| 6 | Insight 4: the August 2020 improvement is mostly customer mix |
| 7 | Impact scenarios and action plan |

Every insight page uses the same layout: a one-sentence conclusion, one chart, 2 to 3 lines of evidence, and an **Impact** box with the number that matters.

## 6. Data model

Star schema built in Power Query from one flat export (`data/powerbi/delivery_trip_flat.csv`).

![Data model](images/08_Data-Modeling.png)

| Table | Type | Content |
|---|---|---|
| `fact_delivery_trip` | Fact | 3,582 bookings × 37 columns: ETA timestamps, delay hours, delay level, route type, distance band, lead-time band, ETA feasibility, expected delay rate, data-quality flags |
| `dim_date` | Dimension | Calendar with month label and sort keys |
| `dim_customer` | Dimension | Customers |
| `dim_supplier` | Dimension | Carriers, with an `is_known` flag (217 bookings have no carrier name) |
| `dim_route` | Dimension | Origin → destination lanes |
| `dim_vehicle_type` | Dimension | Vehicle types |

All relationships are many-to-one and single-direction from dimension to fact. Every rate uses the eligible-booking denominator, and network-wide baselines use `REMOVEFILTERS` so they stay stable under slicers.

## 7. Key findings

### 1. Delays are mainly a planning problem, not a driving problem
- The system sets the ETA to **100 hours after departure for every lane**, regardless of distance. Before 06/2020 it was only 6 to 10 hours.
- As a result, **74.3% of long-haul trips** are given less time than needed to cover the distance at 250 km/day.
- Those trips are late **88.5%** of the time, compared with **29.2%** when the ETA is feasible. The same gap appears in every distance band.
- **None of the 677 trips over 1,895 km** received a feasible ETA.
- **Impact:** 1,794 of 2,184 delayed bookings (**82%**) sit in the infeasible-ETA group.

### 2. Five customers account for 78.5% of all delays, each for a different reason
- **Larsen & Toubro:** late 96.1% with infeasible ETAs but only 24.8% with feasible ones. This is an ETA problem.
- **Ford India:** still late 49.6% even when the ETA is feasible. This is an execution problem on Ford lanes.
- **Ericsson India:** late on 197 of 200 bookings, including 100% of trips with a feasible ETA. This is an account-specific process issue.
- Routes, by contrast, are not concentrated: the top 10 of 517 routes hold only 24.8% of delays.

### 3. Raw delay rate misjudges carriers
- Trans Cargo India is late 87.6% of the time, but 99% of its trips had infeasible ETAs. Its Performance Index is **1.00**, exactly the network expectation.
- After adjusting for distance and ETA feasibility, only **3 of 24 rated carriers** are clearly worse than expected (index ≥ 1.2):
  - Rajdhani Roadways (1.45)
  - Baba Lingaraj Enterprises (1.27)
  - Pawan R Logistics (1.24)
- Together these 3 carriers account for about **38 excess delays**.

### 4. The August 2020 "improvement" is mostly customer mix
- The delay rate fell from 76.5% in June to 32.6% in August 2020.
- With June's customer mix held constant, August would still be at **66.4%**. Only about **10 pp** is a like-for-like improvement; about **34 pp** comes from new low-delay volume (Daimler, Ashok Leyland, Lucas TVS, intra-facility moves).
- The four largest customers actually got worse, from 67.5% in July to 74.0% in August.

### 5. The headline KPI hides long-haul performance
- 564 short internal moves are almost always on time (0 to 3.5% late), which pulls the network rate down.
- Line Haul, the real transport business, runs at **73.3%** late.

## 8. Impact estimates

Each scenario assumes an intervention that removes 20% of delayed bookings in the target group. Scenarios overlap and must not be added together.

| Scenario | Delayed bookings in group | Avoided delays | Projected delay rate | Change |
|---|---:|---:|---:|---:|
| **Fix ETA rule (infeasible-ETA trips)** | 1,794 | 359 | **51.4%** | **-10.1 pp** |
| Top 5 customers | 1,715 | 343 | 51.9% | -9.7 pp |
| Top 5 carriers | 676 | 135 | 57.7% | -3.8 pp |
| Top 10 routes | 542 | 108 | 58.5% | -3.1 pp |

## 9. Recommendations

| Priority | Action | Owner | Expected impact | KPI to track |
|---|---|---|---|---|
| 1 | Replace the fixed 100-hour ETA with `departure + distance ÷ 250 km/day + loading time`. Pilot first on lanes over 1,895 km. | Transport Planning (TMS configuration) | -10.1 pp, about 359 fewer late trips | % infeasible ETA; Line Haul delay rate |
| 2 | Run account-specific reviews: fix the ETA for L&T, audit lane execution for Ford, and hold a joint process review with Ericsson. | Key Account + Transport Operations | -9.7 pp, about 343 fewer late trips | Delay rate by customer, split by ETA feasibility |
| 3 | Score carriers monthly on the Performance Index, not the raw delay rate. Run improvement plans with the 3 underperformers and shift volume toward carriers below 0.8. | Carrier Management | About 38 excess delays addressed; no unfair penalties | Performance Index by carrier |
| 4 | Report Line Haul delay rate as the primary KPI, split by customer group, so mix changes cannot mask performance. | BI / Performance | Prevents misreading trends | Segmented KPI dashboard |
| 5 | Make the carrier name mandatory at booking creation. | Data Governance | 217 bookings become rateable | Bookings with unknown carrier |

**Suggested first-quarter targets:** Line Haul delay rate below 60% (from 73.3%), and infeasible-ETA share below 40% (from 74.3%).

## 10. Limitations

- Findings show association, not causation. Impact figures are scenario-based projections, not measured results.
- The 250 km/day standard comes from a column that is 74% empty, and distance is lane-level master data. Both need confirmation from operations.
- The severe-delay threshold of 72 hours is an analytical threshold, not a contractual SLA.
- There is no cost, revenue or SLA-penalty data, so the impact is expressed in trips and percentage points, not money.

## 11. Repository structure

```
├── notebook/
│   ├── data_cleaning.ipynb        # audit + cleaning, 1 row per booking
│   ├── feature_engineering.ipynb  # delay metrics, route type, ETA feasibility
│   └── eda.ipynb                  # analysis, insights, impact scenarios
│    
├── dashboard/
│   ├── logistic-delivery-dashboard.pbip
│   ├── logistic-delivery-dashboard.pdf   # static export of all 6 pages
│   ├── dashboard.Report/          # report definition (PBIR)
│   └── dashboard.SemanticModel/   # model definition (TMDL)
├── images/                 # dashboard screenshots and report preview for this README
└── report/
    └── Bao_cao_hieu_suat_giao_hang.pdf   # 7-page insight & impact report (Vietnamese)
```

## Tools

Python (pandas, NumPy, matplotlib) · Power BI (Power Query, DAX, PBIP / TMDL) · ReportLab
