Generate an interactive tradeoff space exploration for an architectural decision.

**Usage**: `/arch-viz:tradeoff <decision description, optionally listing specific options>`

## Purpose

Map out the full decision space for an architectural choice. This is not a static comparison chart -- it is an interactive tool for exploring tradeoffs. The user adjusts priority sliders for what matters to them, and the ranked recommendations dynamically reorder. Each option shows what you gain, what you lose, and what downstream consequences follow.

## Process

When invoked, follow these steps:

### 1. Research the Decision Space

- Parse the user's input to understand the decision and candidate options
- If specific options are listed, use those. Otherwise, identify 3-6 strong candidates
- Research each option thoroughly. Use `/exa` for current benchmarks, pricing, ecosystem data, and community sentiment if the decision involves external technologies
- Read relevant codebase files if the decision is about internal architecture
- Identify the context: team size, scale, existing stack, constraints mentioned

### 2. Define Comparison Dimensions

Identify **5-8 dimensions** relevant to this specific decision. These become the priority sliders. Examples by domain:

- **Databases**: latency, throughput, ops complexity, cost, ecosystem/tooling, data model flexibility, scalability, durability
- **Message queues**: latency, throughput, ops complexity, cost, ecosystem, ordering guarantees, exactly-once semantics, horizontal scaling
- **Deployment platforms**: cost, DX/ease-of-use, scalability, cold start, observability, vendor lock-in
- **Frontend frameworks**: performance, DX, bundle size, ecosystem, learning curve, hiring pool

Each dimension needs: `id`, `label`, and a brief description shown on hover.

### 3. Score Each Option

Score every option on every dimension from **1 to 5**:
- 1 = Poor / significant weakness
- 2 = Below average
- 3 = Adequate / middle of the road
- 4 = Good / notable strength
- 5 = Excellent / best in class

For each score, write a one-sentence justification. Be honest and specific -- not marketing copy.

### 4. Prepare Option Metadata

For each option, prepare:
- **name**: Short name (e.g., "Apache Kafka")
- **description**: One-line summary of what it is
- **bestWhen**: One sentence on the ideal use case (e.g., "Best when you need massive throughput and event replay")
- **strengths**: Array of 3-4 specific strengths
- **weaknesses**: Array of 3-4 specific weaknesses
- **downstreamConsequences**: What choosing this forces or influences (other tech choices, team skills needed, operational burden)
- **migrationEffort**: Low / Medium / High with brief explanation
- **pairsWith**: Other technologies that complement this choice
- **codeExample**: A short representative code snippet (setup, basic usage, or config)
- **ecosystemNotes**: Key libraries, community size, corporate backing

### 5. Define Scenario Presets

Create **4-5 slider presets** that snap all sliders to curated positions:
- **Startup** -- favor speed, DX, low cost, low ops overhead
- **Enterprise** -- favor reliability, scalability, ecosystem, observability
- **Budget-constrained** -- maximize cost efficiency, accept tradeoffs elsewhere
- **Scale-first** -- favor throughput, horizontal scaling, performance
- **Developer experience** -- favor DX, learning curve, ecosystem

Each preset is an object mapping dimension IDs to slider values (1-5).

### 6. Generate the HTML

Generate a single self-contained HTML file following the structure below, then save and open it:

```bash
# Save and open
# Filename: /tmp/arch-viz-tradeoff-{slug}.html where slug is kebab-case of the decision
open /tmp/arch-viz-tradeoff-{slug}.html
```

## HTML Structure

### Global Styles

```
Background: #0a0a0f
Text primary: #e2e8f0
Text secondary: #94a3b8
Text muted: #64748b
Surface raised: #141420
Surface overlay: #1e1e2e
Border: #2a2a3a
Accent: #818cf8 (indigo-400, for sliders and highlights)
Green: #4ade80 (strengths)
Red: #f87171 (weaknesses)
Font: system-ui, -apple-system, sans-serif
Monospace: 'SF Mono', 'Fira Code', monospace (for code snippets)
```

### Layout (top to bottom)

#### Title Bar
- Left: "arch-viz / tradeoff" in muted text
- Center: Decision title in large text
- Right: Generation timestamp
- Subtle bottom border

#### Decision Header
- One sentence framing the decision clearly
- Below: pill badges showing the options being compared

#### Priority Sliders Panel
- Full-width panel with a subtle raised background
- Heading: "What matters to you?" in secondary text
- Grid of sliders (2-3 columns on desktop, 1 on mobile)
- Each slider row:
  - Dimension label (bold) + info icon that shows description on hover
  - Range input styled to match theme (accent track color, custom thumb)
  - Current value displayed as a number (1-5)
  - Slider `min=1 max=5 step=1`, default value = 3
- Below the sliders: **Preset buttons** in a row. Styled as pill buttons. Clicking one sets all sliders and triggers update. Active preset is highlighted. If user manually adjusts a slider, clear the active preset indicator
- Everything updates instantly on `input` event (not just `change`)

