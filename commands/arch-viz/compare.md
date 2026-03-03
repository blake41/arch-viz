Generate an interactive side-by-side architecture comparison as a self-contained HTML file.

**Usage:** `/arch-viz:compare REST vs GraphQL for our API layer`

## Your Task

Build an **interactive comparison page** for two architectures, approaches, or systems. NOT a static side-by-side table -- an interactive exploration where toggling choices cascades through the visualization, sliders stress-test both approaches, and the radar chart updates live. Inspired by Google PAIR's LLM Comparator design patterns.

## Step 1: Deep Analysis

Before writing any HTML:

- If comparing codebase features, use subagents to read and analyze relevant source files
- Identify **5-8 comparison dimensions** specific to this decision (not generic -- tailor to what matters)
- For each dimension, determine a winner (A, B, or tie) with a one-sentence reason
- Identify **3-5 "what if?" parameters** whose values change which approach is better (e.g., request volume, team size, data complexity, read/write ratio)
- Map **downstream consequences** of each option: forced decisions, closed doors, unlocked capabilities

## Step 2: Generate the HTML

Single self-contained HTML file. All CSS and JS inline. Zero external dependencies.

### Theme

```css
:root {
  --bg-base: #0a0a0f; --bg-surface: #12121a; --bg-elevated: #1a1a2e;
  --bg-card: #16161e; --border: #2a2a3e; --border-hover: #3a3a5e;
  --text-primary: #e2e8f0; --text-secondary: #94a3b8; --text-muted: #64748b;
  --option-a: #3b82f6; --option-a-dim: #1e3a5f;   /* Blue = Option A */
  --option-b: #8b5cf6; --option-b-dim: #3b1f6e;   /* Violet = Option B */
  --tie: #64748b;
  --win-green: #22c55e; --warn-amber: #f59e0b; --danger-red: #ef4444;
}
```

Fonts: `'SF Mono', 'Fira Code', monospace` for data/labels, `system-ui, -apple-system, sans-serif` for body.

### HTML Structure (7 sections, top to bottom)

**1. Header / Decision Frame**
"Choosing between **[A]** and **[B]** for **[context]**". Subtitle with generation timestamp. Gradient bottom border using both option colors.

**2. A/B Toggle Switch**
Prominent centered pill toggle. Master control -- flipping morphs diagram and updates all indicators. Keyboard hint: "Press T to toggle". Use `role="tablist"` with `aria-selected`.

**3. Main Architecture Diagram (SVG)**
SVG that morphs between states via CSS transitions:
- Render ALL nodes for both architectures with `data-option="a|b|both"` attributes
- Shared nodes stay put; unique nodes fade in/out with `opacity` + `transform` transitions
- Connections animate via `stroke-dashoffset`; duration 500ms ease-in-out
- Body class `show-a` / `show-b` drives visibility

```css
.arch-node { transition: opacity 0.5s ease, transform 0.5s ease; }
body.show-b .arch-node[data-option="a"]:not([data-option="both"]) {
  opacity: 0; transform: translateY(-10px); pointer-events: none;
}
```

**4. Dimension Comparison Cards**
5-8 expandable accordion cards. Each shows: dimension name, winner dot (blue/violet/gray), one-line summary, expand chevron. Expanded state reveals detailed explanation, code snippets if relevant, mini bar comparison. Accordion behavior (one at a time) unless Shift+click.

**5. "What If?" Parameter Sliders**
3-5 range sliders. Each has: label with live value display, range input with `data-param`, annotation beneath showing where each architecture struggles. Slider changes update:
- **Stress badges** on diagram nodes (green/amber/red based on threshold ratio)
- **Radar chart** scores via modifier functions

```html
<div class="slider-group">
  <label><span class="slider-label">Requests/sec</span>
    <span class="slider-value" id="rps-value">1,000</span></label>
  <input type="range" min="100" max="100000" step="100" value="1000"
         data-param="rps" class="what-if-slider">
  <div class="slider-annotations">
    <span class="annotation-a">A struggles above 50k</span>
    <span class="annotation-b">B struggles above 10k</span>
  </div>
</div>
```

**6. Radar / Spider Chart (Canvas)**
Canvas-drawn radar with 5-8 axes matching dimensions. Both options overlaid as semi-transparent filled polygons. Concentric rings at 0.25/0.5/0.75/1.0. Updates when sliders change. Legend below.

