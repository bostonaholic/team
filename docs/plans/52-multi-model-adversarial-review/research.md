---
topic: multi-model-adversarial-review
date: 2026-06-24
phase: research
---

# Research: multi-model-adversarial-review

## Tech Stack
- Claude Code plugin: agents (`agents/*.md`) + skills (`skills/*/SKILL.md`) as Markdown+YAML; hooks in Node ESM (`hooks/*.mjs`). Dev harness: TypeScript + Bun (`tests/`, `evals/`).
- No application runtime — behavior is prompt text the orchestrator/agents execute. plugin.json version 0.13.2.

## Directory Conventions
- Runtime (ships to users): `agents/`, `skills/`, `hooks/`, `.claude-plugin/plugin.json`. Dev-only: `.claude/`, `tests/`, `evals/`.
- Reviewer agents: `agents/{code-reviewer,security-reviewer,ux-reviewer,technical-writer,verifier}.md`. Shared review methodology: `skills/code-review/SKILL.md`. Orchestration: `skills/team/SKILL.md` (phase loop) + `skills/team-implement/SKILL.md` (IMPLEMENT sub-pipeline).

## Answers to Questions

### Q1: Where are the 5 reviewers dispatched — step numbers and artifact paths?
- `skills/team-implement/SKILL.md:137-138` — Execution **step 5**: "Dispatch 5 reviewers in parallel: `code-reviewer`, `security-reviewer`, `technical-writer`, `ux-reviewer`, `verifier`." Aggregate gate is **step 6**, retry loop **step 7**.
- `skills/team/SKILL.md:146` (loop pseudo-code AGGREGATE), `:165` (phase table IMPLEMENT row), `:293` ("the 5 reviewers (security, docs, ux, code, verifier)").
- Artifacts passed (same dir to all): `team-implement/SKILL.md:24-30` — `$ARGUMENTS/{plan,structure,design,task}.md` and `repos.md` (multi-repo). Reviewers also read the git diff themselves (`git diff HEAD~1`, code-reviewer.md:22, security-reviewer.md:28). No reviewer-specific path slicing — every reviewer gets `docs/plans/<id>/`.

### Q2: Which agents hold the `Bash` tool?
From `agents/*.md` frontmatter `tools:` lines:
- code-reviewer.md:7, security-reviewer.md:7, ux-reviewer, verifier, technical-writer, test-architect, implementer, questioner — all list `Bash`.
- NOT Bash: researcher, planner, design-author, structure-planner, file-finder (read-only Read/Grep/Glob[/Write]).
- Of the Bash holders, only code-reviewer, security-reviewer, implementer (+ researcher, no Bash) also hold `Agent`.

### Q3: Full call path from reviewer verdict → aggregate gate decision.
Reviewer returns its verdict text to the **orchestrator** (the dispatcher of the 5 parallel subagents). The orchestrator — not a reviewer — reads/sorts verdicts. Logic lives in two mirrored places: `skills/team-implement/SKILL.md:139-164` (Execution steps 6-8) and `skills/team/SKILL.md:291-319` ("Aggregate Gate"). Both delegate the tier definitions to `skills/code-review/SKILL.md:143-182` ("Severity Tiers" + "Aggregating Verdicts"). The orchestrator collects verdicts from the most recent round only (`team/SKILL.md:296`), bins each finding into one tier, and decides loop-vs-advance.

### Q4: Where would corroboration/reconciliation logic live to be consumed transparently?
Two structural seams exist. (a) **Inside a reviewer before it returns** — the existing skeptic pass already does intra-reviewer reconciliation entirely within `code-reviewer`/`security-reviewer` (agent files lines 76-103 / 98-129); its output is folded into the single verdict the reviewer emits, invisible to the orchestrator. (b) **In the orchestrator's aggregate-gate step** — `team-implement/SKILL.md:139-146` / `team/SKILL.md:296`, which is the only place that sees all reviewers' verdicts together. Cross-reviewer reconciliation can only happen at (b); single-reviewer self-skepticism happens at (a). The aggregate gate consumes whatever verdict strings reviewers emit; it does not call back into reviewers.

