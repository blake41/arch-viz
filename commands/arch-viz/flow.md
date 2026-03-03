Animate a data/request flow through a system step by step.

**Usage**: `/arch-viz:flow <description of the flow to visualize>`

## Purpose

Generate an animated step-through visualization of a request lifecycle, data pipeline, or event chain. Think of it as a debugger for architecture: a glowing "packet" moves through system components with play/pause/step controls. At each step, the user sees what data looks like, what transforms, what code runs, and what can go wrong.

This is an **understanding tool**, not a prompt generator. The output is a self-contained HTML file that teaches someone how a flow works by letting them step through it interactively.

## Process

Follow these steps exactly:

### 1. Analyze the Flow

- If the request references this codebase, **read the relevant source files** to trace the actual flow. Follow imports, middleware chains, handler functions, and data transformations through the code.
- If the request is a general concept (e.g., "HTTP request lifecycle"), use your knowledge to map the canonical flow.
- Identify **8-15 discrete steps**. Fewer than 8 is too shallow; more than 15 is overwhelming. Each step should represent a meaningful boundary crossing, transformation, or decision point.

### 2. Define Each Step

For every step, determine:

| Field | Description |
|-------|-------------|
| `id` | Unique string identifier (e.g., `"dns-lookup"`, `"auth-middleware"`) |
| `component` | Name of the component/service/layer (e.g., `"Express Router"`, `"PostgreSQL"`) |
| `label` | Short label for the diagram node (e.g., `"Router"`, `"DB"`) |
| `x`, `y` | Position in the SVG coordinate space (layout described below) |
| `description` | 2-3 sentences explaining what happens at this step |
| `dataIn` | JSON or code string showing the data/payload arriving at this step |
| `dataOut` | JSON or code string showing the data/payload leaving this step |
| `codeSnippet` | The relevant function signature, middleware call, or code line (3-8 lines) |
| `filePath` | Source file path if from a codebase, or conceptual location (e.g., `"net/http/server.go"`) |
| `failureMode` | What goes wrong here: error type, how it propagates, what the user sees |
| `failureLabel` | Short label for the failure (e.g., `"401 Unauthorized"`, `"ETIMEDOUT"`) |

### 3. Layout the Diagram

Arrange components in a logical flow. Common patterns:

- **Linear horizontal** (left to right): for request/response pipelines
- **Linear vertical** (top to bottom): for layered architectures
- **U-shape or zigzag**: for request-then-response flows (go right, then come back left on a lower row)
- **Hub and spoke**: for event-driven systems with a central broker

Use an SVG viewBox of `0 0 1200 500` for the diagram area. Space components at least 150px apart. Components that represent the same layer should share a y-coordinate.

### 4. Generate the HTML

Generate a single self-contained HTML file following the exact structure below. Then save it and open it.

### 5. Save and Open

```bash
# Save to /tmp with a slug derived from the topic
/tmp/arch-viz-flow-{slug}.html

# Open in default browser
open /tmp/arch-viz-flow-{slug}.html
```

The slug should be lowercase, hyphenated, derived from the first few words of the topic (e.g., `http-request-lifecycle`, `jwt-validation-middleware`).

---

## HTML Structure Requirements

### Overall Layout

```
+----------------------------------------------------------+
| Title Bar: "Flow: {topic}" + timestamp         [?] help  |
+----------------------------------------------------------+
|                                                          |
|              SYSTEM DIAGRAM (SVG)                        |
|   Components as rounded rects, connected by paths.       |
|   Animated glowing packet moves along paths.             |
|                                                   60vh   |
|                                                          |
+----------------------------------------------------------+
| [|<] [<] [ > ] [>|]  Speed: [====o===]  Step 3 of 12   |
+----------------------------------------------------------+
| Timeline: [==|==|==|==X==|==|==|==|==|==|==|==]         |
+----------------------------------------------------------+
|                                                          |
|  DETAIL PANEL                                            |
|  +------------+ +-------------------------------------+ |
|  | Component  | | What happens here                   | |
|  | Name       | | Description text...                 | |
|  | file.ts:42 | |                                     | |
|  +------------+ | Data In:    | Data Out:              | |
|                 | { req... }  | { parsed... }          | |
|                 +-------------------------------------+ |
|                 | Code:                                 | |
|                 | function handle(req) { ... }          | |
|                 +-------------------------------------+ |
|  [Failure Mode: OFF]  <- toggle                         |
+----------------------------------------------------------+
```

### Theme and Colors

```css
:root {
  --bg-primary: #0a0a0f;
  --bg-secondary: #12121a;
  --bg-tertiary: #1a1a2e;
  --text-primary: #e2e8f0;
  --text-secondary: #94a3b8;
  --text-dim: #64748b;
  --accent: #60a5fa;          /* Blue -- packet glow, active highlights */
  --accent-glow: #3b82f6;
  --success: #34d399;         /* Green -- data out, completed steps */
  --warning: #fbbf24;         /* Yellow -- transformations */
  --danger: #f87171;          /* Red -- failure mode */
  --border: #1e293b;
  --component-bg: #1e1e2e;
  --component-active: #2a2a4a;
  --component-border: #334155;
  --component-active-border: #60a5fa;
}
```

