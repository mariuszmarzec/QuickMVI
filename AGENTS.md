# Agent instructions

## Project documentation
- Start with [docs/README.md](docs/README.md) and the root README.
- Keep public library APIs, dependency coordinates, usage examples, lifecycle
  semantics, and migration notes accurate in the same change.
- Do not change published dependency coordinates or compatibility promises in
  documentation unless verified against the build and release configuration.

## Shared documentation standard

This repository uses the shared Globalskills `documentation-standard` skill
for documentation quality and lifecycle rules. Before creating, updating,
reviewing, or reorganizing project documentation, load and follow that skill
from the local agent skill system. Its canonical source is
https://github.com/mariuszmarzec/globalskills/tree/master/skills/documentation-standard.

If the skill is unavailable, report the missing prerequisite and do not claim
to have applied the standard. If documentation changes are required for the
task, treat the missing skill as a blocker rather than guessing. Globalskills
owns the shared standard; this repository owns its documentation and source
of truth. Do not copy the full skill into this repository or impose a
one-size-fits-all documentation layout.

If `.specification/config.yaml` enables Full SDD, also load and follow the
Globalskills `specification-driven-development` skill. Full SDD approval and
traceability gates take precedence; Soft SDD must never weaken them.

## Soft documentation sync
For every change, check whether consumers would need different code, setup, or
expectations. Update the relevant docs in the same change when they would
otherwise be incomplete or misleading. Behavior-neutral refactors need no
docs edit if public behavior is unchanged; state why in the completion summary.
Avoid duplicating API docs and do not invent semantics.

Before finishing, report tests/verification and documentation paths changed
(or why no update was required).
