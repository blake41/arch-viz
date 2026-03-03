Author or edit a page in the interactive Astro documentation site.

**Usage**: `/arch-viz:astro-docs <description of what to create or change>`

## Site Location

```
docs/exploration/
```

This is a self-contained Astro project. Dev server: `cd docs/exploration && bun run dev` → `http://localhost:4321`

## Page Structure

Every MDX page follows this pattern:

```mdx
---
layout: ../../layouts/BaseLayout.astro
title: "Page Title"
---
import { ProgressBar } from '../../components/shared/ProgressBar';
import { ScrollReveal } from '../../components/scroll/ScrollReveal';
// ... other imports

<ProgressBar client:load />

<section id="hero" className="bg-surface-sunken py-16 md:py-24">
  <div className="max-w-5xl mx-auto px-6 md:px-8">
    <ScrollReveal client:visible>
      <h1 className="text-4xl md:text-5xl font-bold text-text-primary mb-4">
        Page Title
      </h1>
      <p className="text-xl text-text-secondary max-w-2xl">Subtitle text</p>
    </ScrollReveal>
  </div>
</section>

{/* Alternate bg-surface-base / bg-surface-sunken between sections */}
<section id="next-section" className="bg-surface-base py-16 md:py-24">
  <div className="max-w-5xl mx-auto px-6 md:px-8">
    ...
  </div>
</section>
```

**Conventions:**
- `BaseLayout.astro` wraps every page (imports fonts, Tailwind, sets dark theme)
- `<ProgressBar client:load />` at the top of every page
- Sections alternate `bg-surface-base` / `bg-surface-sunken`
- All content in `max-w-5xl mx-auto px-6 md:px-8`
- Section IDs are kebab-case for anchor links
- Navigation footer at the bottom links to prev/next pages

## Component Library

### Layout (Astro — no client directive needed)

**Section** — `src/components/layout/Section.astro`
```astro
<Section bg="base|raised|gradient|dark" spacing="sm|md|lg" width="narrow|default|wide|full" id="section-id">
  content
</Section>
```
Shorthand for the `<section>` + `<div>` wrapper.

**SplitPane** — `src/components/layout/SplitPane.astro`
```astro
<SplitPane reverse={false} gap="sm|md|lg" align="top|center|bottom">
  <div slot="left">text</div>
  <div slot="right">visual</div>
</SplitPane>
```
Two-column grid, stacks on mobile. `reverse` flips desktop order.

**Grid** — `src/components/layout/Grid.astro` — responsive grid wrapper.

### Scroll Animations (React — need `client:visible`)

**ScrollReveal** — `src/components/scroll/ScrollReveal.tsx`
```tsx
<ScrollReveal client:visible from="bottom|left|right|none" delay={0} duration={0.8} distance={30}>
  content fades/slides in on scroll
</ScrollReveal>
```
Primary entrance animation. Wrap any content block. Stagger with `delay={0.1}`, `delay={0.2}` etc.

**StepReveal** — `src/components/scroll/StepReveal.tsx`
```tsx
<StepReveal client:visible steps={[
  { title: "Step 1", description: "Text or JSX" },
  { title: "Step 2", description: <><code>code</code> and text</> },
]} />
```
Numbered vertical timeline with connecting lines. Each step animates in from left on scroll.

**ScrollPin** — `src/components/scroll/ScrollPin.tsx`
```tsx
<ScrollPin client:visible
  visual={<SomeVisual activeStep={step} />}
  steps={[
    { id: "step-1", content: <div>Narrative text</div> },
    { id: "step-2", content: <div>Next part</div> },
  ]}
  visualSide="left|right"
  onStepChange={(index) => setStep(index)}
/>
```
Scrollytelling: pinned visual (sticky on desktop, static on mobile) with scrolling narrative steps. `onStepChange` fires when active step changes — use to animate the pinned visual.

**CountUp** — `src/components/scroll/CountUp.tsx`
```tsx
<CountUp client:visible end={1200} prefix="$" suffix="K" duration={1.5} />
```
Animated number counter triggered on intersection.

### Interactive (React — need `client:visible` or `client:load`)

**DataTable** — `src/components/interactive/DataTable.tsx`
```tsx
<DataTable client:visible
  columns={[
    { key: "name", label: "Name", sortable: true },
    { key: "type", label: "Type", width: "120px" },
  ]}
  data={[{ name: "Foo", type: "bar" }]}
  groupBy="type"
  searchable={true}
/>
```
Sortable, searchable, groupable table. Supports dotted paths (e.g. `"plan.mode"`).

