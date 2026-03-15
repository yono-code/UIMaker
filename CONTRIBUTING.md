# Contributing

Thanks for contributing to this project.

## Scope

This repository contains schema and workflow definitions for UI reconstruction.
Please keep changes deterministic and aligned with the mandatory pipeline:

1. segment-ui
2. observe-ui
3. scaffold-ui
4. build-ui-ir
5. compile-ui
6. verify-ui
7. patch-ui

## How to contribute

1. Create a branch from `main`.
2. Keep each pull request focused on one concern.
3. Update related `instructions.md`, `schema.yaml`, and `examples.md` together.
4. Ensure examples still match schema constraints.
5. Open a pull request using the provided template.

## Pull request checklist

- [ ] Change is scoped and documented.
- [ ] Schema and examples are consistent.
- [ ] No conflicting rule added across skills.
- [ ] README is updated when behavior changes.

