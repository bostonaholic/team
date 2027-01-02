---
topic: multi-model-adversarial-review
date: 2026-06-25
phase: plan
---

# Plan: multi-model-adversarial-review

## Context

Add opt-in multi-model corroboration to the IMPLEMENT-phase `code-reviewer`
lane: when `.claude-plugin/plugin.json` names `externalReviewers`, the reviewer
shells out to those CLIs in parallel, reconciles their findings with its own,
and annotates corroboration — all without touching the severity-tier table or
the verdict the gate consumes. Per the approved structure
(`docs/plans/52-multi-model-adversarial-review/structure.md`), this lands in
three sequential slices: two inert deterministic `.mjs` units (probe,
reconciler) that ship behavior-neutral, then a prose contract in
`agents/code-reviewer.md` that wires them in. Both `.mjs` modules live under
`skills/code-review/` beside `SKILL.md`, mirroring how
`skills/nested-agents/supports-nesting.mjs` sits beside that skill's `SKILL.md`.
All deterministic logic is pinned at **L1 free `bun test`**; the slice-3 prose is
pinned by an **L2 static tripwire** (read `docs/testing.md` before any test).

## Slices

### Slice 1: Config-read + per-provider availability probe

**Acceptance tests** (from structure.md):
- `probe returns empty when externalReviewers absent, empty [], or non-array` —
  the config read degrades to today's behavior on missing/empty/wrong-type input.
- `probe reports only providers whose binary resolves` — a named provider is
  reported only when its binary is found and `--version` succeeds within timeout.
- `detection never enables an un-named provider` — a provider absent from config
  is never probed or reported (config enables, detection only gates).

**Steps:**

1. `.claude-plugin/plugin.json` — add one top-level key `"externalReviewers": []`
   (array of provider-name strings). Default value is the empty array, so absent
   behavior and empty-array behavior are identical to today. Do NOT add any other
   keys; this is the single config field (design Decision 3, Out of scope).
   `[sequential]` — must exist before the probe can read it.

2. `skills/code-review/external-reviewers.mjs` — new deterministic module,
   mirror `skills/nested-agents/supports-nesting.mjs` exactly (shebang, doc
   comment, named exports, side-effect-free import, `pathToFileURL` CLI guard,
   parseable stdout, 0/1 exit, fail-closed). `[sequential]` after step 1.
   Export these pure functions:
   - `KNOWN_PROVIDERS` — frozen array `["codex", "gemini", "cursor"]`. Single
     source of truth for the binary name per provider (provider name === binary
     name for these three).
   - `parseConfig(raw)` — accepts the parsed `plugin.json` object (or its
     `externalReviewers` value). Returns a deduped array of lowercased,
     trimmed provider-name strings that are members of `KNOWN_PROVIDERS`.
     Returns `[]` when the field is absent, `[]`, a non-array, or an array whose
     entries are not known-provider strings. Never throws — wrong-type input
     degrades to `[]` (design Edge: invalid input). This is the
     config-enables-detection-only boundary: a name not in `KNOWN_PROVIDERS` is
     dropped here so it can never be probed.
   - `probeProvider(name, { which, version, timeoutMs = 5000 })` — given a
     provider name and injected probe primitives (so the unit test mocks
     `which`/`version` instead of spawning real binaries), returns a boolean:
     true only when `which(name)` resolves to a path AND `version(name)` exits 0
     within `timeoutMs`. Any non-zero exit, throw, or timeout ⇒ false (skip).
     Fail-closed (design Decision 5; Edge: hang, unauthenticated-as-absent).
   - `availableReviewers(config, deps)` — composes `parseConfig` then
     `probeProvider` over each named provider; returns the subset that is both
     named and available. Pure given injected `deps`.
   - CLI entry (under the `import.meta.url === pathToFileURL(...)` guard): read
     `.claude-plugin/plugin.json` relative to `CLAUDE_PLUGIN_ROOT` (fall back to
     `process.cwd()`), run `availableReviewers` with real `which`/`--version`
     spawns (bounded ~5s), `process.stdout.write` the available provider names
     space- or newline-separated (empty string when none), and
     `process.exit(0)`. Exit non-zero only on its own internal error — an empty
     result is still exit 0 (the "behaves exactly as today" path). State the
     exact stdout token shape in the doc comment so slice 3 can parse it.

