# NFA to DFA Conversion

Converts an NFA (possibly with epsilon transitions) into an equivalent DFA using the **subset construction** algorithm. The pipeline handles epsilon removal as preprocessing and produces a complete DFA with sequential state naming.

## Pipeline

```mermaid
flowchart TD
    A["NFA<br/><i>from automaton store</i>"] --> B["removeEpsilonTransitions()<br/><i>close → step → close for each state</i>"]
    B --> C["subsetConstruction()<br/><i>BFS over powerset states</i>"]
    C --> D["ensureCompleteDfa()<br/><i>add trap state ∅ for<br/>missing transitions</i>"]
    D --> E["renameStatesSequentially()<br/><i>q0, q1, q2, ...</i>"]
    E --> F["DFA<br/><i>TupleData</i>"]
```

## Epsilon Removal

`removeEpsilonTransitions()` converts an NFA-epsilon into an epsilon-free NFA by pre-computing closures.

### Algorithm

For each state `s`:
1. Compute `closure(s)` = all states reachable via epsilon transitions from `s`
2. For each symbol `sigma` in the alphabet:
   - For each state `c` in `closure(s)`:
     - Follow symbol-`sigma` transitions from `c` to targets
     - For each target `t`, compute `closure(t)`
   - Union all closures into the target set for `(s, sigma)`
3. Mark `s` as accepting if any state in `closure(s)` is accepting

In short: for each state $q$ in the epsilon closure of $s$, follow the $\sigma$-transitions to targets $t$, then take the epsilon closure of each $t$. Union everything together:

$$\delta'(s, \sigma) = \text{closure}\Big(\lbrace\, t \mid q \in \text{closure}(s),\; t \in \delta(q, \sigma) \,\rbrace\Big)$$

This produces an epsilon-free NFA that is equivalent to the original.

## Subset Construction

`subsetConstruction()` performs BFS through powerset states to build a DFA.

### Set-Notation Naming

Each DFA state is named after its constituent NFA states:

```typescript
function toSetName(ids: string[]): string {
  if (ids.length === 0) return "∅";
  return `{${names.sort().join(",")}}`;
}
```

Examples: `{q0}`, `{q0,q1}`, `{q0,q1,q2}`, `∅`

### Algorithm

```
startSet = epsilonClosure([nfa.startState])
queue = [startSet]
visited = {toSetName(startSet)}

while queue is not empty:
  if visited.size > 1024: throw Error("Too many DFA states")

  currentSet = queue.dequeue()
  dfaStates.add(toSetName(currentSet))

  if currentSet contains an NFA accept state:
    dfaAccepts.add(toSetName(currentSet))

  for each symbol sigma in alphabet:
    targetSet = {}
    for each state q in currentSet:
      for each transition (q, sigma, p):
        targetSet.add(p)

    if targetSet is empty:
      dfaTransitions[currentName][sigma] = ["∅"]
      needsTrapState = true
    else:
      targetClosure = epsilonClosure(targetSet)
      targetName = toSetName(targetClosure)
      dfaTransitions[currentName][sigma] = [targetName]
      if targetName not in visited:
        visited.add(targetName)
        queue.enqueue(targetClosure)

if needsTrapState:
  add ∅ state with self-loops on all symbols
```

### Safety Cap

**Maximum 1,024 DFA states** (`MAX_DFA_STATES`). The subset construction can produce up to $2^n$ states from an $n$-state NFA. The cap prevents memory exhaustion for complex NFAs.

## Trap State

`ensureCompleteDfa()` verifies every `(state, symbol)` pair has a transition. Missing transitions are redirected to a trap state `∅` that has self-loops on all symbols. The trap state is non-accepting.

```
Before:  q0 --a--> q1  (no 'b' transition from q0)
After:   q0 --a--> q1
         q0 --b--> ∅
         ∅  --a--> ∅
         ∅  --b--> ∅
```

## Sequential Renaming

`renameStatesSequentially()` replaces set-notation names with standard form:

- Start state is **always** `q0`
- Remaining states assigned `q1, q2, ...` in their original array order

```
Before:  {q0} → {q0,q1} → {q1} → ∅
After:   q0   → q1       → q2   → q3
```

## Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `MAX_DFA_STATES` | 1,024 | Safety cap for subset construction |
| `TRAP_STATE` | `"∅"` | Dead/trap state name |
| `EPSILON` | `"ε"` | Epsilon transition symbol |

## Key File

- `utils/conversion.ts` — epsilon removal, subset construction, DFA completion, renaming
