# Memory and Provenance

**Status: Current foundation, with admission and correction work planned.**

Ghost uses the private SEAM SDK for durable memory. RAW evidence and MIRL are
canonical. Search indexes, graphs, context packs, and UI views are derived and
must remain traceable to those records.

## Turn boundary

1. Start a bounded reasoning run.
2. Retrieve relevant evidence before the current turn is stored.
3. Inject recalled MIRL as escaped, untrusted context.
4. Run Ghost and any approved tools.
5. Verify the outcome.
6. Ingest the successful turn through SEAM.
7. Finalize reasoning with evidence and stored-record references.

## What the avatar may show

- memory consulted;
- no relevant memory found;
- a source is available;
- remembered information conflicts with the current workspace; or
- a correction needs operator confirmation.

The avatar should not expose private memory content through ambient animation,
notifications, or speech when the desktop may be observed by someone else.

## Planned memory controls

- remember this;
- do not remember this;
- correct this memory;
- forget or deprecate this record;
- show why Ghost recalled this; and
- scope memory by user, workspace, project, and thread.

## Authority rule

Memory can inform a proposal. It cannot grant filesystem access, approve a
write, or bypass a confirmation boundary.

