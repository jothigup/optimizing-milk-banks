# Optimizing Milk Bank Pickup Plans

This project develops pickup and shipping plans for the Oklahoma Milk Bank. It uses depot milk volumes, depot locations, one-way driving distances, and one-way driving times to decide whether each depot should be picked up by truck or ship its milk directly to the milk bank.

The planning problem has five pickup days and 36 depots. A plan must serve every depot exactly once per week, keep each truck route to no more than 720 driving minutes, and minimize weekly labor, fuel, and direct-shipping costs.

## Part A: Manual/baseline pickup plan

Part A builds a practical collection plan using a manually designed **nearest-neighbor** routing approach.

For each weekday, the algorithm:

1. Starts at the milk bank.
2. Visits the nearest remaining depot in the assigned depot group.
3. Continues until no depot remains or the 720-minute route limit would be exceeded.
4. Returns to the milk bank.
5. Ships a depot directly only when it cannot be included in a truck route under the case rules.

The Part A notebook reports route order, route driving time and miles, within-limit status, direct shipments, and total weekly labor, fuel, and shipping costs. It provides a baseline that can be compared with the mathematically optimized plan.

Files:

- [Part A algorithm notebook](part-a/algorithm-a.ipynb)
- [Part A algorithm plan](part-a/algorithm-plan-a.md)
- [Part A customer document](part-a/customer-document-a.pdf)

## Part B: Optimized pickup plan

Part B formulates the planning problem as a **mixed-integer optimization model** and solves it to find a minimum-cost plan.

The model jointly determines:

- Which depots receive direct shipment.
- On which of Monday through Friday each depot is picked up.
- The order of every depot in the daily truck routes.
- Whether a route satisfies the 720-minute daily driving limit.

The Pyomo model uses binary variables for shipments, pickup days, and route legs, with subtour-elimination constraints to prevent depot loops that do not return to the milk bank. It minimizes:

`total cost = driver labor + fuel for truck routes + direct-shipping cost`

Because it explores alternative routes and assignments rather than following a fixed nearest-depot rule, the Part B plan is the optimized solution to the full planning problem.

Files:

- [Part B algorithm notebook](part-b/algorithm-b.ipynb)
- [Part B algorithm plan](part-b/algorithm-plan-b.md)
- [Part B customer document](part-b/customer-doc-b.md)

## Data

The `data/` directory contains:

- `Depot Information.xlsx`: depot names and associated information.
- `Deposits Transactions 2023 2024.xlsx`: historical milk deposits used to calculate depot volume needs.
- `Driving_Dist_Time.xlsx`: one-way driving distance and driving time matrices.

## Cost assumptions

Both parts use the same cost inputs:

- Labor: `$7.25` per hour, converted to `$7.25 / 60` per driving minute.
- Fuel: `$2.70` per gallon at `21` miles per gallon.
- Direct shipping: `$1.00` per mile.
- Maximum route driving time: `720` minutes.