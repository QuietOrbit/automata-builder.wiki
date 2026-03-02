# Force-Directed Layout

A deep dive into the Fruchterman-Reingold force-directed algorithm used to position automaton states when the graph structure is too complex for a simple chain layout. For how this fits into the overall layout pipeline, see [Layout Algorithm](Layout-Algorithm).

## Contents

1. [The Idea: Graphs as Physical Systems](#1-the-idea-graphs-as-physical-systems)
2. [The Force Model](#2-the-force-model) — repulsion, attraction, equilibrium, and why the math works
3. [Running the Simulation](#3-running-the-simulation) — initialization, the iteration loop, and temperature cooling
4. [Automata-Specific Tuning](#4-automata-specific-tuning) — bidirectional edge weighting
5. [Post-Processing](#5-post-processing) — rotation, scaling, and rounding
6. [Examples](#6-examples) — grid, star, and cycle patterns
7. [Complexity](#7-complexity)
8. [Key Files](#8-key-files)
9. [Further Reading](#9-further-reading)

---

## 1. The Idea: Graphs as Physical Systems

Automata come in many shapes. A DFA for "strings ending in 01" is a clean chain. But a DFA for "even number of 0s and even number of 1s" has four states connected in a grid-like pattern — no clear backbone. A Mealy machine for a binary counter might have complex cycles. For graphs like these, we need a layout algorithm that can *discover* a good arrangement without prior knowledge of the graph's shape.

Force-directed layout solves this by modeling the graph as a physical system:

- **States are charged particles** that repel each other (like electrons, or like magnets with the same pole facing each other). This prevents clustering.
- **Transitions are springs** connecting states. Connected states pull toward each other. This keeps related states close.

When you release this system from some initial position, the particles settle into an **equilibrium** where the repulsive and attractive forces balance out. That equilibrium produces layouts where:

- Connected states are near each other (springs pulled them together)
- Unconnected states are spread apart (charge pushed them away)
- Edge lengths are roughly uniform (the spring/charge balance finds a natural spacing)
- Symmetries in the graph are reflected in the layout (symmetric forces produce symmetric positions)

This is the same principle behind layout engines in tools like Graphviz (`neato`), D3.js force layouts, and network visualization software. Our implementation uses the **Fruchterman-Reingold** (FR) algorithm, published in 1991 — one of the most widely used force-directed methods because it's simple, produces good results for small-to-medium graphs, and has only one key parameter.

---

## 2. The Force Model

### The Ideal Distance $k$

The entire algorithm revolves around a single parameter $k$ — the distance at which the attractive and repulsive forces on a pair of connected nodes are exactly equal. Below $k$, repulsion dominates and nodes push apart. Above $k$, attraction dominates and nodes pull together.

$k$ is computed from the available canvas area and the number of nodes:

$$k = \sqrt{\frac{\text{area}}{n}}, \quad \text{where } \text{area} = (n \cdot h_{\text{spacing}})^2$$

This simplifies to $k = \sqrt{n} \cdot h_{\text{spacing}}$. More states get proportionally more room, and the target spacing directly controls the density.

### Repulsive Force (all pairs)

$$F_{\text{repel}}(d) = \frac{k^2}{d}$$

An inverse-distance force (like gravity, but pushing apart). When two nodes are close ($d \ll k$), the repulsion is very strong ($k^2 / d$ becomes large). When they're far apart ($d \gg k$), repulsion fades to near zero.

### Attractive Force (edges only)

$$F_{\text{attract}}(d) = \frac{d^2}{k} \cdot w$$

A quadratic-distance force (like a spring that gets stiffer the more you stretch it). When connected nodes are close, the attraction is weak. When they're far apart, the attraction grows rapidly and pulls them back.

The weight $w$ is 1.0 for unidirectional edges and 1.5 for bidirectional edges (see [Automata-Specific Tuning](#4-automata-specific-tuning)).

### Equilibrium: Where Forces Balance

At what distance do the forces balance for a connected pair? Setting repulsion equal to attraction (with $w = 1$):

$$\frac{k^2}{d} = \frac{d^2}{k} \implies k^3 = d^3 \implies d = k$$

Connected nodes naturally settle at distance $k$ from each other. This is the elegant core of Fruchterman-Reingold — a single parameter controls the entire layout's density.

### Why This Force Model Works

The key insight is in the *asymmetry* between the two forces:

| Property | Repulsion | Attraction |
|----------|-----------|------------|
| Applies to | All pairs | Edges only |
| Growth | Inverse ($k^2/d$) — strong when close | Quadratic ($d^2/k$) — strong when far |
| Range | Long-range (decays slowly) | Short-range when close, but grows unboundedly |

This asymmetry produces several desirable properties:

1. **Non-adjacent nodes stay apart.** Nodes with no edge between them only experience repulsion — they drift apart until repulsion from all other nodes reaches equilibrium.
2. **Adjacent nodes cluster.** Connected nodes feel both forces. Attraction pulls them to distance $k$, while repulsion from the rest of the graph pushes non-neighbors away.
3. **No overlap.** Repulsive force approaches infinity as distance approaches zero, preventing states from sitting on top of each other.
4. **Uniform edge lengths.** Every connected pair seeks the same equilibrium distance $k$, producing visually consistent spacing.
5. **Symmetry preservation.** States with identical connectivity experience identical forces and end up in symmetric positions.

---

## 3. Running the Simulation

### Initialization: Circle Placement

Before the simulation starts, all nodes are placed evenly on a circle of radius $k$:

$$x_i = k \cdot \cos\left(\frac{2\pi i}{n}\right), \quad y_i = k \cdot \sin\left(\frac{2\pi i}{n}\right)$$

This is a deliberate choice over random initialization:

- **Deterministic.** The same graph always produces the same layout. No "run it again and hope for better results."
- **Unbiased.** No node gets a positional advantage. Every node starts at the same distance from the center and from its neighbors on the circle.
- **Convergence depends only on structure.** Since all nodes start equidistant, the simulation's output is determined entirely by the graph's edge structure — which is exactly what we want.

Random initialization can cause the simulation to settle into different local minima on each run, producing inconsistent layouts. Circle initialization avoids this entirely for the graph sizes we deal with (automata rarely exceed 20-30 states).

### The Iteration Loop

The simulation runs for 200 iterations. Each iteration:

```
1. Reset all displacement vectors to zero
2. For every pair of nodes: compute repulsion, accumulate displacement
3. For every edge: compute attraction, accumulate displacement
4. For each node: clamp displacement by temperature, apply to position
5. Decrease temperature
```

**Step 2 — All-pairs repulsion** is $O(n^2)$. For each pair, we compute the distance, the repulsive force magnitude, and add the resulting vector to each node's displacement accumulator (equal and opposite, like Newton's third law).

**Step 3 — Edge attraction** is $O(|E|)$. For each edge, we compute the distance between endpoints, the attractive force, and accumulate the displacement (again, equal and opposite).

**Step 4 — Clamped application** prevents nodes from jumping too far in a single iteration. If a node's total displacement exceeds the current temperature *t*, it gets scaled down so the node moves exactly *t* units in the same direction. A node can never move more than *t* units per iteration, regardless of how large the forces are.

### Temperature and Simulated Annealing

**The problem temperature solves:** Without a movement cap, nodes with large forces overshoot their target, bounce back, overshoot again, and oscillate forever. Temperature is a speed limit that prevents this.

Temperature starts high and decreases linearly to zero:

$$t_0 = 2k, \quad t_{i+1} = t_i - \frac{t_0}{200}$$

The name "simulated annealing" comes from metallurgy — heating metal and cooling it slowly so atoms settle into a stable crystal structure. The simulation does the same:

| Phase | Iterations | Temperature | What's happening |
|-------|-----------|-------------|------------------|
| **Reorganization** | 0–50 | $2k → 1.5k$ | Large moves. The gross structure forms — clusters separate, the overall shape emerges. A node on the wrong side of the graph can migrate to where it belongs. |
| **Adjustment** | 50–100 | $1.5k → k$ | Medium moves. Nodes settle into their neighborhoods. Shape is established, spacing still adjusting. |
| **Fine-tuning** | 100–150 | $k → 0.5k$ | Small moves. Nodes nudge a few pixels to balance forces with immediate neighbors without disrupting global structure. |
| **Freezing** | 150–200 | $0.5k → 0$ | Tiny moves, then frozen. The layout locks in. |

**Why global-to-local order matters:** High temperature must come first. If the layout froze early, nodes stuck in bad positions would need a big move to fix things but the temperature wouldn't allow it. Think of it like arranging furniture — first get the couch in the right room (big moves), then adjust its angle (small moves).

**Why linear cooling?** Exponential cooling (e.g., $t \times 0.97$ each step) drops fast early and then barely changes late — it spends too long in the "almost frozen" zone and not enough time in the "medium moves" zone where most useful adjustment happens. Linear cooling gives equal time to each movement scale, which works well for automata-sized graphs (5-30 states).

---

## 4. Automata-Specific Tuning

### Bidirectional Edge Weighting

In automata, bidirectional transitions are common. For example, in a DFA for "even number of 0s," states $q_0$ and $q_1$ transition to each other on input `0`. These tightly-coupled state pairs should be closer together than states with only a one-way connection.

Bidirectional edges receive an attraction weight of 1.5:

$$F_{\text{attract, bidir}} = \frac{d^2}{k} \cdot 1.5$$

This shifts the equilibrium distance for bidirectional pairs:

$$\frac{k^2}{d} = \frac{d^2}{k} \cdot 1.5 \implies d = k \cdot \left(\frac{1}{1.5}\right)^{1/3} \approx 0.87k$$

Bidirectional pairs settle about 13% closer than unidirectional pairs, visually reflecting their tighter coupling.

Edge deduplication ensures each undirected pair appears once in the edge list. If both $a \to b$ and $b \to a$ exist, the edge gets weight 1.5. Otherwise, weight 1.0. Self-loops are excluded (they don't affect spatial positioning).

---

## 5. Post-Processing

The raw simulation output needs three adjustments before it becomes a usable layout.

### Rotate Start Left

Textbook convention places the start state on the left with an incoming arrow. The simulation doesn't know about this convention — the start state could end up anywhere.

`rotateStartLeft()` fixes this by:
1. Computing the centroid (geometric center) of all reachable states
2. Finding the angle θ from centroid to start state using the difference in their x and y coordinates
3. Rotating all positions so that angle becomes $\pi$ (pointing left)

The rotation uses a standard 2D rotation matrix around the centroid, which preserves all inter-node distances — it's a rigid transformation.

### Scale to Target Spacing

The simulation finds a good *shape* but the *size* depends on $k$, which may not match the desired pixel spacing. `scaleToTargetSpacing()` computes the average edge length among reachable states and uniformly scales all positions so that average matches `hSpacing`.

This is a uniform scale around the centroid — it preserves the topology (angles and relative distances) while normalizing the layout to the desired density.

### Round to Integers

All coordinates are rounded to the nearest integer pixel value. This prevents sub-pixel rendering artifacts in the SVG canvas and produces cleaner coordinate values in the exported JSON.

---

## 6. Examples

### Grid Pattern: "Even 0s and Even 1s"

States: `{q00, q01, q10, q11}` — product construction tracking parity of each symbol.

Edges form a 4-cycle: `q00↔q01`, `q00↔q10`, `q01↔q11`, `q10↔q11` (all bidirectional).

The simulation discovers a square/diamond arrangement because:
- All four repulsive pairs push nodes apart equally
- The four bidirectional edges pull connected pairs to ~0.87k
- The two diagonal pairs (q00↔q11, q01↔q10) have no edges, only repulsion

**Result:** a 2×2 grid layout — the natural visual representation.

### Star Pattern: "Central Hub"

A start state $q_0$ with transitions to $q_1, q_2, q_3, q_4$ (no inter-leaf edges).

- $q_0$ is attracted to all four leaves → stays near center
- Each leaf repels every other leaf → they spread apart
- No edges between leaves → pure repulsion separates them

**Result:** $q_0$ at center, leaves arranged in a roughly even circle around it.

### Cycle: "Modular Counter"

States $q_0 \to q_1 \to q_2 \to q_0$ forming a directed triangle.

- Three pairs, all with edges → all pairs attract to distance $k$
- Three-way repulsion balances to equilateral arrangement

**Result:** an equilateral triangle — the natural layout for a 3-cycle.

---

## 7. Complexity

| Phase | Complexity | Notes |
|-------|-----------|-------|
| Initialization | `O(n)` | Circle position computation |
| Edge list construction | `O(n + \|E\|)` | One pass over adjacency list |
| Per-iteration repulsion | `O(n²)` | All-pairs comparison |
| Per-iteration attraction | `O(\|E\|)` | One pass over edges |
| **Total simulation** | **`O(I · (n² + \|E\|))`** | **I = 200 iterations** |

For typical automata (n < 30, \|E\| < 100), the simulation completes in under a millisecond. The O(n²) repulsion phase is the bottleneck, but it only becomes a problem for graphs with hundreds of nodes — far beyond typical automata.

> **Note:** For very large graphs (n > 1000), production force-directed engines use spatial data structures like Barnes-Hut octrees to approximate long-range repulsion in O(n log n). This isn't needed for our use case.

---

## 8. Key Files

| File | Role |
|------|------|
| `utils/layout/force-simulation.ts` | Core physics engine — force computation, initialization, simulation loop |
| `utils/layout/index.ts` | Integration — calls force simulation, applies post-processing |
| `utils/layout/__tests__/force-simulation.test.ts` | Unit tests for force computation and simulation |
| `utils/layout/__tests__/layout.test.ts` | Integration tests including force-directed layout scenarios |

---

## 9. Further Reading

- Fruchterman, T.M.J. and Reingold, E.M. (1991). ["Graph Drawing by Force-Directed Placement."](https://reingold.co/force-directed.pdf) *Software — Practice and Experience*, 21(11), 1129–1164.
- Kobourov, S.G. (2012). ["Spring Embedders and Force Directed Graph Drawing Algorithms."](https://arxiv.org/abs/1201.3011) *arXiv:1201.3011*. A comprehensive survey of force-directed methods.
