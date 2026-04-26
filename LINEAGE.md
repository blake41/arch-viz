# arch-viz: Origin & Inspiration Lineage

The arch-viz commands are original work, but they sit on the shoulders of a specific lineage of practitioners working on interactive explanation, explorable documents, and agent-generated visualization. This file credits each contribution and points back to the primary sources.

## The trigger

A Hacker News post by **paraschopra** on **Feb 18, 2026** — *"Show HN: Beautiful interactive explainers generated with Claude Code"* (42 points, 30 comments, [HN link](https://news.ycombinator.com/item?id=47058080)) — pointed at [paraschopra.github.io/explainers/](https://paraschopra.github.io/explainers/). That post sparked a research session on Feb 23, 2026 that surveyed the broader landscape and led to the build-out of the arch-viz commands later that same day.

## What each source contributed

### Paraschopra — *the pattern*
- **Single-shot HTML generation** for explorable explanations
- Use Opus in Claude Code to produce full self-contained HTML files (Fourier transforms with audio widgets, cellular automata you can manipulate, LLM architecture step-throughs)
- Specific learnings adopted into `arch-viz:explainer`:
  - **Headless-Chromium verification** — prompt CC to test what it builds in a real browser
  - **Codex plan-review** — validate the implementation plan before generating
- His gap, our opportunity: he was doing it ad-hoc with good prompting; we packaged the pattern as a reusable skill.

### explainers.blog — *the deeper upstream*
The site Paraschopra himself credits. The gold standard for handcrafted explorable explanations. Worth reading directly: <https://explainers.blog>

### Distill.pub — *the academic taxonomy*
The article *["Communicating with Interactive Articles"](https://distill.pub/2020/communicating-with-interactive-articles)* gave us the **four-pattern interaction taxonomy** that shapes Step 2 of `arch-viz:explainer`:

1. **Reactive documents** (Bret Victor's [Tangle](https://worrydream.com/Tangle/)) — change a number, everything updates
2. **Explorable multiverse** — show all outcomes, let the reader filter
3. **Scrollytelling** — narrative unfolds with scroll
4. **Interactive simulations** — directly manipulate the system

These four are a direct lift from Distill. The publication is archived (last published 2021) but remains the reference.

### Bret Victor — *Tangle / reactive documents*
Cited via Distill. The "drag a number to change the model" interaction primitive in `arch-viz:explainer` traces back to Tangle.

### alexanderop/walkthrough — *the parallel-subagents pattern*
- Skill: `npx skills add github.com/alexanderop/walkthrough --skill walkthrough`
- Writeup: <https://alexop.dev/posts/building-walkthrough-skill-claude-code/>
- Contribution: spawn 2–4 subagents in parallel to explore a codebase, synthesize into 5–12 concepts.
- We use this same pattern *inside* the build process: arch-viz itself was authored by 5 parallel subagents on Feb 23, 2026, each given one command to build.
- Limitation we noted: walkthrough is still boxes-and-arrows at its core. arch-viz pushes further into explorable territory.

### softaworks/agent-toolkit — *the token-economy insight*
Key insight from their excalidraw skill: the main agent never reads heavy artifact files (4k–22k tokens each) directly. Instead it delegates to a subagent and gets a text summary back. This is a general **token-economy pattern** for any heavy artifact.

### Transformer Explainer (Georgia Tech / Polo Club)
<https://poloclub.github.io/transformer-explainer/> — GPT-2 running in-browser with live attention-head visualization. Used as the **quality bar** reference, not a code source.

### aessam's D3.js dependency graph (GitHub Gist)
A universal prompt for multi-level D3 visualizations with **3 zoom levels** — system overview (40k ft) / module view (10k ft) / full dependency graph. This pattern became `arch-viz:mental-model`.

### Google PAIR LLM Comparator
<https://pair-code.github.io/llm-comparator/> — side-by-side visual analytics for comparing LLM outputs. Seeded the design of `arch-viz:compare`.

### Honorable mentions surfaced in research, not directly adopted

| Source | What it does | Notes |
|---|---|---|
| **D2** (terrastruct) | Better layout engine than Mermaid | Out of scope for v1 |
| **GitDiagram** | Replace `hub` → `diagram` in GitHub URL | Niche |
| **CodeBoarding** | Static analysis + LLM for multi-level arch diagrams | Heavier than wanted |
| **LIDA (Microsoft)** | 4-stage viz pipeline | Pattern was useful, no direct adoption |
| **smithery/ai excalidraw** | AWS/Azure/GCP/K8s component libraries | Out of scope |

### Skill marketplaces surfaced in research

The Feb 23 research also catalogued the broader skill ecosystem. Listed here for future reference:

- **[skills.sh](https://skills.sh)** (Vercel) — emerging open-spec standard, `npx skills add`
- **[aitmpl.com](https://aitmpl.com)** (davila7) — largest community collection
- **[claude-plugins.dev](https://claude-plugins.dev)** — community marketplace
- **[smithery.ai/skills](https://smithery.ai/skills)** — curated directory with reviews
- **[playbooks.com/skills](https://playbooks.com/skills)** — `npx playbooks add`
- **[skills.rest](https://skills.rest)** — has dependency analysis
- **[agent-skills.md](https://agent-skills.md)** — GitHub-indexed
- **[claudepluginhub.com](https://claudepluginhub.com)** — broader plugin catalog

## Concept-to-source map

| What's in arch-viz | Traces to |
|---|---|
| Single-shot self-contained HTML | Paraschopra |
| Headless-Chromium verification | Paraschopra's writeup |
| Codex plan-review | Paraschopra's writeup |
| 4-pattern interaction taxonomy in `explainer` Step 2 | Distill.pub |
| Reactive number widgets | Bret Victor / Tangle |
| Scrollytelling sections | Distill.pub |
| Multi-zoom (40k/10k/detail) `mental-model` | aessam D3 gist |
| Parallel subagents for exploration | alexanderop/walkthrough |
| Side-by-side comparison with toggles | Google PAIR LLM Comparator |
| Token-economy: delegate heavy artifacts | softaworks/agent-toolkit |
| `arch-viz:playground` body | Anthropic `claude-plugins-official` (the only direct wrap) |
| Dark-theme CSS variable system | playground pattern + own taste |

## What's original to arch-viz

- The `arch-viz:` colon namespace and the decision to bundle **eight commands** as a coherent family
- The specific HTML/CSS conventions across all commands (dark theme, CSS variables, single-file output)
- `arch-viz:tradeoff` (decision-space exploration with priority sliders) — no direct source
- `arch-viz:flow` (animated step-through with timeline scrubbing) — synthesis of multiple patterns
- `arch-viz:waterfall`, `arch-viz:design-concept` (added later) — original

## References

- Hacker News origin post: <https://news.ycombinator.com/item?id=47058080>
- Paraschopra explainers: <https://paraschopra.github.io/explainers/>
- explainers.blog: <https://explainers.blog>
- Distill.pub: <https://distill.pub>
- Distill interaction taxonomy: <https://distill.pub/2020/communicating-with-interactive-articles>
- Bret Victor's Tangle: <https://worrydream.com/Tangle/>
- alexanderop walkthrough writeup: <https://alexop.dev/posts/building-walkthrough-skill-claude-code/>
- Transformer Explainer: <https://poloclub.github.io/transformer-explainer/>
- Google PAIR LLM Comparator: <https://pair-code.github.io/llm-comparator/>
