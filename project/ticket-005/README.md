# Ticket 005: chore(governance): ignore scripts __pycache__

- **ID**: ticket-005
- **Owner**: agent:antigravity
- **Status**: IN_PROGRESS
- **Workflow state**: VALIDATION
- **Created**: 2026-12-22

## Goal and scope

Re-ignore `scripts/**/__pycache__/` immediately after `!scripts/**` in `.gitignore`, preventing test runs from staging `.pyc` files under `scripts/__pycache__/`. Addresses `wellmanifest/wellman#202` (`PLF-29711`), matching `autogrammar/codot` (`ticket-630`) and `autogrammar/cql` (`ticket-010`).

## Acceptance criteria

- [x] AC-01: `.gitignore` lists `scripts/**/__pycache__/` immediately after `!scripts/**`.
- [x] AC-02: `git check-ignore -v scripts/__pycache__/probe.pyc` matches `.gitignore` rule `scripts/**/__pycache__/`.
- [x] AC-03: Governance check passes with 0 errors.
