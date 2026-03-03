Create an interactive HTML playground for: $ARGUMENTS

**This command delegates to the playground skill.** Invoke it now using the Skill tool:

```
Skill(skill: "playground", args: "$ARGUMENTS")
```

The playground skill creates self-contained single-file HTML explorers with interactive controls, live preview, and prompt output with a copy button. It has 6 templates:

- **design-playground** — Visual design decisions (components, layouts, spacing, color, typography)
- **data-explorer** — Data and query building (SQL, APIs, pipelines, regex)
- **concept-map** — Learning and exploration (concept maps, knowledge gaps, scope mapping)
- **document-critique** — Document review (suggestions with approve/reject/comment workflow)
- **diff-review** — Code review (git diffs, commits, PRs with line-by-line commenting)
- **code-map** — Codebase architecture (component relationships, data flow, layer diagrams)

Invoke the playground skill now with the user's request.