#### Ranked Options (main content area)
- Cards stacked vertically, ordered by weighted score (highest first)
- Card reordering is animated using CSS transitions on `transform: translateY()`
- Each card contains:
  - **Header row**: Rank number (#1, #2...) + Option name (large) + one-line description
  - **Score bar**: Horizontal bar whose width is proportional to `weightedScore / maxPossibleScore`. Filled in accent color with score number at the end
  - **Strengths/Weaknesses row**: Two columns side by side
    - Left: Top 2 strengths (green dot + text) -- dynamically chosen as the 2 dimensions where `score * currentWeight` is highest
    - Right: Top 2 weaknesses (red dot + text) -- the 2 dimensions where `score * currentWeight` is lowest relative to other options
  - **"Best when..." line** in italicized secondary text
  - **Expand/collapse toggle** (chevron icon): clicking expands to show:
    - Full dimension breakdown: mini bar chart showing score per dimension
    - Code example in a styled code block with syntax highlighting (basic keyword coloring)
    - Ecosystem notes
    - Migration effort badge (Low=green, Medium=amber, High=red)
    - "If you choose this" section: downstream consequences as bullet list
    - "Pairs well with" as pill badges

#### Tradeoff Matrix
- Heading: "Tradeoff Matrix"
- HTML table styled as a heatmap
- Rows = options (sorted by current rank), Columns = dimensions
- Cell background: gradient from dark red (#7f1d1d at score=1) through neutral (#1e1e2e at score=3) to bright green (#166534 at score=5). Text shows the numeric score
- Column headers show dimension labels, optionally rotated 45deg if many columns
- Row headers show option names
- Weighted score as a final column
- Clicking any cell shows a tooltip/popover with the one-sentence justification for that score
- Highlight the column of the dimension whose slider was most recently changed

#### Radar Chart
- Canvas-based radar/spider chart
- All options overlaid as colored polygons with alpha transparency (0.15 fill, 0.8 stroke)
- Each axis = one dimension, labeled at the perimeter
- Axis scale goes from center (1) to edge (5)
- Concentric guide pentagons/polygons at each integer level (subtle dashed lines)
- Color per option with a legend below the chart
- Updates when slider values change (axes can optionally scale by weight, or stay fixed -- fixed is clearer)
- Canvas should be sized ~400x400, centered, with enough margin for labels

#### Footer
- Muted text: "Generated by arch-viz:tradeoff" + timestamp
- Print hint: "Cmd+P for PDF export"

### Key JavaScript Patterns

```javascript
// Data structures
const options = [
  {
    id: 'kafka',
    name: 'Apache Kafka',
    description: 'Distributed event streaming platform',
    bestWhen: 'Best when you need massive throughput and event replay',
    scores: { latency: 3, throughput: 5, ops: 2, cost: 2, ecosystem: 5, ordering: 5, semantics: 4, scaling: 5 },
    justifications: { latency: 'Optimized for throughput over latency; p99 typically 5-15ms', ... },
    strengths: ['Unmatched throughput at scale', 'Event replay and reprocessing', 'Massive ecosystem', 'Strong ordering guarantees'],
    weaknesses: ['Operational complexity (ZooKeeper/KRaft)', 'Steep learning curve', 'Overkill for simple workloads', 'High resource baseline'],
    downstreamConsequences: ['Need Kafka expertise on team', 'Likely need Schema Registry', 'Forces investment in monitoring (Confluent Control Center, Conduktor, etc.)'],
    migrationEffort: 'High',
    migrationDetail: 'Requires dedicated cluster, schema design, consumer group strategy',
    pairsWith: ['Schema Registry', 'Kafka Connect', 'ksqlDB', 'Flink'],
    codeExample: `// Producer example\nawait producer.send({\n  topic: 'events',\n  messages: [{ key: userId, value: JSON.stringify(event) }]\n});`,
    ecosystemNotes: 'Backed by Confluent. Massive adoption. Client libs in every language.'
  },
  // ... more options
];

const dimensions = [
  { id: 'latency', label: 'Latency', description: 'End-to-end message delivery time', weight: 3 },
  // ... more dimensions (weight = current slider value)
];

const presets = {
  startup: { latency: 3, throughput: 2, ops: 5, cost: 5, ecosystem: 4, ordering: 2, semantics: 2, scaling: 2 },
  enterprise: { latency: 3, throughput: 4, ops: 3, cost: 2, ecosystem: 4, ordering: 5, semantics: 5, scaling: 4 },
  budget: { latency: 2, throughput: 2, ops: 4, cost: 5, ecosystem: 3, ordering: 2, semantics: 2, scaling: 2 },
  scale: { latency: 4, throughput: 5, ops: 2, cost: 2, ecosystem: 3, ordering: 4, semantics: 3, scaling: 5 },
  dx: { latency: 2, throughput: 2, ops: 5, cost: 3, ecosystem: 5, ordering: 2, semantics: 2, scaling: 2 },
};

