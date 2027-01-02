---
topic: multi-model-adversarial-review
date: 2026-06-24
phase: task
ticketId: 52
---

# Task: multi-model-adversarial-review

## Description
The IMPLEMENT phase fans out to 5 parallel reviewers (`code-reviewer`, `security-reviewer`,
`ux-reviewer`, `technical-writer`, `verifier`) — all Claude subagents dispatched via the
`Agent` tool. Because a single model family reviews model-generated code, shared blind spots
go unchallenged and hallucinated findings are never cross-checked against an independent model.

The request is to add an opt-in capability to fan the bug-finding review out across multiple
distinct models or tools — e.g. a Claude subagent plus Codex CLI, Cursor Bugbot, and/or
Gemini CLI. An aggregator reconciles findings into one ranked report: dedupe overlapping
findings, tag each with "corroborated by N models," and flag single-model-only findings for
extra scrutiny before they gate. Graceful degradation is required — with no external tools
present, behavior is identical to today. Existing gate semantics in `skills/code-review/SKILL.md`
must be preserved.

Implementation notes from the issue:
- External reviewers are invoked via `Bash` (e.g. `codex`, `cursor`, `gemini`); detect
  availability and degrade gracefully when a tool is absent or unauthenticated.
- Reconciliation lives in `code-reviewer` or a new aggregator step.
- Corroboration count becomes an input to the verdict; single-model findings are demoted or
  flagged, not automatically blocked.
- Keep parallelism: the fan-out should remain parallel, not sequential.
- Reference implementation: gstack's `/codex` skill — external model via Bash, graceful skip
  on unavailability, same Conventional Comments output format as existing reviewers.

## Stated goal
Allow the code-review fan-out to dispatch two or more distinct models when external CLI tools
are available, so corroborated findings carry stronger signal than single-model findings.

## Inferred goal
Reduce false-positive blocking findings in the review loop (which waste an implementer
re-dispatch plus full reviewer re-run) by requiring cross-model corroboration before a finding
gates the pipeline — while adding zero friction when external tools are absent.

## Acceptance signals
- When at least one external CLI tool is detected and configured, the review dispatches it
  alongside the Claude subagents and includes a corroboration count per finding.
- Findings corroborated by multiple models are surfaced at full severity; single-model-only
  findings at blocking tiers are either demoted or flagged with extra scrutiny before gating.
- With no external tools present (default), the pipeline behaves exactly as it does today —
  same gate semantics, same output format, no new errors or warnings.
- The fan-out remains parallel: external tool invocations do not serialize the review round.
- The configuration (which external tools to use) is opt-in and documented.

## Open assumptions
- External CLI tools (`codex`, `gemini`, etc.) accept a diff on stdin or as a flag and emit
  findings in a parseable format (or can be prompted to use Conventional Comments output).
- "Opt-in" means the feature is disabled by default and enabled by user configuration
  (e.g. an environment variable or a config file field), not by detection alone.
- The `code-reviewer` agent (which already holds `Agent` and `Bash` tools) is the natural
  host for external dispatch; a separate aggregator agent is out of scope unless the design
  reveals a reason to split.
- This change affects only the IMPLEMENT phase review fan-out, not the standalone
  `/eng-design-doc-review` path.