### Q5: Output format external reviewers must match.
- **Conventional Comments** (`code-review/SKILL.md:27-79`): comment body MUST begin with bold label+decoration `**issue (blocking):**`, `**suggestion (non-blocking):**`, `**nitpick (non-blocking):**`, each with a `file:line` reference (literal asterisks required, :56-58).
- **Verdict keywords** the aggregator parses: code-reviewer → `APPROVE` / `REQUEST CHANGES` / `COMMENT` (:107-110); security-reviewer → `PASS` / `FAIL` with severity counts `CRITICAL/HIGH/MEDIUM/LOW` (:93-98, report table security-reviewer.md:133-154); verifier → PASS/FAIL; ux → APPROVE/REQUEST CHANGES/COMMENT; technical-writer → PASS/GAPS.
- Severity vocabularies are mapped onto Blocking/Major/Minor by the tier table (`code-review/SKILL.md:152-156`). Any external reviewer must emit one of these verdict keywords + Conventional-Comment findings for uniform binning.

### Q6: How the skeptic pass dispatches nested sub-agents — template, format, guards.
- code-reviewer.md:76-103, security-reviewer.md:98-129. Guards: only for Blocking-tier `issue:` (code) / CRITICAL+HIGH (security); skip when none or when `Agent` tool absent (optimization, never a dependency).
- Dispatch: one `general-purpose` sub-agent per finding, **at most 4 in flight**, overflow batched into one.
- Prompt template (quoted, code-reviewer.md:89-94): `> Read <file> around line <n>. Claim: "<one-sentence falsifiable statement>". Attempt to REFUTE this claim with concrete evidence... Reply REFUTED or CONFIRMED with file:line evidence, <= 10 lines. If your evidence is inconclusive, reply CONFIRMED. Do not write files or spawn agents.`
- Result handling: **default-keep** — drop/downgrade ONLY on REFUTED-with-verified-evidence; inconclusive ⇒ finding stands; refuted findings listed under `### Refuted by verification` (auditable, never silently dropped).
- Guardrails source: `skills/nested-agents/SKILL.md` (preloaded via `skills:` frontmatter, both agents line 9-11). Key caps: depth 2 of 5 (spawn at most one more level, helpers never spawn further); read-only helpers only; helpers never write `docs/plans/`; neutral falsifiable claims only — never pass verdict/severity/reasoning down; ≤4 in flight; bound replies (≤30 lines / ≤10 here); helpers are non-interactive (no openQuestions envelopes).

### Q7: Existing pattern for detecting optional capabilities + graceful degradation.
Yes — strong precedent. `skills/nested-agents/supports-nesting.mjs`: a **fail-closed** capability check run via Bash — `node supports-nesting.mjs "$(claude --version)"` prints `supported`/`unsupported`, exits 0/1. Anything unparseable/below floor → unsupported → agent degrades to inline work (`SKILL.md` "Version gate" + "Optimization, never a dependency"). The universal gate is **tool presence**: if `Agent` is absent from the toolset, nesting is unavailable, do the work inline. Also `hooks/pre-bash-guard.mjs:6-9,71` fails OPEN on parse error. The dominant idiom is "check capability deterministically; absent/unprovable ⇒ take the fallback path." Comparison core unit-tested at L1 (`tests/nested-agents.test.ts`).