3. `tests/external-reviewers.test.ts` — new L1 unit pin, mirror
   `tests/nested-agents.test.ts` structure (import the named exports, `describe`
   per concern). `[sequential]` after step 2. Assert:
   - `parseConfig` returns `[]` for: missing field (`{}`), `[]`, a string,
     a number, `null`, and an array of unknown names (`["bogus"]`). (Edge: empty
     config / wrong type ⇒ degrade, never crash.)
   - `parseConfig` lowercases, trims, dedupes, and keeps only known providers
     (e.g. `[" Codex ", "codex", "gemini"]` ⇒ `["codex","gemini"]`).
   - `probeProvider` returns true only when both `which` resolves and `version`
     exits 0; returns false on missing binary, non-zero `version`, thrown error,
     and simulated timeout (inject a `version` that rejects/times out). (Edge:
     all-none-installed, hang, unauthenticated.)
   - `availableReviewers` never reports a provider absent from config even when
     its binary is installed (detection-only gating; inject a `which` that
     resolves every name and assert an un-named provider is still excluded).

**Verification:** Run `bun test tests/external-reviewers.test.ts` (and full
`bun test` to confirm no regressions). Then run
`node skills/code-review/external-reviewers.mjs` by hand against this repo
(no `externalReviewers` field present ⇒ empty stdout, exit 0) — provably
equivalent to today. Apply the `skills/engineering-standards/SKILL.md` checklist
to the new `.mjs`.

**Commit:** `feat(code-review): add externalReviewers config-read + availability probe`
(warrants an `[Unreleased]` CHANGELOG bullet at land time — runtime change; the
bump itself is a land-time concern, not a plan step.)

### Slice 2: Reconciliation / dedup `.mjs`

**Acceptance tests** (from structure.md):
- `same file:line, same claim across N models merges to one finding tagged
  corroborated by N models` — happy-path corroboration.
- `same file:line, different claim stays as separate findings` — dedup key
  requires file + line + claim to all match; differing claims are not falsely
  corroborated.
- `single-provider / single-model finding is annotated single-model — extra
  scrutiny and is never dropped` — default-keep; annotate, never auto-demote.

**Steps:**

1. `skills/code-review/reconcile-findings.mjs` — new deterministic module, same
   precedent shape as slice 1 (shebang, doc comment, named exports,
   side-effect-free import). Pure functions, no I/O, no agent wiring — ships
   inert. `[sequential]` (depends on nothing in slice 1; ordered after it per
   the structure). Export:
   - `dedupKey(finding)` — returns the canonical key string
     `${normalizePath(finding.file)}::${finding.line}::${normalizeClaim(finding.claim)}`.
   - `normalizePath(p)` — trim, convert backslashes to `/`, strip a leading
     `./`, collapse repeated slashes. No lowercasing (paths are
     case-sensitive). Deterministic and pure.
   - `normalizeClaim(c)` — trim, lowercase, collapse internal whitespace runs to
     a single space, strip trailing punctuation. This is the claim-equality
     normalization that decides corroboration vs. separate findings; keep it
     conservative so genuinely different claims never collide (design Edge:
     dedup ambiguity).
   - `reconcile(findingsByModel)` — input is a map/array of
     `{ model, findings: Finding[] }` where a `Finding` is
     `{ file, line, claim, tier, body? }` (tier carried through verbatim, never
     altered). Groups all findings across all models by `dedupKey`. For each
     group, emits ONE merged finding carrying: the original finding fields, the
     distinct set of models that raised it, and a `corroboration` count
     (= number of distinct models in the group). Returns the full merged list —
     **default-keep**: every input finding appears in exactly one output group;
     none is dropped (mirrors the skeptic pass default-keep).
   - `annotate(merged, totalModels)` — given the reconciled list and the count
     of models that actually ran this round, returns each finding with an
     `annotation` field: `corroborated by N models` when `corroboration >= 2`,
     else `single-model — extra scrutiny`. Annotation is additive metadata only;
     it never changes `tier` (design Decision 2). Single-model output is the
     default when only one model ran (the corroboration count is 1 ⇒ all findings
     are single-model — extra scrutiny).
   - No CLI entry is required for this module (slice 3 imports it via the agent's
     Bash node invocation OR the reconciliation is described in prose that calls
     it); still add the `pathToFileURL` guard for parity and a small CLI that
     reads a JSON findings blob from argv/stdin and prints the annotated list as
     JSON, so the agent can invoke it deterministically via Bash. State the exact
     stdin/stdout JSON shape in the doc comment.

