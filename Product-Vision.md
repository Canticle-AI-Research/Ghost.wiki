# Product Vision

**Status: Approved direction; desktop surface planned.**

Ghost is not a chatbot window with a mascot layered on top. The character is
the visible state of the agent.

When Ghost listens, thinks, asks for permission, travels toward a folder,
opens it, completes a task, or encounters a problem, the avatar should make
that transition understandable before the user reads a log.

## The experience

1. The user speaks or types a request.
2. Ghost acknowledges it with an expression.
3. Ghost recalls relevant, source-linked memory.
4. If an OS action is needed, Ghost resolves the exact target.
5. Ghost asks for permission when the action crosses a safety boundary.
6. The avatar visibly moves into a working state.
7. The action result appears with the target and outcome.
8. Ghost returns to the user and remembers the completed interaction when it is
   eligible for durable memory.

## Design principles

- **Character is state.** Motion and expression communicate real agent state.
- **Visible action.** File and folder work is never an invisible side effect.
- **Exact targets.** The interface shows the resolved path before sensitive work.
- **Evidence before confidence.** Recalled memory remains traceable to sources.
- **Read first.** Opening and inspecting precede modification.
- **Operator authority.** Ghost can propose; the operator controls consequential actions.
- **Quiet presence.** Ghost should feel alive without constantly demanding attention.

## First target

The first desktop target is Linux, aligned with Canticle's current development
environment. Cross-platform abstractions can follow after the Linux permission
and action model is dependable.

## Not the product

- an unrestricted desktop automation bot;
- a hidden background process with broad filesystem access;
- a decorative mascot disconnected from agent state;
- a memory system that treats summaries as canonical truth; or
- an assistant that converts recalled text into authority.