### Q8: Types/keywords new reconciliation logic must consume unmodified.
- **Severity tier table** (`code-review/SKILL.md:152-156`): three tiers Blocking / Major / Minor-and-below, with the exact mapping of each verdict vocabulary into a tier. Every finding lands in exactly one tier.
- **Consult guard (non-negotiable)** (:158-163): while ANY Blocking or Major finding is unresolved, the orchestrator MUST NOT present findings to the user or ask which to fix — it loops the implementer automatically. User is consulted only for Minor-and-below, only after Blocking+Major reach zero. "A consult prompt that lists a blocking or major finding is a defect."
- **Aggregation rules** (:166-182): ANY Blocking/Major ⇒ gate FAILS, auto-loop, no consult; only Minor ⇒ CONDITIONAL (user decides); none ⇒ PASS. Loop capped at 5 rounds. "A single CRITICAL security finding blocks shipping regardless of how many other reviewers approved."
- Verdict keywords from Q5 are the fixed inputs.

### Q9: Configuration mechanisms an opt-in flag could reuse/extend.
- **None at runtime.** `.claude-plugin/plugin.json` carries only `name/version/description/author/homepage/license/hooks` — no feature-flag or config fields.
- Env vars exist only in **dev/test** tooling, not runtime agents: `EVALS_ANTHROPIC_API_KEY`, `EVALS_TIER` (`scripts/eval-select.ts:28`), `RUN_ALL` (`docs/testing.md:505`). `evals/README.md:78` notes `EVALS_ANTHROPIC_API_KEY` is namespaced specifically so an ambient Claude Code session won't auto-pick it up.
- No project-scoped memory, no config file (`AGENTS.md` "Learned Rules"). An opt-in flag would have no existing runtime config substrate — the precedent for conditional behavior is capability detection (Q7), not config flags. Architecture configuration precedents that DO exist: `CLAUDE_CODE_SUBAGENT_MODEL` env var for model overrides, `.claude/agents/` directory for local agent overrides (architecture.md:315-320).

### Q10: Bash availability/permission model in reviewers — hook restrictions on external CLI.
- Reviewers hold `Bash` with `permissionMode: plan` (code-reviewer.md:8, security-reviewer.md:8). They already run `git diff`, `git log`, and the test suite (code-reviewer.md:22,60; security-reviewer.md:28).
- The only Bash gate is `hooks/pre-bash-guard.mjs` (registered `PreToolUse(Bash)`, plugin.json:11-23). It matches a fixed `DANGEROUS_PATTERNS` list (lines 12-45: rm -rf /, DROP TABLE, git push --force, git reset --hard, chmod 777, dd to block device, mkfs, fork bomb). On match it returns `permissionDecision: "ask"` (prompts user, does not hard-block, lines 55-64); fails OPEN on any parse error (:71). An arbitrary external CLI invocation matches none of these patterns ⇒ allowed. No allowlist, no network restriction, no command-prefix gating.

### Q11: Most similar existing feature — dispatch external process, incorporate output into verdict.
- Closest structural template: the **skeptic pass** (Q6) — a reviewer dispatches an independent process (a sub-agent), parses its REFUTED/CONFIRMED reply, and folds the result into its own verdict before returning. Same shape as "run external tool, parse output, reconcile into verdict."
- Closest Bash-based external-tool-invocation-with-parsed-output: `node supports-nesting.mjs "$(claude --version)"` parsed for `supported`/`unsupported` (nested-agents/SKILL.md "Version gate"). Reviewers already shell out to `git` and the test runner and report parsed results. No agent currently shells out to a *third-party review CLI* — that pattern does not yet exist; the skeptic pass + supports-nesting gate are the two structural precedents.

### Q12: Where round-count is tracked + 5-round cap; data structure.
- `skills/team-implement/SKILL.md:147-153` (step 7) and `skills/team/SKILL.md:304-310`. The round count is carried in the **TodoWrite ledger** — each retry appends an item like `Review round <n+1>` (team-implement.md:150, team.md:304-305). There is no numeric counter variable; the count of `Review round N` ledger items IS the state.
- Cap logic: "If round count < 5: re-dispatch implementer + all 5 reviewers; if ≥ 5: escalate with full unresolved-findings summary" (team-implement.md:151-153). Mirrored in `code-review/SKILL.md:177` ("capped at 5 rounds; at the cap, escalate"). Quality-loop diagram team-implement.md:167-176 ("Maximum 5 rounds. Each round is a complete re-review with fresh context"). Seed ledger: team-implement.md:91-92 `Test-architect → Mechanical gate → Implementer (per slice) → Review round 1`.