2. `tests/reconcile-findings.test.ts` — new L1 unit pin. `[sequential]` after
   step 1. Assert:
   - Full-merge corroboration: three models each raise the same
     `{file, line, claim}` ⇒ `reconcile` returns one finding with
     `corroboration === 3` and `annotate` tags it `corroborated by 3 models`.
   - Same `file:line`, different `claim` ⇒ two separate output findings, each
     `corroboration === 1` (Edge: dedup ambiguity — not falsely corroborated).
     Add a sibling case proving `normalizeClaim` treats trivial whitespace/case
     differences as the same claim (so corroboration still fires through
     formatting noise) but a substantively different sentence stays separate.
   - Single-model: one provider present, a Claude-only finding ⇒ `annotate` tags
     it `single-model — extra scrutiny` and it is present in the output
     (default-keep — never dropped; Edge: one provider present).
   - `normalizePath` canonicalizes `./a/b.ts`, `a\\b.ts`, and `a//b.ts` to the
     same key so the same file reported with cosmetic path differences
     corroborates; differing real paths stay separate.

**Verification:** Run `bun test tests/reconcile-findings.test.ts` and full
`bun test` (slice 1 tests still green). The reconciler is importable and
exercised entirely by the unit suite — no behavioral path yet. Apply the
engineering-standards checklist.

**Commit:** `feat(code-review): add multi-model finding reconciliation with corroboration tagging`
(warrants an `[Unreleased]` CHANGELOG bullet at land time — runtime change.)

### Slice 3: Wire external reviewers into `code-reviewer` (behavior ships here)

**Acceptance tests** (from structure.md):
- `code-reviewer.md names the probe .mjs, the parallel Bash invocation of named
  providers, the reconciliation .mjs, and the degraded/skip fallback` — L2 static
  tripwire asserting the prose wiring exists (string presence, not behavior).
- `code-reviewer.md still contains the cross-reference string
  code-review/SKILL.md` — preserves the existing cross-reference tripwire in
  `tests/architecture.test.ts` / `tests/methodology.test.ts`.

**Steps:**

