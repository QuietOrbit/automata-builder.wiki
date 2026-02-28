# Architecture Overview

The app follows a unidirectional data flow: **Pinia stores** are the single source of truth, **composables** encapsulate interaction logic, and **Vue components** render reactively from store state.

## Store Relationships

```mermaid
graph TD
    automaton["<b>automaton</b><br/>CRUD for states & transitions<br/>alphabet derived from transitions"]
    selection["<b>selection</b><br/>one entity at a time"]
    simulation["<b>simulation</b><br/>step / back<br/>DFA & NFA modes"]
    viewport["<b>viewport</b><br/>pan, zoom<br/>fit-to-content signal"]

    automaton --> selection
    automaton --> simulation
    automaton --> viewport

    style automaton fill:#4a90d9,color:#fff,stroke:#2a6cb8
    style selection fill:#6c757d,color:#fff,stroke:#495057
    style simulation fill:#6c757d,color:#fff,stroke:#495057
    style viewport fill:#6c757d,color:#fff,stroke:#495057
```

- **automaton** owns all state and transition data. Alphabet is a computed getter (never stored directly).
- **selection** tracks the single selected entity (state or transition). Mutually exclusive.
- **simulation** runs step-by-step input processing. Reads from automaton but never writes to it.
- **viewport** is a lightweight signal store. Uses monotonic counters (`fitRequestId++`) to trigger canvas operations without tight coupling.

## Data Flow

```mermaid
graph TD
    subgraph stores ["Pinia Stores &ensp;(source of truth)"]
        direction LR
        A["automaton"]
        B["selection"]
        C["simulation"]
        D["viewport"]
    end

    subgraph composables ["Composables &ensp;(interaction logic)"]
        direction LR
        E["useCanvasInteraction<br/><i>pan/zoom via viewBox</i>"]
        F["useDragState<br/><i>state node dragging</i>"]
        G["useTransitionRouting<br/><i>arrow geometry</i>"]
    end

    subgraph components ["Vue Components &ensp;(rendering)"]
        direction LR
        H["SvgCanvas"]
        I["StateNode"]
        J["TransitionArrow"]
        K["TupleBuilder"]
        L["SimulationBar"]
    end

    stores --> composables --> components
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
