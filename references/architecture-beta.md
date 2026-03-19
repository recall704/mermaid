# Architecture Beta

Use `architecture-beta` for grouped services and infrastructure views when the user explicitly needs this syntax.

## Architecture
```mermaid
architecture-beta
    group api(cloud)[API]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db
```

## Guidance

- Keep service names short.
- Start with the fewest groups and links possible.
- Avoid heavy styling and long labels.
- If rendering fails, fall back to `flowchart` unless the user explicitly requires `architecture-beta`.
