Build an interactive, zoomable mental model visualization -- like Google Maps for systems. The user drills from a 40,000-foot view down to individual components, with each level providing its own diagram, explanation, and key insight.

**Usage**: `/arch-viz:mental-model <system, codebase, or concept to visualize>`

---

## Step 1: Analyze the Target System

Understand what the user wants to visualize. If it references a codebase:

- **Use subagents** to explore in parallel: one per major directory or subsystem. Each subagent maps the components, dependencies, and responsibilities of its area.
- Read key files: entry points, routers, config, schema definitions, package.json.
- Identify 3-5 top-level subsystems, then 5-10 components within each.

If it references an abstract concept or external system, use your knowledge to decompose it.

**Build a hierarchy of 3-4 levels:**

| Level | What to show | Node count | Detail level |
|-------|-------------|------------|--------------|
| 1 - System | Major subsystems | 3-5 | One sentence each, colored by domain |
| 2 - Subsystem | Components within a subsystem | 5-10 | Data flow arrows between components |
| 3 - Component | Internal structure of a component | 3-8 | Key functions, file paths, responsibilities |
| 4 - Code (optional) | Critical code paths | 1-3 | Annotated code snippets with callouts |

For each node at every level, prepare:
- `id`: unique slug (e.g., `auth`, `jwt-validation`)
- `label`: human-readable name
- `summary`: 2-4 sentences explaining what this does
- `insight`: the single most important thing to understand about this node (one sentence)
- `connections`: labeled relationships to siblings at the same level
- `children`: nested nodes for the next zoom level (empty array for leaf nodes)

---

## Step 2: Generate the Self-Contained HTML

Create a single HTML file with all CSS, JS, and SVG inline. No external dependencies whatsoever.

### Data Structure

Embed the model as a JavaScript object at the top of the `<script>` block:

```javascript
const model = {
  id: 'system',
  label: 'System Name',
  summary: 'Top-level summary of the entire system.',
  insight: 'The key architectural principle or pattern.',
  children: [
    {
      id: 'backend',
      label: 'Backend API',
      summary: 'Handles all server-side logic...',
      insight: 'Everything flows through the middleware chain.',
      color: '#60a5fa',
      connections: [
        { to: 'frontend', label: 'REST + SSE' },
        { to: 'database', label: 'Prisma ORM' }
      ],
      children: [
        {
          id: 'auth',
          label: 'Authentication',
          summary: 'Manages user identity...',
          insight: 'Single middleware consolidates all auth paths.',
          connections: [{ to: 'api-routes', label: 'req.user' }],
          children: [
            {
              id: 'jwt-validation',
              label: 'JWT Validation',
              summary: 'Decodes and verifies tokens...',
              insight: 'Tokens are validated on every request, not cached.',
              connections: [],
              children: []
            }
          ]
        }
      ]
    }
  ]
};
```

### Navigation State

```javascript
let currentPath = ['system']; // breadcrumb trail of node IDs

function getNodeAtPath(path) {
  let node = model;
  for (let i = 1; i < path.length; i++) {
    node = node.children.find(c => c.id === path[i]);
  }
  return node;
}

function navigateTo(path) {
  // 1. Update currentPath
  // 2. Get node at path
  // 3. Animate transition (scale + opacity)
  // 4. Render new level's diagram in main canvas
  // 5. Update breadcrumb bar
  // 6. Update explanation panel
}
```

### Page Layout

Use CSS Grid for the layout. The overall structure:

```
+-------------------------------------------------------+
|  Breadcrumb Bar (full width, sticky top)               |
+-------------------------------------------------------+
|                           |                            |
|   Main Canvas (65%)       |   Explanation Panel (35%)  |
|   SVG diagram of          |   - Level name             |
|   current level's         |   - "What this does"       |
|   children as rounded     |   - "Key Insight" box      |
|   rectangles with         |   - "Connections" list     |
|   labels, descriptions,   |                            |
|   and connecting arrows   |                            |
|                           |                            |
+-------------------------------------------------------+
|  Title bar: "Mental Model | <topic> | <timestamp>"     |
+-------------------------------------------------------+
```

