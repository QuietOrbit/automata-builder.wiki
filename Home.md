# Automata Builder

A visual DFA/NFA builder and simulator for Theory of Computation courses. Build automata on an interactive SVG canvas, define them via formal 5-tuple notation, convert between representations, and step through input strings to test acceptance.

**[Live Demo](https://quietorbit.github.io/automata-builder/)**

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Nuxt 3 (SPA mode, SSR disabled) |
| State | Pinia stores |
| Rendering | Hand-rolled SVG (no canvas/WebGL) |
| Routing | Hash-mode (`/#/`) for static hosting |
| Theming | CSS custom properties + `@nuxtjs/color-mode` |
| IDs | `nanoid` |
| Language | TypeScript (strict mode) |

## What the App Does

- **Build** automata visually by placing states and drawing transitions on an SVG canvas
- **Define** automata via 5-tuple $(Q, \Sigma, \delta, q_0, F)$ in a sidebar form
- **Simulate** input strings step-by-step with history (step forward, step back, run to end)
- **Convert** NFA to DFA via subset construction
- **Minimize** DFA using the Myhill-Nerode table-filling algorithm
- **Parse** regular expressions into NFA via Thompson's construction
- **Export** as SVG, PNG, JPEG, or JSON

## How to Read This Wiki

If you're looking for the big picture, start with **[Architecture Overview](Architecture-Overview)** to understand how stores, composables, and components fit together.

For specific algorithms, these are the most interesting pages:

| Page | What You'll Learn |
|------|-------------------|
| [Layout Algorithm](Layout-Algorithm) | How states auto-position using chain detection + force-directed simulation |
| [Force-Directed Layout](Force-Directed-Layout) | Deep dive into the Fruchterman-Reingold physics simulation |
| [Arrow Routing](Arrow-Routing) | How transition arrows avoid overlap via sector-based angle assignment |
| [Simulation Engine](Simulation-Engine) | DFA vs NFA step semantics, epsilon closure, history stack |
| [NFA to DFA Conversion](NFA-to-DFA-Conversion) | Subset construction with epsilon removal preprocessing |
| [DFA Minimization](DFA-Minimization) | Myhill-Nerode table-filling with union-find equivalence classes |
| [Regex to NFA Pipeline](Regex-to-NFA-Pipeline) | Tokenizer, recursive descent parser, Thompson's construction, simplification |
| [Canvas and Viewport](Canvas-and-Viewport) | SVG viewBox pan/zoom, coordinate transforms, drag system |
| [Export System](Export-System) | SVG cloning, style inlining, 2x raster rendering, File System Access API |
