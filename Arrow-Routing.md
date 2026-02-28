# Arrow Routing

Transition arrows are routed using a **sector-based global algorithm** that prevents overlap by spreading arrows into 8 angular sectors around each state. The system handles three arrow types: self-loops, straight lines, and curved bidirectional arrows.

## Sector Model

Each state is surrounded by 8 sectors (compass directions), each spanning 45 degrees:

```
              N (0)
         NW (7)   NE (1)
      W (6)    ●    E (2)
         SW (5)   SE (3)
              S (4)
```

| Sector | Index | Angle |
|--------|-------|-------|
| N (top) | 0 | $-\pi/2$ |
| NE | 1 | $-\pi/4$ |
| E (right) | 2 | $0$ |
| SE | 3 | $\pi/4$ |
| S (bottom) | 4 | $\pi/2$ |
| SW | 5 | $3\pi/4$ |
| W (left) | 6 | $\pi$ |
| NW | 7 | $-3\pi/4$ |

## Routing Algorithm

`computeRouting()` runs a global routing pass over all transitions, returning a `Map<transitionId, TransitionRoute>`.

### Step 1: Initialize Occupancy

Each state gets a per-sector occupancy counter. **Start states** have the W sector (index 6) pre-populated with count 1 — the start arrow indicator lives there.

### Step 2: Partition Transitions

Transitions are split into **regular** (source != target) and **self-loops** (source == target). Pinned transitions (user-locked) are preserved as-is.

### Step 3: Build Pending Arrows

For each regular transition, two `PendingArrow` entries are created — one for the source endpoint, one for the target. The **natural angle** between state centers determines sector assignment:

```typescript
naturalAngle = Math.atan2(target.y - source.y, target.x - source.x)
sector = angleToSector(naturalAngle)         // source side
reverseSector = angleToSector(naturalAngle + pi)  // target side
```

### Step 4: Spread Within Sectors

When multiple arrows land in the same sector of the same state, they're spread evenly across 70% of the sector's $45°$ span:

| Arrows in sector | Spread |
|------------------|--------|
| 1 | Clamped to sector center |
| 2 | $\pm 7.9°$ from center |
| 3 | Across $\sim 31.5°$ range |

Angles are always clamped to stay within $\pm 22.5°$ of the sector center to prevent crossing into adjacent sectors.

### Step 5: Assign Self-Loop Slots

Each self-loop is placed in the **least occupied sector** of its state. The preference order for ties is N, S, E, W, then diagonals. Start states **exclude the W sector** to avoid colliding with the start arrow.

## Three Arrow Types

### Self-Loop (Arc)

A circular arc extending outward from the assigned sector, with a radial line segment at the end for arrowhead alignment.

```typescript
function computeSelfLoopPath(
  center: Position,
  radius: number,
  sectorAngle?: number   // defaults to -π/2 (top)
): TransitionPath
```

The arc spans $\pm 30°$ around the sector center. The label is placed at $r + 2 \cdot R_{\text{loop}} + 8$ units outward along the sector angle.

### Straight Line (Unidirectional)

A simple line from the source circle boundary to the target circle boundary.

```typescript
function computeStraightPath(
  source: Position, target: Position,
  sourceRadius: number, targetRadius: number
): TransitionPath
```

Endpoints are computed on each circle's boundary using `circlePoint()`. Accept states use a larger radius (`STATE_RADIUS + ACCEPT_RING_OFFSET = 35`) so arrows connect to the outer ring. Labels are offset perpendicular to the line by `LABEL_OFFSET` (15 units).

### Curved Line (Bidirectional)

When two states have transitions in both directions, both arrows curve to avoid overlapping. Each is rendered as a quadratic Bezier curve.

```typescript
function computeCurvedPath(
  source: Position, target: Position,
  sourceRadius: number,
  curveDirection: 1 | -1,   // +1 curves one way, -1 the other
  magnitude?: number,        // default 1; scaled by CURVE_OFFSET
  targetRadius?: number
): TransitionPath
```

The control point is offset perpendicular to the source-target line:

$$P_{\text{control}} = \text{midpoint}(S, T) + C_{\text{offset}} \cdot d \cdot \hat{n}$$

where $d \in \{+1, -1\}$ is the curve direction and $\hat{n}$ is the unit perpendicular. The A&rarr;B arrow uses $d = +1$ and the B&rarr;A arrow uses $d = -1$, creating symmetric separation.

## Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `SECTOR_COUNT` | 8 | Angular sectors per state |
| `SECTOR_WIDTH` | $\pi/4$ (45°) | Width of each sector |
| `STATE_RADIUS` | 30 | Base circle radius |
| `SELF_LOOP_RADIUS` | 25 | Arc radius for self-loops |
| `CURVE_OFFSET` | 50 | Bezier control point offset |
| `ARROWHEAD_SIZE` | 10 | Triangle marker size |
| `LABEL_OFFSET` | 15 | Perpendicular label distance |
| `START_ARROW_LENGTH` | 45 | Horizontal start indicator length |
| `ACCEPT_RING_OFFSET` | 5 | Gap between circle and accept ring |

## Reactivity Integration

The `useTransitionRouting` composable bridges routing to Vue:

```typescript
const routeMap = computed(() => computeRouting(automaton.states, automaton.transitions));
```

The route map recomputes automatically whenever states or transitions change. `getTransitionPath(transition)` reads from the map and dispatches to the appropriate path function (self-loop, straight, or curved) based on the transition's source/target relationship.

## Key Files

- `utils/canvas/routing.ts` — sector-based global routing algorithm
- `utils/canvas/geometry.ts` — vector math, circle intersections, SVG path generation
- `composables/useTransitionRouting.ts` — Vue integration, reactive route map