### Theme and Styling

```css
:root {
  --bg-primary: #0a0a0f;
  --bg-secondary: #12121a;
  --bg-tertiary: #1a1a2e;
  --bg-hover: #252540;
  --text-primary: #e2e8f0;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;
  --border: #2d2d44;
  --accent-blue: #60a5fa;
  --accent-green: #34d399;
  --accent-purple: #a78bfa;
  --accent-orange: #fb923c;
  --accent-pink: #f472b6;
  --insight-bg: #1e293b;
  --insight-border: #f59e0b;
}

* { margin: 0; padding: 0; box-sizing: border-box; }
body { background: var(--bg-primary); color: var(--text-primary); font-family: 'Inter', system-ui, -apple-system, sans-serif; }
```

Assign each Level 1 subsystem a distinct accent color from the palette. Children inherit their parent's color with slight brightness variations.

### Breadcrumb Bar

- Sticky at top, `var(--bg-secondary)` background with subtle bottom border.
- Each segment is clickable and navigates to that level: `System > Backend > Auth > JWT Validation`.
- Current (deepest) segment is highlighted with `var(--text-primary)`. Parent segments use `var(--accent-blue)` and show a hover underline.
- Separator character: ` > ` in `var(--text-muted)`.

### Main Canvas (Left 65%)

Render the current node's **children** as an SVG diagram:

- **Nodes**: Rounded rectangles (`rx="12"`) with:
  - Node label (bold, 14-16px)
  - One-line description below the label (12px, `var(--text-secondary)`)
  - Background fill: the node's assigned color at 15% opacity
  - Border: the node's color at 40% opacity, 1.5px
  - **Drill-down indicator**: If the node has children, show a small `+` icon or chevron (`>`) in the bottom-right corner of the rectangle, colored at 60% opacity
- **Arrows**: SVG paths connecting nodes based on their `connections` array. Use curved paths (`Q` or `C` bezier). Label each arrow at its midpoint. Arrow color: `var(--text-muted)` with arrowhead markers.
- **Layout**: Use a simple force-directed or grid layout algorithm implemented in JS. For most levels (3-8 nodes), a 2-3 column grid with centered rows works well. Connections route between node edges.
- **Leaf nodes** (no children): No drill-down indicator. Clicking does nothing (or shows a subtle "this is a leaf" message).

### Explanation Panel (Right 35%)

Fixed sidebar with scrollable content:

1. **Level name** as an `<h2>` with the node's accent color as a left border.
2. **"What this does"** section: the `summary` text, 2-4 sentences, in `var(--text-secondary)`.
3. **"Key Insight"** callout box:
   - Background: `var(--insight-bg)`
   - Left border: 3px solid `var(--insight-border)` (amber)
   - Icon: a lightbulb emoji or SVG icon before the text
   - Text: the `insight` string in `var(--text-primary)`, slightly larger font
4. **"Connections to outside"** list:
   - If the current node has `connections`, list them: "Connected to **Frontend** via REST + SSE"
   - If viewing a subsystem, also show how the parent connects to its siblings

When navigating, the explanation panel content fades out and fades back in (200ms opacity transition).

### Zoom Animation

When the user clicks a node that has children:

1. The clicked node's rectangle scales up (CSS `transform: scale()`) over 300ms, expanding to fill the canvas area. Other nodes fade out (opacity 0) simultaneously.
2. After the scale animation completes, the canvas content is replaced with the child-level diagram, which fades in (opacity 0 to 1, 200ms).
3. The breadcrumb updates with the new level appended.
4. The explanation panel transitions to the new node's content.

When navigating back (via breadcrumb or back button):

1. Current level fades out (200ms).
2. Parent level fades in with all its child nodes visible again (200ms).
3. Breadcrumb truncates to the target level.

