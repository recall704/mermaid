# State Diagram

Use `stateDiagram-v2` for lifecycle, finite-state logic, and status transitions.

## Skeleton

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Loading: Submit
  Loading --> Success: OK
  Loading --> Error: Fail
  Success --> [*]
  Error --> Idle: Retry
```

## Useful Patterns

- Initial or final marker: `[*]`
- Transition label: `A --> B: Event`
- Composite state:

```mermaid
stateDiagram-v2
  state Checkout {
    [*] --> Cart
    Cart --> Payment
    Payment --> Review
  }
```

## Label Guidance

- Keep state names noun-like and short.
- Keep transition labels short and event-like.
- Use quotes only when a specific state label needs them and the syntax remains clear.
- Avoid mixed Chinese punctuation in transition labels.

## Notes

- Use this when state identity matters.
- For simple business flow, `flowchart` is often easier to read.
