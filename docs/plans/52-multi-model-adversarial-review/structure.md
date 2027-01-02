---
topic: multi-model-adversarial-review
date: 2026-06-25
phase: structure
---

# Structure: multi-model-adversarial-review

## Slices

Ordered by integration safety, not user value, because the user-visible
behavior (multi-model corroboration in a review round) only exists once all
three slices land. Slices 1–2 are deterministic `.mjs` units that ship inert
(they change *no* behavior on their own and degrade to today). Slice 3 is the
prose contract that wires them into `code-reviewer` and is the first slice that
changes observable behavior. This ordering keeps the pipeline runnable after
every slice: landing slice 1 or 2 alone leaves `code-reviewer` byte-identical to
today, so a partial merge never breaks IMPLEMENT.

**Reviewer note (testing layer):** read `docs/testing.md` before writing any
test. All deterministic probe/dedup logic is pinned at **L1 free `bun test`
(`*.test.ts`)** — never the paid `*.evals.ts` layer (research Test Patterns;
`tests/nested-agents.test.ts` is the template). Slice 3's prose contract is
pinned by an **L2 static tripwire** (string-presence assertions over the agent
file), with an L6 behavioral eval noted as optional follow-up, not a slice gate.

**Runtime note:** every slice here touches `skills/` / `agents/` /
`.claude-plugin/` — these are **distributed runtime** changes, so a version bump
happens at land time (handled by the `version-bump` skill, not in any slice).
No new agent is added, so `skills/team/registry.json` ↔ `agents/` inventory is
**unchanged** across all slices.

### Slice 1: Config-read + per-provider availability probe
**Goal:** A deterministic `.mjs` reads the `externalReviewers` array from
`.claude-plugin/plugin.json` and reports which named providers are actually
installed; absent/empty/wrong-type config yields an empty result (today's
behavior), so nothing changes until a later slice consumes it.
**Layers touched:** `.claude-plugin/plugin.json` (add one field:
`externalReviewers`, array of provider names — Decision 3), new probe `.mjs`
under `skills/code-review/` (mirrors `skills/nested-agents/supports-nesting.mjs`
— parseable stdout, 0/1 exit, fail-closed; Patterns-to-follow + Decision 5).
**Tests (L1 `*.test.ts`):**
- `probe returns empty when externalReviewers absent, empty [], or non-array`
  (Edge: empty config / zero providers; Invalid input — wrong type ⇒ degrade,
  never crash).
- `probe reports only providers whose binary resolves` (mock `which` +
  `<binary> --version`; named-but-missing ⇒ skipped; ~5s timeout / non-zero exit
  / throw ⇒ skipped — Decision 5, Edge: all named none installed, CLI hangs,
  present-but-unauthenticated treated as absent).
- `detection never enables an un-named provider` (a provider absent from config
  is never probed or reported — Decision 5: config enables, detection only
  gates).
**Verification checkpoint:** `bun test` passes; running the probe by hand
against the current repo (no `externalReviewers` field) prints an empty result
and exits 0 — provably equivalent to today.
**Atomic commit message:** `feat(code-review): add externalReviewers config-read + availability probe`