Use CSS transitions on a wrapper element -- toggle classes like `.zooming-in`, `.zooming-out`, `.visible`.

### Hover Preview Tooltip

When hovering any node for 500ms (use a `setTimeout` with mouseenter/mouseleave):

- Show a floating tooltip near the cursor with:
  - Node label (bold)
  - One-line summary
  - "Click to explore" if it has children, or "Leaf node" if not
- Tooltip styling: `var(--bg-tertiary)` background, `var(--border)` border, 8px rounded corners, slight box-shadow.
- Tooltip disappears immediately on mouseleave (clear the timeout).

### Keyboard Navigation

| Key | Action |
|-----|--------|
| `Tab` | Cycle focus through nodes at current level (show focus ring) |
| `Shift+Tab` | Cycle focus in reverse |
| `Enter` | Drill into the focused node (if it has children) |
| `Escape` | Zoom out one level (same as clicking parent breadcrumb) |
| `Backspace` | Zoom out one level (alias for Escape) |
| `Home` | Zoom out to root level |

Add a visible focus ring (`outline: 2px solid var(--accent-blue)`, offset 4px) to the currently focused node.

### Title Bar

A subtle footer bar at the bottom:
- Left: "Mental Model" label
- Center: the topic/system name
- Right: generation timestamp
- Background: `var(--bg-secondary)`, text: `var(--text-muted)`, 12px font

### Print Styles

```css
@media print {
  body { background: white; color: #1a1a1a; }
  .breadcrumb, .title-bar { position: static; }
  .explanation-panel { break-inside: avoid; }
  .insight-box { border-left-color: #d97706; background: #fefce8; }
  /* Print the current view as-is */
}
```

### Responsive Considerations

- Minimum viewport: 1280px wide.
- Below 1024px, stack the explanation panel below the canvas instead of beside it.
- SVG diagram should use `viewBox` and scale proportionally.

---

## Step 3: Save and Open

1. Generate a slug from the topic: lowercase, hyphens, no special chars, max 40 chars.
2. Save to: `/tmp/arch-viz-mental-model-{slug}.html`
3. Open in the default browser:
   ```bash
   open /tmp/arch-viz-mental-model-{slug}.html
   ```
4. Tell the user the file path and a brief summary of the levels you created.

---

## Quality Checklist

Before saving the file, verify:

- [ ] The `model` object has 3-4 levels of depth with real content (not placeholders)
- [ ] Every node has `id`, `label`, `summary`, `insight`, and `children`
- [ ] Connections between sibling nodes are labeled and meaningful
- [ ] Level 1 has 3-5 nodes, Level 2 has 5-10 per parent, Level 3 has 3-8 per parent
- [ ] SVG layout does not overflow -- nodes fit within the canvas viewport
- [ ] Clicking a leaf node does not break the UI
- [ ] Breadcrumb navigation works at every level (test by mentally tracing navigateTo calls)
- [ ] Escape from root level does nothing (no crash)
- [ ] All text content is real analysis, not lorem ipsum
- [ ] The HTML file is completely self-contained with zero external requests
- [ ] Dark theme colors are consistent throughout
- [ ] Print styles are included

---

## Example Invocations

- `/arch-viz:mental-model our entire keystone application` -- Analyze the keystone codebase and build a 3-4 level map from system down to key components.
- `/arch-viz:mental-model the React rendering pipeline` -- From Virtual DOM at the top to fiber reconciliation at the bottom.
- `/arch-viz:mental-model our authentication and authorization system` -- Zoom from "Auth" as a box down through middleware, JWT handling, session management, and role checks.
- `/arch-viz:mental-model how Next.js processes a page request` -- From incoming HTTP request to rendered HTML response, with levels for routing, data fetching, rendering, and hydration.
- `/arch-viz:mental-model Kubernetes pod lifecycle` -- From cluster level down to container runtime details.

$ARGUMENTS
