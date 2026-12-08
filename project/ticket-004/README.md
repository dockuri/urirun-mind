# Ticket 004: Add urirun_mind/** to application.ownedPaths (#6)

- **ID**: ticket-004
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Extend `coordination.workstreams.application.ownedPaths` in `.governance/manifest.json` with `urirun_mind/**` so application tickets can update `urirun_mind/cli.py` and resolve `PYTHON-DIST-002` (closes #6).

## Acceptance criteria

- [x] AC-01: `.governance/manifest.json` declares `urirun_mind/**` under `coordination.workstreams.application.ownedPaths` while preserving `manifest.base.json` extension rules.
- [x] AC-02: `work_start_check.py --workstream application --path urirun_mind/cli.py` exits `0` and `./project/governance-check.sh` passes.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
