# Part A Formulation Write-up: Baseline Collection Plan

## Algorithm Description
Part A builds a practical collection plan using a manually designed nearest-neighbor routing approach.

Part A builds a practical collection plan using a manually designed **nearest-neighbor** routing approach.

For each weekday, the algorithm:

1. Starts at the milk bank.
2. Visits the nearest remaining depot in the assigned depot group.
3. Continues until no depot remains or the 720-minute route limit would be exceeded.
4. Returns to the milk bank.
5. Ships a depot directly only when it cannot be included in a truck route under the case rules.

## Sets and parameters

| Set/Symbol | Definition |
|---|---|
| $N$ | All 37 locations, including the milk bank $B$ |
| $D = N \setminus \{B\}$ | The 36 depots, excluding milk bank |
| $K = \{\text{Mon}, \text{Tue}, \text{Wed}, \text{Thu}, \text{Fri}\}$ | Workdays |
| $A = \{(i, j) : i, j \in N,\ i \neq j\}$ | Directed arcs (1,332) |
| $G_k \subseteq D$ | Day group for day $k$: Local, Tulsa, Kansas, Other, Other |

| Parameter | Meaning | Units | Value / source | Why it is included |
|---|---|---|---|---|
| $t_{ij}$ | Driving time from $i$ to $j$ | minutes | driving file | Measures route length for the 720-minute rule and labor cost |
| $d_{ij}$ | Driving distance from $i$ to $j$ | miles | driving file | Drives fuel cost and, as $d_{iB}$, shipping cost |
| $\alpha$ | Labor cost per driving minute | dollars per minute | 7.25 / 60 | Case cost input; unrounded as required |
| $\beta$ | Fuel cost per mile | dollars per mile | 2.70 / 21 | Case cost input: fuel price divided by miles per gallon |
| $\sigma$ | Shipping rate | dollars per mile | 1.00 | Case cost input for direct shipment |
| $H$ | Maximum driving time per route | minutes | 720 | 12-hour daily driving limit |

Two derived costs follow from these:

- the cost of one truck leg, $c_{ij} = \alpha \cdot t_{ij} + \beta \cdot d_{ij}$
- the cost of shipping depot $i$, $s_i = \sigma \cdot d_{iB}$

## Decision variables

The algorithm makes the same three decisions the case asks of both solutions: which depots ship, which day each pickup happens, and the order of stops on each route.

| Variable | Domain | Meaning | Why I Included it |
|---|---|---|---|
| $z_i$ | $\{0, 1\}$, for $i \in D$ | 1 if depot $i$ ships directly to the bank | Given. Pickup vs Shipping |
| $y_{ik}$ | $\{0, 1\}$, for $i \in D$, $k \in K$ | 1 if depot $i$ is picked up on day $k$ | Records which day serves each depot, so **served once** can be verified |
| $x_{ijk}$ | $\{0, 1\}$, for $(i, j) \in A$, $k \in K$ | 1 if the day-$`k`$ route drives directly $i \to j$ | Captures the ordered stops; the same variable Part B uses, so routes compare leg by leg |

## Objective function

The plan is scored by total weekly collection cost: driver labor plus fuel for every truck leg, plus shipping for every depot that ships.

```math
\text{Total weekly cost} =
\underbrace{\sum_{k \in K} \sum_{(i,j) \in A} \alpha\, t_{ij}\, x_{ijk}}_{\text{Labor: driving minutes} \times \$7.25/60}
+ \underbrace{\sum_{k \in K} \sum_{(i,j) \in A} \beta\, d_{ij}\, x_{ijk}}_{\text{Fuel: miles driven} \times \$2.70/21}
+ \underbrace{\sum_{i \in D} \sigma\, d_{iB}\, z_i}_{\text{Shipping: } \$1.00 \times \text{miles to bank}}
```

## Constraints

Legend: $x$ = route legs, $y$ = pickup day, $z$ = ship

| # | Constraint | For all | Meaning |
|---|---|---|---|
| 1 | $\sum_{k \in K} y_{ik} + z_i = 1$ | $\forall\, i \in D$ | Every depot is picked up on one day **or** shipped (Rule 1) |
| 2 | $\sum_{j} x_{ijk} = \sum_{j} x_{jik} = y_{ik}$ | $\forall\, i \in D,\ k \in K$ | A depot picked up on day $k$ is driven into and out of on day $k$ |
| 3 | $\sum_{j \in D} x_{Bjk} = \sum_{i \in D} x_{iBk} \le 1$ | $\forall\, k \in K$ | At most one route per day, starting and ending at the bank (Rule 2) |
| 4 | $\sum_{(i,j) \in A} t_{ij}\, x_{ijk} \le 720$ | $\forall\, k \in K$ | Each route drives at most 12 hours, including the return (Rule 2) |
| 5 | one chain $B \to \cdots \to B$ | $\forall\, k \in K$ | No loops that skip the bank (nearest neighbor builds one chain) |
| 6 | $t_{ij},\ d_{ij}$ used in the direction driven | $\forall\, (i,j) \in A$ | Travel $i \to j$ can differ from $j \to i$ (Rule 4) |
| 7 | $x_{ijk},\ y_{ik},\ z_i \in \{0, 1\}$ | | Each leg driven or not; each depot served or not; no partial pickups |