1. `agents/code-reviewer.md` — add a new `## External reviewer corroboration`
   section immediately AFTER the skeptic-pass section (after line 103, before
   `## Rules`). Do NOT edit lines 76–103 (the skeptic pass) or the
   `## Review Methodology` cross-reference to `skills/code-review/SKILL.md` —
   that string must stay present (L2 tripwire). `[sequential]`. The new prose
   must, in order:
   - State that corroboration is **opt-in and config-gated**: run the probe
     `node "${CLAUDE_PLUGIN_ROOT}/skills/code-review/external-reviewers.mjs"`
     via Bash to learn which named providers are installed. Empty output ⇒
     behave **exactly as today** (single-model review, same output format, no
     new errors/warnings — graceful degradation).
   - Instruct: for each available provider, invoke its CLI **in parallel** via
     Bash against the same `git diff` snapshot, holding it to the **same**
     fresh-context Conventional-Comments + verdict-keyword contract Team
     reviewers already emit (cross-reference `code-review/SKILL.md`). Name
     `codex` and `gemini` as the corroborating providers; mark `cursor` as
     **best-effort/degraded** — skipped if no documented headless invocation
     yields parseable Conventional-Comments output (design Decision 4).
   - Instruct: parse each provider's output; a provider whose output is not
     parseable Conventional-Comments (no verdict keyword) is **discarded as
     unparseable and logged degraded** for the round — it does not corroborate
     or block (Edge: non-conforming output; fail-loud in the report, not the
     gate). A missing / unauthenticated / hung CLI is skipped identically (the
     probe already excludes it).
   - Instruct: feed Claude's own findings plus each parsed provider's findings
     into `node "${CLAUDE_PLUGIN_ROOT}/skills/code-review/reconcile-findings.mjs"`
     (the slice-2 reconciler) to dedupe and tag corroboration. Do NOT
     re-implement dedup in prose — call the `.mjs`.
   - Instruct: fold the annotations into the **single** returned verdict. List
     uncorroborated findings under a new `### Single-model findings` section
     (alongside the existing `### Refuted by verification`), tagged
     `single-model — extra scrutiny`. State explicitly that corroboration is
     **annotation only**: it never re-tiers a finding and never changes the
     verdict keyword (design Decision 2; the tier table / consult guard at
     `code-review/SKILL.md:152–182` are untouched).
   - State the default-keep invariant: no finding is dropped on the basis of
     corroboration count.

2. `tests/external-reviewers.test.ts` — extend with an L2 static-tripwire
   `describe` block over `agents/code-reviewer.md` (use the `flat()` whitespace-
   collapse helper from `tests/helpers/text`, mirroring `nested-agents.test.ts`).
   `[sequential]` after step 1. Assert the agent body contains, as flattened
   substrings: `external-reviewers.mjs`; `reconcile-findings.mjs`; an
   indication of parallel Bash invocation of named providers (e.g. `parallel`
   near the provider invocation); `single-model — extra scrutiny`; a
   degraded/skip fallback phrase (e.g. `degrade`/`graceful`/`discarded as
   unparseable`); and that `code-review/SKILL.md` is still referenced. Keep
   these as string-presence checks — no behavioral assertions (those edge cases
   are already pinned by the slice-1 and slice-2 unit suites; the agent prose
   only routes to those pinned paths).

**Verification:** Run `bun test` — the new L2 tripwire is green, and the
pre-existing cross-reference tripwires in `tests/architecture.test.ts` /
`tests/methodology.test.ts` plus the SOFT-gate severity guard in
`tests/protocol.test.ts:459–471` all stay green because `code-review/SKILL.md`
is untouched. Manual demo: with no `externalReviewers` field, a review round is
byte-equivalent to today; with `"externalReviewers": ["codex"]` and `codex`
installed, a shared finding is tagged `corroborated by 2 models` and a
Claude-only finding `single-model — extra scrutiny`, with the verdict keyword
unchanged. Apply the engineering-standards checklist to the prose contract.

**Commit:** `feat(code-review): invoke external review CLIs in parallel and reconcile findings`
(warrants an `[Unreleased]` CHANGELOG bullet at land time — this is the
first user-visible slice.)

## Done Criteria

- All acceptance tests for every slice pass (`bun test` green).
- No regressions in existing tests — in particular the
  `tests/architecture.test.ts` / `tests/methodology.test.ts` cross-reference
  tripwires and the `tests/protocol.test.ts:459–471` SOFT-gate severity guard
  stay green (`code-review/SKILL.md` and its tier table at lines 152–182 are
  never edited).
- The `skills/team/registry.json` ↔ `agents/` inventory is unchanged (no new
  agent added).
- With `externalReviewers` absent or `[]`, `code-reviewer` output is
  byte-equivalent to today (graceful degradation, zero added cost).
- Corroboration is annotation-only: no finding is re-tiered, demoted, or dropped
  by corroboration count; the verdict the gate consumes is unchanged.
- `.claude-plugin/plugin.json` gains exactly one new field (`externalReviewers`)
  and no config framework.
