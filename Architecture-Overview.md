# Architecture Overview

The app follows a unidirectional data flow: **Pinia stores** are the single source of truth, **composables** encapsulate interaction logic, and **Vue components** render reactively from store state.

## Store Relationships

```
                    ┌──────────────┐
                    │   automaton  │  ← CRUD for states & transitions
                    │              │     alphabet derived from transitions
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
     ┌────────▼───┐  ┌─────▼─────┐  ┌──▼────────┐
     │  selection  │  │ simulation│  │  viewport  │
     │             │  │           │  │            │
     │ one entity  │  │ step/back │  │ pan, zoom  │
     │ at a time   │  │ DFA / NFA │  │ fit signal │
     └─────────────┘  └───────────┘  └────────────┘
```

- **automaton** owns all state and transition data. Alphabet is a computed getter (never stored directly).
- **selection** tracks the single selected entity (state or transition). Mutually exclusive.
- **simulation** runs step-by-step input processing. Reads from automaton but never writes to it.
- **viewport** is a lightweight signal store. Uses monotonic counters (`fitRequestId++`) to trigger canvas operations without tight coupling.

## Data Flow

```
  Pinia Stores (source of truth)
       │
       ▼
  Composables (interaction logic)
       │  useCanvasInteraction  ← pan/zoom via viewBox
       │  useDragState          ← state node dragging
       │  useTransitionRouting  ← arrow geometry computation
       │
       ▼
  Vue Components (rendering)
       │  SvgCanvas.vue         ← SVG container + event delegation
       │  StateNode.vue         ← circle + name label
       │  TransitionArrow.vue   ← SVG path + arrowhead + label
       │  TupleBuilder.vue      ← 5-tuple sidebar form
       │  SimulationBar.vue     ← input + step controls
       ▼
```

## Key Conventions

### ViewBox-Based Pan/Zoom

All pan and zoom is done by manipulating the SVG `viewBox` attribute, not CSS transforms. The viewBox string is:

```
viewBox = "${pan.x} ${pan.y} ${screenWidth / zoom} ${screenHeight / zoom}"
```

This means zooming in shrinks the viewBox (showing less world space), while panning shifts the viewBox origin. See [Canvas and Viewport](Canvas-and-Viewport) for the full math.

### Alphabet Derived from Transitions

The alphabet is never stored as independent data. It's always computed from transition symbols:

```typescript
// In automaton store
const alphabet = computed(() => {
  const symbols = new Set(transitions.map(t => t.symbol));
  symbols.delete(EPSILON);  // ε is not an alphabet symbol
  return [...symbols].sort((a, b) => a.localeCompare(b));
});
```

### Atomic Updates with `$patch`

`buildFromTuple()` uses Pinia's `$patch()` to apply all state changes (ID, name, type, states, transitions) in a single reactive batch. This prevents intermediate renders where, say, states exist but transitions don't yet.

### Transition Data Model

Each transition is a single directed edge with one symbol:

```typescript
interface Transition {
  id: string;
  sourceId: string;
  targetId: string;
  symbol: string;  // Single character, or 'ε' for epsilon
}
```

NFAs are represented as **multiple `Transition` objects** from the same source on the same symbol — not via a target array. This keeps the model flat and makes rendering straightforward (one arrow per transition).

### DFA Mode Enforcement

In DFA mode, `addTransition()` replaces an existing transition on the same `(sourceId, symbol)` pair rather than creating a duplicate:

```typescript
if (type === AutomatonType.DFA) {
  const existing = transitions.find(
    t => t.sourceId === sourceId && t.symbol === symbol
  );
  if (existing) {
    existing.targetId = targetId;  // Replace, don't duplicate
    return existing;
  }
}
```

## File Structure

```
stores/
├── automaton.ts          # State/transition CRUD, buildFromTuple, import/export
├── selection.ts          # Single-entity selection, pinned bubble editors
├── simulation.ts         # Step engine, DFA/NFA modes, history stack
└── viewport.ts           # Pan/zoom sync, fit-to-content signal

composables/
├── useCanvasInteraction.ts   # Pan/zoom, screenToWorld, fitToContent
├── useDragState.ts           # State dragging with grab offset
├── useSimulation.ts          # Thin wrapper connecting simulation ↔ automaton
└── useTransitionRouting.ts   # Arrow geometry (self-loop, straight, curved)

utils/
├── canvas/
│   ├── geometry.ts       # Vector math, circle-line intersections, SVG paths
│   ├── routing.ts        # Sector-based global arrow routing
│   └── collision.ts      # AABB overlap detection and resolution
├── layout/
│   ├── index.ts          # Chain vs force-directed layout selection
│   └── force-simulation.ts   # Fruchterman-Reingold physics engine
├── regex/
│   ├── tokenizer.ts      # Character-level tokenization
│   ├── parser.ts         # Recursive descent (Sipser grammar)
│   ├── thompson.ts       # Fragment-based NFA construction
│   └── simplify.ts       # ε-removal + signature merging
├── conversion.ts         # NFA→DFA subset construction
├── minimization.ts       # Myhill-Nerode table-filling
├── epsilon.ts            # BFS epsilon closure
├── export.ts             # SVG/PNG/JPEG export pipeline
└── ids.ts                # nanoid wrapper

types/
├── automaton.ts          # AutomatonState, Transition, AutomatonType enum
└── regex.ts              # RegexNode AST types, TokenType enum
```
