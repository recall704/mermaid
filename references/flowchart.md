# Flowchart

Use `flowchart` for processes, branching logic, navigation, and general relationship diagrams.

## Skeleton

```mermaid
flowchart TD
  A[Start] --> B{Check}
  B -->|Yes| C[Continue]
  B -->|No| D[Stop]
```

## Useful Patterns

- Direction: `TD`, `TB`, `LR`, `RL`, `BT`
- Node forms:
  - `A[Rect]`
  - `A(Round)`
  - `A{Decision}`
  - `A[(Database)]`
- Edges:
  - `-->` arrow
  - `---` line
  - `-- text -->` labeled edge

## Grouping

```mermaid
flowchart LR
  subgraph Client
    A[Web]
    B[Mobile]
  end
  subgraph Server
    C[API]
  end
  A --> C
  B --> C
```

## Label Guidance

- Keep node labels short.
- Put long Chinese text in quotes only when the syntax supports quoted labels cleanly.
- Avoid mixing brackets, colons, quotes, `<br/>`, `&`, and Chinese punctuation in one label.
- If a label becomes noisy, shorten the node text and move explanation outside the diagram in Markdown prose.

## Notes

- Prefer `flowchart` over legacy `graph` in new output.
- Keep subgraphs shallow.
- When labels are fragile, simplify punctuation before adding styling.
