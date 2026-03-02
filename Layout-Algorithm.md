# Layout Algorithm

Auto-positions states when constructing an automaton from a 5-tuple definition. The algorithm detects graph topology and selects between two strategies: **chain layout** for linear machines or **force-directed layout** for complex graphs.

## Pipeline Overview

```mermaid
flowchart TD
    A["computeLayout()"] --> B["BFS from start state"]
    B --> C["findDominantPath()<br/><i>longest simple path via DFS</i>"]
    C --> D{"isChainLike()?<br/><i>≥60% coverage &<br/>low cross-edge density</i>"}

    D -- Yes --> E["layoutChainWithOffPath()<br/><i>horizontal backbone +<br/>off-path placement</i>"]

    D -- No --> F["layoutForceDirected()<br/><i>Fruchterman-Reingold<br/>200 iterations</i>"]
    F --> G["rotateStartLeft()"]
    G --> H["scaleToTargetSpacing()"]
    H --> I["resolveCollisions()"]

    E --> J["Position[]"]
    I --> J
```

## Entry Point

```typescript
function computeLayout(
  stateCount: number,
  startIndex: number,
  transitions: LayoutTransition[],
  spacing?: LayoutSpacing
): Position[]
```

Returns a `Position[]` indexed by state index, with `(x, y)` coordinates for each state.

## Strategy Selection

### Dominant Path Detection

`findDominantPath()` runs exhaustive DFS with backtracking to find the longest simple path from the start state. If the path covers **at least 60%** of reachable states (`DOMINANT_PATH_THRESHOLD = 0.6`), it qualifies as dominant.

**Pruning:** branches are skipped early if `path.length + remaining <= bestPath.length` — they can't beat the current best.

### Chain-Like Validation

Even with a dominant path, the graph might have too many cross-edges for a clean chain layout. `isChainLike()` counts edges between path nodes that skip adjacent positions (e.g., in path `[0,1,2,3]`, edge `0→3` is cross-path). If the ratio exceeds `MAX_CROSS_EDGES_PER_NODE = 0.5`, chain layout is rejected.

## Chain Layout

`layoutChainWithOffPath()` places states on a horizontal backbone:

```
  off-path          B           D
     ↑         ↗         ↗
  backbone:  q0 ──── q1 ──── q2 ──── q3
                        ↘
                          C
```

- **Path states** are placed at `y = 0`, evenly spaced by `hSpacing` (default 150px), centered around `x = 0`.
- **Off-path states** are grouped by their nearest path neighbor (via `findBestPathNeighbor()`, which counts bidirectional connections). Groups alternate above/below the backbone at `y = ±vSpacing` (default 120px).

## Force-Directed Layout

When the graph isn't chain-like, `layoutForceDirected()` runs a **Fruchterman-Reingold** physics simulation. States act as repelling particles and transitions act as springs — the system settles into an equilibrium that naturally reflects the graph's structure.

For a comprehensive explanation of the algorithm, the physics model, why it works, and implementation details, see the dedicated **[Force-Directed Layout](Force-Directed-Layout)** page.

**Quick summary:**

- **Forces:** All-pairs repulsion ($k^2/d$) keeps nodes apart; edge attraction ($d^2/k \cdot w$) pulls connected nodes to ideal distance $k$. Bidirectional edges get 1.5× attraction weight.
- **Simulation:** 200 iterations with linear temperature cooling (simulated annealing). High temperature allows large structural moves early; low temperature fine-tunes positions.
- **Initialization:** Deterministic circle placement — no randomness, so the same graph always produces the same layout.

### Post-Processing

After the simulation converges:

1. **`rotateStartLeft()`** — Rotates all positions so the start state is the leftmost node (textbook convention). Computes the angle from centroid to start state and applies a 2D rotation matrix.

2. **`scaleToTargetSpacing()`** — Uniformly scales positions so the average edge length matches `hSpacing`. Prevents the simulation from producing overly compact or spread-out layouts.

3. **`resolveCollisions()`** — Iteratively pushes overlapping state AABBs apart (up to 30 iterations when called from `buildFromTuple`). Uses axis-aligned bounding boxes that account for circle radius, name labels, self-loop arcs, and start arrows.

## Unreachable States

States not reachable from the start state via BFS are placed in a horizontal row below the main layout at `y = max(reachable_y) + hSpacing`.

## Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `DOMINANT_PATH_THRESHOLD` | 0.6 | Min fraction of states for chain layout |
| `MAX_CROSS_EDGES_PER_NODE` | 0.5 | Max cross-edge ratio before rejecting chain |
| `DEFAULT_H_SPACING` | 150px | Horizontal distance between states |
| `DEFAULT_V_SPACING` | 120px | Vertical offset for off-path states |
| `FR_ITERATIONS` | 200 | Force simulation steps |
| `BIDIR_WEIGHT` | 1.5 | Extra attraction for bidirectional edges |
| `MIN_DIST` | 0.1 | Prevents division by zero in force calculations |

## Key Files

- `utils/layout/index.ts` — strategy selection, chain layout, post-processing
- `utils/layout/force-simulation.ts` — Fruchterman-Reingold physics engine
- `utils/canvas/collision.ts` — AABB computation and iterative collision resolution
