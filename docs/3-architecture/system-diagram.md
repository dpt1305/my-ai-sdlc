# System Diagram — [Project name]

> Template filled by the SA sub-agent, using Mermaid.

## Context (C4 Level 1)
```mermaid
C4Context
    Person(user, "User")
    System(app, "[System]", "Short description")
    System_Ext(ext, "[External service]", "e.g. Payment, Email")
    Rel(user, app, "Uses")
    Rel(app, ext, "Calls API")
```

## Container (C4 Level 2)
```mermaid
flowchart LR
    FE[Web App\nReact + TS] -->|REST/JSON| API[Backend API\nNode + TS]
    API --> DB[(Database)]
    API --> EXT[External service]
```

## Sequence — P0 business flow [name]
```mermaid
sequenceDiagram
    participant U as User
    participant FE as Web App
    participant API as Backend
    U->>FE: [action]
    FE->>API: [request]
    API-->>FE: [response]
    FE-->>U: [result]
```
