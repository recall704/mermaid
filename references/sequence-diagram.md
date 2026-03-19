# Sequence Diagram

Use `sequenceDiagram` for time-ordered interactions between users, services, or components.

## Skeleton

```mermaid
sequenceDiagram
  participant U as User
  participant W as Web
  participant A as API

  U->>W: Submit
  W->>A: POST /orders
  A-->>W: 201
  W-->>U: Success
```

## Useful Patterns

- Participants:
  - `participant U as User`
  - `actor Admin`
- Arrows:
  - `->>` request
  - `-->>` response
  - `-x` or `--x` stop or failure when supported
- Blocks:
  - `alt` / `else`
  - `opt`
  - `loop`
  - `par`
  - `rect`
  - `note over`

## Example

```mermaid
sequenceDiagram
  participant U as User
  participant S as Service

  U->>S: Login
  alt Valid
    S-->>U: Token
  else Invalid
    S-->>U: Error
  end
```

## Label Guidance

- Keep message text short and action-oriented.
- Prefer simple Chinese verbs or verb phrases.
- Avoid mixing `:` with extra quotes or bracket-heavy text in the same message line.
- If the message text is long, shorten it in the diagram and explain the full meaning below the code block in Markdown.

## Notes

- Keep participant count small.
- Use notes sparingly.
