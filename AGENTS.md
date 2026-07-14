# Two-Mac Codex Workflow

## Purpose

This repository is the shared test project for verifying Codex task handoff and context continuity between two Macs.

## Roles

- **Mac 1 — manager:** starts tasks, defines scope, initiates handoff, and accepts results.
- **Mac 2 — worker:** validates the received state, continues implementation, runs checks, and reports results.

## Single-owner rule

- A task and its branch have exactly one active owner at a time.
- After a successful handoff, the previous owner must stop editing the task immediately.
- Two Macs must never edit or push the same task branch concurrently.
- If ownership is unclear, stop work and ask the manager to identify the active owner.

## Git rules

- Never commit directly to `main`.
- Use one branch per task, named `agent/<short-task-name>`.
- Inspect `git status`, the current branch, and `git rev-parse HEAD` before making changes.
- Do not overwrite unrelated or uncommitted user changes.
- Before a manual cross-device transfer, commit and push the checkpoint.
- Prefer pull requests for merging into `main`.

## Before handoff

Pause at a stable point and report:

- original goal;
- completed work;
- remaining work;
- current branch;
- current commit SHA;
- changed files and any uncommitted changes;
- checks already run and their results;
- known risks or open questions;
- the exact next action for the receiving Mac.

## After handoff

The receiving Mac must not modify files until it has verified:

1. the repository and saved project are correct;
2. the task goal and checkpoint are visible;
3. the current branch and commit match the checkpoint;
4. `git status --short` and the working-tree diff match the reported state;
5. the previous Mac is no longer working on the task.

If any check fails, stop and report the mismatch instead of attempting an automatic repair.

## Context policy

- Durable project rules belong in `AGENTS.md`.
- Architecture decisions and reusable knowledge belong in repository documentation.
- Task-specific continuity belongs in the task checkpoint and Git history.
- Do not synchronize `~/.codex`, ChatGPT/Codex authentication caches, SSH private keys, or hidden model reasoning between Macs.
- Transfer conclusions, evidence, decisions, test results, risks, and next actions rather than an unlimited transcript.

## Verification

Before marking a task complete:

- run the most relevant project tests and static checks;
- run `git diff --check`;
- inspect `git status --short`;
- confirm that only task-scoped files changed;
- include the commands and results in the final handoff report.

