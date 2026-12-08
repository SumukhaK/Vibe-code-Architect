# 2. GitKeeper's builder is owner-triggered, not autonomous

**Status:** Accepted

## Context

The template's loop ends with a human merge. A companion that picks issues and runs models
by itself would spend a shared weekly quota, create branches nobody asked for, and make it
harder to keep one task in flight.

## Options

1. **Autonomous loop:** the companion polls the next issue and opens PRs indefinitely.
2. **Owner-triggered builder:** the owner presses Start, confirms one task, and the companion
   runs exactly one worker, opens one PR, then stops.

## Decision

Option 2. GitKeeper claims one task per repository, creates
`feature/<ticket>-<slug>` from the default branch, renders `prompts/task.md`, runs one worker
pass, requires a commit, pushes and opens one PR with `Closes #N` and Verification. It never
merges, never pushes the default branch, and never edits docs/status or guardrails. Paused/off
refuses; a worker error or no commit opens no PR and keeps the claim with the reason.

## Consequences

- No model call happens without an owner action.
- Human merge remains the only gate; the builder cannot approve or merge.
- One task, one branch, one PR, one claim; a failed run is visible and needs a reset.
- The PR template's `Closes #N`, acceptance criteria and Verification sections are what the
  builder fills; the template does not need a second contract.