### Slice 2: Reconciliation / dedup `.mjs`
**Goal:** A deterministic `.mjs` merges a set of per-model findings into one
list, tagging each with its corroboration count and never dropping a finding
(default-keep) — the novel logic the design flags as riskiest (Risks: "dedup key
and default-keep semantics are the riskiest new logic; pin them with a
`*.test.ts`").
**Layers touched:** new reconciliation `.mjs` under `skills/code-review/`
(dedup key `(normalized file path, line, normalized claim)`; corroboration-count
tagging; single-model annotation; default-keep). Pure function — no I/O, no agent
wiring yet, so it ships inert.
**Tests (L1 `*.test.ts`):**
- `same file:line, same claim across N models merges to one finding tagged
  corroborated by N models` (happy path of corroboration).
- `same file:line, different claim stays as separate findings`
  (Edge: dedup ambiguity — differing claims at one line are NOT falsely
  corroborated; key requires file+line+claim all match).
- `single-provider / single-model finding is annotated single-model — extra
  scrutiny and is never dropped` (Decision 2: annotate, never auto-demote;
  default-keep mirrors the skeptic pass — Edge: one provider present).
**Verification checkpoint:** `bun test` passes; the reconciler is importable and
exercised entirely by the unit suite (no behavioral path yet).
**Atomic commit message:** `feat(code-review): add multi-model finding reconciliation with corroboration tagging`

### Slice 3: Wire external reviewers into `code-reviewer` (behavior ships here)
**Goal:** When `externalReviewers` names available CLIs, `code-reviewer` invokes
each in parallel via Bash, holds them to the same Conventional-Comments +
verdict-keyword contract, reconciles their findings with its own via the slice-2
`.mjs`, folds corroboration annotations into its single returned verdict, and
degrades to exactly today's single-model behavior whenever the config is
absent/empty or a CLI is missing / unparseable / hung. This is the first slice a
user can demo.
**Layers touched:** `agents/code-reviewer.md` (prose contract only — extends the
existing skeptic-pass seam at lines 76–103; Decision 1). Adds an auditable
`### Single-model findings` section alongside the existing `### Refuted by
verification` (Patterns-to-follow: default-keep reconciliation). Cursor is
**best-effort/degraded** — skipped if no documented headless review invocation
yields parseable output (Decision 4, Risks: cursor non-interactivity).
**Verdict out is unchanged:** the tier table + consult guard at
`code-review/SKILL.md:152–182` are **not edited** (Out of scope); corroboration
is annotation only and never re-tiers a finding (Decision 2).
**Tests (L2 static tripwire `*.test.ts`):**
- `code-reviewer.md names the probe .mjs, the parallel Bash invocation of named
  providers, the reconciliation .mjs, and the degraded/skip fallback` (asserts
  the prose wiring exists — string presence, not behavior).
- `code-reviewer.md still contains the cross-reference string
  code-review/SKILL.md` (preserves the existing cross-reference tripwire in
  `tests/architecture.test.ts` / `tests/methodology.test.ts`; the SOFT-gate /
  severity-tier guard in `tests/protocol.test.ts:459–471` stays green because
  `code-review/SKILL.md` is untouched). The tier-table integrity is enforced by
  (a) not editing `code-review/SKILL.md:152–182` and (b) keeping this
  cross-reference string present — there is no verbatim-text pin to add.
- *Edge cases proven by reuse, not new L2 tests:* graceful degradation
  (absent/empty config, missing/hung/unauthenticated CLI, non-conforming output
  ⇒ discarded as unparseable + logged degraded) is exercised by the slice-1
  probe unit tests and slice-2 reconciler unit tests; the agent prose only
  routes to those already-pinned paths. The L2 tripwire confirms the prose names
  the degraded fallback so the routing is auditable.
**Verification checkpoint:** `bun test` passes (L2 tripwire green). Manual demo:
with no `externalReviewers` field, run a review round and confirm
`code-reviewer` output is byte-equivalent to today (graceful degradation); add
`"externalReviewers": ["codex"]` with `codex` installed and confirm a shared
finding is tagged `corroborated by 2 models` and a Claude-only finding is tagged
`single-model — extra scrutiny`, with the returned verdict keyword unchanged.
**Atomic commit message:** `feat(code-review): invoke external review CLIs in parallel and reconcile findings`

## Cross-slice concerns

- **`externalReviewers` config field** — defined in slice 1
  (`.claude-plugin/plugin.json`), read by slice 1's probe, consumed by slice 3's
  prose. This is the single new config field; the design forbids growing it into
  a config framework (Out of scope; Risks: keep it one narrow read).
- **The fresh-context output contract (Conventional Comments + verdict keyword)**
  is the contract every external CLI must honor (research Q5;
  `code-review/SKILL.md:27–110`). It is *fixed*; the per-provider invocation
  flags (`gemini`/`cursor` headless mode + output-format prompt) are the open
  question resolved against installed CLIs during slice 3 / implement (design
  Open questions).
- **The reconciliation `.mjs` interface** (input shape: per-model finding lists;
  output: annotated merged list) is defined in slice 2 and called by slice 3 —
  slice 3 must not re-implement dedup in prose.
- **Tier table / consult guard immutability** spans slices 1–3: no slice edits
  `code-review/SKILL.md:152–182`. The verdict `code-reviewer` returns flows into
  the existing aggregate gate unchanged (Decision 2; Out of scope).
- **Default annotation breadth** — the design defaults to annotating all tiers
  (not just Blocking/Major) and revisiting if it adds report noise (Open
  questions). Slice 2's reconciler tags every finding; slice 3 surfaces them.

## Out of structure

Restated from `design.md` `## Out of scope` so the planner does not pull these in:

- **`security-reviewer` multi-model corroboration** — change is confined to the
  bug-finding (code-review) lane only (Decision 1).
- **Changing the severity-tier table, consult guard, or aggregation rules**
  (`code-review/SKILL.md:152–182`) — corroboration is annotation-only; these stay
  byte-for-byte intact.
- **The standalone `/eng-design-doc-review` path** — only the IMPLEMENT review
  fan-out is affected.
- **A general plugin config system / new env vars / a config file beyond
  `plugin.json`** — exactly one field, one read.
- **Auto-installing or authenticating external CLIs** — the user provisions and
  authenticates `codex`/`gemini`/`cursor`; Team only detects and uses.
- **Demoting, re-tiering, or auto-resolving findings based on corroboration
  count** — annotation only (Decision 2).
- **Docs / CHANGELOG** — the `[Unreleased]` changelog bullet and version bump are
  handled at PR/land time by the changelog + `version-bump` skills, not a slice.
  Any `plugin.json`-field doc note (architecture.md) is optional and may be
  folded into slice 1's commit rather than carried as a separate slice.