```js
function drawRadar(ctx, center, radius, dims, scoresA, scoresB) {
  const n = dims.length, step = (2 * Math.PI) / n;
  // Draw axes, labels, concentric rings
  for (let i = 0; i < n; i++) {
    const angle = i * step - Math.PI / 2;
    // axis line from center to edge, label just past edge
  }
  // Draw polygons for A (rgba(59,130,246,0.15) fill) and B (rgba(139,92,246,0.15) fill)
  function drawPoly(scores, color, alpha) {
    ctx.beginPath();
    scores.forEach((s, i) => {
      const a = i * step - Math.PI / 2;
      const x = center.x + radius * s * Math.cos(a);
      const y = center.y + radius * s * Math.sin(a);
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    });
    ctx.closePath();
    ctx.fillStyle = color.replace('1)', `${alpha})`);
    ctx.fill(); ctx.strokeStyle = color; ctx.lineWidth = 2; ctx.stroke();
  }
  drawPoly(scoresA, 'rgba(59,130,246,1)', 0.15);
  drawPoly(scoresB, 'rgba(139,92,246,1)', 0.15);
}
```

**7. "If You Choose X" Consequence Panels**
Two panels (one per option), only active one visible with crossfade. Each lists:
- **Forced decisions**: what you must also adopt
- **Doors that close**: lost migration paths or capabilities
- **Doors that open**: unlocked patterns
- **Estimated effort**: T-shirt size
- **Watch out for**: #1 risk

Styled with option color as left border.

### Core JS Architecture

```js
const state = {
  activeOption: 'a',
  sliderValues: {},
  expandedCards: new Set(),
  baseScoresA: [/* 0-1 per dimension */],
  baseScoresB: [/* 0-1 per dimension */],
};

function updateAll() {
  updateDiagram();       // Toggle body.show-a / body.show-b
  updateDimensionCards(); // Highlight active winner indicators
  updateRadarChart();    // Recompute scores from sliders, redraw canvas
  updateStressIndicators(); // Green/amber/red badges on diagram nodes
  updateConsequencePanels(); // Show/hide based on activeOption
}

// Toggle listener
document.querySelector('.ab-toggle').addEventListener('click', (e) => {
  const btn = e.target.closest('.toggle-option');
  if (!btn) return;
  state.activeOption = btn.dataset.option;
  updateAll();
});

// Slider listeners
document.querySelectorAll('.what-if-slider').forEach(s => {
  s.addEventListener('input', (e) => {
    state.sliderValues[e.target.dataset.param] = parseFloat(e.target.value);
    updateAll();
  });
});

// Keyboard: T=toggle, arrows=navigate cards, Enter=expand, Escape=collapse all
document.addEventListener('keydown', (e) => {
  if (e.key === 't' || e.key === 'T') {
    state.activeOption = state.activeOption === 'a' ? 'b' : 'a';
    updateAll();
  }
});
```

### Stress Indicators

```js
document.querySelectorAll('.stress-badge').forEach(badge => {
  const ratio = state.sliderValues[badge.dataset.param] / parseFloat(badge.dataset.threshold);
  badge.className = 'stress-badge ' +
    (ratio < 0.7 ? 'stress-ok' : ratio < 1.0 ? 'stress-warn' : 'stress-danger');
});
```

### Print Styles

```css
@media print {
  body { background: white; color: #1a1a2e; }
  .what-if-slider, .ab-toggle { display: none; }
  .dimension-card { break-inside: avoid; }
  .dimension-card .detail { display: block !important; max-height: none !important; }
  .consequence-panel { display: block !important; }
}
```

### Responsive

Cards and sliders stack vertically on narrow screens. Radar chart scales down. Min width 1024px; below that, show a message suggesting wider screen.

## Step 3: Save and Open

```bash
# Save to /tmp/arch-viz-compare-{slug}.html (slug = kebab-case topic, e.g. rest-vs-graphql)
open /tmp/arch-viz-compare-{slug}.html
```

## Quality Checklist

- [ ] All CSS/JS inline, zero external requests
- [ ] Dark theme consistent throughout
- [ ] Toggle morphs diagram (not replaces)
- [ ] 5-8 dimension cards with winner indicators and expand/collapse
- [ ] Sliders update stress indicators AND radar chart in real time
- [ ] Radar chart draws both polygons correctly
- [ ] Consequence panels swap on toggle
- [ ] Keyboard shortcuts: T (toggle), arrows (cards), Enter (expand), Escape (collapse)
- [ ] Print styles produce clean static version
- [ ] No console errors

## Example Invocations

- `/arch-viz:compare REST vs GraphQL for our data layer` -- query flexibility, caching, type safety, N+1, learning curve
- `/arch-viz:compare monolith vs microservices for keystone` -- analyzes actual codebase for deployment, velocity, failure isolation
- `/arch-viz:compare polling vs SSE vs WebSockets` -- extend toggle to tri-state for three-way comparison
- `/arch-viz:compare Prisma vs Drizzle for our ORM` -- references actual migration code patterns
- `/arch-viz:compare S3 vs R2 for file storage` -- cost, latency, ecosystem, vendor lock-in

$ARGUMENTS
