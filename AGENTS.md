# Agent instructions

## Project documentation
- Start with [docs/README.md](docs/README.md) and the root README.
- Keep public library APIs, dependency coordinates, usage examples, lifecycle
  semantics, and migration notes accurate in the same change.
- Do not change published dependency coordinates or compatibility promises in
  documentation unless verified against the build and release configuration.

## Soft documentation sync
For every change, check whether consumers would need different code, setup, or
expectations. Update the relevant docs in the same change when they would
otherwise be incomplete or misleading. Behavior-neutral refactors need no
docs edit if public behavior is unchanged; state why in the completion summary.
Avoid duplicating API docs and do not invent semantics.

Before finishing, report tests/verification and documentation paths changed
(or why no update was required).
