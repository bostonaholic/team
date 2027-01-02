---
topic: multi-model-adversarial-review
date: 2026-06-24
phase: design
approved: true
approved_at: 2026-06-24T00:00:00Z
revision: 0
---

# Design: multi-model-adversarial-review

## Current state

The IMPLEMENT phase fans out to 5 parallel Claude subagents (`code-reviewer`,
`security-reviewer`, `ux-reviewer`, `technical-writer`, `verifier`), dispatched
at `skills/team-implement/SKILL.md:137-138`. Each returns a verdict string to the
orchestrator, which bins every finding into one of three tiers via the
authoritative table at `skills/code-review/SKILL.md:152-156` and decides
loop-vs-advance (`team/SKILL.md:291-319`). All five reviewers share one model
family, so a hallucinated finding from any of them is never cross-checked against
an independent model, and a real bug in a model's blind spot is never caught by a
*different* model.

`code-reviewer` already holds both `Bash` and `Agent`
(`agents/code-reviewer.md:7`), and already shells out to `git diff` and the test
suite. It already runs an intra-reviewer **skeptic pass**
(`code-reviewer.md:76-103`): it dispatches `general-purpose` sub-agents to try to
*refute* Blocking findings, folds the result into its single verdict
(default-keep — drop only on verified REFUTED), and lists refuted findings under
`### Refuted by verification`. This is the structural seam multi-model
corroboration extends.

There is no runtime config substrate: `.claude-plugin/plugin.json` carries only
`name/version/description/author/homepage/license/hooks` (research Q9). The only
deterministic capability-probe precedent is
`skills/nested-agents/supports-nesting.mjs` — a Bash-invoked `.mjs` that prints a
parseable result, exits 0/1, fails closed, and is pinned by
`tests/nested-agents.test.ts`.

## Desired end state

When the effective reviewer set (resolved by the precedence chain in Decision 4:
per-run request ▸ user-owned `.claude/team.json` ▸ detect-and-prompt ▸ off) names
external reviewers, `code-reviewer` invokes each named CLI (`codex`, `gemini`) in
parallel via `Bash`, holds them to the **same** fresh-context Conventional-Comments
+ verdict-keyword contract Team reviewers already emit, and reconciles their
findings with its own *before* returning its single verdict. Reconciliation dedupes
overlapping findings, tags each with `corroborated by N models`, and annotates
single-model-only findings with `single-model — extra scrutiny`. The verdict
`code-reviewer` returns flows into the existing aggregate gate **unchanged** —
the tier table and consult guard at `code-review/SKILL.md:152-163` are untouched;
corroboration is annotation only.

When nothing is requested, recorded in `.claude/team.json`, or detected, or when a
named CLI is missing / unauthenticated, `code-reviewer` behaves **exactly** as
today: single-model review, same output format, no new errors or warnings (graceful
degradation). External invocations run in parallel, so the review round is not
serialized.

## Patterns to follow

- **Capability probe:** mirror `skills/nested-agents/supports-nesting.mjs` — a
  deterministic `.mjs` invoked via Bash, parseable stdout, 0/1 exit, fail-closed,
  pinned by a `*.test.ts` (`tests/nested-agents.test.ts` is the template).
- **Default-keep reconciliation:** mirror the skeptic pass
  (`code-reviewer.md:96-100`) — annotations never *remove* a finding; an
  auditable section (`### Single-model findings` alongside the existing
  `### Refuted by verification`) records the corroboration state.
- **Single verdict out:** mirror the decoupled-microservice contract — the
  orchestrator reads one verdict string per reviewer and never reads cross-agent
  state. Corroboration is invisible to the gate; it only sharpens the report.
- **Deterministic logic in `.mjs`, prose in the agent:** parse/probe/dedup go in
  `.mjs` with a `*.test.ts` pin (`docs/testing.md`); the agent file holds the
  prose contract for invoking it.

## Decisions made

