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
- [Part A algorithm document](part-a/algorithm-plan-a.md)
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

### Written Deliverables:

- [Part B mathematical formulation document](part-b/mathematical-formulation-document-b.md)
- [Part B customer document](part-b/customer-doc-b.md)

### Code Part I: The Files As Run On Google Colab
1) **[algorithm-b-first-solver-run.ipynb](part-b/algorithm-b-first-solver-run.ipynb)**: Contains implementation of the mathematical formulation along with a bonus Constraint 9 of day k's driving time >= day k+1's driving time for all k $\in$ K purely for solver runtime purposes (since same sets of routes could be derived except just on different days of the week without this constraint). Data inputs include **Depot Information.xlsx (renamed as Depot_Information.xlsx when run in Google Colab)** and **Driving_Dist_Time.xlsx**. Results for this first 100-min run correspond to **Slide 8** of our Presentation Slide Deck - PART B · OPTIMIZED PLAN · FIRST SOLVER RUN.


2) **[algorithm-b-warm-start-run.ipynb](part-b/algorithm-b-warm-start-run.ipynb)**: Version of algorithm-b-first-solver-run.ipynb whose solver is warm started with the results of the first solver run and whose auxiliary variable u is relaxed from nonnegative integers to nonnegative continuous to improve runtime. Data inputs include **Depot Information.xlsx (renamed as Depot_Information.xlsx when run in Google Colab)** and **Driving_Dist_Time.xlsx**. Results for this follow-up 60-min run correspond to **Slide 9** of our Presentation Slide Deck - PART B · OPTIMIZED PLAN · FOLLOW-UP RUN.

3) **[algorithm-b-daily-labor-fuel-costs.ipynb](part-b/algorithm-b-daily-labor-fuel-costs.ipynb)**: Takes the routes produced from algorithm-b-warm-start-run.ipynb **([part_b_warm_start_routes.txt](data/part_b_warm_start_routes.txt))** as additional input to compute the daily labor and fuel costs. Also has data inputs of **Depot Information.xlsx (renamed as Depot_Information.xlsx when run in Google Colab)** and **Driving_Dist_Time.xlsx**. The reason for this additional file is runtime disconnect in Google Colab post-run of algorithm-b-warm-start-run.ipynb.

### Code Part II: The Solver
Gurobi was used as the solver for our optimization model formulation - accessed through a private free academic license. The following are the steps to be taken to obtain such a free academic license for running the code and running the files.

1) Navigate to https://portal.gurobi.com/iam/login/?target=https%3A%2F%2Fportal.gurobi.com%2F
2) Click Register
3) Fill in with email, name, country, and state/province as appropriate and go to the next tab
4) On the next tab, click "Academic" and indicate your university and academic position
5) Set Password
6) Go To Licenses
7) Go To Request
8) Generate a WLS Academic License
9) Download the license
10) Using the downloaded license, extrapolate the values for LICENSEID, WLSACCESSID, and WLSSECRET (for security, store as secrets - especially if on Google Colab)
11) Run the files mentioned in Code Part I (if running on VS Code, uncomment the # VS Code: commands - if there are any issues with running on VS Code, please do so on Google Colab)

## Required Packages
Please use the requirements.txt to get access to the required packages for both the Part A and Part B code.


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