### SVG Diagram (Top Section -- 60vh)

- **Components**: Rounded rectangles (`rx="8"`) with:
  - Fill: `var(--component-bg)`, stroke: `var(--component-border)`, stroke-width 1.5
  - Active component: stroke changes to `var(--component-active-border)`, stroke-width 2.5, fill: `var(--component-active)`, add subtle glow via SVG filter
  - Label centered inside, font 13px, fill: `var(--text-primary)`
  - Dimensions: roughly 120x50 for standard nodes, adjustable for longer labels

- **Connection paths**: SVG `<path>` elements between component centers:
  - Use quadratic or cubic bezier curves for smooth routing -- not straight lines
  - Stroke: `var(--border)` normally, `var(--accent)` when the packet is on that segment
  - Stroke-width: 2, with `stroke-dasharray` for inactive paths (optional, subtle)
  - Direction arrowheads via SVG `<marker>` definitions

- **Animated packet**: An SVG `<circle>` (r="6") with:
  - Fill: `var(--accent)`
  - SVG filter for glow effect: `<feGaussianBlur>` + `<feComposite>` creating a soft halo
  - Position animated via JavaScript (update `cx`/`cy` with CSS `transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1)`)
  - A trailing "comet tail" effect using a second, larger, semi-transparent circle that follows with slight delay (optional but nice)

- **SVG glow filter** (define in `<defs>`):
  ```xml
  <filter id="glow">
    <feGaussianBlur stdDeviation="3" result="blur"/>
    <feMerge>
      <feMergeNode in="blur"/>
      <feMergeNode in="SourceGraphic"/>
    </feMerge>
  </filter>
  ```

- **Component glow filter** for active state:
  ```xml
  <filter id="activeGlow">
    <feDropShadow dx="0" dy="0" stdDeviation="4" flood-color="#60a5fa" flood-opacity="0.5"/>
  </filter>
  ```

### Transport Controls

A horizontal bar below the diagram:

- Buttons: `|<` (first), `<` (prev), `>` / `||` (play/pause toggle), `>|` (next), `>|` (last)
- Style buttons as rounded, `var(--bg-tertiary)` background, `var(--text-primary)` text, hover brightens
- **Speed slider**: range input, 0.5x to 3x, default 1x. Label shows current speed.
- **Step indicator**: "Step 3 of 12" text, right-aligned

### Timeline Bar

A horizontal segmented bar spanning the full width:

- Each step is a segment (equal width)
- Past steps: filled with `var(--accent)` at 40% opacity
- Current step: filled with `var(--accent)` at full opacity, slightly taller
- Future steps: `var(--bg-tertiary)`
- Clickable: clicking any segment jumps to that step
- Show tiny step labels on hover (tooltip with component name)

### Detail Panel (Bottom Section -- 40vh, scrollable)

A two-column layout within the panel:

**Left column (narrow, ~200px)**:
- Component name in large text
- File path in monospace, dim text
- Step number badge
- Small icon or colored dot indicating component type

**Right column (remaining width)**:
- **"What happens here"**: Description text in normal prose, `var(--text-primary)`
- **Data display** in a two-pane sub-section:
  - "Data In" and "Data Out" side by side
  - Each in a `<pre>` block with syntax-highlighted JSON/code
  - Use simple inline syntax coloring: strings in green, keys in blue, numbers in yellow, punctuation in dim
- **Code snippet**: `<pre><code>` block with the relevant code, monospace, subtle background (`var(--bg-tertiary)`), with the file path as a small header above it

### Failure Mode Toggle

- A toggle button in the detail panel footer: "Failure Mode: OFF" / "Failure Mode: ON"
- When ON for the current step:
  - The packet turns red (`var(--danger)`)
  - All path segments after the current step turn red with dashed stroke
  - The detail panel gains a red-bordered "Failure" section showing:
    - Error type and message
    - How the error propagates (which steps are affected)
    - Error handling: what catches it, what the user sees
  - Components after the failure point dim to 30% opacity
- Toggle affects only visualization from the current step forward

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Right Arrow` or `l` | Step forward |
| `Left Arrow` or `h` | Step back |
| `Space` | Play / Pause |
| `Home` | Jump to first step |
| `End` | Jump to last step |
| `f` | Toggle failure mode for current step |
| `?` | Toggle help overlay |

Display a small "Press ? for shortcuts" hint in the title bar.

---

## JavaScript Architecture

### Data Structure

```javascript
const flowData = {
  title: "HTTP Request Lifecycle",
  generated: new Date().toISOString(),
  steps: [
    {
      id: "dns-lookup",
      component: "DNS Resolver",
      label: "DNS",
      x: 80, y: 250,        // center position in SVG viewBox
      description: "Browser checks its DNS cache, then queries the recursive resolver...",
      dataIn: `hostname: "api.example.com"`,
      dataOut: `ip: "203.0.113.42"`,
      codeSnippet: `// OS-level resolution\nconst addr = await dns.resolve4(hostname);`,
      filePath: "net/dns/resolver.c",
      failureMode: "NXDOMAIN — domain does not exist. Browser shows ERR_NAME_NOT_RESOLVED.",
      failureLabel: "NXDOMAIN"
    },
    // ... more steps
  ]
};
```

### Core Functions

```javascript
// State
let currentStep = 0;
let isPlaying = false;
let playInterval = null;
let speed = 1;           // multiplier
let failureActive = false;