1. **Reconciliation lives inside `code-reviewer`** (chosen: "Inside
   code-reviewer"). Extends the existing skeptic-pass seam; external CLIs are
   shelled out, reconciled, and folded into one verdict — no new agent, no
   `team/SKILL.md` gate-logic edits, no registry name-sync churn. *Alternative:*
   a new aggregator step/agent in the orchestrator — rejected for blast radius on
   the most load-bearing gate prose and new model spend on an opt-in feature.
   *Boundary:* only the **code-review lane** gains multi-model corroboration;
   `security-reviewer` stays single-model (see Out of scope) — this matches the
   issue's AC, which targets the bug-finding review.

2. **Single-model findings are annotated, never auto-demoted** (chosen:
   "Annotate, never auto-demote"). An uncorroborated Blocking finding stays
   Blocking (default-keep, mirrors the skeptic pass) and is tagged
   `single-model — extra scrutiny`. The tier table and consult guard are
   untouched: corroboration count never changes a finding's tier and is never the
   reason to surface a Blocking/Major finding to the user. *Alternative:* demote
   uncorroborated Blocking to Major — rejected because a real bug only one model
   caught would loop with less urgency, risking a ship.

3. **On by default (opt-out), controlled per-run in the prompt** (chosen: final
   revision, superseding the earlier opt-in / config-file designs). Every code
   review **attempts** the known external providers (`codex`, `gemini`) alongside
   the Claude pass, uses whichever are installed + authenticated, and **reports
   the rest as attempted-but-skipped**. A user turns it off — all, or a specific
   provider — by saying so in the prompt; the orchestrator threads that per-run
   opt-out into the `code-reviewer` dispatch. **There is no config file:** the
   `.claude/team.json` gate from the prior revision is removed (the user chose
   "explicit in the prompt" over a persistent file). Models default to each CLI's
   own default (no per-tool model config). *Rationale:* opt-out maximizes the
   chance a bug gets a second independent model without setup; the cost is a
   deliberate default of sending the diff to a third party (see Risks). *Prior
   revisions (superseded):* `plugin.json` field → project-local `.claude/team.json`
   (opt-in) → this opt-out-via-prompt design.

4. **Precedence: per-run opt-out ▸ default (all known providers).**
   - **Per-run opt-out** — the orchestrator dispatches `code-reviewer` with an
     instruction to skip external review (all, or named providers), derived from
     the user's prompt; honored for that run only.
   - **Default** — attempt every `KNOWN_PROVIDERS` entry; the probe splits them
     into available (invoked) and unavailable (skipped + reported).
   Availability never *enables* — it only decides available-vs-skipped among the
   always-attempted default set. **History:** an earlier revision had a mid-run
   `AskUserQuestion` detect-and-prompt on-ramp; it was dropped on the rebase onto
   main 0.24.0 (no mid-run human gates), then the whole opt-in/config-file model
   was replaced by this opt-out-by-default design at the user's direction.

5. **Slice supports `codex` and `gemini`.** (`cursor` was considered and dropped
   — `cursor-agent` is an interactive REPL with no reliable non-interactive
   "write findings and exit" mode, so it would only ever be best-effort. The
   `KNOWN_PROVIDERS` allowlist is `["codex", "gemini"]`.) Each is held to the same
   Conventional-Comments + verdict-keyword contract; an optional per-tool `model`
   from config is passed through to each CLI's `-m/--model` flag. The exact
   read-only headless invocations are verified and baked in (see the resolved open
   question below): `codex exec --sandbox read-only` and
   `gemini --approval-mode plan --skip-trust`.

6. ~~**Detect-and-prompt is an orchestrator step**~~ **DROPPED (post-rebase onto
   main 0.24.0).** Originally the orchestrator would `AskUserQuestion` which
   detected providers to include and write the choice back to `.claude/team.json`.
   Main retired all mid-run human gates and forbids `AskUserQuestion` in the
   orchestrator skill, so this layer is removed. Opt-in is now purely explicit
   (project file or per-run override); no mid-run prompt, no auto-enable by
   detection.

7. **Availability detection is explicit and per-tool.** For each candidate
   provider: `which <binary>`, then `<binary> --version` with a ~5s timeout; any
   non-zero exit, throw, or timeout ⇒ that provider is unavailable. Detection
   never *enables* a provider on its own (the project file or a per-run override
   does, per Decision 4); it only confirms an already-selected one before it is
   invoked.

## Out of scope

- **`security-reviewer` multi-model corroboration.** Decision 1 confines the
  change to the bug-finding lane. Extending it to security is a separate task.
- **Changing the severity-tier table, consult guard, or aggregation rules**
  (`code-review/SKILL.md:152-182`). Corroboration is annotation-only; these stay
  byte-for-byte intact.
- **The standalone `/eng-design-doc-review` path.** This change affects only the
  IMPLEMENT review fan-out.
- **A general plugin config system.** `.claude/team.json` reads exactly one
  namespaced key (`review.externalReviewers`); it is not a config framework. No
  env vars in this slice (deferred, Decision 3).
- **Auto-installing or authenticating external CLIs.** The user provisions and
  authenticates `codex`/`gemini` themselves; Team only detects and uses.
- **Demoting, re-tiering, or auto-resolving findings based on corroboration
  count.** Annotation only (Decision 2).

## Edge cases

- **Boundary — no decision recorded, nothing detected:** `review.externalReviewers`
  absent and no external CLI installed ⇒ identical to today, no prompt, no dispatch.
- **Boundary — decision recorded as `[]`:** explicit Claude-only ⇒ identical to
  today AND the detect-and-prompt step never fires (a decision exists).
- **Boundary — one provider declared/requested, present:** single external model;
  findings it shares with Claude are `corroborated by 2 models`, the rest single-model.
- **Boundary — provider declared/requested but none installed:** every probe fails
  ⇒ pure graceful degradation, behaves exactly as today, no error surfaced.
- **Invalid input — `.claude/team.json` missing, malformed, or wrong-type:** treat
  as *undecided* (degrade); never crash. The parse `.mjs` validates shape and a
  malformed file does not count as a recorded decision.
- **Precedence — per-run request vs file:** an explicit per-run set overrides the
  file for that round only; it is not written back (only the Decision 6 prompt persists).
- **Invalid input — external CLI emits non-conforming output** (not
  Conventional-Comments / no verdict keyword): that provider's findings are
  discarded as unparseable and the provider is logged as degraded for the round;
  it does **not** corroborate or block. Fail-loud in the report's degraded list,
  not in the gate.
- **Failure — external CLI hangs:** the ~5s `--version` probe and a bounded
  per-invocation timeout cap latency; a timed-out provider is skipped, not
  retried, and the round proceeds.
- **Failure — CLI present but unauthenticated:** treated identically to absent
  (skip + continue); auth errors are never fatal.
- **Concurrency — parallel external invocations:** all named-and-available CLIs
  run concurrently with the Claude review work; the round does not serialize.
  Each invocation reads the same `git diff` snapshot, so inputs are consistent.
- **Authorization — `pre-bash-guard.mjs`:** external CLI invocations match none
  of `DANGEROUS_PATTERNS` (research Q10) ⇒ allowed; no new guard entries needed.
  No network/allowlist gating exists or is added.
- **Resource limits — token/cost/latency:** external spend is opt-in and bounded
  by the number of named providers; with the default (none named) there is zero
  added cost. Per-provider timeouts bound latency.
- **Dedup ambiguity — same file:line, different claim:** the dedup key is
  `(normalized file path, line, normalized claim)`; differing claims at the same
  line are kept as **separate** findings (not falsely corroborated). Two findings
  merge only when file, line, and claim all match.

## Open questions (deferred)

- ~~Exact `codex` / `gemini` headless invocation flags~~ **RESOLVED** — verified
  against the installed CLIs and baked into the skill as a tested single source of
  truth (`PROVIDER_INVOCATION` / `buildInvocation` in `external-reviewers.mjs`, emitted
  by the probe and documented verbatim in `code-reviewer.md`). Both run **read-only**,
  diff on stdin, prompt held to the Conventional-Comments + verdict-keyword contract:
  `codex exec --sandbox read-only [-m <model>] "<prompt>"` and
  `gemini --approval-mode plan --skip-trust [-m <model>] -p "<prompt>"`. The runtime
  no longer discovers flags at review time.
- Whether the corroboration tag should also annotate Minor-and-below findings, or
  only Blocking/Major — default to all tiers; revisit if it adds report noise.
- Whether to record per-provider latency/availability in a round artifact for
  observability — nice-to-have, not required for the AC.

## Risks

- **Cursor non-interactivity** may force best-effort-only support, leaving slice
  1 effectively `codex` + `gemini` for real corroboration. Mitigated by stating
  the degradation explicitly (Decision 4) so it is not a surprise.
- **Establishing the first config-read** sets precedent others may copy; keep it
  a single narrow field read, not a config framework, to avoid scope creep.
- **External-model output drift** — a CLI that stops honoring the
  Conventional-Comments contract silently degrades to "discarded as unparseable."
  Mitigated by fail-loud degraded reporting and the strict parse in `.mjs`.
- **Runtime version bump:** any `.mjs`/agent/skill change here is a distributed
  runtime change — it triggers a version bump and must keep `registry.json` ↔
  `agents/` name-synced (no new agent is added, so the inventory is unchanged).
- **Corroboration is novel** (neither Team nor OMC has it) — the dedup key and
  default-keep semantics are the riskiest new logic; pin them with a `*.test.ts`.
