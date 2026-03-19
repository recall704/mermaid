# Journey

Use `journey` for experience stages and satisfaction scoring.

## Skeleton

```mermaid
journey
  title Checkout experience
  section Browse
    Find product: 5: User
    Add to cart: 4: User
  section Purchase
    Pay: 2: User, Gateway
    Receive email: 4: User, System
```

## Authoring Guidance

- Keep sections chronological.
- Keep step labels short.
- Use simple score ranges and consistent actors.
- Be careful with colons because `journey` syntax depends on them. Avoid extra colons inside step text.

## Notes

- Scores usually reflect satisfaction or ease.