## Patterns Observed
- Behavior is prose+tables in agent/skill Markdown; deterministic logic pushed to `.mjs` with `*.test.ts` pins (e.g. supports-nesting + nested-agents.test.ts).
- Capability degradation idiom: detect deterministically, fail-closed/fail-open explicitly, fall back to inline path. Never a hard dependency on an optional capability.
- Severity is multi-vocabulary (Conventional Comments / security CRITICAL.. / verdict keywords) collapsed through ONE authoritative tier table; reconciliation always routes through `code-review/SKILL.md`.
- The orchestrator is the sole aggregator; reviewers are decoupled microservices returning verdict strings, never reading each other.

## Test Patterns
- Bun `bun test` (free static gate, `*.test.ts`) vs `bun run test:evals` (paid, `*.evals.ts`, needs `EVALS_ANTHROPIC_API_KEY`). `tests/code-reviewer.evals.ts` is the reviewer behavioral eval.
- Pure logic units (parseVersion/meetsMinimum) unit-tested at L1; agent behavior tested via LLM-judge evals. `docs/testing.md` is mandatory reading before adding any test (six-layer strategy, push checks as low/deterministic as possible).

## Reusable Components
- `skills/nested-agents/supports-nesting.mjs` — exported `parseVersion`, `meetsMinimum`, `MIN_VERSION` + CLI; the template for a Bash capability probe with parsed stdout/exit code.
- `skills/code-review/SKILL.md` — single source for tier table, consult guard, aggregation rules, Conventional Comments format.
- `skills/nested-agents/SKILL.md` — guardrail set for any nested dispatch (caps, depth, neutral claims, read-only).
- `hooks/pre-bash-guard.mjs` — the only Bash interception point; `DANGEROUS_PATTERNS` array is the extension seam for command gating.

## Constraints
- HARD: any new reviewer/reconciliation must emit Conventional-Comment findings + a recognized verdict keyword, and every finding must bin into exactly one Blocking/Major/Minor tier per `code-review/SKILL.md:152-156`.
- HARD: consult guard — never surface a Blocking/Major finding to the user; loop automatically; 5-round cap then escalate.
- HARD: nested dispatch obeys `nested-agents/SKILL.md` — optimization-not-dependency, ≤4 in flight, depth 2/5 (one more level max), read-only helpers, neutral falsifiable claims, no openQuestions from helpers, never write `docs/plans/`.
- SOFT: capability detection is fail-closed for nesting; Bash guard fails open. No runtime config substrate — conditional behavior precedent is capability detection, not config flags.
- SOFT: Runtime-vs-Development split — changes under `agents/`/`skills/`/`hooks/` are distributed and trigger version bump; registry.json + agents/ must stay name-synced.

## Open Questions (codebase-level, for design)
- Q4 asks where reconciliation "needs" to live; the codebase has two seams (in-reviewer skeptic pass vs orchestrator aggregate gate) but no existing cross-reviewer corroboration logic — which seam is intended is a design decision, not a codebase fact.
- Q11: no existing precedent for invoking a third-party review CLI; the nearest analogs (skeptic-pass sub-agent dispatch, supports-nesting probe) are structural, not literal external-tool integrations.

---

## File Map (from file-finder)

### Dispatch Locations and Reviewer Fan-Out
- `skills/team-implement/SKILL.md` (lines 137-153) — 5-reviewer parallel dispatch, dispatch timing, artifact paths; aggregate gate logic with severity-tier sorting and round-count capping
- `skills/team/SKILL.md` (lines 155-176, 291-320) — Phase table documenting IMPLEMENT agents; aggregate-gate collection and severity-tier processing with the consult guard rule

