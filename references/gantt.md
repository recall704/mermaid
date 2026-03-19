# Gantt

Use `gantt` for schedules, milestones, and dependencies.

## Skeleton

```mermaid
gantt
  title Release Plan
  dateFormat  YYYY-MM-DD
  section Build
  API work       :a1, 2026-03-01, 5d
  UI integration :after a1, 4d
  section Launch
  Release        :milestone, 2026-03-12, 1d
```

## Authoring Guidance

- Always specify `dateFormat`.
- Prefer explicit dates when the source prompt uses relative dates.
- Keep task names short.
- Avoid extra punctuation in task labels because Gantt lines already use colons heavily.

## Notes

- Use `timeline` when dates matter but durations do not.
