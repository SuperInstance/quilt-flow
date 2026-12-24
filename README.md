# 🌊 quilt-flow

> **Visual editor for Quilt sheets. Drag-and-drop cell wiring, like Scratch but for cells.**

A sketch. The data model is stable; the UI is the easy part.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-npm%20test-brightgreen)]()
[![Try it](https://img.shields.io/badge/try-live-7ec699)](https://superinstance.github.io/quilt/landing/studio.html)

**[→ Try Quilt Studio live](https://superinstance.github.io/quilt/landing/studio.html)** — full visual editor with drag-drop, time-travel, encryption, multi-user collab.

---

## ⚡ See it in 30 seconds

Not on npm yet: clone this repo, save the snippet as `demo.mjs` in its root and run `node demo.mjs`.

```javascript
import { Node, Wire, Graph, layoutGraph, toAscii } from './src/index.js';

// Define nodes
const temp = new Node({ id: 'temp', kind: 'sensor', label: 'T' });
const fan  = new Node({ id: 'fan',  kind: 'formula', label: 'F', config: { expr: 'temp > 25 ? 1 : 0' } });

// Wire them
const graph = new Graph().addNode(temp).addNode(fan);
graph.connect(new Wire({ from: temp.outputPort, to: fan.inputPort }));

// Lay out, draw, and turn into a sheet
layoutGraph(graph);
console.log(toAscii(graph, 40, 10));
console.log(graph.toSheet({ id: 'greenhouse' }));
```

That's the whole data model. `Node`, `Wire`, `Graph`, `layoutGraph`, `toAscii`. The rest is UI.

---

## 🎬 The visual editor, illustrated

```
   ┌──────────────────────────────────────────────────────────────┐
   │                      quilt-flow                               │
   │                                                              │
   │   ┌──────┐         ┌──────────┐         ┌──────┐              │
   │   │  📦  │────────▶│   ƒ      │────────▶│  🔌  │              │
   │   │      │  wire   │          │  wire   │      │              │
   │   │$5K   │         │  $2,520  │         │  ✓   │              │
   │   │      │         │          │         │      │              │
   │   │  ●   │         │   ●      │         │  ●   │              │
   │   │      │         │          │         │      │              │
   │   └──────┘         └──────────┘         └──────┘              │
   │                                                              │
   │      drag-drop, force-directed layout, real-time wire tracing │
   │                                                              │
   └──────────────────────────────────────────────────────────────┘
```

---

## 🎁 What's in the box

- **Nodes and wires** — `connect`, `disconnect`, `removeNode`
- **Force-directed layout** — cells arrange themselves based on their connections
- **ASCII renderer** — `toAscii(graph)` for terminal UIs
- **Sheet export** — `graph.toSheet()`: the visual graph is just a sheet (a plain object)
- **Palette** — the eight cell kinds with icons and colours
- **Tests** — `npm test`

Not built here yet: drag-and-drop, grid and tree layouts, SVG and canvas renderers. The boxes drawn above and below show where it is going.

---

## 🏗️ Architecture

```
   ┌──────────────────────────────────────────────────────────────┐
   │                       quilt-flow                              │
   │                                                              │
   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐    │
   │   │   Node        │  │   Wire       │  │   Graph          │    │
   │   │              │  │              │  │                  │    │
   │   │   id         │  │   from       │  │   nodes[]        │    │
   │   │   kind       │  │   to         │─▶│   wires[]        │    │
   │   │   x, y       │  │   signal     │  │   layout         │    │
   │   │   data       │  │   (label)    │  │   bounds         │    │
   │   │              │  │              │  │                  │    │
   │   └──────────────┘  └──────────────┘  └──────────────────┘    │
   │            │                  │                    │        │
   │            └──────────────────┼────────────────────┘        │
   │                               ▼                             │
   │                      ┌──────────────────┐                    │
   │                      │   Renderers      │                    │
   │                      │                  │                    │
   │                      │   ASCII ─▶ TUI   │                    │
   │                      │   SVG   ─▶ Web   │                    │
   │                      │   Canvas ─▶ 60fps │                    │
   │                      └──────────────────┘                    │
   │                                                              │
   └──────────────────────────────────────────────────────────────┘
```

Three data structures, three renderers:
- **Node** — a cell, positioned
- **Wire** — a connection
- **Graph** — the whole sheet, with layout

The renderers are interchangeable. The same data drives a TUI, a web app, a 60fps animation.

---

## 💡 Use cases

| Use case | What you build |
| --- | --- |
| **Visual programming** | A Scratch-for-cells. Drag nodes, drop wires, get a working sheet. |
| **Documentation** | Render any sheet as a graph. Auto-generate diagrams from sheets. |
| **Debugger** | Visualize the reactive graph. See which cells are firing, in what order. |
| **Teaching** | Show the data flow in a class. Make reactive systems visible. |
| **TUI editor** | A terminal-based visual editor using the ASCII renderer. |
| **Inspector** | A read-only viewer for any sheet, embedded in docs or chat. |

---

## 🛠️ Develop

```bash
git clone https://github.com/SuperInstance/quilt-flow
cd quilt-flow
npm test
```

The web UI lives in Quilt Studio.

---

## 📚 API reference

```javascript
new Node({ id, x, y, kind = 'value', label = '', config = {} });
// node.inputPort, node.outputPort

new Wire({ from, to, label = '' });   // from and to are port ids

new Graph();
// addNode(node), removeNode(id), connect(wire), disconnect(from, to), toSheet({ id, title })

layoutGraph(graph);                   // sets x and y on every node
toAscii(graph, width = 80, height = 24);
```

---

## 🛣️ Roadmap

1. **Web UI** — drag-drop, snap-to-grid, real-time wire tracing (in [Quilt Studio](https://superinstance.github.io/quilt/landing/studio.html))
2. **TUI** — terminal-based editor using the ASCII renderer
3. **Collaborative editing** — multiple users wiring the same sheet (CRDTs for the graph)
4. **Animation** — value propagation, like the [synoptic view](https://superinstance.github.io/quilt/landing/synoptic.html)
5. **Live sheets** — edit while running, see values update
6. **Mobile** — touch-drag wiring on tablets

---

## 🔗 Related

- [Quilt (TypeScript)](https://github.com/SuperInstance/quilt) — the canonical reactive runtime
- [Quilt Studio](https://superinstance.github.io/quilt/landing/studio.html) — the full visual editor
- [Quilt Synoptic](https://superinstance.github.io/quilt/landing/synoptic.html) — the animation view
- [Quilt (Rust)](https://github.com/SuperInstance/quilt-rust) — the desktop runtime
- [Quilt Live](https://github.com/SuperInstance/quilt-live) — single-file browser runtime
- [Quilt 5-year roadmap](https://github.com/SuperInstance/quilt/blob/main/quilt-roadmap-2026.md)

## License

MIT.