### Reviewer Agent Files
- `agents/code-reviewer.md` (1-117) — Hard-gate code reviewer with Bash/Agent tools, skeptic pass (76-103), verdict criteria (APPROVE/REQUEST CHANGES/COMMENT)
- `agents/security-reviewer.md` (1-164) — Hard-gate security reviewer with Bash/Agent tools, skeptic pass for CRITICAL/HIGH (98-129), verdict logic (PASS/FAIL)
- `agents/ux-reviewer.md` (1-118) — Auto-fix reviewer (non-hard-gate) with Bash, REQUEST CHANGES treated as Major-tier, working/broken/could-improve report
- `agents/verifier.md` (1-103) — Hard-gate mechanical verifier, runs format/lint/typecheck/build/test in speed order, PASS/FAIL
- `agents/technical-writer.md` (1-124) — Advisory reviewer (no blocking), documentation gap analysis, REQUIRED/RECOMMENDED classification

### Aggregate Gate & Severity Tiers
- `skills/code-review/SKILL.md` (81-183) — Authoritative severity-tier mapping (Blocking/Major/Minor-and-below), gate types by reviewer (HARD/AUTO-FIX/ADVISORY), consult guard (156-163), Conventional Comments format, verdict aggregation (165-182)

### Nested-Agent Guardrails & Skeptic Pass
- `skills/nested-agents/SKILL.md` (1-92) — Version gate for Agent-tool presence, graceful-degradation fallback (14-28), neutral-claim template (77-82), default-keep policy (84-91)
- `skills/nested-agents/supports-nesting.mjs` (1-64) — Deterministic version-floor check (MIN_VERSION = "2.1.172"), parseVersion/meetsMinimum, fail-closed gate, CLI contract for Bash

### Skill-Loading and Configuration
- `skills/team/registry.json` (1-35) — Agent inventory with phase mapping and hard-gate list (line 33: security-reviewer, verifier, code-reviewer)
- `.claude-plugin/plugin.json` (1-59) — Hook configuration pattern (PreToolUse, PostToolUse, PreCompact, SessionStart with command + timeout)
- `docs/architecture.md` (281-325, 577-625) — Model tiering, agent Tool frontmatter, nested-agent allowlist enforcement (603-604), env-var overrides like CLAUDE_CODE_SUBAGENT_MODEL (318)

### Implementation Details (Typed Failure Classes)
- `agents/implementer.md` (43-94) — Review-fix dispatch receiving typed failure classes (security, lint, typecheck, build, test, review, suggestion, ux); fix per class and re-run suite

### Agent Tool & Nested Dispatch Allowlist
- `tests/nested-agents.test.ts` (28, 62-85) — Allowlist enforcement tripwire testing exactly 4 agents with Agent tool

### Related Documentation & Testing
- `skills/progress-tracking/SKILL.md` (1-40) — Per-step TodoWrite convention
- `skills/agent-open-questions/SKILL.md` (1-150) — Open-questions envelope protocol (defines how orchestrator parses subagent responses)
- `evals/rubrics/code-reviewer.md` (1-20) — Rubric format for testing reviewer output

**Suggested reading order:** `code-review/SKILL.md` (143-182) → `team/SKILL.md` (291-320) → `team-implement/SKILL.md` (137-153) → reviewer agents (skeptic pass 76-129) → `nested-agents/SKILL.md` (21-44) → `architecture.md` (577-625) → `agents/*.md` frontmatter + `registry.json`.

**Notes from file-finder:**
- The aggregate gate in the orchestrator (`skills/team/SKILL.md`, not a separate skill) reads all 5 reviewer return values and sorts severity inline — no separate "aggregator" agent exists.
- The skeptic pass uses the `Agent` tool to spawn `general-purpose` helpers (not specialized sub-agents) — documented inline in the agent files.
- `Agent`-tool presence is the universal gate; Bash version check via `supports-nesting.mjs` is the deterministic floor.
- Bash tool available to all 5 reviewers; no hook-level restrictions beyond `pre-bash-guard.mjs` DANGEROUS_PATTERNS.
