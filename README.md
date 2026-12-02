# TransLog Argentina | Logistics Performance & Fleet Profitability

## Project Overview

TransLog Argentina is a fictional transportation and logistics company created for this Business Intelligence portfolio project.

The objective is to analyze fleet performance, transportation costs, delivery efficiency and estimated vehicle profitability using Power BI.

The project transforms operational data into actionable insights to support data-driven business decisions.

## Business Objectives

- Analyze transportation costs and cost per kilometer.
- Compare planned and actual kilometers.
- Evaluate vehicle utilization and idle capacity.
- Monitor delivery performance and on-time delivery rates.
- Analyze estimated revenue, operating costs and profitability by vehicle.
- Identify opportunities for fleet optimization.

## Dashboards

### 1. Transportation Costs & Efficiency
Analysis of operating costs, cost per kilometer, planned vs. actual kilometers, excess kilometers and monthly cost trends.

![Transportation Costs & Efficiency](screenshots/dashboard-costs-efficiency.png)

### 2. Fleet Performance & Utilization
Analysis of total trips, fleet utilization, idle capacity, completed deliveries and on-time delivery performance.

![Fleet Performance & Utilization](screenshots/dashboard-fleet-performance.png)

### 3. Vehicle Profitability
Analysis of estimated revenue, transportation costs, operating profit and profitability margins by vehicle.

![Vehicle Profitability](screenshots/dashboard-vehicle-profitability.png)
## Tools & Technologies

- Power BI
- Power Query
- DAX
- Microsoft Excel
- Data Modeling
- Data Visualization
- Business Intelligence

## Data & Methodology

This project uses a synthetic dataset created for educational and portfolio purposes.
This project uses a synthetic dataset representing six months of logistics operations (January–June 2026), including 600 trips and 12 vehicles.

### Revenue Model
Estimated revenue is calculated based on actual kilometers traveled and an assumed billing rate per kilometer.

### Profitability Model
Estimated operating profit is calculated as estimated revenue minus transportation costs.

These indicators represent a simplified business simulation and do not constitute actual financial statements.

### Limitations
- Revenue is based on an illustrative billing assumption.
- The model does not include a detailed breakdown of fixed and variable costs.
- The dataset does not represent real company operations.

## Project Deliverables

- Power BI dashboard (.pbix)
- Dashboard screenshots
- Synthetic dataset
- Business analysis and performance indicators

## Key Business Insights

> **Data note:** all figures are calculated directly from the synthetic Excel dataset (600 trips, 12 vehicles, January–June 2026). Estimated revenue relies on a modelling assumption (ARS 1,800 per actual km) that is **not** part of the dataset. All amounts are in simulated ARS.

### Headline KPIs

| KPI | Value | Formula |
|---|---|---|
| Total operating (transport) cost | ARS 146,228,236 | `SUM(transport_cost_ars)` |
| Actual km driven | 119,035.4 km | `SUM(actual_km)` |
| Planned km | 110,069 km | `SUM(planned_km)` |
| Extra km vs. plan | +8,966.4 km (+8.15%) | `(actual − planned) / planned` |
| Average cost per km | ARS 1,228.44 | `total cost / total actual km` |
| Trips | 600 | `COUNT(trip_id)` |
| Fleet | 12 vehicles (11 active, 1 flagged "Maintenance") | `Vehicles` sheet |
| Weighted load utilization | 67.19% (32.81% idle) | `SUM(load_tons) / SUM(capacity_tons)` |
| Deliveries planned / completed | 6,542 / 6,114 (93.46%) | `SUM(completed) / SUM(planned)` |
| On-time deliveries (of completed) | 88.17% | `SUM(on_time) / SUM(completed)` |
| Estimated revenue *(assumption: ARS 1,800/km)* | ARS 214,263,720 | `actual_km × 1,800` |
| Estimated operating result | ARS 68,035,484 | `revenue − operating cost` |
| Estimated operating margin | 31.75% | `result / revenue` |

