---
name: mermaid
description: Create, repair, and refactor Mermaid diagram code for Markdown, documentation, notes, READMEs, design docs, and architecture specs. Use when Codex needs to generate a Mermaid diagram from prose, choose the right Mermaid diagram type, convert structured information into Mermaid syntax, explain Mermaid syntax, or debug parse/render problems in Mermaid blocks such as flowchart, sequenceDiagram, classDiagram, stateDiagram-v2, erDiagram, journey, gantt, pie, gitGraph, mindmap, timeline, quadrantChart, requirementDiagram, sankey-beta, xychart-beta, block-beta, and architecture-beta.
---

# Mermaid

Turn user intent into valid Mermaid code blocks that render cleanly inside Markdown. Prefer simple, readable syntax over feature-heavy output. Keep labels short, avoid unnecessary styling, and choose the smallest diagram type that matches the task.

## Quick Workflow

1. Identify the diagram goal before writing code.
2. Pick the diagram family that best matches the content.
3. Read `references/basics.md` first for shared Markdown and label rules.
4. Read only the single diagram reference needed for the requested type.
5. Draft the smallest valid Mermaid block first.
6. Add labels, grouping, links, or styling only when they materially improve readability.
7. If the user reports an error, reduce the diagram to the smallest failing snippet, fix syntax, then rebuild.

## Choose The Diagram Type

- Use `flowchart` for processes, branching logic, page navigation, API/data flow, and most general-purpose diagrams.
- Use `sequenceDiagram` for time-ordered interactions between actors, services, or components.
- Use `classDiagram` for object models, inheritance, composition, and member visibility.
- Use `stateDiagram-v2` for finite states, transitions, and lifecycle modeling.
- Use `erDiagram` for entities, attributes, and relational data modeling.
- Use `journey` for user experience stages and sentiment scoring.
- Use `gantt` for schedules, milestones, dependencies, and deadlines.
- Use `pie` for simple part-to-whole breakdowns.
- Use `gitGraph` for branch and merge history.
- Use `mindmap` for hierarchical brainstorming.
- Use `timeline` for chronological events.
- Use `quadrantChart` for 2-axis positioning.
- Use `requirementDiagram` for requirements, dependencies, and verification relationships.
- Use `sankey-beta`, `xychart-beta`, `block-beta`, and `architecture-beta` only when the user explicitly needs those forms or already uses them. Treat beta syntaxes as more fragile.

## Authoring Rules

- Return Markdown-safe output. Wrap Mermaid in fenced code blocks with the `mermaid` info string unless the user asks for raw source only.
- Start from a minimal example and expand incrementally.
- Keep one clear direction per diagram. Split oversized content into multiple diagrams instead of forcing everything into one block.
- Keep labels concise, especially when using Chinese text.
- When a diagram type supports it cleanly, put complex text in quotes instead of overloading the label.
- Avoid labels containing mixed brackets, colons, quotes, `<br/>`, `&`, and Chinese punctuation when parse issues are likely. Simplify punctuation first.
- Prefer ASCII punctuation unless the surrounding document already uses non-ASCII text naturally.
- Do not assume styling directives are supported everywhere. Add `classDef`, `style`, `linkStyle`, `theme`, or init directives only when necessary.
- When fixing errors, check indentation, unmatched brackets, invalid arrows, reserved keywords, and unsupported features for the chosen diagram type.

## Repair Workflow

When Mermaid code fails:

1. Confirm the declared diagram type matches the body syntax.
2. Remove styling, comments, and advanced directives.
3. Reduce to 2-3 nodes or participants and verify the base grammar.
4. Reintroduce sections one at a time until the failure source is obvious.
5. If a feature looks version-sensitive, replace it with a simpler supported pattern and note the inference.

## References

- Read [references/basics.md](./references/basics.md) for shared syntax rules, Markdown output rules, debugging guidance, and label heuristics.
- Read exactly one diagram-specific reference file when possible:
- [references/flowchart.md](./references/flowchart.md)
- [references/sequence-diagram.md](./references/sequence-diagram.md)
- [references/class-diagram.md](./references/class-diagram.md)
- [references/state-diagram-v2.md](./references/state-diagram-v2.md)
- [references/er-diagram.md](./references/er-diagram.md)
- [references/journey.md](./references/journey.md)
- [references/gantt.md](./references/gantt.md)
- [references/pie.md](./references/pie.md)
- [references/git-graph.md](./references/git-graph.md)
- [references/mindmap.md](./references/mindmap.md)
- [references/timeline.md](./references/timeline.md)
- [references/quadrant-chart.md](./references/quadrant-chart.md)
- [references/requirement-diagram.md](./references/requirement-diagram.md)
- [references/sankey-beta.md](./references/sankey-beta.md)
- [references/xychart-beta.md](./references/xychart-beta.md)
- [references/block-beta.md](./references/block-beta.md)
- [references/architecture-beta.md](./references/architecture-beta.md)
- Load only `basics.md` plus the single diagram reference needed for the user's requested output.
