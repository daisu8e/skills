---
name: plan-change
description: Use when planning a code change before editing files, including new features, refactors, behavior changes, enhancements, code additions, or non-bugfix implementation work. Investigate the current implementation, identify existing patterns and constraints, propose numbered implementation options, list planned file paths, recommend one option, and wait for explicit user approval before implementation.
---

# Plan Change

## Overview

Use this skill to turn a requested code change into an implementation proposal without editing files. The output should give the user enough context to choose an option before any implementation begins.

## Workflow

1. Inspect the current codebase before proposing changes.
2. Identify relevant entry points, existing patterns, ownership boundaries, and likely files.
3. Prefer the repository's established conventions over new abstractions.
4. Propose numbered implementation options with tradeoffs.
5. Recommend one option and explain why it is the best default.
6. List the files planned for implementation.
7. Stop and wait for explicit user approval before editing, generating, formatting, or applying code.

## Output Requirements

Respond in the user's language. Keep the answer concise but decision-ready.

Include these sections:

- Current findings: what was inspected and what matters.
- Implementation options: numbered options with practical tradeoffs.
- Recommended option: the option number and the reason.
- Planned file paths: files expected to be created or edited.
- Validation plan: checks, tests, or manual verification to run after implementation.
- Waiting statement: explicitly say that implementation is paused until the user approves an option.

## Guardrails

- Do not mutate files while using this skill.
- Do not run formatters, code generators, migrations, or auto-fix commands that rewrite files.
- Do not collapse meaningful alternatives into a single plan when there are real tradeoffs.
- Ask a question only when the missing answer materially changes the proposal and cannot be discovered from the repository.
