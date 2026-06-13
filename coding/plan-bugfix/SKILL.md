---
name: plan-bugfix
description: Use when planning a bug fix before editing files, including errors, failing tests, regressions, unexpected behavior, broken workflows, or mismatches between expected and actual results. Investigate symptoms and evidence, identify likely root causes, propose numbered fix options, list planned file paths, recommend one option, include verification checks, and wait for explicit user approval before implementation.
---

# Plan Bugfix

## Overview

Use this skill to turn a bug report or failing behavior into a root-cause-oriented fix proposal without editing files. The output should separate what is known from what is inferred, then give the user clear fix options.

## Workflow

1. Inspect the current codebase, tests, logs, or reproduction clues before proposing fixes.
2. Separate symptoms, evidence, and likely root cause.
3. Avoid proposing a patch without a cause hypothesis.
4. Prefer the repository's established conventions over new abstractions.
5. Propose numbered fix options with tradeoffs and risk.
6. Recommend one option and explain why it is the best default.
7. List the files planned for the fix.
8. Stop and wait for explicit user approval before editing, generating, formatting, or applying code.

## Output Requirements

Respond in the user's language. Keep the answer concise but decision-ready.

Include these sections:

- Symptoms and evidence: observed behavior, relevant logs, failing tests, or code paths.
- Likely root cause: the current best hypothesis and confidence level.
- Fix options: numbered options with practical tradeoffs.
- Recommended option: the option number and the reason.
- Planned file paths: files expected to be created or edited.
- Verification plan: tests, reproduction checks, or manual validation to run after implementation.
- Waiting statement: explicitly say that implementation is paused until the user approves an option.

## Guardrails

- Do not mutate files while using this skill.
- Do not run formatters, code generators, migrations, or auto-fix commands that rewrite files.
- Do not treat symptoms alone as root cause.
- Include tests or reproduction checks when applicable.
- Ask a question only when the missing answer materially changes the proposal and cannot be discovered from the repository.
