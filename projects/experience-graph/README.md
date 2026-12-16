# Career graph in 3D

**[Live demo](https://vipulvs91.github.io/projects/experience-graph/)** · Standalone repo: [vipulvs91/career-graph-3d](https://github.com/vipulvs91/career-graph-3d)

My resume as an interactive 3D knowledge graph, in the spirit of Obsidian's graph view. Every role, organization, program, project, degree and skill is a glowing node in space. Nodes are placed so that **the distance between two nodes reflects how correlated they are**. Links are **weighted by time spent and impact**, and a **timeline mode** lines everything up by date.

![The graph: glowing nodes for roles, programs, projects and skills, clustered by how related they are](../../images/experience-graph.jpg)

![Timeline mode: the same nodes arranged left to right from 2012 to 2026](../../images/experience-graph-timeline.jpg)

## Try it

- **Drag** to rotate. The graph turns in the direction you drag, like a trackball, and keeps spinning a little when you let go.
- **Right-drag or shift-drag** to pan. **Scroll or pinch** to zoom. Arrow keys also rotate, and +/- zoom.
- **Click a node** to fly to it. A panel shows its dates, resume bullets, time-or-impact badge, its **8 most correlated nodes**, and its weighted links. Every entry in the panel is clickable.
- **Hover** a node to light up its links. Dashed lines point to highly correlated nodes that aren't directly linked.
- **Timeline** turns the x axis into a time axis running from 2012 to today, with year ticks. The other two axes still group related work together.
- **Filter** by node type, or **search** for a skill, company or project.

## How it works

### Data

All the content is in three structures at the top of the script in `index.html`:

- `T`: node types, with their colours.
- `N`: nodes, written as `[id, type, label, when, where, bullets]`. Skills only need `[id, 'skill', label]`.
- `E`: edges, written as `"a b"` pairs.

To build your own graph, replace `N` and `E`. If you want different impact scores, edit `IMPACT` too. Everything else is computed from those.

### Edge weights

| Edge touches | Weight |
|---|---|
| A program (PTC work) | Impact score from 1 to 3, set in `IMPACT` |
| A role or degree | 0.6 + 0.6 × years spent, taken from the date range |
| Anything else | 1 |

Brighter links have higher weights. The panel shows each link's weight next to the node name.

### Correlation

1. Each node gets a **weighted neighbourhood profile**: itself, plus its direct links at their weights, plus 2-hop neighbours at a damped weight (divided by the square root of the neighbour's total link strength, so big hubs don't dominate).
2. **Correlation** = the cosine similarity of two profiles, from 0 to 1.

### 3D layout

- Target distance `D(i,j) = 30 + 330 × (1 − correlation)`.
- **Stress minimisation by stochastic gradient descent** (Zheng, Pawar & Goodman). Each pair is pulled towards its target distance with weight 1/D² and an exponentially decaying step size. It runs 260 rounds from a seeded random start, so the layout is the same on every load.
- **Timeline mode** pins x to each node's date: the midpoint of its date range. Skills and programs without dates take the weighted average of their dated neighbours. It then reruns the same stress layout on y and z only. Switching modes animates between the two layouts.

### Rendering

- **Three.js (WebGL)**: lit spheres with a physically based material, a key light, a violet rim light and a headlight on the camera, plus an Unreal bloom pass for the glow and distance fog.
- **CSS2DRenderer** draws the labels. Which labels show depends on the node's type, its number of links, the zoom level and what you're focused on.
- **The camera** rotates the whole world with quaternions, so dragging never hits gimbal lock. Panning converts the screen movement through the inverse rotation.
- One HTML file. Three.js 0.160.0 loads from jsDelivr through an import map, and nothing else is needed.

## Run it locally

The page loads ES modules, so open it through a local web server rather than straight from the file:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Ideas

- Add edges between roles and the skills they grew, with dates, and animate the graph growing over time.
- Let visitors paste their own resume data into the page to build their own graph.