// Core ranking function
function computeRanking() {
  const maxPossible = dimensions.reduce((sum, d) => sum + 5 * d.weight, 0);
  return options.map(o => ({
    ...o,
    weightedScore: dimensions.reduce((sum, d) => sum + o.scores[d.id] * d.weight, 0),
    maxPossible,
    // Dynamic strengths: top 2 dims by score * weight
    topStrengths: [...dimensions].sort((a, b) => o.scores[b.id] * b.weight - o.scores[a.id] * a.weight).slice(0, 2),
    // Dynamic weaknesses: bottom 2 dims by raw score
    topWeaknesses: [...dimensions].sort((a, b) => o.scores[a.id] - o.scores[b.id]).slice(0, 2),
  })).sort((a, b) => b.weightedScore - a.weightedScore);
}

// Master update function -- called on every slider input event
function updateAll() {
  const ranked = computeRanking();
  renderCards(ranked);       // Re-render cards with animated reorder
  renderMatrix(ranked);      // Update heatmap colors and sort order
  renderRadarChart(ranked);  // Redraw canvas radar
  updatePresetHighlight();   // Highlight active preset if sliders match
}

// Card reorder animation
// Assign each card a data-option-id. On update:
// 1. Record current Y positions of all cards
// 2. Re-sort DOM (or update order style)
// 3. Record new Y positions
// 4. Apply transform: translateY(oldY - newY) immediately (FLIP technique)
// 5. requestAnimationFrame -> remove transform with transition

// Radar chart drawing
function drawRadar(ctx, ranked, centerX, centerY, radius) {
  const n = dimensions.length;
  const angleStep = (2 * Math.PI) / n;
  // Draw guide polygons
  for (let level = 1; level <= 5; level++) {
    ctx.beginPath();
    for (let i = 0; i < n; i++) {
      const angle = i * angleStep - Math.PI / 2;
      const r = (level / 5) * radius;
      const x = centerX + r * Math.cos(angle);
      const y = centerY + r * Math.sin(angle);
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.closePath();
    ctx.strokeStyle = '#2a2a3a';
    ctx.setLineDash([4, 4]);
    ctx.stroke();
  }
  // Draw axis labels at perimeter
  // Draw each option as a filled polygon
  const colors = ['#818cf8', '#4ade80', '#f87171', '#fbbf24', '#22d3ee', '#e879f9'];
  ranked.forEach((opt, idx) => {
    ctx.beginPath();
    for (let i = 0; i < n; i++) {
      const angle = i * angleStep - Math.PI / 2;
      const val = opt.scores[dimensions[i].id];
      const r = (val / 5) * radius;
      const x = centerX + r * Math.cos(angle);
      const y = centerY + r * Math.sin(angle);
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.closePath();
    ctx.fillStyle = colors[idx % colors.length] + '26'; // alpha
    ctx.fill();
    ctx.strokeStyle = colors[idx % colors.length];
    ctx.lineWidth = 2;
    ctx.setLineDash([]);
    ctx.stroke();
  });
}
```

### Keyboard Navigation

- **Number keys 1-5**: Select preset by index (1 = first preset, etc.)
- **Tab / Shift+Tab**: Move between sliders
- **Arrow keys**: Adjust focused slider value
- **Escape**: Collapse any expanded card
- **/** : Focus the first slider

### Print Styles

```css
@media print {
  body { background: white; color: #1a1a2e; }
  /* Show all cards expanded */
  .card-details { display: block !important; }
  /* Hide sliders panel, show a "Weights used" summary instead */
  .sliders-panel { display: none; }
  .print-weights { display: block; }
  /* Radar chart: redraw with print-friendly colors or hide */
  canvas { max-width: 300px; }
  /* Remove animations */
  * { transition: none !important; }
}
```

### Responsive Behavior

- **1280px+**: Sliders in 3-column grid. Cards full width. Matrix and radar side by side
- **768-1279px**: Sliders in 2-column grid. Matrix and radar stacked
- **<768px**: Sliders single column. Simplified matrix (scrollable). Radar below

## Quality Checklist

Before saving the file, verify:

- [ ] All CSS and JS are inline -- zero external requests
- [ ] Dark theme colors are consistent throughout
- [ ] Every slider triggers `updateAll()` on the `input` event
- [ ] Card reordering animates smoothly (not jump-cut)
- [ ] Radar chart redraws correctly when weights change
- [ ] Matrix cell click shows justification tooltip
- [ ] Presets set all sliders and trigger update
- [ ] Expand/collapse on cards works
- [ ] Keyboard shortcuts work (number keys for presets, Tab between sliders)
- [ ] Print stylesheet produces a clean single-page summary
- [ ] No console errors
- [ ] File is saved to `/tmp/arch-viz-tradeoff-{slug}.html`
- [ ] File is opened with `open` command after saving

## Example Invocations

- `/arch-viz:tradeoff message queue: SQS vs RabbitMQ vs Redis Pub/Sub vs Kafka`
- `/arch-viz:tradeoff database for our API: Postgres vs DynamoDB vs PlanetScale`
- `/arch-viz:tradeoff deployment platform: Render vs Fly.io vs Railway vs Vercel`
- `/arch-viz:tradeoff state management in React: Redux vs Zustand vs Jotai vs Context API`
- `/arch-viz:tradeoff choosing between REST, GraphQL, and tRPC for our internal API`
- `/arch-viz:tradeoff monorepo tooling: Turborepo vs Nx vs Bazel vs Rush`

## Your Decision

$ARGUMENTS
