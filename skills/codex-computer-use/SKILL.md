---
name: codex-computer-use
description: Ask Codex CLI (gpt-5.5) to run local app verification that needs computer use, browser automation, simulators, screenshots, app launching, or independent runtime inspection. This is how gpt-5.5 is invoked for computer-use work. Use when the user asks Claude to have Codex or gpt-5.5 test a flow, verify UI behavior, inspect a running app, capture screenshots, or report confirmation and feedback about implemented behavior.
---

# Codex Computer Use

> **Note:** This skill is incomplete — we don't have full screenshots from the original setup yet. Expand it when more details are available.

Use Codex as a separate local verification agent when the task needs real UI interaction, screenshots, simulator/browser/device state, or an independent runtime check outside Claude's current context.

Do not use this for ordinary code reading, typechecking, linting, or tests Claude can run directly. Launching apps, simulators, or browsers to verify the requested work is fine without asking; ask first only if the run could disrupt the user's environment beyond that (closing their apps, deleting files, or wiping data).

## Workflow

1. Define what to verify: the flow, expected UI state, and what evidence to capture (screenshots, logs, etc.).
2. Run Codex with computer-use access (likely `-s danger-full-access` — confirm against your Codex config).
3. Read Codex's report and verify claims before presenting them to the user.

## Reporting Back

- Separate confirmed findings from unverified Codex claims.
- If Codex finds nothing, say what it inspected.
- If `codex` is not installed or the command fails, report the error and offer to verify directly instead.