### 1. Transportation costs & efficiency
- Vehicles drove **8.15% more km than planned**. 422 trips ran above plan (+12,066.6 km) and 178 below plan (−3,100.2 km), so the net figure hides a larger gross deviation.
- **268 trips (44.7%) exceeded their planned km by more than 10%**; 137 exceeded it by more than 20%.
- Highest deviation by %: **V07 (+10.47%)**, V06 (+10.21%), V01 (+10.13%). Lowest: **V09 (+3.29%)**. In absolute km, V07 (+1,202.1) and V02 (+1,138.1) lead.
- Cost per km was stable across the semester, from ARS 1,247.96 (Jan) to ARS 1,208.40 (Jun), with monthly cost between ARS 22.6M (Apr) and ARS 25.9M (Jun). Monthly cost follows trip volume.
- In this dataset trip cost is strongly correlated with actual km (r ≈ 0.96). As an **illustrative exposure only**, 8,966.4 extra km at the average cost/km equals ≈ ARS 11.0M (≈ 7.5% of total cost). This is not a demonstrated saving: part of the deviation may be unavoidable.

### 2. Fleet performance & utilization
- **32.81% of the available load capacity (2,795 t) went unused.** 146 trips (24.3%) ran below 50% load; 93 trips (15.5%) ran at 90% or more.
- Highest utilization: **V03 (72.34%)**, V09 (71.19%). Lowest: **V11 (58.78%)**, V12 (61.60%), V07 (62.29%).
- Semi-trailers (V07–V10) hold **≈ 62% of all idle tonnage** (1,732 t), led by V07 (534 t) and V10 (473 t).
- 6,114 of 6,542 planned deliveries were completed (93.46%); 428 were not. Of the completed ones, 723 were late (on-time rate 88.17%). 53.3% of trips (320) were "Partial".

### 3. Vehicle profitability (simplified model)
- Estimated result: **ARS 68.0M on ARS 214.3M revenue (31.75% margin)**. Every trip shows a positive result, because the highest cost per km (ARS 1,498.65) is below the assumed rate.
- Best absolute result: V02 (ARS 7.80M), V07 (ARS 7.20M). Lowest: V11 (ARS 4.14M), V05 (ARS 4.92M). Absolute results mostly reflect the number of trips (V02: 73 trips; V11: 41).
- By margin: V11 33.80% (highest) and V02 30.19% (lowest). Margin differences are narrow (30.2%–33.8%) and, by construction, reflect only differences in cost per km.
- Monthly margin ranged from 30.67% (Jan) to 32.87% (Jun).
- Sensitivity: if only **planned** km were billable, the margin would fall to **26.19%** (result ARS 51.9M on ARS 198.1M).

### 4. Prioritized findings
1. **Route deviation** is the largest controllable inefficiency (8.15% net, 44.7% of trips above +10%).
2. **Idle capacity** is concentrated in semi-trailers, but the data show little room for simple same-day consolidation: only 23 trips (11 groups) shared date + origin + destination, and only 6 trips would have fit into spare capacity of another one.
3. **Service level**: 53.3% of trips closed as partial and 11.8% of completed deliveries were late.
4. **Vehicles to review**: V07 (highest deviation, high idle tonnage), V11 (lowest utilization and lowest total result), V12 (flagged "Maintenance" in the master sheet yet with 47 trips).
5. **Data governance**: planned km are not consistent per route, and several records need validation (see limitations).

### Methodological limitations
- Synthetic data created for portfolio purposes; results illustrate the method, not a real company.
- The profitability model is **simplified and not an accounting profit**: it excludes fixed costs, taxes, salaries, itemized maintenance, depreciation and tolls. Revenue is assumed at ARS 1,800 per actual km, so margin differences between vehicles reflect only cost per km, and low load utilization does not reduce modelled revenue.
- Not calculable with the available data: cost structure (fuel vs. other), time/hours-based utilization, distances between localities, empty-return km, demand from new clients, and real invoiced revenue.
- Data checks: 600 unique trip IDs, no nulls, no duplicates. Flagged for validation (not excluded): V12 "Maintenance" status vs. 47 trips; vehicle-days with several trips (one case of 5 trips and 984.7 km on a single day); 30.8% of trips on weekends; the same origin–destination pair carries very different planned km across trips (≈ 80 km average standard deviation), so route-level distance analysis is unreliable; a duplicated `trip_status` column header (the second one is a duplicate-check formula).
- Correlations reported here are descriptive and do not prove causation.

