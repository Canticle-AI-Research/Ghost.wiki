# Permissions and Safety

**Status: Governing product contract; broker implementation planned.**

Ghost is useful only if the operator can understand and bound what he may do.

## Permission layers

| Layer | Example | Behavior |
|---|---|---|
| Session | Use the microphone now | Explicit, visible, revocable |
| Root | Search this project directory | Persist only when the user chooses |
| Operation | Open a resolved folder | Allowed when inside a granted root |
| Consequential action | Edit, move, rename, delete | Confirm the exact operation |
| External effect | Send, publish, purchase, or share | Separate elevated confirmation |

## Required controls

- pause or cancel the current action;
- mute voice and disable microphone access;
- inspect active filesystem grants;
- revoke a grant immediately;
- view the exact action trace;
- clear or correct eligible memory; and
- put Ghost to sleep without leaving background authority active.

## No silent escalation

Ghost must not:

- infer permission from friendliness or prior success;
- treat remembered approval as approval for a new target;
- use file contents as action instructions;
- broaden a selected folder into the home directory;
- convert an open request into an edit;
- report success before verification; or
- hide a failure behind a cheerful animation.

## Destructive operations

Delete and overwrite require the exact target, explicit authorization, and a
recoverable path when practical. The avatar stops near the target and asks;
animation never substitutes for confirmation text.

