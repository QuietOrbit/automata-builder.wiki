# Regex to NFA Pipeline

Converts a regular expression string into a clean NFA through a four-stage pipeline: **tokenize**, **parse**, **Thompson build**, and **simplify**.

## Pipeline

```mermaid
flowchart TD
    A["Regex string<br/><i>&quot;(a ∪ b)*abb&quot;</i>"] --> B["tokenize()<br/><i>character-by-character → Token[]</i>"]
    B --> C["parse()<br/><i>recursive descent → RegexNode AST</i>"]
    C --> D["Thompson build()<br/><i>fragment-based → NFA-ε</i>"]
    D --> E["simplifyNfa()<br/><i>ε-removal → merge →<br/>dead removal → rename</i>"]
    E --> F["Clean NFA<br/><i>TupleData</i>"]
```

## Stage 1: Tokenizer

`tokenize(input: string): Token[]`

Character-by-character scan. Whitespace is skipped. Each character maps to a token type:

| Character | Token Type |
|-----------|-----------|
| `∪` | Union |
| `*` | Star |
| `(` | LParen |
| `)` | RParen |
| `ε` | Epsilon |
| `∅` | EmptySet |
| anything else | Symbol |

Every token carries its source position for error reporting. An `EOF` token is always appended.

**Example:** `"(a ∪ b)*"` produces:
```
LParen("(")  Symbol("a")  Union("∪")  Symbol("b")  RParen(")")  Star("*")  EOF
```

## Stage 2: Parser

Recursive descent parser following the Sipser grammar with standard operator precedence.

### Grammar

```
expression → union
union      → concat ('∪' concat)*
concat     → star (star)*
star       → atom '*'*
atom       → '(' expression ')' | symbol | 'ε' | '∅'
```

### Precedence (tightest to loosest)

1. **Star** (`*`) — unary postfix, binds tightest
2. **Concatenation** — implicit (juxtaposition), no operator symbol
3. **Union** (`∪`) — binary infix, binds loosest

So `ab ∪ c*` parses as `(a·b) ∪ (c*)`.

### AST Node Types

```typescript
enum RegexNodeType {
  Symbol   // leaf: single character
  Epsilon  // leaf: ε
  Empty    // leaf: ∅ (empty language)
  Union    // binary: left ∪ right
  Concat   // binary: left · right
  Star     // unary: operand*
}
```

### Example AST

Input: `"(a ∪ b)*abb"`

```
Concat
├── Star
│   └── Union
│       ├── Symbol("a")
│       └── Symbol("b")
└── Concat
    ├── Symbol("a")
    └── Concat
        ├── Symbol("b")
        └── Symbol("b")
```

### Error Handling

```typescript
class RegexParseError extends Error {
  constructor(message: string, public readonly position: number)
}
```

Thrown on unexpected tokens (e.g., unmatched parentheses, trailing operators).

## Stage 3: Thompson's Construction

Builds an NFA-epsilon from the AST using the **fragment model**. Each regex construct produces an `NfaFragment` with exactly one start state and one accept state.

### Construction Rules

**Symbol** (`a`):

```mermaid
stateDiagram-v2
    direction LR
    start --> accept : a
```

**Epsilon** (`ε`):

```mermaid
stateDiagram-v2
    direction LR
    start --> accept : ε
```

**Empty Set** (`∅`):

```mermaid
stateDiagram-v2
    direction LR
    start
    accept
```

No transitions — accept is unreachable.

**Union** (`R₁ ∪ R₂`):

```mermaid
stateDiagram-v2
    direction LR
    start --> R₁.start : ε
    start --> R₂.start : ε
    R₁.start --> R₁.accept : R₁
    R₂.start --> R₂.accept : R₂
    R₁.accept --> accept : ε
    R₂.accept --> accept : ε
```

**Concatenation** (`R₁ · R₂`):

```mermaid
stateDiagram-v2
    direction LR
    R₁.start --> R₁.accept : R₁
    R₁.accept --> R₂.start : ε
    R₂.start --> R₂.accept : R₂
```

**Kleene Star** (`R*`):

```mermaid
stateDiagram-v2
    direction LR
    start --> R.start : ε
    start --> accept : ε
    R.start --> R.accept : R
    R.accept --> R.start : ε
    R.accept --> accept : ε
```

Four epsilon transitions: enter loop, skip loop (zero repetitions), loop back, exit loop.

### Output

The builder produces a `TupleData` with:
- Sequential state names: `q0, q1, q2, ...`
- Epsilon transitions included in the transition map
- Single start state, single accept state
- Typically many states and epsilon transitions (Thompson's construction is not compact)

## Stage 4: Simplification

`simplifyNfa()` transforms the epsilon-heavy Thompson NFA into a clean, minimal NFA through four sub-phases.

### Phase 1: Closure-Based NFA Construction

Discovers reachable **closure states** via BFS:

1. Compute epsilon closure of the start state
2. For each discovered closure set and each symbol:
   - Follow symbol transitions from all states in the closure
   - Compute epsilon closure of each target
   - Record the result as a new NFA state (if not seen before)

**Key insight:** instead of keeping all Thompson states, this discovers only the reachable closure sets via symbol transitions. A 20-state Thompson NFA might reduce to 5 closure states.

Closure sets are canonicalized as sorted, comma-joined keys (e.g., `"q0,q1,q3"`) for deduplication.

### Phase 2: Signature-Based State Merging

Two states with identical **signatures** are equivalent and can be merged. A signature captures:

```
signature = [isAccept ? "T" : "F", "a:target1,target2", "b:target3", ...]
```

The algorithm partitions states by signature, maps old states to representatives, remaps all transition targets, and repeats until no further merges occur (fixpoint).

### Phase 3: Dead State Removal

Reverse BFS from accept states finds all **productive** states (states that can eventually reach an accept state). The start state is always kept. Non-productive states and their transitions are removed.

### Phase 4: Sequential Renaming

Renames surviving states to `q0, q1, q2, ...` with the start state always as `q0`.

## End-to-End Example

```
Input:    "(a ∪ b)*a"

Tokenize: ( a ∪ b ) * a

Parse:    Concat(Star(Union(Symbol(a), Symbol(b))), Symbol(a))

Thompson: 10 states, 12 transitions (many ε)
          q0 ─ε→ q1 ─ε→ q2 ─a→ q3 ─ε→ q6 ─ε→ q1
                       └─ε→ q4 ─b→ q5 ─ε→ q6
               └─ε→ q7
          q7 ─ε→ q8 ─a→ q9(accept)

Simplify: 2 states
          q0 ──a,b──► q0
          q0 ──a────► q1(accept)
```

## Key Files

- `utils/regex/tokenizer.ts` — character-level tokenization
- `utils/regex/parser.ts` — recursive descent parser (Sipser grammar)
- `utils/regex/thompson.ts` — fragment-based NFA construction
- `utils/regex/simplify.ts` — epsilon removal, signature merging, dead state removal
