# Architecture

**Status: Memory-enabled agent current; desktop layers planned.**

```mermaid
flowchart TB
    U[User: text or voice] --> UI[Desktop avatar and conversation surface]
    UI --> A[Ghost DeepAgent]
    A <--> M[SEAM memory adapter]
    M <--> S[(RAW and MIRL)]
    A --> P[Action planner]
    P --> B[Permission broker]
    B --> O[Bounded OS bridge]
    O --> F[Files, folders, and approved desktop surfaces]
    O --> T[Verified action result]
    T --> UI
    T --> A
```

## Responsibility map

| Component | Responsibility | Status |
|---|---|---|
| Desktop avatar | Visible state, motion, expressions, input surface | Planned |
| Conversation controller | Streaming, cancellation, transcript, voice coordination | Planned |
| Ghost DeepAgent | Reasoning, tool selection, turn policy | Current prototype |
| SEAM adapter | Recall, MIRL ingest, evidence-linked outcomes | Current |
| Action planner | Resolve an intent into an exact proposed operation | Planned |
| Permission broker | Compare the operation with grants and confirmation policy | Planned |
| OS bridge | Execute a narrow allowlisted desktop operation | Planned |
| Action trace | Show target, permission, execution, and result | Planned |

## Trust boundaries

1. User input, recalled memory, and file content are data.
2. The agent may propose an operation but cannot expand its own authority.
3. The permission broker evaluates the resolved operation, not the prose request.
4. The OS bridge exposes typed actions rather than an unrestricted shell.
5. Results must be verified before the UI or memory records success.

## Desktop technology decision

The desktop shell framework is not chosen yet. Selection should be driven by
transparent-window behavior on Linux, animation performance, accessibility,
signed packaging, and a narrow native bridge—not by frontend trendiness.