---

## Business Recommendations

| # | Finding | Recommended action | Potential benefit | Additional information needed |
|---|---|---|---|---|
| 1 | +8.15% km vs. plan; 268 trips above +10% | Record a reason code for every deviation; review V07, V06, V01 and V02 first; flag trips above a tolerance threshold | Illustrative exposure ≈ ARS 11.0M (≈ 7.5% of cost) if cost/km holds; actual savings not proven | Deviation causes, GPS routes, whether extra km are billable |
| 2 | 32.81% idle capacity, 62% in semi-trailers | Review vehicle-to-load assignment (e.g., match smaller loads to smaller vehicles) and set a minimum-load alert | Fewer or fuller trips; not quantifiable yet, as cost/km is almost identical across vehicle types in this data | Cost per vehicle type, order sizes, time windows |
| 3 | V11 lowest utilization/result; V12 status inconsistency | Confirm V12's real status; review V11's route and load allocation | Cleaner fleet baseline and better assignment | Fixed costs, maintenance records, availability calendar |
| 4 | Cost/km stable at ≈ ARS 1,200–1,250 | Track monthly cost/km by vehicle and by type; split fuel from other costs | Early detection of cost drift | Cost breakdown, fuel prices |
| 5 | 428 undelivered and 723 late deliveries; 53.3% partial trips | Analyse causes of partial trips and delays by vehicle and route | Better service level; revenue impact cannot be quantified here | Failure reasons, customer contracts and penalties |
| 6 | Possible vehicle release (consolidation scenario) | Run a pilot on real routes **before** deciding; compare (a) reducing the fleet vs. (b) keeping the vehicle to serve new clients | Not demonstrable with current data | Distance matrix, time windows, fixed cost per vehicle, demand and pricing for new clients |
| 7 | Inconsistent `planned_km` per route; duplicate header | Standardize planned distances per route and clean the data model | Reliable route-level KPIs | Official distance table |

**On the fleet-size scenario:** releasing a vehicle does not automatically create savings or revenue. Option (a) requires proof that the remaining vehicles can absorb its trips (in this data only 6 trips would fit in another same-day trip with the same origin and destination) and knowledge of its fixed costs. Option (b) requires real demand from new clients. The dataset supports neither conclusion on its own.

---

## Conclusion

The six-month analysis reveals opportunities to improve transportation efficiency, fleet utilization and delivery performance.

The simplified financial model estimates an operating margin of 31.75%, based on an assumed billing rate of ARS 1,800 per actual kilometer and before accounting for excluded costs. This figure should not be interpreted as actual accounting profitability.

Two key operational findings stand out: actual kilometers exceeded planned distances by 8.15%, while weighted load capacity utilization reached 67.19%, indicating that 32.81% of the recorded load capacity remained unused.

The analysis also identified opportunities to improve delivery performance, investigate vehicle-level inefficiencies and strengthen fleet planning. Vehicles V07, V06 and V01 should be prioritized for reviewing kilometer deviations, while V11 requires further assessment of its load allocation. V12's maintenance status should also be validated against its recorded activity.

Although the estimated cost exposure associated with additional kilometers is approximately ARS 11.0 million, this amount does not represent guaranteed savings. Actual cost reductions would depend on the causes of the deviations and the company's cost structure.

Overall, this project demonstrates how Business Intelligence can transform operational data into actionable insights, helping management identify inefficiencies, monitor performance and make better-informed logistics decisions. Further operational and financial data would be required to validate potential fleet restructuring and profitability improvements.

## Author

Leisa Varayoud

Junior Data Analyst | Business Intelligence | Logistics Analytics
