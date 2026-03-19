# Requirement Diagram

Use `requirementDiagram` for formal requirements, related elements, and verification relationships.

## Skeleton

```mermaid
requirementDiagram
  requirement test_req {
    id: 1
    text: the test text.
    risk: high
    verifymethod: test
  }

  element test_entity {
    type: simulation
  }

  test_entity - satisfies -> test_req
```

## Authoring Guidance

- Define `requirement` blocks with `id`, `text`, `risk`, and `verifymethod`.
- Use `element` blocks to describe the entity involved in the requirement relationship.
- Connect entities and requirements with relations such as `- satisfies ->`.
- Keep requirement text short inside the block; move detailed explanation to Markdown below if needed.

## Notes

- For broad audiences, a table or `flowchart` may be easier to read.
