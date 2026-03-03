Generate an interactive explorable explanation as a single self-contained HTML file.

**Quality standard:** Paraschopra-style explainers (https://paraschopra.github.io/explainers/) and Distill.pub articles. These make complex things *click* through interaction -- not just pretty visuals, but genuine understanding through manipulation.

---

## Process

### Step 1: Analyze the Topic

- If it references codebase features, read the relevant source files to understand the actual implementation
- If it is a general concept, reason through the key ideas, common misconceptions, and the "aha moment"
- Identify 2-3 parameters that, when manipulated, reveal how the system behaves

### Step 2: Structure the Explanation (4-8 Sections)

Break into scrollable sections, each building on the last:

1. **Hook** -- question, surprising fact, or relatable scenario
2. **Foundation** -- simplest possible mental model (1-2 concepts max)
3. **Build-up sections** -- each adds ONE concept with an interactive element
4. **The "aha" section** -- full picture clicks, most interactive widget
5. **Implications** -- what this means in practice, edge cases, failure modes
6. **Summary** -- compact recap with all reactive values visible at once

For each section, choose: static SVG, animated SVG, interactive widget, or code + visualization combo.

### Step 3: Generate and Open

Save to `/tmp/arch-viz-explainer-{slug}.html` (kebab-case slug), then `open` it.

---

## HTML Structure

### Document Shell and Theme

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Explainer: {Topic}</title>
  <style>/* ALL styles inline */</style>
</head>
<body>
  <header class="title-bar">
    <span class="title-label">Explorable Explanation</span>
    <h1>{Topic}</h1>
    <span class="title-meta">Generated {timestamp} -- {n} sections</span>
  </header>
  <main class="explainer">
    <section class="section" data-section="0">...</section>
  </main>
  <nav class="section-nav">
    <button class="nav-dot active" data-target="0" title="Section name"></button>
  </nav>
  <script>/* ALL scripts inline */</script>
</body>
</html>
```

CSS variables -- use these throughout:
```css
:root {
  --bg-primary: #0a0a0f;
  --bg-surface: #12121a;
  --bg-elevated: #1a1a2e;
  --border: #2a2a3e;
  --text-primary: #e2e8f0;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;
  --accent: #60a5fa;
  --accent-warm: #f59e0b;
  --accent-green: #34d399;
  --accent-red: #f87171;
}
body {
  background: var(--bg-primary); color: var(--text-primary);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
  font-size: 18px; line-height: 1.7;
}
```

Code blocks for JSON, config, or pseudocode:
```css
.code-block {
  background: var(--bg-surface); border: 1px solid var(--border);
  border-radius: 10px; padding: 20px 24px; margin: 20px 0;
  font-family: 'SF Mono', 'Fira Code', 'Cascadia Code', monospace;
  font-size: 13.5px; line-height: 1.8;
  white-space: pre-wrap; word-break: break-word; /* CRITICAL: preserves formatting */
  overflow-x: auto; color: var(--text-secondary);
}
```

- **Title bar**: fixed top, backdrop blur, subtle bottom border, ~60px. Label small/uppercase in `var(--accent)`.
- **Sections**: `min-height: 80vh`, `max-width: 800px`, centered. Start at `opacity: 0.3; transform: translateY(20px)` and transition to full opacity when `.active`.
- **Nav dots**: fixed right side, clicking scrolls to section, active dot highlighted.

---

## Interaction Patterns

### Pattern 1: Scroll-Triggered Transitions

Use IntersectionObserver to fade in sections and trigger animations:

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('active');
      const idx = entry.target.dataset.section;
      activateSection(idx);
      document.querySelectorAll('.nav-dot').forEach((dot, i) =>
        dot.classList.toggle('active', i === parseInt(idx)));
    }
  });
}, { threshold: 0.3 });
document.querySelectorAll('.section').forEach(s => observer.observe(s));
```

### Pattern 2: Reactive Values (Tangle-style) -- THE SIGNATURE INTERACTION

Inline draggable numbers. Drag to change; prose, diagrams, and calculations all update simultaneously.

```html
<span class="reactive-value" data-key="throughput" data-min="10" data-max="1000" data-step="10">100</span>
```

Build a `ReactiveDoc` class that:
- Stores values by key, with `set(key, value)` updating all `[data-key]` display elements
- Fires registered listener functions for dependent computations
- Calls `updateVisuals()` to sync SVG/diagram state
- Binds drag on mousedown/touchstart: track `startX`, compute delta as `Math.round((clientX - startX) / 5) * step`, clamp to min/max

Style reactive values with: `cursor: ew-resize; border-bottom: 2px dashed var(--accent); font-weight: 700; color: var(--accent)`.

Prose must read naturally at ANY value: "At <reactive:throughput> requests/sec, the server processes each in <reactive:latency>ms, using <reactive:cpuPct>% of CPU."

### Pattern 3: Animated SVG Diagrams

Inline SVGs inside `.diagram-container` (bg: `var(--bg-surface)`, border-radius: 12px, padding: 1.5rem). Components use `fill: var(--bg-elevated); stroke: var(--border)`. Animated packets use `<animateMotion>` or CSS keyframes. All SVGs must have `viewBox` and `width="100%"`.

### Pattern 4: "Try It Yourself" Blocks

Visually distinct interactive blocks with controls (sliders, toggles) that update a live visualization:

```html
<div class="try-it">
  <div class="try-it-header">Try it yourself</div>
  <div class="try-it-controls">
    <label><span>Request rate</span>
      <input type="range" min="1" max="100" value="50" />
      <output>50 req/s</output></label>
  </div>
  <div class="try-it-visual"><!-- SVG updates when controls change --></div>
</div>
```

Style: `background: var(--bg-elevated); border: 2px solid var(--accent)`. Header uppercase, accent-colored. Outputs use `font-variant-numeric: tabular-nums`.

### Pattern 5: Step-Through Animations

For sequential processes. Transport controls (prev/play/next) with step counter. SVG elements show/hide per step. Description panel updates with each step.

```html
<div class="step-controls">
  <button data-action="prev">&#9664;</button>
  <button data-action="play">&#9654;</button>
  <button data-action="next">&#9654;|</button>
  <span>Step <strong>1</strong> of <strong>5</strong></span>
</div>
```

---

## Keyboard Navigation

Arrow keys jump between sections:
```javascript
document.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowDown' || e.key === 'ArrowRight') {
    e.preventDefault(); scrollToSection(currentSection + 1);
  } else if (e.key === 'ArrowUp' || e.key === 'ArrowLeft') {
    e.preventDefault(); scrollToSection(currentSection - 1);
  }
});
```

---

## Key Insight Callout

End each section with a takeaway:
```html
<div class="takeaway">
  <strong>Key insight:</strong> The event loop processes I/O callbacks between ticks,
  which is why a blocking operation freezes <em>everything</em>.
</div>
```
Style: `background: color-mix(in srgb, var(--accent) 10%, transparent); border-left: 4px solid var(--accent); padding: 1rem 1.5rem; border-radius: 0 8px 8px 0`.

---

## Print Styles

```css
@media print {
  :root { --bg-primary:#fff; --bg-surface:#f8f9fa; --bg-elevated:#f0f1f3;
          --border:#d0d5dd; --text-primary:#111; --text-secondary:#444; --accent:#2563eb; }
  body { font-size: 12pt; }
  .title-bar { position: static; border-bottom: 2px solid #111; }
  .section-nav { display: none; }
  .section { opacity:1; transform:none; min-height:auto; page-break-inside:avoid; }
  .reactive-value { border-bottom: none; }
}
```

---

## Content Guidelines

- **Write for a smart person unfamiliar with this topic.** No jargon without definition.
- **Every interactive element must teach something.** If dragging a slider produces no insight, remove it.
- **Short paragraphs** (2-4 sentences). Use sub-headings within sections.
- **Simple diagrams.** Max 6-8 elements per diagram. Label everything.
- **Concrete examples.** "A user clicks Login" not "an authentication request is initiated."
- **Each section ends with a key-insight takeaway** callout.

## Important Reminders

- **Zero external dependencies.** No CDN links, no Google Fonts, no libraries.
- **Every SVG must have a viewBox** and be responsive (width: 100%).
- **Test reactive values at min and max** -- prose must still make sense at extremes.
- **Animations: subtle and purposeful.** No gratuitous motion. Everything communicates.
- **Prefer SVG over Canvas** (sharper, accessible, styleable).
- **Include aria-labels** on interactive elements.
- **Must work when opened from filesystem** (no server required).

---

## Example Invocations

- `/arch-viz:explainer how TCP congestion control works`
- `/arch-viz:explainer our SSE streaming reconnection logic` (reads codebase)
- `/arch-viz:explainer how React reconciliation and the virtual DOM work`
- `/arch-viz:explainer database indexing -- B-trees, hash indexes, and query planning`
- `/arch-viz:explainer the JavaScript event loop`
- `/arch-viz:explainer how our Prisma schema maps to SQL queries` (reads codebase)
- `/arch-viz:explainer public key cryptography and TLS handshakes`

---

$ARGUMENTS
