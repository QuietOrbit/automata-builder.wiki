# DFA Minimization

Minimizes a DFA using the **Myhill-Nerode table-filling algorithm**. The implementation runs in six sequential phases: dead state removal, transition indexing, distinguishability marking, equivalence class construction via union-find, representative naming, and result assembly.

## Entry Point

```typescript
function minimizeDfa(
  states: AutomatonState[],
  transitions: Transition[]
): MinimizationResult

interface MinimizationResult {
  tuple: TupleData;     // Minimized 5-tuple
  merges: string[];     // e.g., ["q2 and q3 merged into q1"]
}
```

## Phase 0: Dead and Unreachable State Removal

Two BFS passes remove states that cannot contribute to the automaton's language:

1. **Forward BFS** from the start state finds **reachable** states
2. **Reverse BFS** from all accept states finds **live** states (those that can reach an accept state)

Only states in `reachable ∩ live` are kept. The start state is always preserved even if it can't reach an accept state.

```
Before:          After removal:
q0 → q1 → q2    q0 → q1 → q2(accept)
      ↓
      q3 (dead)  q3 removed — can't reach any accept state
```

## Phase 1: Transition Lookup Table

Builds a `Map<stateId, Map<symbol, targetId>>` for $O(1)$ transition lookup. This replaces linear scans during the iterative refinement phase.

## Phase 2: Distinguishability (Table-Filling)

The core of Myhill-Nerode. Marks pairs of states as **distinguishable** if they must be in different equivalence classes.

### Base Case

Any pair $(a, b)$ where one is accepting and the other is not is immediately marked:

$$a \in F \oplus b \in F \implies \text{mark}(a, b)$$

### Iterative Refinement

Repeatedly scan all unmarked pairs until no new marks are added (fixpoint):

For each unmarked pair $(a, b)$ and each symbol $\sigma \in \Sigma$:
- Let $t_a = \delta(a, \sigma)$ and $t_b = \delta(b, \sigma)$
- If exactly one is undefined &rarr; mark $(a, b)$
- If $t_a \neq t_b$ and $(t_a, t_b)$ is already marked &rarr; mark $(a, b)$

**Intuition:** two states are distinguishable if there's any input string that leads one to an accept state and the other to a non-accept state. The iterative pass discovers this by following transitions and checking if destinations are already known to be distinguishable.

## Phase 3: Union-Find with Path Compression

All pairs that are **not** distinguished are equivalent. Union-find groups them into equivalence classes.

```typescript
// Initialize: every state is its own representative
parent = { id: id } for all states

// Union non-distinguished pairs
for all pairs (i, j) where NOT distinguished:
  ufUnion(i, j, parent)

// Find representative for every state
representative[id] = ufFind(id, parent) for all ids
```

`ufFind` uses **path compression** — after finding the root, all nodes on the path are repointed directly to the root:

```typescript
function ufFind(x: string, parent: Map<string, string>): string {
  let root = x;
  while (parent.get(root) !== root) root = parent.get(root);

  // Compress path
  let current = x;
  while (current !== root) {
    const next = parent.get(current);
    parent.set(current, root);
    current = next;
  }
  return root;
}
```

## Phase 4: Representative Naming

Each equivalence class gets the **lexicographically smallest** member name as its display name:

```typescript
names = members.map(id => id.name).sort((a, b) => a.localeCompare(b))
representativeName = names[0]
```

For example, if `{q1, q3, q5}` are equivalent, the merged state is called `q1`.

## Phase 5: Result Construction

Builds the minimized TupleData:

- **States:** one per equivalence class (using representative names)
- **Transitions:** for each representative, follow any member's transitions (all members have the same transition structure by definition of equivalence), map targets to their representatives
- **Start state:** representative of the original start state's class
- **Accept states:** representatives of classes containing any original accept state

## Phase 6: Merge Descriptions

Human-readable descriptions for the UI:

```
"q2 and q3 merged into q1"
"q5 merged into q4"
```

Only classes with 2+ members generate a description. Members are sorted alphabetically.

## Example

```
Original DFA:                  After minimization:
q0 --a--> q1                   q0 --a--> q1
q0 --b--> q2                   q0 --b--> q1
q1 --a--> q1 (accept)          q1 --a--> q1 (accept)
q1 --b--> q1 (accept)          q1 --b--> q1 (accept)
q2 --a--> q2 (accept)
q2 --b--> q2 (accept)

Merge: "q2 merged into q1"    (q1 and q2 were equivalent)
```

## Key File

- `utils/minimization.ts` — all six phases of Myhill-Nerode minimization
