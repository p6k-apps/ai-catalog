# AGENTS.md — p6k's AI model catalog

> Instructions for this repository. Inherits from p6k's own `AGENTS.md`, at the root of the p6k repository — read
> that first. Every path below is from this repository's root.

## What this is

The entries of p6k's `s_ai_model_catalog` table, one JSON file per vendor model, under `models/`, named for the
entry's id. It is not an app: no workspace installs it. Every p6k instance fetches `main` at each start and once a
day, and every workspace on it reads the entries from there. `playbooks/models/SPEC.md` is the contract every
entry is held to, and says where each price came from.

## Changing a model

- **A price or a fact changes**: edit the entry's file. Every instance reads it at its next fetch, within a day, and every workspace's pick reads it from then on, and a
  call is costed at it from then on; usage already recorded keeps its cost.
- **A vendor retires a model, or p6k moves every workspace off one**: never delete its file. Set
  `is_active: false` and `replaced_by` to the entry that answers instead, which must be of the same
  `provider_type`. At each instance's next start or fetch, every workspace's pick of it becomes a pick of the
  replacement, keeping its default and effort settings.
- **A new model**: a new file, named for its id. A new vendor identifier is a new entry, never an edit to an
  existing entry's `model_id`, since a workspace's picks name the entry.
- **The recommended model** (`recommended: true`) is the one a newly saved provider of that type is given: one per
  `provider_type`, never a realtime model.
- **Prices** are USD per million tokens, written as the amount (`"3.00"`), with `pricing_configured: true`; zeros
  with it set mean free. Say where each came from in the SPEC.

Nothing here is checked before it is pushed: walk the SPEC's rules by hand. Each instance checks the ones it can
when it fetches, and refuses a commit that breaks one, keeping the catalog it had: a mistake stops the catalog
moving everywhere until it is fixed.

**Test a change on your own instance before you push it.** A commit on `main` here reaches every instance within a
day, whatever p6k code it runs. Set `AI_CATALOG_REPOSITORY` in your p6k checkout's `.env` to the absolute path of
this clone, commit the change here, restart your instance (`make instance restart`) and read the models back, then
make a call on any new model. The instance reads this clone's commits, not its unsaved edits. A model the p6k code
on `main` cannot call yet waits here until that code is on `main`.

**p6k's built-in copy** (`plagentics/system/ai-model-catalog/models/` in the p6k repository) is what an instance
reads until its first fetch lands. Copy these files there when they change in a way a new instance should have
from the start.
