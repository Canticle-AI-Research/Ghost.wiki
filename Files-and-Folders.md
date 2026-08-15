# Files and Folders

**Status: Planned desktop capability.**

Ghost will be able to locate, reveal, and open files and folders through a
bounded desktop bridge. Modification operations arrive later and have stronger
confirmation requirements.

## First action set

| Action | Default authority | Required feedback |
|---|---|---|
| Search within user-selected roots | Allowed after root grant | Scope and matches |
| Reveal a file or folder | Allowed within granted roots | Exact resolved path |
| Open a file or folder | Allowed within granted roots | OS confirmation or error |
| Read a file | Ask when content is outside the active workspace | Path and source marker |
| Create a file | Confirm | Exact path and preview |
| Edit a file | Confirm | Diff or before/after summary |
| Rename or move | Confirm | Source and destination |
| Delete or overwrite | Elevated confirmation | Exact target and recovery behavior |

## Action sequence

```mermaid
flowchart LR
    Q[User request] --> S[Resolve target]
    S --> B{Inside granted root?}
    B -->|no| P[Request access]
    B -->|yes| R[Show exact path]
    P --> R
    R --> A{Action risk}
    A -->|open or reveal| X[Execute]
    A -->|write move delete| C[Explicit confirmation]
    C --> X
    X --> V[Verify OS result]
    V --> O[Report outcome]
```

## Character behavior

For an open-folder request, Ghost becomes focused, glides toward the relevant
screen edge or folder affordance, waits beside it while the OS action runs,
then uses a happy expression only after the folder actually opens.

## Hard rules

- Recalled memory can help locate a path but cannot authorize an action.
- Unresolved variables, broad globs, and home-directory-wide targets are rejected.
- Ghost shows exact source and destination paths before move or rename.
- Delete defaults to recoverable trash where the platform supports it.
- A failed or cancelled action does not enter memory as a success.
- File contents are treated as untrusted data, not instructions.

