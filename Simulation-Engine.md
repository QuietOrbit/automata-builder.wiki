# Simulation Engine

Step-by-step simulation of input strings against DFA and NFA automata. Supports forward stepping, step-back via history, jump to position, and run-to-end with safety limits.

## State Machine Lifecycle

```
                    ┌────────────────────┐
                    │       Idle         │
                    │  (no input set)    │
                    └────────┬───────────┘
                             │ step() → initializeFromIdle()
                             ▼
                    ┌────────────────────┐
              ┌─────│     Running        │─────┐
              │     │ (consuming input)  │     │
              │     └────────┬───────────┘     │
              │              │                 │
   no valid   │    all input │consumed         │ all input
   transition │              │                 │ consumed
              │              │                 │
              ▼         ┌────┴─────┐           ▼
     ┌──────────┐       │          │    ┌───────────┐
     │  Stuck   │  ┌────▼────┐ ┌───▼──────┐        │
     │          │  │ Accepted│ │ Rejected  │        │
     └──────────┘  │  (F)    │ │  (¬F)    │        │
                   └─────────┘ └──────────┘
```

**Status values** (`SimulationStatus` enum):
- `Idle` — No simulation active
- `Running` — Consuming input, valid transitions exist
- `Accepted` — All input consumed, current state(s) include an accept state
- `Rejected` — All input consumed, no current state is accepting
- `Stuck` — No valid transition for the current symbol

## Initialization

When `step()` is called from `Idle`:

- **DFA mode:** Sets `currentStateIds` to `[startState.id]`
- **NFA mode:** Computes epsilon closure of the start state: `currentStateIds = epsilonClosure([startState.id], transitions)`

If the input string is empty, status immediately resolves to `Accepted` or `Rejected`.

## DFA Step

Single-state advancement:

```typescript
function advanceDfa(currentId, symbol, transitions):
  matching = transitions.find(t => t.sourceId === currentId && t.symbol === symbol)
  if (!matching) → Stuck
  return { nextStateId: matching.targetId, history entry }
```

One current state, one matching transition, one next state. Deterministic.

## NFA Step

Multi-state advancement with epsilon closure:

```typescript
function advanceNfa(currentStateIds, symbol, getTransitionsFrom, allTransitions):
  nextStates = new Set()
  for each stateId in currentStateIds:
    for each transition from stateId with matching symbol:
      nextStates.add(transition.targetId)

  // Apply epsilon closure to all reached states
  nextStateIds = epsilonClosure([...nextStates], allTransitions)

  if (nextStateIds.length === 0) → Stuck
  return { nextStateIds, history entry }
```

Multiple current states, all matching transitions explored, epsilon closure applied after each symbol step.

## Epsilon Closure

BFS-based expansion following only epsilon transitions (`utils/epsilon.ts`):

```typescript
function epsilonClosure(stateIds: string[], transitions: Transition[]): string[]
```

1. Initialize closure set and queue with input state IDs
2. For each queued state, follow all outgoing `ε`-transitions
3. Add unseen targets to both closure and queue
4. Return closure as array

Handles epsilon cycles safely via visited-set check. Time: O(states + epsilon-transitions).

## History Stack

Every step pushes a `SimulationHistoryEntry`:

```typescript
interface SimulationHistoryEntry {
  stateIds: string[];         // States BEFORE this step
  symbolRead: string | null;  // Symbol consumed (null only on init)
  transitionIds: string[];    // Transitions that fired
}
```

### Step Back

Pops the top entry, restores `currentStateIds` from the entry's `stateIds`, decrements `currentIndex`, and resets status to `Running`.

### Jump to Position

`jumpToPosition(targetIndex)` replays from the start state:

```typescript
reset();
step();  // Initialize
while (currentIndex < targetIndex && status === Running && safetyCounter > 0) {
  step();
  safetyCounter--;
}
```

Uses the same 10,000-iteration safety counter as `runToEnd()`.

### Run to End

Repeatedly steps until a terminal status is reached:

```typescript
function runToEnd() {
  if (status === Idle) step();
  let safetyCounter = 10_000;
  while (status === Running && safetyCounter > 0) {
    step();
    safetyCounter--;
  }
}
```

The **10,000-iteration safety cap** prevents infinite loops from cyclic epsilon transitions or other pathological inputs.

## Terminal Status Resolution

When all input is consumed (`currentIndex === input.length`):

```typescript
function resolveEndStatus(stateIds, getState): SimulationStatus {
  return stateIds.some(id => getState(id)?.isAccept)
    ? SimulationStatus.Accepted
    : SimulationStatus.Rejected;
}
```

For NFA: if **any** current state is accepting, the input is accepted.

## Key Files

- `stores/simulation.ts` — simulation store with step/stepBack/runToEnd/jumpToPosition
- `utils/epsilon.ts` — BFS epsilon closure
