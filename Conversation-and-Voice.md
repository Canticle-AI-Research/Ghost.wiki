# Conversation and Voice

**Status: Terminal conversation current; desktop text and voice planned.**

Ghost should support both typed and spoken conversation without making voice a
requirement.

## Turn flow

```mermaid
flowchart LR
    U[User input] --> R[Bounded SEAM recall]
    R --> G[Ghost reasons]
    G --> C{Clarification or permission?}
    C -->|yes| A[Ask visibly]
    C -->|no| X[Respond or plan action]
    X --> O[Show outcome and sources]
    O --> M[Eligible turn enters MIRL]
```

## Conversation behavior

- keep responses concise while an action is in progress;
- distinguish a suggestion from an action Ghost can actually execute;
- show when memory contributed to an answer;
- ask one precise question when a target is ambiguous;
- use the same operation name from request through completion; and
- never claim a file opened, changed, or moved until the OS bridge confirms it.

## Voice surface

Planned voice support includes push-to-talk, an explicit listening indicator,
interrupt and cancel, optional spoken confirmations, and a visible transcript.
Microphone access must be off by default until the user enables it.

## Example

> **User:** Open the project notes from yesterday.
>
> **Ghost:** I found two files called “project notes.” Do you mean
> `Canticle/notes/2026-08-14.md` or `Ghost/notes/2026-08-14.md`?

Ghost resolves ambiguity before acting instead of choosing from memory alone.

