# Entity Relationship Diagram

Use `erDiagram` for relational data models and entity links.

## Skeleton

```mermaid
erDiagram
  USER ||--o{ ORDER : places
  ORDER ||--|{ ORDER_ITEM : contains

  USER {
    int id PK
    string email
  }

  ORDER {
    int id PK
    int user_id FK
    datetime created_at
  }
```

## Relationship Hints

- `||` exactly one
- `o|` zero or one
- `|{` one or many
- `o{` zero or many

## Authoring Guidance

- Keep attribute types pragmatic.
- Mark `PK` and `FK` only when the distinction matters.
- Prefer ASCII entity names and field names for compatibility.
- Put Chinese explanation outside the diagram when table or field text would become verbose.

## Notes

- If the user needs process flow instead of schema, use `flowchart`.
