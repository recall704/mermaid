# Block Beta

Use `block-beta` for arrangement-oriented layouts when the user explicitly wants block syntax.

## Block

```mermaid
block-beta
columns 1
  db(("DB"))
  blockArrowId6<["&nbsp;&nbsp;&nbsp;"]>(down)
  block:ID
    A
    B["A wide one in the middle"]
    C
  end
  space
  D
  ID --> D
  C --> D
  style B fill:#969,stroke:#333,stroke-width:4px
```

## Guidance

- Keep the structure minimal.
- Prefer short block labels.
- Avoid mixing complex punctuation with Chinese labels.
- Fall back to `flowchart` when shape placement is not essential.
