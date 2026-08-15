# Ghost

<p align="center">
  <img src="https://raw.githubusercontent.com/Canticle-AI-Research/Ghost/main/branding/ghost-512.png" width="220" alt="Ghost, the luminous Canticle desktop companion" />
</p>

<p align="center">
  <strong>A conversational desktop companion with durable, source-linked memory.</strong>
</p>

Ghost is being built as a small luminous avatar who lives on the desktop. You
can talk with him, ask him to find or open a file, and watch his expression and
movement show what he is doing. Behind the character, SEAM preserves durable
memory as evidence-linked MIRL rather than an opaque chat summary.

> [!IMPORTANT]
> The memory-enabled DeepAgent and terminal interface exist today. The animated
> desktop avatar, voice surface, and operating-system action bridge are the
> approved product direction and remain **planned** until their implementation
> and safety gates are complete.

## Start here

| Route | What it answers |
|---|---|
| [[Product Vision]] | What Ghost should feel like and why the avatar matters |
| [[Desktop Avatar]] | How Ghost moves, reacts, and communicates state |
| [[Conversation and Voice]] | How users talk with Ghost |
| [[Files and Folders]] | How Ghost opens and works with desktop items |
| [[Architecture]] | How the character, agent, permissions, OS bridge, and SEAM fit together |
| [[Memory and Provenance]] | What Ghost remembers and how evidence stays attached |
| [[Permissions and Safety]] | What Ghost may do automatically and what needs confirmation |
| [[Expressions and Motion]] | The canonical mascot faces and animation language |
| [[Roadmap]] | The path from the current prototype to a dependable desktop companion |

## Product sentence

**Ghost is a desktop companion who can converse, remember with provenance, and
carry out visible, permissioned actions without hiding what he is doing.**

## Current foundation

- DeepAgent orchestration through LangChain and LangGraph;
- private SEAM SDK integration;
- bounded recall before each successful root turn;
- MIRL ingest after the response;
- evidence-linked reasoning outcomes;
- one-shot and interactive terminal use; and
- a canonical RGB mascot with twelve terminal-style expressions.

## The promise

Ghost should be cute enough to feel present, legible enough to trust, and
bounded enough to stay under the operator's control.

