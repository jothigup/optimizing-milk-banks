# Part B: Algorithm Document (Solution using optimization)

## Sets and parameters

| Set/Symbol | Definition |
|---|---|
| $N$ | All 37 locations, including the milk bank $[B]$ |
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
| $n$ | Number of depots, $\lvert D \rvert$ | count | 36 | Upper bound on a stop's position in a route, used to prevent loops |

Two derived costs follow from these:

- the cost of one truck leg, $c_{ij} = \alpha \cdot t_{ij} + \beta \cdot d_{ij}$
- the cost of shipping depot $i$, $s_i = \sigma \cdot d_{iB}$

## Decision variables

The algorithm makes the same three decisions the case asks of both solutions: which depots ship, which day each pickup happens, and the order of stops on each route.

| Variable | Domain | Meaning | Why I Included it |
|---|---|---|---|
| $z_i$ | $\{0, 1\}$, for $i \in D$ | 1 if depot $i$ ships directly to the bank | Given. Pickup vs Shipping |
| $y_{ik}$ | $\{0, 1\}$, for $i \in D,\ k \in K$ | 1 if depot $i$ is picked up on day $k$ | Records which day serves each depot, so **served once** can be verified |
| $x_{ijk}$ | $\{0, 1\}$, for $(i, j) \in A,\ k \in K$ | 1 if the day-$k$ route drives directly $i \to j$ | Captures the ordered stops; the same variable Part B uses, so routes compare leg by leg |
| $u_{ik}$ | $0 \leq u_{ik} \leq n$, for $i \in D,\ k \in K$ | Position of depot $i$ in the day-$k$ route (1 = first stop) | Rules out loops that skip the bank |

## Objective function

The plan is scored by total weekly collection cost: driver labor plus fuel for every truck leg, plus shipping for every depot that ships.

$$
\text{Total weekly cost} (WC) =
\underbrace{\sum_{k \in K} \sum_{(i,j) \in A} \alpha\, t_{ij}\, x_{ijk}}_{\text{Labor}}
+ \underbrace{\sum_{k \in K} \sum_{(i,j) \in A} \beta\, d_{ij}\, x_{ijk}}_{\text{Fuel}}
+ \underbrace{\sum_{i \in D} \sigma\, d_{iB}\, z_i}_{\text{Shipping}}
$$

- **Labor:** driving minutes × \$7.25/60
- **Fuel:** miles driven × \$2.70/21
- **Shipping:** \$1.00 × miles to bank

The objective is to minimize total weekly cost

$$
\text{min WC} =
\underbrace{\sum_{k \in K} \sum_{(i,j) \in A} \alpha\, t_{ij}\, x_{ijk}}_{\text{Labor}}
+ \underbrace{\sum_{k \in K} \sum_{(i,j) \in A} \beta\, d_{ij}\, x_{ijk}}_{\text{Fuel}}
+ \underbrace{\sum_{i \in D} \sigma\, d_{iB}\, z_i}_{\text{Shipping}}
$$

## Subject to

The objective function is subject to the listed constraints. 

**1. Every depot is served exactly once per week (picked up on one day or shipped)**

$$
\sum_{k \in K} y_{ik} + z_i = 1 \qquad \forall\, i \in D
$$

**2. A visit takes all of the milk (no partial pickups)**

$$
y_{ik},\ z_i \in \{0, 1\} \qquad \forall\, i \in D,\ k \in K
$$

A depot's milk moves as one unit: picking up or shipping depot $i$ takes all of its milk. Because $y_{ik}$ and $z_i$ are binary, and constraint 1 allows exactly one of them to equal 1, a depot cannot be split between a pickup and a shipment, or across two days.

**3. A depot picked up on day $k$ is driven into and out of on day $k$**

$$
\sum_{j \in N,\, j \neq i} x_{ijk} \;=\; \sum_{j \in N,\, j \neq i} x_{jik} \;=\; y_{ik} \qquad \forall\, i \in D,\ k \in K
$$

**4. At most one route per day, starting and ending at the bank**

$$
\sum_{j \in D} x_{Bjk} \;=\; \sum_{i \in D} x_{iBk} \;\leq\; 1 \qquad \forall\, k \in K
$$

**5. Each route stays within the maximum driving time, including the return to the bank**

$$
\sum_{(i,j) \in A} t_{ij}\, x_{ijk} \;\leq\; H \qquad \forall\, k \in K
$$

**6. No loops that skip the bank (subtour elimination)**

$$
u_{jk} \;\geq\; u_{ik} + 1 - n\,(1 - x_{ijk}) \qquad \forall\, i, j \in D,\ i \neq j,\ k \in K
$$

$$
y_{ik} \;\leq\; u_{ik} \;\leq\; n\, y_{ik} \qquad \forall\, i \in D,\ k \in K
$$

If the truck drives $i \to j$, depot $j$'s position must come after depot $i$'s. Positions therefore strictly increase along the route, so a cycle among depots that never returns to the bank is impossible. The route must start at $B$ and end at $B$ as one chain. A depot not visited on day $k$ gets position 0.

**7. Travel times and distances are used in the direction driven**

$t_{ij}$ and $d_{ij}$ are taken from the driving file for the direction $i \to j$; they can differ from $t_{ji}$ and $d_{ji}$.

**8. Variable domains**

$$
x_{ijk},\ y_{ik},\ z_i \in \{0, 1\}, \qquad 0 \leq u_{ik} \leq n
$$

