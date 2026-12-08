# Ticket 003: Add goal.yaml for governed Python release lifecycle (#4)

- **ID**: ticket-003
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Add canonical `goal.yaml` in `dockuri/urirun-mind` for governed Python release lifecycle (`wellmanifest/python` `PYTHON-GOAL-001` / `#4`).

Scoped to `goal.yaml` under the `governance` workstream (`project/ticket-003/intent.json`).

## Acceptance criteria

- [x] AC-01: Canonical `goal.yaml` added with `governance.delivery.require_goal_a: true`, accurate `versioning.files`, and `strategies.python` publishing configuration.
- [x] AC-02: `wellman.python_pack_checker.check_python_pack` reports 0 `PYTHON-GOAL-*` findings and governance checks pass (`GOV-PASS`).

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
