# Class Diagram

Use `classDiagram` for type structure, inheritance, composition, and member visibility.

## Skeleton

```mermaid
classDiagram
  class Animal {
    +String name
    +eat()
  }
  class Dog {
    +bark()
  }
  Animal <|-- Dog
```

## Common Relationships

- Inheritance: `<|--`
- Composition: `*--`
- Aggregation: `o--`
- Association: `-->`
- Dependency: `..>`
- Realization: `<|..`

## Authoring Guidance

- Keep member lists short.
- Include only attributes and methods needed for the explanation.
- Use visibility markers only when they add value.
- Prefer English identifiers for class ids even when the surrounding explanation is Chinese.

## Notes

- If the user cares more about runtime flow than structure, switch to `flowchart` or `sequenceDiagram`.
