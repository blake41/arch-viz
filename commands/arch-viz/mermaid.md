Render beautiful Mermaid diagrams using the beautiful-mermaid library.

**Usage**: `/mermaid <description or raw mermaid code>`

## What I'll Do

When you invoke this skill, I will:

1. **Parse your input** - either raw mermaid syntax or a natural language description
2. **Generate mermaid code** if you provided a description
3. **Render to ASCII/Unicode** for immediate terminal display
4. **Optionally save SVG** if you want a file (just ask)

## CLI Tool Location

```bash
node ~/Documents/Development/tools/mermaid-render/cli.js
```

## Rendering Commands

```bash
# ASCII/Unicode output (default - Unicode box-drawing)
echo -e 'graph TD\n  A --> B' | node ~/Documents/Development/tools/mermaid-render/cli.js

# ASCII only (no Unicode)
echo -e 'graph TD\n  A --> B' | node ~/Documents/Development/tools/mermaid-render/cli.js --ascii

# Save SVG to file
echo -e 'graph TD\n  A --> B' | node ~/Documents/Development/tools/mermaid-render/cli.js --svg -o diagram.svg

# Use a specific theme for SVG
echo -e 'graph TD\n  A --> B' | node ~/Documents/Development/tools/mermaid-render/cli.js --svg -t dracula -o diagram.svg
```

## Available Themes (for SVG)

- tokyo-night (default)
- dracula
- github-dark
- github-light
- nord
- catppuccin-mocha
- solarized-dark
- one-dark

## Supported Diagram Types

- **Flowcharts**: `graph TD`, `graph LR`, `graph BT`, `graph RL`, `flowchart TD`
- **State diagrams**: `stateDiagram-v2`
- **Sequence diagrams**: `sequenceDiagram`
- **Class diagrams**: `classDiagram`
- **ER diagrams**: `erDiagram`

## Important Notes

- Mermaid syntax must use **newlines** (not semicolons) to separate statements
- The library renders ASCII synchronously and SVG asynchronously
- Unicode box-drawing characters look best in modern terminals

## Example Flow

User: `/mermaid authentication flow from login to dashboard`

I will:
1. Generate appropriate mermaid code
2. Render it to ASCII in the terminal
3. Ask if you want an SVG file saved

## Your Request

$ARGUMENTS