**TabGroup** — `src/components/interactive/TabGroup.tsx`
```tsx
<TabGroup client:visible tabs={[
  { id: "v1", label: "V1", badge: "Legacy", content: <div>V1 content</div> },
  { id: "v2", label: "V2", content: <div>V2 content</div> },
]} defaultTab="v1" />
```
Tab bar with sliding underline indicator and fade transitions.

**AnnotatedJSON** — `src/components/content/AnnotatedJSON.tsx`
```tsx
<AnnotatedJSON client:visible
  json={someObject}
  annotations={[
    { path: "type", label: "Type field", description: "Determines the entity type", color: "#3b82f6" },
    { path: "plan.mode", label: "Plan mode", description: "How the plan executes" },
  ]}
/>
```
Scrollytelling JSON explorer: sticky syntax-colored JSON (left) with scrolling annotation cards (right). As you scroll, matching JSON paths highlight. `path` uses dot notation.

**SchemaVersionTabs** — version comparison with syntax-highlighted code blocks.

**EnvelopeBuilder** — interactive envelope config explorer (domain-specific to Terra).

### Content (Astro — no client directive)

**Callout** — `src/components/content/Callout.astro`
```astro
<Callout type="info|warning|tip|danger" title="Optional Title">
  Body text with **markdown**.
</Callout>
```
Colored left-border aside. Types: info (blue), warning (amber), tip (green), danger (red).

**Badge** — `src/components/content/Badge.astro` — inline label badge.

**TechCard** — `src/components/content/TechCard.tsx`
```tsx
<TechCard name="React" description="UI framework" color="#61DAFB" />
```

**TechStackGrid** — `src/components/content/TechStackGrid.tsx` — grid of TechCards.

### Diagrams

**FlowDiagram** — `src/components/diagrams/FlowDiagram.tsx` — SVG pipeline stages with active/past/pending states. Designed for use with ScrollPin.

**TaxonomyExplorer** — `src/components/diagrams/TaxonomyExplorer.tsx` — interactive drill-down taxonomy tree.

**D2 Diagrams** — Place `.d2` files in `diagrams/`, run `bun run d2:render`, reference via:
```tsx
import { diagramPath } from '../../lib/d2';
<img src={diagramPath("system-context")} alt="System context" />
```

### Shared

**GlowCard** — `src/components/shared/GlowCard.astro` — card with mouse-tracking glow effect.

**CopyButton** — `src/components/shared/CopyButton.tsx` — clipboard copy with feedback.

**ProgressBar** — `src/components/shared/ProgressBar.tsx` — page scroll progress bar. Always `client:load`.

## Design Tokens

Defined in `src/styles/theme.css`:

| Token | Value | Usage |
|-------|-------|-------|
| `bg-surface-base` | #09090b | Default page bg |
| `bg-surface-raised` | #18181b | Cards, panels |
| `bg-surface-overlay` | #1f1f23 | Hover states |
| `bg-surface-sunken` | #050507 | Alternate section bg |
| `text-text-primary` | #fafafa | Headings |
| `text-text-secondary` | #a1a1aa | Body text |
| `text-text-muted` | #71717a | Labels, captions |
| `text-accent-blue` | #3b82f6 | Blue accent |
| `text-accent-violet` | #8b5cf6 | Violet accent |
| `text-accent-cyan` | #06b6d4 | Cyan accent |

**CSS utilities** (from `src/styles/animations.css`):
- `.text-gradient` — blue-to-violet gradient text
- `.bg-grid` — subtle 64px grid background
- `.bg-dots` — 24px dot grid background

## Data Files

Put example data in `src/data/`. Follow the pattern in `src/data/terra-examples.ts`:
- Export typed objects and arrays
- Use TypeScript interfaces
- Group exports by page

## Navigation

Update `src/data/navigation.ts` when adding pages:

```typescript
export const navigation: NavItem[] = [
  {
    label: 'Section Name',
    href: '/section',
    children: [
      { label: 'Page Title', href: '/section/page' },
    ],
  },
];
```

## New Page Checklist

1. Create `src/pages/<section>/<slug>.mdx`
2. Add frontmatter with `layout` and `title`
3. Import components after frontmatter
4. Add `<ProgressBar client:load />`
5. Alternate `bg-surface-base` / `bg-surface-sunken` sections
6. Wrap text blocks in `<ScrollReveal client:visible>`
7. Add navigation footer linking to prev/next pages
8. Update `src/data/navigation.ts`
9. Add data constants to `src/data/` if needed
10. Test: `cd docs/exploration && bun run dev`

## Your Request

$ARGUMENTS
