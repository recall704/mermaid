# Mermaid Basics

## Scope

Use this file for shared Mermaid rules, Markdown output constraints, debugging steps, and cross-diagram authoring habits.

## Minimal Shape

Most Mermaid snippets follow this shape:

```mermaid
diagramType
  body
```

Example:

```mermaid
flowchart TD
  A[Start] --> B[Finish]
```

## Shared Syntax Habits

- Put the diagram keyword on the first line, such as `flowchart TD` or `sequenceDiagram`.
- Use two spaces for indentation when nesting improves readability.
- Keep identifiers simple, such as `A`, `login_api`, or `OrderService`.
- Separate machine-friendly ids from human labels when possible.
- Prefer short labels. Long prose inside nodes quickly becomes unreadable.
- When a label contains punctuation that may confuse the parser, quote or simplify it.

## Markdown Output Rules

- Return Mermaid inside a fenced code block with the `mermaid` info string unless the user explicitly asks for raw source only.
- Keep the code block standalone in Markdown. Do not place it inside blockquotes, nested lists, or another code fence unless the user asks for that format.
- Put any explanation before or after the code block in normal Markdown prose.
- Do not rely on HTML tags such as `<br/>` to force layout.

## Chinese Label Rules

- Chinese text is allowed, but keep node or step labels as short as possible.
- If a diagram type supports quoted labels cleanly and the text is complex, put the complex text in quotes.
- Avoid mixing brackets, colons, quotes, `<br/>`, `&`, ASCII punctuation, and Chinese punctuation in one label.
- Prefer one punctuation style per label. When in doubt, simplify the label and move detail outside the diagram.

## Safe Authoring Strategy

1. Draft the smallest valid diagram.
2. Add one construct at a time.
3. Re-render mentally after every addition.
4. Split the diagram if the structure becomes hard to scan.

## Common Failure Patterns

- Diagram header and body do not match.
- Missing closing bracket, parenthesis, or quote.
- Arrow syntax belongs to a different diagram type.
- Styling directive references a missing class or node id.
- A beta feature is used in an environment that does not support it.
- Labels contain special characters that should be quoted or simplified.

## Debugging Checklist

1. Keep only the header and 2 nodes or participants.
2. Remove comments, `classDef`, `style`, and init directives.
3. Replace complex labels with plain ASCII text or short Chinese text.
4. Re-add groups, notes, and styling one section at a time.
5. If still uncertain, rewrite the diagram using a more common type such as `flowchart`.

## Diagram Selection Heuristic

- Relationship or process: `flowchart`
- Time-ordered interaction: `sequenceDiagram`
- Code structure: `classDiagram`
- Lifecycle or status machine: `stateDiagram-v2`
- Database modeling: `erDiagram`
- Plan or schedule: `gantt`
- Experience stages: `journey`

## Output Pattern

Unless the user asks otherwise, return:

1. A fenced `mermaid` block.
2. A one-line Markdown note describing the chosen diagram type if the choice is non-obvious.