// Move packet to step n with animation
function animateToStep(n) {
  // Clamp n to valid range
  n = Math.max(0, Math.min(n, flowData.steps.length - 1));
  currentStep = n;
  const step = flowData.steps[n];

  // Update packet position (CSS transition handles animation)
  packet.setAttribute('cx', step.x);
  packet.setAttribute('cy', step.y);

  // Highlight active component, dim others
  updateComponentHighlights(n);

  // Light up path segments up to current step
  updatePathSegments(n);

  // Update detail panel content
  updateDetailPanel(step);

  // Update timeline bar
  updateTimeline(n);

  // Update step counter
  updateStepCounter(n);

  // Handle failure mode visual state
  if (failureActive) applyFailureVisuals(n);
}

// Play loop
function togglePlay() {
  if (isPlaying) {
    clearInterval(playInterval);
    isPlaying = false;
  } else {
    isPlaying = true;
    playInterval = setInterval(() => {
      if (currentStep < flowData.steps.length - 1) {
        animateToStep(currentStep + 1);
      } else {
        togglePlay(); // stop at end
      }
    }, 2000 / speed);  // base interval is 2 seconds
  }
  updatePlayButton();
}

// Speed control
function setSpeed(newSpeed) {
  speed = newSpeed;
  if (isPlaying) {
    togglePlay(); // restart with new speed
    togglePlay();
  }
}
```

### SVG Path Calculation

For curved paths between components, compute quadratic bezier control points:

```javascript
function createPath(from, to) {
  const dx = to.x - from.x;
  const dy = to.y - from.y;
  // Control point offset perpendicular to the line
  const cx = (from.x + to.x) / 2;
  const cy = (from.y + to.y) / 2 - Math.abs(dx) * 0.15;
  return `M ${from.x} ${from.y} Q ${cx} ${cy} ${to.x} ${to.y}`;
}
```

For flows that reverse direction (request going right, response coming back left), use an S-curve or route the return path along a lower y-coordinate so the paths do not overlap.

### Packet Glow (CSS)

```css
.packet {
  filter: url(#glow);
  transition: cx 0.6s cubic-bezier(0.4, 0, 0.2, 1),
              cy 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.packet-trail {
  filter: url(#glow);
  opacity: 0.3;
  transition: cx 0.8s cubic-bezier(0.4, 0, 0.2, 1),
              cy 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## Print Styles

Include `@media print` rules:

- White background, dark text
- Diagram renders at current step (no animation)
- Detail panel for current step prints below diagram
- Hide transport controls, timeline, and toggle buttons
- Each step could optionally print as a separate section (use `page-break-before` if printing all steps)

---

## Title Bar

Top bar includes:
- Left: Skill label "arch-viz:flow" in small monospace, dim
- Center: Topic title in larger text
- Right: Generation timestamp + "Press ? for shortcuts" hint

---

## Help Overlay

When `?` is pressed, show a centered overlay (semi-transparent backdrop) listing all keyboard shortcuts. Press `?` or `Escape` to dismiss.

---

## What NOT to Include

- No external CDN links, fonts, or scripts. Everything inline.
- No prompt/copy output section. This is a viewing tool.
- No editable parameters or configuration controls (beyond speed and failure toggle).
- No localStorage or persistence.

---

## Quality Checklist

Before saving the file, verify:

- [ ] All steps have complete data (description, dataIn, dataOut, code, failure)
- [ ] SVG components do not overlap and labels are readable
- [ ] Packet animation is smooth (CSS transitions on cx/cy)
- [ ] Arrow keys and Space work for navigation
- [ ] Failure mode visually distinguishes the error path with red coloring
- [ ] Timeline is clickable and updates correctly
- [ ] Detail panel scrolls if content overflows
- [ ] Print stylesheet produces a clean single-page output
- [ ] File has zero external dependencies
- [ ] File is saved to `/tmp/arch-viz-flow-{slug}.html` and opened

---

## Example Invocations

- `/arch-viz:flow HTTP request from browser to database and back in our Express app`
- `/arch-viz:flow how a Slack message triggers our email classification pipeline`
- `/arch-viz:flow JWT token validation through our middleware stack`
- `/arch-viz:flow React component render cycle from setState to DOM paint`
- `/arch-viz:flow Git push to deploy: local commit to production container`
- `/arch-viz:flow DNS resolution to TLS handshake to first byte`

$ARGUMENTS
