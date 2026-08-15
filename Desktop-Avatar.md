# Desktop Avatar

**Status: Planned.**

Ghost will live in a small transparent desktop surface that can rest near a
screen edge, move toward an item he is acting on, expand into a conversation
surface, and get out of the way when idle.

## State model

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Listening: user speaks or types
    Listening --> Thinking: request accepted
    Thinking --> Asking: permission or clarification needed
    Asking --> Thinking: user responds
    Thinking --> Traveling: desktop target resolved
    Traveling --> Working: target reached
    Working --> Done: action succeeds
    Working --> Blocked: permission or system failure
    Done --> Idle
    Blocked --> Asking
    Idle --> Sleeping: quiet timeout
    Sleeping --> Listening: wake interaction
```

## Visible states

| State | Expression | Motion | Meaning |
|---|---|---|---|
| Idle | default or blank | slow hover | Ready without demanding attention |
| Listening | curious | slight lean | Capturing the user's request |
| Thinking | focused | constellation activity increases | Reasoning or recalling memory |
| Asking | curious | stays near the conversation surface | Waiting for clarification or permission |
| Traveling | default | glides toward the target | Moving to a file or folder action |
| Working | focused | settles beside the target | Operating on the resolved item |
| Done | happy, blissful, or excited | small lift, then return | Action completed |
| Blocked | flustered | stops and faces the user | Needs a decision or new authority |
| Error | error | brief distortion, no frantic loop | The action failed |
| Sleeping | sleepy | dim and still | Quiet mode |

## Interaction zones

- **Avatar:** drag, wake, mute, or open conversation.
- **Conversation surface:** transcript, sources, permission requests, and results.
- **Action trace:** exact target, requested operation, status, and outcome.
- **Memory indicator:** shows whether recalled evidence informed the response.

## Accessibility

- reduced motion replaces travel and bounce with state fades;
- every expression has a text status;
- keyboard navigation can reach every control;
- voice is optional, never required; and
- color is never the only carrier of meaning.

