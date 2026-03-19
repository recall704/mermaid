# Git Graph

Use `gitGraph` for branch and merge history.

## Skeleton

```mermaid
gitGraph
  commit
  branch feature/login
  checkout feature/login
  commit
  checkout main
  merge feature/login
  commit
```

## Authoring Guidance

- Keep branch names short.
- Show only the commits and merges that matter to the explanation.
- This is explanatory, not a full git simulator.
