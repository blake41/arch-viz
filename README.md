# arch-viz

Interactive architecture visualizations for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

Eight slash commands that generate self-contained HTML files — no dependencies, no build step, just open in a browser.

## Commands

| Command | What it generates |
|---------|-------------------|
| `/arch-viz:explainer` | Explorable explanations with reactive values, animated SVGs, and step-through animations |
| `/arch-viz:compare` | Side-by-side architecture comparisons with morphing diagrams and radar charts |
| `/arch-viz:tradeoff` | Decision space explorers where priority sliders dynamically reorder recommendations |
| `/arch-viz:flow` | Animated data/request flows with play/pause, timeline scrubbing, and data transformations |
| `/arch-viz:mental-model` | Zoomable system maps — drill from 40,000ft overview down to individual components |
| `/arch-viz:mermaid` | Beautiful Mermaid diagrams with theme support |
| `/arch-viz:playground` | Interactive single-file HTML explorers from templates |
| `/arch-viz:astro-docs` | Pages for an interactive Astro documentation site |

## Install

Copy the commands into your Claude Code config:

```bash
# Clone
git clone https://github.com/blake41/arch-viz.git

# Copy to your Claude Code commands directory
cp -r arch-viz/commands/arch-viz ~/.claude/commands/arch-viz
```

## Usage

In Claude Code, run any command with a topic:

```
/arch-viz:explainer how TCP congestion control works
/arch-viz:compare monolith vs microservices for our payment system
/arch-viz:tradeoff database options for time-series data
/arch-viz:flow how a GraphQL query resolves through our schema
/arch-viz:mental-model our authentication and authorization system
```

Each command generates a single HTML file at `/tmp/arch-viz-*.html` and opens it in your browser.

## Design

All visualizations share a dark theme, work offline, and require zero external dependencies. The explainer command follows [Paras Chopra's explorable explanations](https://paraschopra.github.io/explainers/) as a quality benchmark.

Key interaction patterns:
- **Reactive values** — drag inline numbers to see how systems behave at different parameters
- **Animated SVGs** — packet flows, state transitions, and architecture diagrams
- **Step-through animations** — play/pause/scrub through sequential processes
- **Scroll-triggered sections** — progressive disclosure with keyboard navigation

## Lineage & inspirations

These commands sit on the shoulders of a specific lineage of practitioners working on interactive explanation. See [LINEAGE.md](./LINEAGE.md) for full credits — Paraschopra, Distill.pub, Bret Victor's Tangle, alexanderop/walkthrough, and others.

## License

MIT
