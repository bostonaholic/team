# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Team opens pull requests ready for review by default and moves the linked ticket to In review when the home PR is ready. [#581](https://github.com/bostonaholic/team/issues/581)

## [0.193.0] - 2026-11-21

### Changed

- **Cross-model reviews start no courier subagents.** The design gate and code review start each ready vendor CLI as a job in one foreground shell call, then read each job's output file. No courier subagent starts to run or relay a vendor CLI. [#580](https://github.com/bostonaholic/team/pull/580)
- **`structure-planner` writes the structure and the plan.** One `structure-planner` dispatch writes `7-structure.md` and `8-plan.md`, `/team-structure` now ends at the plan, and the `planner` agent is gone. **What this asks of you:** a copy of `agents/planner.md` in `.claude/agents/` for a model override no longer runs, and you can delete it. [#580](https://github.com/bostonaholic/team/pull/580)
- **Skill steps run inline unless a named keep-condition holds.** Step delegation now defines the keep-conditions, and a skill delegates a step only when one holds. The architecture docs name the condition that keeps each agent and each delegated step in its own context. [#580](https://github.com/bostonaholic/team/pull/580)
- **Team prompts state each rule in plain case.** Rules that used capitals or bold for emphasis keep their normative word, such as must, never, or do not, in plain case. Agent personas carry no praise adjectives. [#580](https://github.com/bostonaholic/team/pull/580)

## [0.192.0] - 2026-11-17

### Fixed

- **`/team-pr` marks a PR ready only after every check passes.** A failing check that branch protection does not require, such as codecov, now blocks `gh pr ready` instead of being skipped as optional. [#577](https://github.com/bostonaholic/team/pull/577)

## [0.191.0] - 2026-11-17

### Fixed

- **`discover-topic.sh` finds plan directories on Linux.** GNU `stat -f %m` prints filesystem info instead of failing, so every directory was skipped and phase commands found no topic. The script now tries GNU `stat -c %Y` first and falls back to BSD `stat -f %m`. [#574](https://github.com/bostonaholic/team/pull/574)

## [0.190.0] - 2026-11-16

### Changed

- **`/team fix` and `/team-fix` find the root cause and write a failing reproduction test before any fix.** `/team-fix` routes to `/team fix`, and the compressed pipeline is gone. The run adds a ROOT CAUSE phase after WORKTREE, then runs the full QRSPI pipeline to a draft PR. Each root link gets a test that fails before the fix, passes after it, and stays in the suite. A run never works or ships on the default branch: a failed worktree creation switches to the run's branch first, and `/team-pr` refuses to push from the default branch. **What this asks of you:** expect a full pipeline run from either command, even for a known cause. Finish or discard any in-flight `/team-fix` run before you upgrade. Start on a clean tree, in a repo with a project test runner that can run the reproduction; otherwise the run halts at ROOT CAUSE and names what is missing. [#573](https://github.com/bostonaholic/team/pull/573)

## [0.189.0] - 2026-11-15

### Added

- **Testing rules cover proving a coverage gap.** To claim a behavior is untested, delete the code that implements it and show the suite still passes. [#417](https://github.com/bostonaholic/team/pull/417)

## [0.188.0] - 2026-11-15

### Added

- **Testing rules cover claimed races.** A test that claims to prove a race drives each side on its own connection, and detects blocking with a timeout instead of reading the engine's lock table. [#416](https://github.com/bostonaholic/team/pull/416)

## [0.187.0] - 2026-11-15

### Changed

- **Research reports size their key findings to what was found.** The report no longer asks for exactly 3–5 key-finding bullets, matching the removal of fixed length caps from pipeline artifacts. [#488](https://github.com/bostonaholic/team/pull/488)

## [0.186.0] - 2026-11-15

### Fixed

- **`/team-implement` never implements on the default branch.** Run standalone, it stops when the checkout or a linked worktree is on the default branch, and offers in-place implementation only on another branch. **What this asks of you:** switch to a feature branch or worktree before running `/team-implement`. [#489](https://github.com/bostonaholic/team/pull/489)

## [0.185.0] - 2026-11-15

### Changed

- **`/team-question` keeps the ticket tracker read-only.** Standalone QUESTION may read a ticket's issue body but never moves, comments on, or edits the ticket. In a full `/team` run, the setup phase still owns the pickup move. [#496](https://github.com/bostonaholic/team/pull/496)

## [0.184.0] - 2026-11-15

### Changed

- **`/team-worktree` prefers the host's native worktree support.** It creates `.claude/worktrees/<branch>` through the host's worktree feature when one is offered, and falls back to `git worktree add` otherwise. [#497](https://github.com/bostonaholic/team/pull/497)

## [0.183.0] - 2026-11-15

### Fixed

- **The test architect checks the design's real edge-case sections.** Its gap check looked for a `## Edge cases` section the design template does not have, so happy-path-only slices passed unflagged. It now reads the edge cases listed under `## Desired end state` and `## Interface`. [#500](https://github.com/bostonaholic/team/pull/500)

## [0.182.2] - 2026-11-15

### Fixed

- **`/team` references point at the files that hold their rules.** Several references named files or sections that had been split or moved, or described retired migration steps. They now name the current files. [#501](https://github.com/bostonaholic/team/pull/501)

## [0.182.1] - 2026-11-15

### Changed

- **Implement and verify state their rules without all-caps emphasis.** "Write ALL … BEFORE" and the "Do NOT" lines now read as plain instructions, which current models follow without over-applying. The rules themselves are unchanged. [#502](https://github.com/bostonaholic/team/pull/502)

## [0.182.0] - 2026-11-15

### Changed

- **Documents are sized to the decision instead of capped at one page.** The writing standard told every document to keep to one page. It now says to include what the reader needs to decide or act, which matches the earlier removal of artifact length caps. A longer document still opens with a standalone summary. [#504](https://github.com/bostonaholic/team/pull/504)

## [0.181.0] - 2026-11-15

### Fixed

- **Team loads in OpenCode 2.x again.** OpenCode 2 rejected `opencode/team.js` at startup, so no Team command or skill appeared. The adapter now exports an OpenCode 2 plugin definition. Each skill is still a command, and each skill without `disable-model-invocation: true` is still a native skill. Arguments now reach the model as literal text: shell syntax such as `` !`printf example` `` no longer runs before the model call. OpenCode 1.x is no longer supported. **What this asks of you:** use OpenCode 2.0 or later, then restart OpenCode. [#572](https://github.com/bostonaholic/team/pull/572)

## [0.180.0] - 2026-11-15

### Changed

- **The PR phase and `/team-fix` Ship now state steps only, and `/team-migrate` is removed.** `/team-pr` and the `/team` PR phase list the steps: commit, update an existing `CHANGELOG.md` under `## [Unreleased]`, push, open a draft PR per repo, attach screenshots when the branch changes a UI, and refresh the body after every push. `/team-fix` Ship lists its commit, push, draft PR, and screenshot steps the same way. Both pass the facts, such as the why, check results, review status, and the ticket closing line. Team no longer carries PR body, commit message, or changelog style rules, or screenshot upload scripts, so the skills your agent has loaded shape that text. IMPLEMENT commits use the plan's slice subject. `/team-update` keeps its plan and release clone, and now points a harness without Team to `INSTALL.md`. **What this asks of you:** to install Team in a new harness, follow `INSTALL.md`. Restart every agent session after you update. [#570](https://github.com/bostonaholic/team/pull/570)

## [0.179.0] - 2026-11-13

### Fixed

- **PR bodies now link every PR number in full.** GitHub does not autolink a PR's own `#<n>` inside its body, so the bolded self row of a `## Stack` table rendered as plain text. The [`/team-pr` body template](https://github.com/bostonaholic/team/blob/main/skills/team-pr/references/03-pr-body-template.md) now writes each PR number as `[#<n>](<pr-url>)`. **What this asks of you:** nothing. [#569](https://github.com/bostonaholic/team/pull/569)

## [0.178.0] - 2026-11-13

### Fixed

- **Links in playbooks and references now resolve from the file that contains them.** 202 links and backticked paths in 50 files under `skills/` were written relative to the skill directory, so an agent that resolved them from the playbook or reference directory read a missing file and stopped the step. Every one now resolves from its own file, and each link-base header says so. The phase table and each dispatch step link the agent definition under the plugin's `agents/` directory, and the phase loop names the gate file for each gate, so agents no longer guess `skills/team/agents/<name>.md` or a gate filename. A new `.claude/scripts/check-links.mjs` check runs on every PR and fails when a link does not resolve. **What this asks of you:** restart every agent session after you update.

## [0.177.0] - 2026-11-13

### Changed

- **A stacked PR body now lists the whole stack.** `team-pr` adds a `## Stack` table of every PR in the stack, bottom to top, with this PR's row bold, when the PR's base is another open PR's head branch or another open PR builds on it. When the stack changes, the table is rewritten in every open PR of the stack.

## [0.176.0] - 2026-11-13

### Fixed

- **The cross-model `codex-review` and `agy-review` couriers now run the vendor command instead of refusing it.** `skills/team/references/cross-model-review.md` dispatched them as `Explore` agents, which are read-only and refused to run `external-review.mjs`, so every round fell back to an inline run. Couriers are now `general-purpose` agents on `haiku`, and the errand says running the pinned runner is the whole job. The errand also asked for a 660000 ms Bash timeout, above Claude Code's 600000 ms foreground maximum, so a slow vendor call was backgrounded and its output lost. The runner's `TIMEOUT_MS` drops from 600 s to 540 s and the courier asks for 600000 ms, so the runner's own timeout skip always prints first. The errand now also forbids an exit-code line after the stdout, which made replies malformed. `external-review.mjs` gains `AGY_PROMPT_CAP_BYTES` (48 KB): every logged agy call above that size ran out the full timeout with no review, so `run agy` now prints `skip: agy prompt is <n> bytes, over the 49152-byte agy cap` and starts nothing. codex keeps the 128 KB cap. **What this asks of you:** restart every agent session after you update.

## [0.175.0] - 2026-11-13

### Changed

- **CODE REVIEW no longer runs the test suite.** The implementer runs the tests while building, and CI reports failures. The `code-reviewer` judges each changed test against the testing rules, and APPROVE no longer needs a passing suite. The `verifier` runs format, lint, typecheck, and build only. **What this asks of you:** restart every agent session after you update, and rely on your CI for test results on the PR.

## [0.174.0] - 2026-11-11

### Changed

- **Both review phases now measure each round's change and pick one of three review depths before they dispatch a reviewer.** A new script, `skills/team-code-review/scripts/change-profile.mjs`, counts the changed lines, files, and areas of the pinned range. It also flags four risk classes: `config`, `multi-repo`, `removal`, and `sensitive-path`. A change of 20 lines or fewer in 3 files or fewer gets `light`. A change of 400 lines or fewer, 20 files or fewer, and 6 areas or fewer gets `standard`, which is the review you get today. Every larger change gets `deep`. Any risk class raises the depth one step, and `deep` stays `deep`. At `light`, `code-reviewer` makes no vendor CLI call. At `deep`, `code-reviewer` and `security-reviewer` each report a `Coverage:` line that names what they read. A report without that line retries once, and a second miss halts the phase with no record. Every reviewer still runs at every depth, and no verdict, severity, or fix-loop rule changes. Each `review-<n>.md` and `security-review-<n>.md` record gains a `## Depth` section with the script output, and the PASS hand-off states the depth. A script fault halts the phase before dispatch, and the round writes no record. Records from earlier versions have no `## Depth` and stay well-formed. **What this asks of you:** restart every agent session after you update, because a session can keep the agent definitions it loaded at start.

## [0.173.0] - 2026-11-05

### Changed

- **A reviewer retry now carries the failed return's line 1 labeled untrusted and fenced.** Status-return retries already did this. A `FAILED:` line can be shaped by the code under review, so `skills/team/references/15-host-dispatch.md` now applies the same rule to the review-loop retry. `docs/cross-host-portability.md` also drops its stale JSON-envelope wording and describes the status-line and report returns.

## [0.172.0] - 2026-11-04

### Changed

- **Each Team agent definition now states its own return in a `## Return` section, so the return shape holds on every dispatch without a dispatcher instruction.** The questioner, design-author, structure-planner, and planner return a status line (`DONE`, `BLOCKED`, or `FAILED`), then one absolute path per file written. Their JSON return blocks are gone. No Team consumer read those fields, but if a script of yours parses an agent's return, it must read the status line instead. `skills/team/references/15-host-dispatch.md` gains one failure-line recognizer and the routing steps: `BLOCKED` takes its stated route or halts, `FAILED` retries once and then halts, and a halt names each file a resume would count as done. Routing and saves use the agent's own text, after removing any frame, indent, or trailer lines the host added. A return that cannot be separated from those lines counts as a `FAILED` line, so it is never saved, retries once, and then halts. The seven agents without `Write` (`file-finder`, `researcher`, `code-reviewer`, `security-reviewer`, `technical-writer`, `ux-reviewer`, and `verifier`) return their template report in full, or one `FAILED:` line when they cannot finish, and write no findings file. RESEARCH and the review loops (`skills/team-code-review/references/02-execution.md`) never save a failure line; they retry only that agent once, then halt. `test-architect` returns a status line, then its gate report, and its scope-defect and authoring-gate stops become two `BLOCKED` forms routed to PLAN. Because `test-architect` commits nothing, each halt or stop after it names every uncommitted path, and `/team` moves back to PLAN only when none exists. The implementer's line 1 is `DONE`, `BLOCKED: <k> of <n> slices blocked`, or `FAILED`, followed by its completion report; in review-fix mode `DONE` carries one `fixed` line per finding, and a `blocker` line blocks the return whatever line 1 says. The per-slice progress block and the per-slice JSON in `skills/team/playbooks/implement.md` are gone. `skills/team/references/step-delegation.md` now says when a step stays inline: when its reads are no larger than its return. No current step changes class. **What this asks of you:** restart every agent session after you update, because a session can keep the agent definitions it loaded at start. When a halt names files, remove or finish each one before you re-invoke the command.

## [0.171.0] - 2026-10-29

### Changed

- **Every subagent Team starts now asks its host for a fresh context window, never a fork of the parent conversation.** `skills/team/references/step-delegation.md` gains a "Fresh context" section and new per-host cells, including a new row for Cursor and any unlisted host. The Antigravity, OpenCode, and Cursor rows ask for a fresh child, but Team cannot yet prove the child starts fresh there. `skills/team/references/model-selection.md` accepts `fork_context: false` when the Codex `spawn_agent` takes no `fork_turns`. A Codex build that takes neither argument stops at a named-agent dispatch and names that limit. A test now pins the resolver's spawn arguments. A host that can start only a forked child now counts as a host that cannot spawn. On such a host, or one with no spawn tool, RESEARCH stops with the artifact directory instead of running `file-finder` or `researcher` inline (`skills/team/references/15-host-dispatch.md`). Nested scouts and skeptics (`skills/team/references/agent-dispatch.md`), the design reviewer (`skills/team/references/08-design-review-gate-design.md`, `skills/team-design/SKILL.md`), and the `codex-review` and `agy-review` couriers (`skills/team/references/cross-model-review.md`) now link the rule. A `SendMessage` follow-up continues only that scout's own context. **What this asks of you:** nothing, unless your Codex build takes neither argument. Then Team stops at the first agent dispatch and names that limit. When RESEARCH stops for a fork-only or no-spawn host, rerun `/team-research docs/plans/<id>/` on a host that can spawn.

## [0.170.0] - 2026-10-29

### Changed

- **When a doc disagrees with the code, Team's agents now act on the code.** A new "Docs and code" section in `skills/team/references/execution.md` covers any prose about the code, such as `AGENTS.md`, `CLAUDE.md`, a README, a comment, or a design doc. The agent treats the code as current behavior and reports each conflict with the doc's `file:line` and what the code shows, so you can fix the stale doc. The 12 agents and the `/team` orchestrator already read that file before work. The step brief in `skills/team/references/step-delegation.md` now names it too, so the subagents that `/team-fix`, `/team-pr`, and `/team-implement` start for each step get the rule. **What this asks of you:** nothing. When an agent reports a conflict, fix the doc it names.

## [0.169.0] - 2026-10-22

### Added

- **`/team-update` updates Team in every harness that already has it.** It reads Claude Code, Codex, Antigravity, OpenCode, and Cursor, prints one ordered plan with the exact command for each step, and runs only after you confirm that plan. It updates installs that came from a release. It installs Team into no harness that lacks it, retires no skill copy, and does not touch the `bostonaholic/skills` plugin. A dev install from a local checkout is left alone and the plan names the checkout, so you can pull it and rerun `script/dev-install`. `/team-update` shares its harness detection and plan runner with `/team-migrate`, whose output does not change. **What this asks of you:** nothing. Run `/team-update` (`team:team-update` on Codex) when you want the latest release, then start a new session in each harness.

## [0.168.1] - 2026-10-21

### Changed

- **Team's skills and agents load about 25% fewer tokens.** The runtime Markdown under `skills/` and `agents/` drops from 485,020 to 361,262 bytes, about 121k to 90k tokens. Filler, rationale, and repeated rules are gone, and prose that described what a script already checks now gives only the command and what to do with each outcome. Every command, threshold, gate, template field, and authorization rule is kept. **What this asks of you:** nothing.

## [0.168.0] - 2026-10-21

### Changed

- **Security review is now its own phase, SECURITY REVIEW, with a new `/team-security-review` command.** The pipeline runs IMPLEMENT → CODE REVIEW → SECURITY REVIEW → PR. CODE REVIEW now runs four reviewers: code, docs, UX, and verifier. After CODE REVIEW passes, SECURITY REVIEW runs the security-reviewer alone over the whole branch and fixes CRITICAL and HIGH findings until none remain, with no round cap and no prompt. Each round writes `docs/plans/<id>/security-review-<n>.md`. MEDIUM and LOW findings go to the PR's `review-notes` comment with CODE REVIEW's Minor findings. A security fix commit moves HEAD, so the run goes back through CODE REVIEW once SECURITY REVIEW passes. The draft PR opens only when the newest review record and the newest security record both passed at the current HEAD. `/team-pr` reads both records, and it discloses a missing security record instead of refusing. A `/team` resume picks up at SECURITY REVIEW when CODE REVIEW has passed and no current passing security record exists. `/team-question` and `/team-implement` have shorter catalog descriptions to offset part of the new one. **What this asks of you:** after a standalone `/team-code-review`, run `/team-security-review docs/plans/<id>/` before `/team-pr`. When `/team-security-review` fixes a finding, it names `/team-code-review` as the next command. Start a new session after you upgrade so the command appears.
- **The security reviewer brief now sets only the pipeline contract, not a review method.** It keeps the input range, the intent, the rule that a finding in unchanged code needs the branch to make it newly reachable, read-only status, the report template, and the verdict: any CRITICAL or HIGH finding fails the round. It drops the review steps, the vulnerability checklist, and the per-severity example lists. The security-reviewer now chooses each finding's severity with its own judgment. Its skeptic pass on CRITICAL and HIGH findings stays. **What this asks of you:** nothing.

## [0.167.0] - 2026-10-21

### Changed

- **Code review is now its own phase, CODE REVIEW, with a new `/team-code-review` command.** The pipeline runs IMPLEMENT → CODE REVIEW → PR. IMPLEMENT now only builds: it writes the tests and commits the slices, and dispatches no reviewer. CODE REVIEW runs the five reviewers over the whole branch, from the merge-base to HEAD, and fixes Blocking and Major findings until none remain. Each round writes `docs/plans/<id>/review-<n>.md`, and a `/team` resume reads those records to pick up at the right phase. A resume enters CODE REVIEW only after every slice in `8-plan.md` has its commit in each repo it touches, so an interrupted build resumes at IMPLEMENT. The merge-base comes from `origin/<default>`, the ref each worktree is cut from, so a stale local default branch adds no upstream commits to the review. The implementer commits each fix round, and a record counts as current only while the tree is clean outside `docs/plans/`. `/team-code-review` refuses to start while the tree holds uncommitted changes outside `docs/plans/`, and names each path. After three failed rounds in a row, each fix round must reconsider its approach instead of patching the cited lines. The loop still has no round count cap. A code-reviewer finding on a defect older than the branch carries `issue (pre-existing)`, goes to the PR's `review-notes` comment, and does not force a fix. Findings name their bug class and list each instance, so one fix round covers the class. `/team-pr` takes the Minor findings from the newest review record, so they reach `review-notes` in a new session too. The implementer runs the project's static checks before it hands off to CODE REVIEW. **What this asks of you:** after a standalone `/team-implement`, run `/team-code-review docs/plans/<id>/` before `/team-pr`. Start a new session after you upgrade so the command appears.
- **The code reviewer brief now sets only the pipeline contract, not a review method.** It keeps the input range, the intent and done criteria, the locked-test rule (a finding whose only fix is to edit a locked acceptance test is non-blocking), the pre-existing evidence rule, the report shape, and the verdict. It drops the inspection checklist and the per-class severity rules for test, flaky-test, and comment findings. The code-reviewer now chooses each finding's severity with its own judgment, and the finding label sets the tier. **What this asks of you:** nothing.

## [0.166.0] - 2026-10-21

### Changed

- **Each gate script now exists once, under `skills/team/scripts/`, and every entry point calls that copy.** `/team-research` writes `5-research.md` with the orchestrator's `render-research.mjs`, `/team-design` records each round with `record-design-review.mjs`, and one `design-review-status.sh` answers "has this design passed review?" for `/team-design`, `/team-structure`, resume detection, and `discover-topic.sh`. A new `plan-id.sh` builds every `docs/plans/<id>` and is the only definition of the id pattern discovery uses; `/team`, `/team-fix`, `/team-implement`, and `/team-question` all call it rather than spelling the rule out. Where two copies disagreed, the stricter one won: a rerun of `/team-research` stops rather than overwriting a different `5-research.md`, a design-review round is never recorded without a `6-design.md`, and a new topic must be two to four kebab-case words in every entry point. **What this asks of you:** nothing.

## [0.165.0] - 2026-10-21

### Changed

- **IMPLEMENT's reviewer tree check now runs as a script.** `skills/team-implement/scripts/tree-check.sh` records `HEAD` and `git status` before the five-reviewer dispatch and compares them after it, printing each moved `HEAD` and changed path, so the orchestrator no longer holds and diffs the status output itself. Status is now read with `--no-renames`, so a reviewer rename names both paths. A tree check that cannot run halts the phase. **What this asks of you:** nothing.

## [0.164.0] - 2026-10-21

### Changed

- **`/team-pr` now runs scripts for its fixed checks instead of retyping commands.** Three scripts handle steps that always give the same result: one finds each repo's base branch and its unshipped commits, one lists the commits the changelog must cover since the last release, and one reads the screenshot manifest and writes the upload's entries file. The changelog wording, the screenshot captions, and the PR body still come from the agent. **What this asks of you:** nothing.

## [0.163.0] - 2026-10-21

### Changed

- **`/team` writes its own gate artifacts with scripts.** The environment preflight, the `5-research.md` envelope around the two research returns, each `design-review-<n>.md` record with its round number and verdict, and each `cross-model-notes.md` block now come from scripts under `skills/team/scripts/` rather than the orchestrator retyping commands and formats each run. The preflight's signing probe also no longer depends on a `timeout` command, which macOS lacks, so it stops reporting a false `FAILED OR HUNG` there. **What this asks of you:** nothing.

## [0.162.0] - 2026-10-21

### Changed

- **`/team-worktree` runs its worktree commands as tested scripts.** Detecting an existing worktree, creating each repo's worktree behind the containment check, sweeping leftover directories under `.claude/worktrees/`, and running a repo's `.teamteardown` now each call a script in `skills/team-worktree/scripts/` instead of command blocks the agent retyped. The teardown script enforces the 120-second per-command timeout itself and kills a hung command with its children. **What this asks of you:** nothing.

## [0.161.0] - 2026-10-21

### Changed

- **`/team-design` records each review round with a script.** `scripts/review-record.mjs` reports whether the latest `design-review-<n>.md` passed and which round comes next, then writes the round record: the verdict from the last verdict token in the report, the report verbatim, and any `### Cross-model disposition` section appended to `cross-model-notes.md` under its `> **Design round <n>**` label. The session no longer numbers rounds, parses the verdict, or blockquote-wraps the disposition by hand, so two runs on the same report write the same files. **What this asks of you:** nothing.

## [0.160.0] - 2026-10-21

### Changed

- **`/team-question` derives the artifact directory with a script.** `skills/team-question/scripts/prepare-plan-dir.sh` builds `<id>` from the chosen topic and an optional ticket, stamps today's date, creates `docs/plans/<id>/`, and reports whether the run is new, resumes at `2-questions.md`, or is already complete. It rejects a topic or ticket that downstream phases' discovery would skip, and refuses to dispatch over an orphaned `2-questions.md`. The same script confirms the stop condition after the questioner returns. **What this asks of you:** nothing.

## [0.159.0] - 2026-10-21

### Changed

- **`/team-research` assembles `5-research.md` with a script.** The new `scripts/assemble.mjs` copies the topic from `2-questions.md`, stamps the date, writes the untrusted-evidence authority line, and fences each return one backtick longer than its longest backtick run, so the envelope is identical on every run instead of retyped by the model. The model still writes the one synthesis line. **What this asks of you:** nothing.

## [0.158.0] - 2026-10-21

### Changed

- **`/team-fix` runs its branch gate as a bundled script.** The Worktree phase and the Ship re-check both run `skills/team-fix/scripts/branch-gate.sh` in place of a shell block the agent retyped. It prints `ok <branch>` or `on-default` exactly as before, now exits non-zero on `on-default`, and fails loud outside a git checkout instead of printing a bare `ok`. Ship's re-check now applies the same `origin/HEAD`, then `main`, then `master` rule as Worktree. **What this asks of you:** nothing.

## [0.157.0] - 2026-10-21

### Changed

- **`/team-structure` checks the design review with a script.** A bundled `check-design-review.sh` finds the highest-numbered `design-review-<n>.md`, reads its frontmatter verdict, and exits non-zero unless it is APPROVE or COMMENT, on the same rule discovery already applies. The agent no longer parses the review file by hand for an explicit path, so an unreviewed or rejected design is refused the same way on every run. **What this asks of you:** nothing.

## [0.156.0] - 2026-10-08

### Changed

- **Codex bundled defaults now name model classes.** The `opus`, `sonnet`, and `haiku` tiers map to the Codex classes `astra`, `sol`, and `luna`, and Team sends the newest model in each class from the running host's catalog that supports the agent effort. A new or retired Codex model no longer needs a Team release. A class override in `.team/config.json` resolves the same way, and a concrete catalog ID still pins one version. The run report now shows the configured class beside the model ID Team sent. **What this asks of you:** if you want the models Team sent before, pin the concrete ID from your Codex catalog in `.team/config.json`.

## [0.155.0] - 2026-10-08

### Changed

- **The PR ticket link now leads the PR body.** `/team-pr`, the `/team` PR gate, and `/team-fix` Ship render `Closes #<n>` (or a companion PR's `Part of` reference) as the first line of the body, above `## Summary`, instead of the last, so reviewers see the linked ticket without scrolling. Body refreshes keep it first. **What this asks of you:** nothing.

## [0.154.0] - 2026-10-07

### Fixed

- **IMPLEMENT now catches a reviewer that changes the tree** ([#535](https://github.com/bostonaholic/team/pull/535)). Claude Code ignores `permissionMode` for plugin subagents, so `permissionMode: plan` never held the five reviewers read-only, and each holds `Bash`. The orchestrator now records `HEAD` and `git status` before and after the reviewer dispatch, and any change is a Blocking finding the implementer resolves. The docs no longer claim plan mode enforces read-only. **What this asks of you:** nothing, unless your checks leave untracked files that aren't gitignored; a reviewer round now reports those as Blocking.

## [0.153.0] - 2026-10-07

### Changed

- **Skills hand each step to a fresh subagent.** `/team-fix` now runs Reproduce, Red, Green, Verify, and Ship each in its own subagent, and `/team-pr` does the same for input gathering, screenshots, the changelog, the PR body, screenshot upload, and review comments. The test gate in `/team` and `/team-implement` hands its suite and static-check run to a subagent and still decides the gate itself. The main session keeps only user questions, gate decisions, one-command steps, and the todo list, so long runs keep less noise in context. One shared rule covers Claude Code, Codex (`spawn_agent` with `fork_turns: "none"`), Antigravity, and OpenCode, and a host without subagents runs the step inline. **What this asks of you:** nothing.

## [0.152.0] - 2026-10-07

### Removed

- **Team no longer ships `/principle-fix-root-causes`** ([#533](https://github.com/bostonaholic/team/pull/533)). The `/team-fix` bug-fix playbook states the root-cause rule inline. **What this asks of you:** nothing, unless you invoked `/principle-fix-root-causes` directly; that command is gone.

## [0.151.0] - 2026-10-06

### Changed

- **Pipeline artifacts and agent returns no longer carry a length cap.** The file-finder (80/120 lines), researcher (100/140), and nested scout (80) returns, the assembled `5-research.md` (191/271), the design (~300 lines), the structure (~2 pages), the plan (under 300 lines), `1-task.md` (under 80 lines), and skeptic (10 lines) and helper (30 lines) replies now run as long as their content needs. Research no longer counts lines, retries an oversized return, or stops blocked on a second one. Concurrency limits, the 8–15 question range, and the cross-model byte limits stay. **What this asks of you:** nothing.

## [0.150.0] - 2026-10-06

### Added

- **`/team-migrate` moves a machine set up before 0.147.0 onto the native plugins.** It reads every harness on the machine (Claude Code, Codex, Antigravity, OpenCode, Cursor), prints one ordered plan that names each gap and the exact command that closes it, and runs only after you confirm that plan. It installs `bostonaholic/skills` first, so no moved skill goes missing. It removes the stale `bostonaholic-skills@bostonaholic` registration. It moves old-name copies such as `shipit` out of every directory an agent loads skills from, and moves bare copies that double a plugin, into a `-retired` folder beside that directory. Then it runs a full `script/dev-uninstall` from each checkout that installed Team, which also removes the pull hooks that reinstalled Team on every pull. Last, it installs Team from GitHub on Claude Code and Codex, and from a clean clone of the latest release on Antigravity, OpenCode, and Cursor. Those three get the collection as copies in their own skill folders, not through `npx skills`, which would put them in `~/.agents/skills` where Codex shows each one twice. It deletes no skill copy, never overwrites a retired copy, and a second run has nothing to do. `scripts/verify.sh` checks the result in every harness and lists what is left on disk. **What this asks of you:** if your setup predates 0.147.0, run `/team-migrate` once, confirm the plan, restart your agent sessions, and empty the `-retired` folders when you no longer need them.

## [0.149.0] - 2026-10-06

### Fixed

- The `/team` worktree teardown now removes worktrees that an earlier teardown left behind ([#512](https://github.com/bostonaholic/team/pull/512)). A session cannot remove its own worktree, and a host can park an archived session's worktree with a detached HEAD, so these piled up. Each teardown now removes every worktree and local branch in the repo whose PR merged, including a detached worktree and a squash merge. It also prunes worktree entries whose directory is gone, and it never forces a removal. It keeps a worktree that holds the current session, is in use, or is locked. It also keeps one with untracked or changed files or with commits past its merged PR, and prints why for each. **What this asks of you:** nothing, if `jq` is installed. Without `jq`, the sweep reports that it did not run, and the rest of teardown continues.

## [0.148.0] - 2026-10-06

### Removed

- The worktree teardown no longer has a step that deletes recorded temp paths. No step recorded any, and the folder it read them from was deleted before it ran, so it never removed anything.

## [0.147.0] - 2026-10-06

### Removed

- Team no longer ships 19 skills that are not part of its pipeline: `/agent-prompt`, `/audit-complexity`, `/audit-tests`, `/code-review`, `/eng-design-doc-review`, `/groom-backlog`, `/how`, `/no-comments`, `/paparazzi`, `/pr-cleanup`, `/pr-open-comments`, `/pr-rebase`, `/pr-screenshots`, `/pr-watch-as-author`, `/pr-watch-as-reviewer`, `/prove`, `/retro`, `/shipit`, and `/why`. Eighteen moved to [bostonaholic/skills](https://github.com/bostonaholic/skills), which installs without Team, under gerund names: for example `/shipit` is now `/landing-prs` and `/code-review` is now `/reviewing-code`. The README's "Skills that moved" table maps every name (docs: https://skills.bostonaholic.dev). The standalone `/pr-cleanup` command is retired; Team retains its internal pipeline cleanup. `/audit-complexity` moved with the features released in 0.142.0 and 0.144.0 unchanged, including `--coverage` and CRAP scoring. `/pr-watch-as-author` moved with the CI checks and CI fixes released in 0.146.0 unchanged, and `/pr-open-comments` with the 0.145.0 rule that leaves Team's review comments out of its triage. **What this asks of you:** if you use any of the 18 moved commands, update Team, then install the collection: `claude plugin marketplace add bostonaholic/skills` and `claude plugin install bostonaholic@skills` on Claude Code, `codex plugin marketplace add bostonaholic/skills` and `codex plugin add bostonaholic@skills` on Codex, or `npx skills@latest add bostonaholic/skills` elsewhere, and invoke each skill by its new name.

### Changed

- The pipeline runs as before without those skills. The reviewer agents and the design review gate read their briefs from Team itself, the PR phase uploads screenshots itself, and worktree teardown runs your `.teamteardown` itself. `/team-fix` and the design phase trace why deliberate-looking code exists with git history instead of calling `/why`, and the PR phase's final report tells you how to mark the PR ready instead of naming a watch command. **What this asks of you:** nothing.

## [0.146.0] - 2026-10-01

### Added

- `pr-watch-as-author` now reads the CI checks for the PR head on every poll. Each snapshot shows the head SHA, the pending, passing, and failing counts, and the failing and pending check names. Each new failure is reported once for that head, with a short excerpt of its GitHub Actions log. When you arm the watch with a CI fix phrase, it also pushes fixes for failures it can tie to a file the PR changes: at most 2 attempts per check and 3 fix commits per arming, through the push command your instructions name, or `git push` by default. It fixes only when your checkout is on the PR's head branch and the push command sends that branch to the same branch in the PR's head repository. The fix commit carries a fixed subject plus the head SHA and job ids, never check names or log text. It stops by name when a check still fails after its second attempt (`CI fix bound`). It also stops when a fix would edit a test, CI or check configuration, or a file outside the PR, or would add a skip, disable, or suppression marker or a new security-sensitive construct (`CI exclusion`). Without that phrase, it changes no file for a red check. Green CI does not stop the watch, and approval still ends with `Next: run /shipit when you want to land it.` **What this asks of you:** nothing for reports. To let the watch fix CI, say `watch and fix CI`, or `watch and fix comments and CI` to also fix review feedback. `watch and fix` alone still fixes review feedback only.

## [0.145.0] - 2026-10-01

### Changed

- **`/team-pr` posts review notes as a PR comment, not in the PR description.** A PR body with deferred findings and cross-model notes ran to about 14,500 characters, which buried the Summary and Merge risk. The body no longer has a `## Review notes` section. `/team-pr` posts one `review-notes` comment on the home PR with the Minor-and-below findings and the IMPLEMENT-round cross-model notes, and one `design-round-<n>` comment for each design round. Each body refresh posts only the comments that are missing, so a follow-up push adds no duplicates. `/pr-open-comments` leaves those comments out of its triage. A PR opened before this change keeps its `## Review notes` section on each body refresh.

## [0.144.0] - 2026-10-01

### Added

- `/audit-complexity` takes an optional `--coverage <file>`, a per-line coverage file you already have inside the repository. The report then gives each hot function its covered and missed lines and a CRAP (Change Risk Anti-Patterns) score, which grows when complex code runs untested. A new Change risk section ranks the riskiest functions first, and lists each function with no score and the reason. The summary adds combined and average CRAP, so you can compare one audit with a later one. Without the flag, the report says CRAP did not run and never assumes a coverage value. Every report now labels each cyclomatic complexity and CRAP value with a band, such as "moderate" or "high risk". A final Reading the numbers section explains the bands, lists general ways to lower complexity under one direction (find the 20 lines that replace the 200, as a figure of speech), and tells you to track trends across runs. A band never fails the audit. The audit never runs your tests. **What this asks of you:** nothing, unless you want CRAP scores. Then pass `--coverage` with a top-level-relative path to a coverage file that lists each coverable line with its hit count, and each line that did not run with a count of 0. The audit stops before it measures anything when the file lists no count of 0.

## [0.143.0] - 2026-10-01

### Changed

- **`researcher` returns up to 100 lines, or 140 in multi-repo mode.** At 15 research questions, the 60-line cap left about 3 lines per question, so returns hit the cap and paid a retry. The researcher cap rises from 60/100 lines to 100/140, and the assembled `5-research.md` ceiling moves from 151/231 lines to 191/271. The `file-finder` cap (80/120) and the nested scout cap (80) stay. The `design-author` now aims for ~300 lines instead of ~200, which holds the 230- and 261-line designs that recent reviews approved. **What this asks of you:** nothing.

## [0.142.0] - 2026-09-30

### Added

- `/audit-complexity` ranks where complexity concentrates in a codebase, or in a part you name. It requires a git repository. A script lists every tracked file in scope and counts its lines. Read-only analysts read each source file and count its imported modules and its writes to shared mutable state, and list up to 20 of those writes by line. They also measure each function's cyclomatic complexity, nesting depth, length, and parameters, with the line of every decision point, so you can recount any number. Files rank by their most complex function, then by size. Every file in scope shows up in the report: measured, set aside with a reason, or listed as not measured, such as a binary file. The result is `report.json` and `inventory.json` for agents plus a rendered `report.md` for people, in `docs/plans/<date>-audit-complexity/`. It edits no code. **What this asks of you:** nothing.

## [0.141.0] - 2026-09-30

### Added

- `/audit-tests` audits a whole test suite, or a part you name, against Team's test value bar. It sorts the tests by the production code they exercise, runs the suite once to find tests that already fail, and marks every test: retain, fix the assertion, consolidate into a stronger test, or delete. A delete or consolidate mark needs full evidence and an independent check that another test still catches the same bug; anything in doubt stays. It also names redundant test layers and production code that only tests use. The result is one report, `report.json` for agents plus a rendered `report.md` for people, in `docs/plans/<date>-audit-tests/`. It edits no code or test. **What this asks of you:** nothing. Run `/audit-tests` when you want to prune a suite, then act on the report one batch at a time.

## [0.140.0] - 2026-09-30

### Fixed

- `/agent-prompt` now prints its prompt inside a fenced `markdown` code block, so you see and copy the raw markdown instead of a rendered page. A file written with `--out` still holds the plain prompt, with no fence.

## [0.139.0] - 2026-09-29

### Changed

- Team now asks every test to earn its keep. Before, the test workflows rewarded more tests. Now structure, plan, the test-architect, the implementer, and the bug-fix pipeline check each new test against one shared value bar before writing it. The code-reviewer blocks an editable test that re-asserts source, duplicates stronger proof, cannot fail, or needs a test-only production hook, and it records the same flag on a locked acceptance test as a review note. Removing an existing test now needs a short evidence record in the commit body. A bug-fix `test:` commit records the command and the failing assertion from its Red run. `/prove`, `/pr-open-comments`, `/team-pr`, and `/shipit` stop treating a test count as proof. **What this asks of you:** expect fewer, stronger tests in Team runs, and expect review to flag low-value tests you add by hand.

## [0.138.0] - 2026-09-29

### Changed

- `/shipit` no longer versions your project. Team no longer ships a `version-bump` skill: versioning belongs to each project. Before merging, `/shipit` runs whatever step your project's agent instructions declare (for example, a version bump), and it reads the PR title at merge time, so a title that step sets lands as the commit subject. With no declared step, it just pushes, waits for CI, and merges. This also fixes `/shipit` stopping before merging in every project other than Team, because it ran a version check script that only exists in Team's own repository. **What this asks of you:** if you relied on `/shipit` to bump your version, add that step to your project's agent instructions (for example `AGENTS.md` or `CLAUDE.md`).

## [0.137.0] - 2026-09-28

### Fixed

- Code review is more consistent. The code-reviewer checks the siblings and conventions it was told to check. It verifies the history behind removed code with git instead of a tool it didn't have. It treats only a broken flow as a blocking UX problem. The security and docs reviewers' finding formats are mapped to the shared severity tiers. **What this asks of you:** nothing.

## [0.136.0] - 2026-09-28

### Fixed

- The security reviewer now consistently treats HIGH findings as a hard gate, alongside CRITICAL. Its opening instruction said only CRITICAL findings block shipping, which contradicted its own verdict rule, so a HIGH finding could be under-weighted. **What this asks of you:** nothing.

## [0.135.0] - 2026-09-29

### Changed

- **`/pr-verify` is now `/prove`, and it proves any claim, not just a PR's test plan.** Pass it claims in plain text, such as a behavior, a fact about the code, or the state of a file, or pass it a PR, and it proves each claim the same principled way. It restates the claim as something falsifiable and tries to disprove it with the strongest evidence it can reach: driving the change on its own surface first, then the project's checks, then a traced `file:line`, then file contents. It rates each claim PROVEN, PARTIAL, DISPROVEN, or UNPROVEN, with a confidence level. When a claim needs screenshots, a subsystem walkthrough, or design history, it calls `/paparazzi`, `/how`, or `/why` and judges what comes back. Other skills can call `/prove` too: the report's first line is always `Verdict: PROVEN`, `NEEDS ATTENTION`, or `DISPROVEN`. It still changes nothing, and it still runs code only on a tree you trust. With no argument it still proves the current branch's PR test plan, and the PR verdict still reads READY, NEEDS ATTENTION, or NOT READY. **What this asks of you:** invoke `/prove` where you used to invoke `/pr-verify`. The old name is gone with no alias and no longer resolves.

## [0.134.0] - 2026-09-28

### Added

- `/paparazzi` captures verified screenshots of an app. It shoots the screens, states, elements, and variants you name, viewport-sized, cropped to an element, or full page. Every frame uses one fixed browser setup: frozen animations, loaded fonts, a fixed viewport, scale, locale, and timezone, and masked volatile content. Every frame goes through mechanical gates (blank, oversized, error status) and then a visual check against its caption. The output is PNGs and a manifest. What the frames are for is up to you or the calling skill; it never commits, pushes, or edits a PR. **What this asks of you:** nothing. For browser capture it installs Playwright into `~/.cache/team-paparazzi` when your project lacks it, and falls back to an installed Google Chrome when the browser download fails.

## [0.133.0] - 2026-09-28

### Changed

- Engineering reviews and investigations now distinguish evidence from assumptions, prioritize high-risk behavior, compare type contracts with runtime values, and trace bad values to their source.

## [0.132.23] - 2026-09-25

### Changed

- `/pr-cleanup` is shorter to read. Its restated rules, repeated pitfalls, and background prose are gone, and the empty "Execution" reference file is deleted. It still verifies a merged PR by identity and containment before deleting anything, refuses protected and unsafe branch names, stops on a dirty tree, deletes remote branches only on an abandon request or your answer to its offer, and runs only the `.teamteardown` committed to the default branch. **What this asks of you:** nothing.

## [0.132.22] - 2026-09-25

### Changed

- `/shipit` is 26% shorter to read and lands a PR the same way. It still fires only on explicit ship intent, runs `version-bump` before pushing, waits for CI through the bounded settle, watch, and verify gate, rebases a branch that fell behind with `--force-with-lease`, squash-merges with the PR title as the commit subject, and runs `/pr-cleanup` only after a merge that landed. The removed text explained why the rules exist or repeated them. **What this asks of you:** nothing.

## [0.132.21] - 2026-09-25

### Changed

- `version-bump` is about a third shorter. The restated land-process overview, the runtime-vs-dev file list the gate script already decides, precedent commit hashes, a worked example, and rationale paragraphs are gone. Every guard stays: explicit land intent, the fail-closed invariant run and its exact-match verdicts, the six version strings, the changelog cut, the consistency assertion, and the title reset. **What this asks of you:** nothing.

## [0.132.20] - 2026-09-25

### Changed

- `/team` and the shared rules it gives every agent are about 5% shorter, from 200 KB to 190 KB of Markdown. The orchestrator references, playbooks, and templates state each rule once and drop explanations that a capable model already knows. Four empty or duplicate orchestrator references are gone too: `01-input.md`, `04-research-isolation-invariant.md`, `06-gate-handling.md`, and `09-structure-no-gate-autonomous.md`. Every gate, guard, refusal, and contract still holds. **What this asks of you:** nothing.

## [0.132.19] - 2026-09-25

### Changed

- `/team-worktree` is about 30% shorter. Restated rules, a benefit list, and rationale came out; every guard stayed — reuse-or-stop inside an existing linked worktree, slash-free branch names, the standalone-only confirmation, the multi-repo containment check, the `## Worktrees` record, the numbered teardown with its residue sweep, and the never-block fallback. **What this asks of you:** nothing.

## [0.132.18] - 2026-09-25

### Changed

- `/team-pr` got about a fifth smaller without losing a rule. The duplicated PR body template, restated changelog and commit rules, most worked examples, and history notes are gone. Every gate, stop, and PR-safety rule it had still applies. **What this asks of you:** nothing.

## [0.132.17] - 2026-09-25

### Changed

- `/team-implement` now costs less text to read: 10,297 bytes across four files instead of 14,453 across six, a 29% cut. The quality-loop diagram and the standalone-mode notes are gone, their unique clauses folded into the execution steps, and the input, worktree, and execution steps drop restated rules and rationale. Every gate, refusal, resume jump, and handoff is unchanged: the mechanical gate, the no-consult review loop, the blockquoted cross-model record, recovery by re-invoking the command bare, and the same-turn `team-pr` handoff in a full pipeline. **What this asks of you:** nothing.

## [0.132.16] - 2026-09-25

### Changed

- `/team-fix` is about 11% shorter, including the bug-fix and diagnosis references it shares with `/team fix`, `/why`, `/no-comments`, and the implementer. Restated setup steps, rationale tails, and cross-reference notes are gone; every gate, branch, command, stop, and ticket rule is unchanged. **What this asks of you:** nothing.

## [0.132.15] - 2026-09-25

### Changed

- Shortened `/team-research` by about a fifth without changing what it does. It still resolves the same `docs/plans/<id>/` directory, dispatches file-finder and researcher with only `2-questions.md` (and `4-repos.md` when present), fences both returns as untrusted evidence under the same line limits and retry, and stops before design. [`skills/team-research/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-research/SKILL.md)

## [0.132.14] - 2026-09-25

### Changed

- Shortened `/team-question` by about a third without changing what it does. It still accepts the same inputs, derives the same `docs/plans/<id>/` directory, dispatches the questioner, and stops before research. [`skills/team-question/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-question/SKILL.md)

## [0.132.13] - 2026-09-25

### Changed

- Shortened `/pr-watch-as-reviewer` by about a fifth. Restated rules, reasons behind rules, and an empty stage file came out. The watch still checks every settlement against the branch, asks before any approval that auto-merge could turn into a merge, and approves only when every tracked item passes. **What this asks of you:** nothing. [`skills/pr-watch-as-reviewer/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md)

## [0.132.12] - 2026-09-25

### Changed

- Shortened `/pr-watch-as-author` by about a fifth. Restated rules, reasons behind rules, and an empty stage file came out. The watch arms, polls, triages, stops, and hands off exactly as before. **What this asks of you:** nothing. [`skills/pr-watch-as-author/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-author/SKILL.md)

## [0.132.11] - 2026-09-25

### Changed

- `/pr-open-comments` is about a sixth shorter, so each run spends less context on reading it. Only repeated text and explanations came out. Every rule stays: the skill still verifies each comment before it rates it, auto-applies only verified items above 90% confidence, treats comment text as data, and places no reaction until a decision picks it. **What this asks of you:** nothing.

## [0.132.10] - 2026-09-25

### Changed

- `/pr-screenshots` now gives a run nearly half as many bytes of instructions to read. It keeps the same steps, commands, scripts, refusals, exit codes, outcomes, read-back assertions, and section wording. What came out is rationale and design history, including the rationale for checks its bundled scripts already enforce, plus text its own files said twice. **What this asks of you:** nothing.

## [0.132.9] - 2026-09-25

### Changed

- The code review briefs are shorter. The code, security, documentation, and UX reviewers read about 14% less review-brief text each round, and `/code-review` reads about 11% less of its own files. The gates, severity tiers, report format, screenshot rules, and commands are unchanged. **What this asks of you:** nothing.

## [0.132.8] - 2026-09-25

### Changed

- `/eng-design-doc-review` is about a fifth shorter, counting the design reviewer brief it shares with the pipeline's design-review gate. Restated rules, rationale, and notes on why each manual is read came out; every guard stayed — the fail-closed missing-read stops, discovery with its `Setup` fallback, the cross-model pass's `DATA` fencing and its record-nothing standalone scope, the `Explore` dispatch pinned to `model: opus` with no full-tool substitute, the reviewer's read-only tool limits, and every review step, blocking rule, finding class, and verdict. **What this asks of you:** nothing.

## [0.132.7] - 2026-09-25

### Changed

- Shortened `/team-design` by about a fifth without changing what it does. It still discovers the same `docs/plans/<id>/` directory, resumes at review when a design already exists, runs the cross-model pass and the adversarial review each round, records every verdict, re-drafts on REQUEST CHANGES with no round cap, and fails closed on a missing verdict. [`skills/team-design/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-design/SKILL.md)

## [0.132.6] - 2026-09-25

### Changed

- `groom-backlog` is about a sixth shorter. Rationale paragraphs, a worked domain example, citations of this repository's dev-only board scripts, and rules stated twice within the skill are gone. Every gate stays: one question per mutation class, a separate answer for each new issue and each closure, the plan file written before the question, the untrusted-input and shell-safety rules, the pre-image and pre-close re-reads, the Ready limit of 5, the `bug` refusal, and every tracker command. **What this asks of you:** nothing.

## [0.132.5] - 2026-09-25

### Changed

- `/retro` is shorter. Its instructions no longer carry rationale paragraphs or explanations of what its bundled scripts already enforce. Every approval question, refusal, write fence, untrusted-input rule, and host-specific fact is unchanged. **What this asks of you:** nothing.

## [0.132.4] - 2026-09-25

### Changed

- `/pr-verify` is about a fifth shorter. Restated rules and rationale came out; every guard stayed — the digits-only PR number, never running a command quoted in a PR body, test-plan items passed to helpers only as fenced data, the build/test trust boundary for PRs you did not author, no writes or pushes, at most 4 verifications in flight, and the mechanical READY / NEEDS ATTENTION / NOT READY verdict where one FAIL always wins. **What this asks of you:** nothing.

## [0.132.3] - 2026-09-25

### Changed

- `/why`'s own files are nearly a fifth shorter, with the same rules. Its closing rules file restated rules the entry file and other references already give, so it is gone. Its one unique rule — hand a failure being diagnosed to the bug-diagnosis reference — now sits in the skill's entry file. It still anchors the question in git and PR history and fans out one read-only investigator per evidence source. It still sorts every claim into a confidence tier and names every source it skipped. **What this asks of you:** nothing.

## [0.132.2] - 2026-09-25

### Changed

- `/how` is now almost a quarter shorter. Its separate rules file is gone; those rules now live in files every run already reads. It still states its reading of a vague question before exploring, fans large questions out to read-only explorers, cites `file:line`, and runs the same three critics in Critique mode. **What this asks of you:** nothing.

## [0.132.1] - 2026-09-25

### Changed

- `/agent-prompt` is about 34% shorter. The template's filled example, a paragraph that repeated the skill's elevation step, and sentences the skill said twice came out; every rule stayed — the one question when the target repo is ambiguous, the open question instead of a guessed reading, a source or `unknown` on every fact, elevation that keeps every command, path, and check, the output file as the only write, no secrets or untrusted text in the prompt, and no dispatch or execution. **What this asks of you:** nothing.

## [0.132.0] - 2026-09-25

### Fixed

- Fixed bundled scripts that exited silently with no output when run through a symlinked path such as macOS `/tmp`: `/retro`'s transcript resolver and `write-target.mjs`, `/pr-screenshots`' `splice.mjs`, and the nested sub-agent version check `supports-nesting.mjs`, which on such an install never reported `supported`, so pipeline agents always worked inline. They now run from any path. `/retro`'s tracker check also ran `gh repo view --repo`, a flag `gh repo view` does not have, so filing to GitHub issues never resolved; it now passes the repository as a positional argument.

## [0.131.2] - 2026-09-25

### Fixed

- Removed the leftover references to the runtime hooks that v0.131.0 removed. The version-bump check no longer treats a root `hooks/` directory as a runtime change, and the version-bump criteria, README, and versioning docs no longer mention hook behavior.

## [0.131.1] - 2026-09-24

### Fixed

- Fixed `version-bump` so its changelog step points to Team's current changelog rules. It used to point to a changelog skill that no longer exists, so an agent that followed the pointer found no file.

## [0.131.0] - 2026-09-24

### Removed

- **Runtime hooks are gone.** Team no longer ships or registers any runtime hooks: the `hooks/` tree (session recovery, compaction anchor, plugin-file validation, and the `.team/config.json` guard), the Claude Code `SessionStart`/`PreCompact`/`PostToolUse`/`UserPromptSubmit` registrations, the Codex `hooks/hooks.json` bindings, the Antigravity root `hooks.json`, and the OpenCode recovery, compaction, and write-validation adapters. Session recovery now lives entirely in the orchestrator's Setup step — any `/team-*` command resolves `docs/plans/<id>/` and rebuilds the ledger from artifact presence and frontmatter on entry — and `.team/config.json` is validated by the resolver at dispatch time instead of ahead of a prompt. Development hooks under `.claude/hooks/` and the clone-local Git pull hooks are unchanged. **What this asks of you:** nothing; the change arrives with your next plugin update.

## [0.130.0] - 2026-09-24

### Changed

- `/pr-rebase` is now a short procedure instead of 882 lines across thirteen files. It still discovers the base, rebases the current branch, resolves conflicts from both sides' intent, runs the project's checks before and after, and publishes with an explicit `--force-with-lease`. The baseline-classification table, per-run rebase logs, publisher detection, and stack restacking are gone — on a repository whose publishing belongs to a stack manager, run that tool after the rebase rather than the skill's push. **What this asks of you:** nothing on a plain git repository.

## [0.129.0] - 2026-09-22

### Changed

- Skill descriptions now put concise semantic use conditions first and omit redundant slash-command names, preserving more catalog context for routing.

## [0.128.0] - 2026-09-22

### Changed

- Skill descriptions now put invocation phrases first and use fewer catalog characters, so hosts retain each skill's trigger terms when they shorten the shared catalog.

## [0.127.0] - 2026-09-22

### Changed

- Team now requires authors to replace unexplained specialist terms with plain language or define them at first use. A term that controls an action or decision must define the action, allowed inputs or sources, and pass-or-fail condition. A link may add detail but cannot replace that definition.
- `version-bump` now ships in the shared skill catalog, and `shipit` runs it before pushing or merging. Codex and other plugin hosts now use the same context-aware land-time versioning procedure as Claude.

## [0.126.0] - 2026-09-21

### Changed

- Team now requires tests to derive expectations independently and blocks implementation review when a changed test only confirms its own setup, repeats production logic, or asserts a configured mock result.

### Fixed

- Pull-request feedback retrieval now includes top-level conversation comments, review-summary bodies, and inline review threads across `/pr-open-comments`, both PR watch skills, and `/why` without duplicate items.

## [0.125.0] - 2026-09-18

### Fixed

- Team no longer introduces a root `CHANGELOG.md` during the PR phase in repositories that do not already use one. Existing changelogs still receive user-facing entries, and an explicit request can still create one.

## [0.124.0] - 2026-09-17

### Fixed

- Retro preserves the full normalized session transcript, including long entries and early records, instead of applying per-entry, record-count, and total-size limits.

## [0.123.0] - 2026-09-17

### Changed

- Team PR descriptions now use project terms, observed verification evidence, and merge-risk classifications with concrete recovery steps.

## [0.122.0] - 2026-09-17

### Added

- **`/agent-prompt` composes an agent-optimized prompt for a task.** It reads a short task description plus an optional target repo or file set, records every fact with the path or command that shows it, marks anything it cannot verify as unknown, and emits the prompt — title and goal, repo and scope, why, ground truth, required changes, constraints, acceptance criteria, out of scope, and an evidence rule — to stdout or an optional output path. Before emitting, it applies concept elevation. Where several instructions share a purpose, it states one durable rule, and it never drops a fact, command, path, or check to gain length. The output is already optimized, so a later prompt improver is unnecessary. It produces text only: no dispatch, no execution. To admit it without raising Team's shared Codex catalog ceiling, nine over-long descriptions each dropped one redundant trigger phrase, so the catalog grows from 26 to 27 skills inside the existing footprint. **What this asks of you:** nothing.

## [0.121.0] - 2026-09-17

### Changed

- **`file-finder` returns up to 80 lines, or 120 in multi-repo mode.** The 40-line cap (60 multi-repo) truncated the file inventory on mid-sized repos, so relevant files never reached the researcher. The producer cap doubles, the nested `team:file-finder`/`Explore` scout caps rise from 40 to 80 to match, and the assembled `5-research.md` ceiling moves from 111/171 lines to 151/231. **What this asks of you:** nothing.

## [0.120.0] - 2026-09-16

### Changed

- **Writing guidance now removes incidentals from explanations.** Every comment, doc, and explanation an agent writes carries the point and its evidence only: background the reader did not ask for, the search or discovery account, restatement, and decision-irrelevant caveats all go. The rule lives in the writing standards as `Remove incidentals` and is wired through the comment, documentation, and explanation surfaces. **What this asks of you:** nothing.

## [0.119.0] - 2026-09-16

### Added

- **A sixth shared principle, `boil-the-ocean`, makes completeness part of the implement contract.** The marginal cost of completeness is near zero, so the implementer and the `team` orchestrator now read a rule set that forbids the partial solve: fix the cause, not the symptom; ship tests and docs, not just compiling code; return the finished product, not a plan to finish it. Completeness is scoped to the authorized work, so adjacent defects and unapproved features are still recorded rather than folded in. **What this asks of you:** nothing.

## [0.118.0] - 2026-09-15

### Added

- **`/retro` now reads an OpenCode session, not only Claude Code and Codex.** The transcript resolver gains OpenCode as a third host: it detects `OPENCODE=1`, opens the host's SQLite store read-only, and resolves the one childless session whose parts carry the run's cache-path marker. A duplicate marker fails as `ambiguous-session` rather than picking a session. **What this asks of you:** nothing.

## [0.117.0] - 2026-09-15

### Fixed

- **`pr-rebase` now stops instead of quietly dropping its strongest check when a local dev server holds the project's build lock.** A check that could not run because the project's own dev/build lock was held (for example a `next dev` server holding `.next`) was classified `UNKNOWN`, so the run published without the check that verifies the rebase. The run now stops and asks you to free the lock, or verifies that check before the rebase starts; `UNKNOWN` stays reserved for genuinely unavailable tooling. **What this asks of you:** stop the dev server before rebasing.

- **`pr-rebase` now reconciles a conflicted generated file to the smallest correct change.** A lockfile, `structure.sql`, or compiled asset that conflicts during the rebase is restored from the rebase's current copy and given only the direct change, or regenerated with the project's own frozen/consistent command, and the result is checked for a minimal diff. A non-frozen install that re-resolves unrelated entries is no longer the path. **What this asks of you:** nothing.

## [0.116.0] - 2026-09-15

### Fixed

- **A PR that changes what a user sees now always carries screenshots, whichever path opened it, and an uncertain call defaults to including them.** `/team-pr` decided the `## Screenshots` section from `ux-reviewer`'s capture manifest and treated a missing manifest as a non-UI change, so a standalone `/team-pr` or a `/team-fix` PR could ship a UI change with no screenshots. The ux-reviewer brief's UI-impact gate now counts any substantial interface change, including a backend, data, or configuration change that alters rendered output, and it captures when the impact is uncertain. `/team-pr` computes that gate from the full branch diff: when it holds and no captured manifest exists, it captures per the brief, then attaches through `/pr-screenshots`. Non-UI changes still omit the section, and a capture that cannot run still degrades to the note instead of blocking the PR. **What this asks of you:** nothing.

## [0.115.0] - 2026-09-15

### Added

- **Team's four runtime hooks now have bindings on Codex CLI, Antigravity CLI, and OpenCode, not only Claude Code.** `session-start-recover` and `pre-compact-anchor` run on Codex through stdout-envelope copies under `hooks/codex/`; `post-write-validate` runs on Codex against `apply_patch` writes and on OpenCode through a `tool.execute.after` adapter; the `.team/config.json` guard reuses the canonical hook on Codex and injects an advisory message at Antigravity `PreInvocation`; and OpenCode gets recovery and compaction context through the plugin's `experimental.chat.system.transform` and `experimental.session.compacting` callbacks. Codex registers through `hooks/hooks.json` via `.codex-plugin/plugin.json`, Antigravity through a root `hooks.json`. Antigravity has no public `SessionStart`, `PreCompact`, or blocking `PostToolUse`, and OpenCode has no prompt-block hook, so those cells are documented gaps rather than silent stubs. `docs/hooks-portability.md` is the hook × host matrix.

### Changed

- **`hooks/post-write-validate.mjs` validates hook syntax with a parse-only check instead of importing the file.** It no longer executes a written plugin file in the hook process; on Bun it parses through `Bun.Transpiler`, on Node through `node --check`. The plugin-file rules moved to a shared `hooks/lib/validate-plugin-file.mjs` used by the Claude, Codex, and OpenCode callers. **What this asks of you:** nothing.

## [0.114.0] - 2026-09-15

### Fixed

- Fixed the weekly `unslop` live-model eval failures. The writing standards now protect modal verbs and defer to a brief's terminal-verdict contract, so pipeline prose keeps `may`/`should` and design reviews end with their verdict instead of leading with it. The eval harness no longer fails on valid paraphrases, or on a note that quotes discarded evidence to mark it inert.

## [0.113.0] - 2026-09-15

### Added

- A `UserPromptSubmit` hook validates `.team/config.json` before a prompt is processed. When the file is present and invalid — unreadable, malformed JSON, or failing the schema — the prompt is blocked with exit 2 and the reason is shown; an absent file stays valid. The schema is shared with the model resolver, so the two cannot drift.

### Changed

- Local model-selection overrides now live in `.team/config.json` instead of `.team/models.json`. The resolver reads the new filename.

## [0.112.0] - 2026-09-15

### Changed

- **The `/reflect` skill is renamed to `/retro`.** Same procedure, same user-invoked-only guard, same bundled scripts; only the name changes. **What this asks of you:** invoke `/retro` where you used to invoke `/reflect`.

## [0.111.0] - 2026-09-15

### Changed

- **`/reflect` now classifies each finding as mechanical or a judgement call, and sends mechanical ones to a deterministic check instead of skill prose.** The tooling lens reads the repo's own check command first, so an existing check that sits unwired or silently broken is the finding rather than a second check beside it, and a repo with no guardrail at all is now a finding in its own right. **What this asks of you:** nothing.

## [0.110.0] - 2026-09-15

### Added

- Explicit model selections for body-loaded Codex and Antigravity agents, with optional `.team/models.json` overrides, validation against host capabilities, and separate requested/resolved model reporting. Claude agent frontmatter is unchanged.

## [0.109.0] - 2026-09-14

### Added

- **Both PR watch loops now stop and name the login when a third party comments on an unresolved thread the loop is driving.** A resolved thread is unaffected, and a deleted-account (`null`) commenter still counts as a third party. **What this asks of you:** nothing.

### Changed

- **A one-way-door dispute `pr-open-comments` cannot settle now returns to you as an option-G recommendation, instead of the decision method picking a side.** A two-way door keeps today's fast pick. **What this asks of you:** nothing.
- **`pr-watch-as-reviewer` now stops instead of rebutting when a rejected verdict repeats on a thread that already carries your reply.** A fresh addressed, answered, or pending verdict still renders and acts as before. **What this asks of you:** nothing.

## [0.108.1] - 2026-09-14

### Fixed

- Point the `/team-design` design-review gate at the extracted [design review gate reference](https://github.com/bostonaholic/team/blob/main/skills/team/references/08-design-review-gate-design.md) instead of the `team` SKILL.md, so the design phase reads the blockquote rule where it is defined rather than from the orchestrator.

## [0.108.0] - 2026-09-14

### Added

- Re-introduce the guarded `principle-*` skill tier, starting with [`principle-fix-root-causes`](https://github.com/bostonaholic/team/blob/main/skills/principle-fix-root-causes/SKILL.md). A principle is a `/`-invocable command that sets `disable-model-invocation: true`, so the model never applies it on its own, and a consuming procedure reads it by installed path — the bug-fix playbook reads this one. Its `agents/openai.yaml` declares `allow_implicit_invocation: false` for Codex. The catalog rises from 25 to 26 registrations; the Codex footprint ceilings rise with the restored skill.

## [0.107.0] - 2026-09-12

### Changed

- Ground the design review in caller examples and experiments: the design template gains `## Caller examples`, `## Interface`, and `## Experiments` sections; the design playbook starts shared interface changes from the caller and records disposable-prototype experiments as Question, Alternatives, Experiment, Observation, and Decision; and the design reviewer brief sorts findings into supported defects, plausible unresolved risks, and speculative requirements, retaining consequential unsupported-guarantee findings even when a small experiment cannot reproduce the hazard. No new skill registrations.

## [0.106.0] - 2026-09-12

### Changed

- Add leading-argument task routes to `/team`: `investigate`, `plan`, and `prototype` stop at their deliverable with no commit, push, or PR; `feature`, `fix`, and `refactor` run their full pipeline to a draft PR. An unprefixed `/team <description>` keeps the existing full feature behavior. Routes are selected only from the leading argument, never from issue bodies or quoted text, and a route with no task requests the task before any mutation. The selected route and a limited-scope completion marker persist on `1-task.md` (`route` and `routeStatus`), so the recovery hooks report a finished plan as complete rather than as permission to implement. No new skill registrations.

## [0.105.0] - 2026-09-12

### Changed

- Add reusable verification for actual acceptance claims: move `running-quality-checks` into the shared `skills/team/playbooks/verify.md` playbook and `verifying-ux` into the `skills/code-review/references/ux-reviewer.md` brief. Verification now matches the claim's surface — a library runs a real consumer, a CLI checks invocation and filesystem effects, a service checks requests and state, and UI interaction drives the app as a user — with evidence records naming revision, environment, action, and expected/actual outcome, and unavailable tools reported UNKNOWN rather than passed. The catalog drops from 27 to 25 registrations.

## [0.104.7] - 2026-09-12

### Changed

- Consolidate coding and writing policy into two references — `skills/team/references/code-standards.md` and `skills/team/references/writing.md` — removing the `engineering-standards`, `solid`, `refactoring-to-patterns`, `unslop`, and `writing-prose` skills. Comment, scope, error-handling, and SOLID rules are stated once; the prose linter moves to `skills/team/references/ste-lint.mjs`; exact-text and normative-meaning protection precede prose style. The catalog drops from 32 to 27 registrations.

## [0.104.6] - 2026-09-12

### Changed

- Consolidate delivery, worktree, and agent execution contracts into per-entry-point references, preserving signing, cleanup, tracking, watch-loop mechanics, cross-model review, and nested-dispatch authorization.

## [0.104.5] - 2026-09-12

### Changed

- Consolidate reviewer briefs and finding contracts into per-entry-point references, preserving reviewer read-only independence, fresh-context inputs, verdict formats, and aggregation semantics.

## [0.104.4] - 2026-09-12

### Changed

- Consolidate planning, implementation, and bug-fix procedures into playbooks, and test-quality policy into one reference, preserving acceptance-scope fences, Red gates, and bug-fix classification and commit rules.

## [0.104.3] - 2026-09-12

### Changed

- Consolidate Question, Research, and Design procedures into three playbooks with shared templates and a dependency checklist, preserving artifact schemas, research isolation, return limits, and the design-review gate.

## [0.104.2] - 2026-09-12

### Changed

- Consolidate shared principles into ordinary installed resources while preserving command scope, review gates, and evaluation inputs.

## [0.104.1] - 2026-09-12

### Changed

- Load artifact schemas and shell safety rules as explicit installed resources, with connected evaluation inputs.
- **The clone-local pull hooks now re-run `script/dev-install` for every harness, and install for every target rather than only `claude`.** A merge or rebase pull refreshes whichever harnesses that checkout installed, so a Codex-only install gets the same auto-refresh Claude had. Because the hooks serve the whole clone, only a full `script/dev-uninstall` removes them; a targeted one leaves them for the harnesses that remain. The hook file moves from `script/dev-install-claude-pull-hook` to `script/dev-install-pull-hook`. **What this asks of you:** nothing; re-running `script/dev-install` replaces the old hook.

## [0.104.0] - 2026-09-11

### Fixed

- **`file-finder` now fits the files it finds inside its output budget.** The 28-line cap was smaller than the report format it was paired with: the title, four category headings, blank separators, and two-line wrapped descriptions spent roughly twenty-one lines before the first extra finding, so a normal repo pushed the return over the cap, the single retry also overflowed, and the RESEARCH phase stopped blocked. The output format now emits a heading only for populated categories, writes no blank or separator lines, and holds exactly one finding per line, and the producer cap rises to 40 lines (60 in multi-repo mode). The nested `team:file-finder`/`Explore` scout caps in the `nested-agents` skill rise from 28 and 30 to 40 to match. The assembled `5-research.md` ceiling moves from 99/149 lines to 111/171. **What this asks of you:** nothing.

## [0.103.0] - 2026-09-10

### Added

- **Native OpenCode installation from a live Team checkout.** `script/dev-install opencode` registers canonical skills and file-reading commands; `script/dev-uninstall opencode` removes only that checkout's link. Aggregate lifecycle commands include OpenCode. Registration preserves native configuration and credentials. Full pipeline execution, reviewer isolation, and hooks remain unverified; OpenCode session `/reflect` is unsupported.

## [0.102.0] - 2026-09-10

### Changed

- **`/team` runs its full pipeline on Codex CLI and Antigravity CLI, not only on Claude Code.** The orchestrator previously dispatched each specialist through Claude Code's named-agent registry alone, so a Codex or Antigravity session loaded the `/team-*` commands but could not run a phase. It now dispatches each specialist from its portable `agents/<name>.md` definition, which any host that can spawn a subagent runs; a reviewer still never runs in the author's context. Worktree setup uses the host's native support where one exists and `git worktree add` otherwise. Claude Code's behavior is unchanged. **What this asks of you:** nothing.

## [0.101.0] - 2026-09-10

### Added

- **Team now applies the [`unslop`](https://github.com/bostonaholic/team/blob/main/skills/unslop/SKILL.md) methodology across every `/team` phase and all phase agents.** It removes common AI prose patterns while preserving meaning, schemas, quoted text, verdicts, and other protected content. Research helper output remains byte-identical inside untrusted-data fences. **What this asks of you:** nothing.

## [0.100.0] - 2026-09-10

### Changed

- **`/pr-open-comments`' punch-list menu drops from eight options to seven, and two of them stop reading as duplicates.** "Attach the screenshot they asked for" was a peer option, but A–G are response postures — apply, vary, answer, decline, defer, resolve as-is, clarify — and a screenshot request is one request *type* whose posture is A. The routing to `/pr-screenshots` moves into A's text, where it still fires when a reviewer asks for an image. Separately, C was labelled "Reply to clarify / answer", which read as G ("Needs clarification") even though the two run opposite directions: C is your answer to a question you understood, G is your question about an ask you did not. C is now "Reply with the answer", and only G is a Hard Rule 3 exclusion that can never auto-apply. A `STALE` or `INACCURATE` verdict now routes to C or D rather than to "a clarifying reply (C/G)" — both are verdicts you reached with evidence, so neither is a clarification ask. **What this asks of you:** nothing, unless you refer to these options by letter in your own notes; H is gone and C is renamed.

### Fixed

- **`/pr-open-comments` no longer reacts to a review comment before you have decided what to do about it.** Triage placed the 👍/👎 during verification, keyed to its own verdict, so an item that then landed on the punch list already carried a public signal — and when you read the same comment as invalid and declined it, the 👍 was already on GitHub and there is no honest way to take one back. The reaction now waits for the decision that picks it: an item the skill auto-applies above the 90% bar reacts 👍 as the change lands, and every presented item reports `Reaction: none yet` and states in its option menu which reaction each option would place, so choosing an action is choosing the signal it sends. Declining still reads as 👎 only when the decline rests on the claim not holding; a sound ask you are deferring on scope or priority gets no thumbs-down. `/pr-watch-as-author`, which delegates its triage here, inherits all of it — the fix matters more in an unattended loop, which would otherwise publish a verdict on every wake with nobody reading it. **What this asks of you:** nothing, though a punch list now shows one more line per item.

## [0.99.0] - 2026-09-10

### Changed

- **`/team` now uses high effort for full-pipeline coordination.** The design author and structure planner use extra-high effort because their artifacts determine later implementation work; all other model and effort assignments remain at their existing cost-based tiers.

## [0.98.0] - 2026-09-10

### Fixed

- **`script/dev-install claude` no longer replaces Claude Code's copy of the plugin with a symlink to your checkout.** The cache path carries the version, so the directory name was fixed at install time while its contents followed the checkout: on a branch that bumped the version, `claude plugin list` named the old release while Claude ran the new code. The install now follows the loop Claude Code documents for local plugins: stamp a `+claude.<timestamp>` cachebuster onto `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — the plugin cache is keyed on the version and `claude plugin update` copies nothing when it has not moved — refresh the marketplace, install, then restore the manifests and prune the copy the previous run left. `script/dev-uninstall claude` now sweeps the whole cache tree, including a symlink an install from before this change left behind. **What this asks of you:** the install is a copy now, so a skill you edit does not reach Claude Code until you re-run `script/dev-install claude`. The clone-local pull hooks already re-run it after a merge or rebase pull. Verified on 2026-09-10.

### Changed

- **Team takes up less room in the host's shared skills catalog.** Hosts render every installed skill — Team's, every other plugin's, and their own — into one list on a fixed budget. Codex caps that list at 8,000 characters, or 2% of the context window in tokens, and over the cap it shortens every skill's description, Team's and its neighbors' alike, then starts dropping skills off the list. Team ships 90 skills and cannot see who else is installed, so it cannot know whether it is the reason a catalog overflowed; what it can do is stop spending the pool on words that earn nothing. Thirteen descriptions listed three trigger phrases where two of them meant the same thing. The duplicates are gone: 11,344 description characters down to 10,975. Every skill keeps at least two distinct triggers plus its slash command, and no first sentence changed. **What this asks of you:** nothing. If a host warned that skill descriptions were shortened, Team is now a smaller part of that total, though the warning depends on everything else you have installed.

## [0.97.0] - 2026-09-10

### Fixed

- **`script/dev-install codex` now runs Codex's own plugin install instead of linking the checkout's whole `skills/` directory into `~/.agents/skills/team`.** That collection link made Codex read every Team skill as one nested standalone skill root, so with a plugin install also present each skill registered twice and the doubled catalog truncated every description to roughly a quarter of its length. It also kept Team out of any index that discovers skills through Codex's plugin install, so those indexes attributed every Team skill to Claude Code. The install now follows the loop Codex documents for local plugins: register the checkout as a marketplace, stamp a `+codex.<timestamp>` cachebuster onto the manifest version — the plugin cache is keyed on it — run `codex plugin add team@team-dev`, then restore the manifest and prune the copy the previous run left. The install is a copy, so re-run it after changing a skill. `script/dev-uninstall codex` removes the plugin, the marketplace entry, and the cache tree, and leaves no dangling link behind. **What this asks of you:** nothing — both scripts delete the old `~/.agents/skills/team` link for you, and refuse to touch that path if it holds anything they did not create. Verified against codex-cli 0.153.4.

- **Team's Codex plugin manifest now passes Codex's own plugin validator.** `.codex-plugin/plugin.json` was missing `author`, `interface.longDescription`, `interface.defaultPrompt`, and `interface.capabilities`, all of which `plugin-creator`'s `validate_plugin.py` requires. It reports nothing against Team now except the four skills that set `disable-model-invocation: true` — a key Claude Code needs and Codex's validator rejects. Codex's runtime does not enforce it, and Team already ships that host's own equivalent (`policy.allow_implicit_invocation: false` in each skill's `agents/openai.yaml`), so all four stay out of Codex's implicit catalog exactly as intended. **What this asks of you:** nothing.

- **`script/dev-install claude` now prunes the cached copies it used to leave behind.** The Claude Code cache path carries the plugin version, so every version ever installed from a checkout kept a full copy of the plugin — eighteen of them on the machine this was found on, alongside a stale symlink from an older dev install. The installer now keeps the version it just installed plus any other install Claude still reports, and removes the rest. A stale entry that is a symlink is unlinked, never followed. **What this asks of you:** nothing, though the first run after this change will report the copies it swept.

### Changed

- **The skills catalog now shows which skills use each skill and which skills it uses.** The separate relationship table is gone, so each entry shows both directions of every skill load. **What this asks of you:** nothing.

## [0.96.0] - 2026-09-08

### Added

- **A new [`decision-making`](https://github.com/bostonaholic/team/blob/main/skills/decision-making/SKILL.md) methodology matches decision rigor to reversibility and risk.** Two-way doors get a quick choice. One-way doors get a weighted comparison in which Reversibility and Risk receive the two largest weights and together exceed half the total. Design authoring, ADR drafting, technical design, slice planning, PR-comment triage, and backlog grooming load the method when viable options remain. It does not add a slash command.

## [0.95.0] - 2026-09-08

### Added

- **Added `/no-comments`, an explicit-only utility that sends source comments to a fresh, read-only reviewer before removing them.** It asks before replacing constraint comments with types, checks, tests, lint rules, or CI rules. The utility never commits or pushes.

## [0.94.0] - 2026-09-07

### Added

- **A new standalone utility, [`/pr-screenshots`](https://github.com/bostonaholic/team/blob/main/skills/pr-screenshots/SKILL.md), attaches local images to any pull request's body.** Until now the only way this plugin could put an image into a PR description was to run the whole QRSPI pipeline: the procedure lived inside `team-pr`, it fired only when `ux-reviewer` had written a capture manifest, and it took no PR number or URL, so a session that simply wanted screenshots on PR 1234 had no way to ask. The new skill takes a PR number or URL and a list of image paths with captions, uploads each file through GitHub's own attachment pipeline, and writes one `## Screenshots` section into the body — then reads the body back through GitHub's renderer and reports whether the images actually render. Open, draft, closed, and merged PRs are all in scope, private repositories included, and a run needs no browser, no second sign-in, and no pipeline artifacts. Every failure path still ends with an open PR and a visible note, and every entry is accounted for: one that landed a URL is listed with it, one that did not is listed under `Not uploaded:` with the failure class that stopped it, so a run where nothing uploads can never report an empty failure list beside a body claiming the images were only captured. The body edit is deliberately conservative: it models a closed set of markdown constructs and refuses any body carrying something outside that set — an unterminated HTML comment, a heading indented into a code block, a raw HTML tag anywhere on a line (a `<div>`, a `<table>`, a `<details>`, or a `<video>` in a list item or mid-sentence, not only at column zero), an image written as `<img>`, `![alt][ref]`, or a bare auto-embedded URL, and anything inside the Screenshots section that the skill did not write, prose included — leaving the body byte-identical and naming the reason, the line number, and the offending text, because a duplicate is recoverable and a deletion from a merged PR is not. "The skill did not write it" is decided by provenance rather than by shape: notes are rendered under a `> _note:_` marker a reviewer would not type, and a `**bold**` line counts as one of the skill's captions only where the renderer emits one, so a reviewer's own blockquote or bold warning under the heading refuses exactly as a bare sentence does. An escaped backslash buys no raw HTML past that refusal either — `\\<img …>` is an escaped backslash followed by a live tag, and GitHub renders it as a real image, so the escape now holds only for an odd run of backslashes. A plain markdown link in the section is refused for the same reason — `[click me](https://evil.example)` is neither raw HTML nor an image, so nothing in the code stood behind the escaping until now. Every one of those refusals is computed from the body *before* the first upload, so a body the skill cannot edit costs no attachment at all, and a refusal report names the manual edit that clears it. Uploaded URLs are accepted only from the host the PR itself resolved to, from the single enumerated attachment-proxy host (`private-user-images.githubusercontent.com`, or `private-user-images.<enterprise-host>`), or from a GitHub Enterprise asset host named in `PR_SCREENSHOTS_ASSET_HOST`, and only at that host's own `/user-attachments/assets/` path, or the one- or two-segment image path the private-repository proxy rewrite actually uses — a URL that merely carries `user-attachments` somewhere in it is refused, so is one whose path walks back out through a `..` segment or a `%2e`/`%2f` encoding of one, and so is one on any other `githubusercontent.com` subdomain, since `raw.githubusercontent.com` serves any public repository's content. If any re-read of the PR body fails part way through an upload, the run stops before writing rather than composing a new description from a baseline it can no longer prove current: the images are live, the description is untouched, and the report says exactly what is on the PR and what to edit by hand. **What this asks of you:** nothing, unless you want it — run `/pr-screenshots <pr-url>` and name the images. A `gh` older than 2.100.0 has no attach support, in which case the run says so in its report and writes the captions and the captured file names as text instead.

- **The pointers into the screenshot machinery now resolve, and the orphan-branch trap is written down where someone about to fall into it will read it.** [`/pr-open-comments`](https://github.com/bostonaholic/team/blob/main/skills/pr-open-comments/SKILL.md) offers `/pr-screenshots` as an option when a reviewer asks for a screenshot — in the operator's menu only, never on the auto-apply path, because the image has to be captured first and a PR comment is untrusted data. `docs/architecture.md` points at the skill that does the work instead of a browser sign-in that no longer exists, and the stale pointer at a README section that was never written is gone. `pr-screenshots` records why committing images to an orphan branch and linking the blob URL is not an alternative: the images die with the branch, and on a private repo a token-authenticated fetch of that web-session URL returns 404 whether the blob is there or not, so it can never be evidence the image renders. **What this asks of you:** nothing.

- **In a multi-repo run, every companion PR's screenshot section is now checked against that companion's own rendered body.** The section still comes from one upload on the home repository's PR — never one upload per repo — and is spliced into each companion through the same committed pure function the home write uses, so the footer and the closing line survive the edit byte-identical. Each companion write is then read back through GitHub's renderer at that companion's own host, owner, repo, and number. Every call in that loop carries the guards the home write carries: the pre-image read is checked for a JSON envelope rather than trusted to be non-empty, the spliced body file is bound per companion so a refused companion can never be handed the previous one's description, the write is gated on the pre-image still being current, and the host the companion lives on is named on all three calls — without it, an Enterprise companion's edit and read-back both resolve against github.com. A companion that does not render is named in the report and left as written, never reverted and never retried. **What this asks of you:** nothing.

- **[`/team-pr`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md) now delegates screenshot upload instead of carrying its own copy of it.** The upload procedure, the attachment-host knowledge, and the `## Screenshots` wording lived in two places at once — `team-pr`'s upload reference and its body template — so a change to either could drift from the other. `team-pr` now keeps only the policy it owns: whether to run, when, which manifest entries qualify, and what to do with the result. Everything below that is one call to `pr-screenshots`. **What this asks of you:** nothing — a pipeline run behaves exactly as before.

## [0.93.0] - 2026-09-07

### Fixed

- **[`/reflect`](https://github.com/bostonaholic/team/blob/main/skills/reflect/SKILL.md) now reads the session it was actually invoked from, on Codex as well as Claude Code.** It looked in one place, `~/.claude/projects/`, and understood one record format, so running it from Codex — including a Codex session inside Conductor — stopped at `no-match` before a single lens read anything. It now resolves the session through the id the host itself exported (`CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID`), which names the transcript file directly, and re-checks that file's own header before reading it. Codex rollouts under `${CODEX_HOME:-~/.codex}/sessions/` normalize into the same bounded records Claude Code transcripts always did: your prompts, the replies, and each tool call with its name and arguments, with the host's own injected preamble kept out of the user-turn count. **Conductor is not a separate case.** It runs Claude Code, Codex, Cursor Agent, or OpenCode in a worktree and the backend writes its own transcript, so a Conductor session resolves as whichever backend it runs — and its two other backends now fail as `unsupported-host` instead of resolving to something plausible. Where two agents' session variables are set in one process, which happens when one launches the other, the run cache path this run printed breaks the tie on evidence; where it settles nothing, the run stops at `ambiguous-host` rather than picking. Every existing safeguard is unchanged — stores are only read, searches return file names only, the record and byte ceilings still bound the stream, findings still paraphrase and cite a path or a turn index, and every skill edit and tracker issue still waits on your approval. What the transcript does not carry is now reported rather than filled in: unreadable records, truncated spans, a bounded read, and the earlier turns a forked Codex thread left in its parent's file. **What this asks of you:** nothing.

## [0.92.0] - 2026-09-07

### Changed

- **[`running-quality-checks`](https://github.com/bostonaholic/team/blob/main/skills/running-quality-checks/SKILL.md) now warns that two checks can poison each other.** The skill detected a project's checks and ordered them by speed, and said nothing about checks that interfere. Running a production build immediately before a dev-server-backed browser suite, in one sequential loop, left the shared build directory in a state the dev server did not recover from: two browser tests failed on assertions that looked exactly like real regressions — a form control that never appeared, page metadata with the wrong value — and clearing the build directory and running the suite alone returned it to green, twice. The skill now states the hazard, the mitigation (clear the build directory, run the browser suite alone, never beside another agent's dev server), and the stronger rule for baselines: a before/after comparison is valid only when both sides ran under the same isolation. That last one is the expensive case — the observed run was capturing a baseline for a rebase, so it nearly recorded a false red as the pre-change state, which would have reclassified a later regression as pre-existing. **What this asks of you:** nothing.

## [0.91.0] - 2026-09-07

### Changed

- **[`reviewing-designs`](https://github.com/bostonaholic/team/blob/main/skills/reviewing-designs/SKILL.md) now calibrates the bar to the class of change.** The brief held every design to one standard, so a design for a pure refactor — file moves plus reference updates, zero behavior change — took five review rounds. Rounds 1 and 2 found real defects; by round 3 the findings were defects in the review's own verification commands, and rounds 4 and 5 turned on one internal contradiction and then a wording nit. What made it converge was calibration typed into the review prompt by hand, which meant it depended on whoever was driving noticing the problem. It is in the brief now: a refactor design is legitimately thin on edge cases, concurrency, and authorization because the change adds no behavior there; blocking means acting on the design as written produces a wrong or incomplete result; `COMMENT` is the verdict for a design carrying only non-blocking observations; and a reviewer never manufactures a blocking finding to justify another round. The defects the first two rounds caught — a self-contradiction, a missing edit, a verification command that would reject a correct implementation — stay blocking under the new wording, whatever the class of change. **What this asks of you:** nothing. `/eng-design-doc-review` dispatches the same brief, so it calibrates the same way.

## [0.90.0] - 2026-09-07

### Changed

- **[`/pr-rebase`](https://github.com/bostonaholic/team/blob/main/skills/pr-rebase/SKILL.md)'s semantic sweep now also reads what the base branch *added*.** The sweep already covered a file this branch still cites after the base renamed or moved something. The mirror case is sharper and it went unhandled: the base creates a brand-new file citing paths this branch had moved, and it merges perfectly cleanly — not because the merge was smart, but because this branch never touched that file, so there was nothing to conflict. No marker, no stop, nothing in the conflicted-path list to review, and the new file lands on the default branch stale the day it was written. The sweep now enumerates the base's additions across the replayed range with `git diff --name-only --diff-filter=A`, reads each for the paths and symbols this branch moved, and stages the fixups into the replayed commit like any other resolution. **What this asks of you:** nothing.

## [0.89.0] - 2026-09-07

### Changed

- **The IMPLEMENT phase's mechanical gate now has an answer for a pure refactor.** The gate advanced only when every acceptance test failed with an assertion error, which is correct for a change that adds behavior and wrong for one whose stated contract is zero behavior change. There the acceptance tests already exist — they are the current suite — and their correct state throughout is green, so `test-architect` had nothing to write and writing tests for the mechanics of a file move would add tests the task never asked for. For that class the gate's polarity inverts: the `test-architect` dispatch is skipped with a recorded reason rather than silently, the suite and every static check are captured as a baseline **before** any file moves, and the gate becomes "the checks reproduce that baseline". Structural checks — a `grep` with an exact expected match count, a path that must no longer exist — carry the acceptance criteria the tests cannot express there. **What this asks of you:** nothing. A change that adds behavior runs the same red-tests gate as before.

## [0.88.0] - 2026-09-07

### Added

- **[`/team`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md) now names a ledger to fall back to when the host offers no TodoWrite.** The orchestrator's live ledger is TodoWrite, and the procedure said nothing about a host that lacks it, so a run improvised one — in an observed session, a file ledger invented on the spot in the artifact directory. The substitute is now named: `docs/plans/<id>/ledger.md`, the same items in the same order, rewritten in place, seeded once the leading WORKTREE phase creates the directory. It replaces TodoWrite rather than joining it, and the run reports which of the two it used. Because it is on disk, the review-round counts the aggregate gate tracks survive a restart there, which the session-scoped ledger's counts do not. **What this asks of you:** nothing. A host with TodoWrite behaves exactly as before.
- **A new methodology skill, [`pr-watch-mechanics`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-mechanics/SKILL.md), owns the bounded watch-loop mechanics that `pr-watch-as-author` and `pr-watch-as-reviewer` used to duplicate.** Both skills carried their own copy of the cycle timing, the soft cap, and the handoff to the scheduled watch job, so a change to one — such as the 3-cycle soft cap (~90 minutes) that hands off to the scheduled `~/dotfiles/bin/pr-watch.sh` launchd job — had to land twice and could drift. Each watch skill now loads `pr-watch-mechanics` and binds three slots: its poll command, its cycle-0 subject, and its handoff state. The three stop conditions that are loop mechanics rather than either skill's own action — a user interrupt, the soft cap, and 3 consecutive poll failures — are also defined once, there. The catalog grows from 85 to 86 skills. **What this asks of you:** nothing — both watch skills behave the same as before the extraction.

## [0.87.0] - 2026-09-04

### Fixed

- **[`/shipit`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md)'s CI watch no longer fails under zsh.** The land sequence captured the watch exit code into `status`, which zsh reserves as a read-only alias of `$?`, so the backgrounded watch reported failure on a fully green PR and the operator had to verify CI by hand. The capture now uses `WATCH_STATUS`. **What this asks of you:** nothing.

## [0.86.0] - 2026-09-04

### Changed

- **[`/pr-rebase`](https://github.com/bostonaholic/team/blob/main/skills/pr-rebase/SKILL.md) no longer holds the turn open while the project's checks run.** The skill runs the full check suite twice — once for the baseline before the rebase, once to compare after it — and it was the only long-wait skill in the plugin that did not cite `principle-non-blocking-waits`. It cites it now, and the step that captures the baseline says to spend that wait as one backgrounded call. A foreground wait gets killed at the harness ceiling, so on a repo whose checks run longer than that, the run used to lose its baseline instead of timing out. **What this asks of you:** nothing.
- **[`principle-evidence-over-assertion`](https://github.com/bostonaholic/team/blob/main/skills/principle-evidence-over-assertion/SKILL.md) now treats a version range as a claim, not as evidence.** To support a statement about what a dependency does, load the lowest version its range admits and call the API there. That boundary is where a removed constant or a missing symbol actually breaks, and neither the range nor a changelog shows it. Every skill and agent that applies the principle picks up the new rule. **What this asks of you:** nothing.

## [0.85.0] - 2026-09-04

### Added

- **A new principle skill, [`principle-subtract-before-you-add`](https://github.com/bostonaholic/team/blob/main/skills/principle-subtract-before-you-add/SKILL.md), sequences removal before construction.** Remove what a change replaces or leaves unused, then build on the smaller base; add no validator, guard, or option the design, plan, or tests do not demand; and simplify prompts and skills the same way. `engineering-standards`, `implementing-slices`, `refactoring-to-patterns`, and `authoring-designs` cite it, so the planner, implementer, code-reviewer, and design-author apply it where they add code, refactor, or draft a design. Removals stay inside the approved scope per `principle-scope-fence`. The catalog grows from 84 to 85 skills. **What this asks of you:** nothing.

## [0.84.0] - 2026-09-04

### Added

- **[`writing-prose`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md) now carries a document-level rule, not only sentence-level ones.** Every rule in the skill governed a sentence: the word caps, the substitutions, the delete list. None said where the point goes. The new `## One busy reader` rule comes from Kenneth Roman and Joel Raphaelson's *Writing That Works: How to Communicate Effectively in Business*, which is about memos and proposals — the same job a PR description does, for one busy reader making one decision with no time. Nine sub-rules in the style guide: lead with the recommendation, make the title say something, name the action and owner and date, cut the throat-clearing, write to a person, be specific, take a stand, keep it to one page, and read it aloud. A tenth self-lint item, **Buried point**, fails a draft whose recommendation is not in the first paragraph. **What this asks of you:** nothing. Design docs, PR bodies, and review comments the pipeline writes should open with the point instead of building to it.
- **[`/team-pr`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md) now holds the PR body to the prose bar.** The skill that writes the PR description was the one authoring surface that never loaded `writing-prose` — nine other surfaces did, including `git-commit`, `changelog`, and every design-doc skill. It loads it now and applies the new one-busy-reader rule, so `## Summary` opens with the recommendation or the observable outcome rather than a sentence describing the PR. **What this asks of you:** nothing.

## [0.83.0] - 2026-09-04

### Changed

- **Team skills now load concise routers instead of repeated instructions.** Shared topic discovery runs from one bundled helper. Repeated progress banners and principle paths are removed. Detailed procedures live in adjacent references. Skill-source budgets gate principles at 25 lines, methodology at 80 lines, entry points at 150 lines, and descriptions at 200 characters. Methodology descriptions use 150 characters. Every cross-skill load keeps the machine-readable `Call the Skill tool with <name>` form. Tests validate the required load names for each component. **What this asks of you:** nothing. Commands and behavior are unchanged.

## [0.82.0] - 2026-09-04

### Added

- **Clone-backed Claude installs now refresh after merge and rebase pulls.** Run `script/dev-install claude` once. Team keeps Claude Code pointed at the pulled version, and `script/dev-uninstall claude` removes only Team-owned hooks. A hooks surface Team does not own — an existing non-Team hook, or a `core.hooksPath` pointing outside the clone — is preserved, and the install completes anyway and tells you it skipped the refresh. **What this asks of you:** reinstall once to add the hooks.

### Changed

- **Pipeline artifacts are now numbered in phase order:** `1-task.md`, `2-questions.md`, `3-prd.md`, `4-repos.md`, `5-research.md`, `6-design.md`, `7-structure.md`, `8-plan.md`. A `docs/plans/<id>/` listing now reads in the order the pipeline produces the files, and the two conditional artifacts (`3-prd.md`, `4-repos.md`) hold fixed slots whether or not a run writes them. Review records keep their names: `design-review-<n>.md`, `cross-model-notes.md`, `cross-model-raw.md`, `review-<n>.md`. The unnumbered names are no longer recognized anywhere — the recovery hooks, the eight discovery blocks, and every agent prompt read only the numbered form. **What this asks of you:** a run started on an earlier version will not resume — rename its artifacts to the numbered form, or finish that run before upgrading.

## [0.81.0] - 2026-09-03

### Changed

- **The cross-model vendor couriers now run the vendor in the foreground and reply only after it exits, and a vendor that times out on two consecutive rounds sits out the rest of the run.** In the 0.80.0 design review 13 of 22 courier replies came back as commentary because the courier answered before its backgrounded command finished, and one vendor timed out on 13 of 14 rounds at ten minutes each. **What this asks of you:** nothing.
- **`/team`'s preflight now proves a commit can be signed** with a twenty-second scratch-repo probe, so a stalled signing agent is reported before the first slice commit instead of stopping the pipeline mid-run. **What this asks of you:** nothing.
- **Four procedural clarifications:** `/team-pr` ticks a `## Pre-merge` box for work the run completed and verified itself; `/team-fix` refuses to ride on a branch that is another open PR's head and isolates instead; `/pr-cleanup` leaves a worktree that Team did not create (a workspace manager's, or one made by hand) for that tool's own teardown; and the design-author derives every closed set — surfaces, class members, blast radii, inventories — by enumeration with the command recorded, which was the root of nine of fourteen REQUEST CHANGES rounds. **What this asks of you:** nothing.

## [0.80.0] - 2026-09-03

### Added

- **The design-review brief is now its own methodology skill, [`reviewing-designs`](https://github.com/bostonaholic/team/blob/main/skills/reviewing-designs/SKILL.md), and `/eng-design-doc-review` is the front door over it.** The brief used to live inside the entry point, which both pipeline orchestrators loaded as a building block — the same dual role `code-review` gave up in 0.75.0. The pipeline's DESIGN gate and `/eng-design-doc-review` now load `reviewing-designs`; the entry point keeps its discovery, dispatch, and completion steps. The catalog grows from 82 to 83 skills. **What this asks of you:** nothing — `/eng-design-doc-review` behaves as before.

### Changed

- **Six entry points now trigger only on stated intent: `/team`, `/team-implement`, `/team-pr`, `/team-worktree`, `/pr-open-comments`, and `/pr-watch-as-author`.** Each one commits, pushes, opens a PR, creates a branch, or moves a ticket, and each description now says so and names the phrases (or the pipeline advance) that invoke it, on the model `/team-fix` and `/shipit` already used. **What this asks of you:** say what you mean — "run the pipeline", "open the PR", "watch the PR" — rather than expecting a plain "fix this" or "the PR has comments" to start one of them.
- **Every rule Team states now reads without an exception clause.** The audit that followed 0.75.0 found sixty-nine "with one exception", "is exempt", "carve-out", and "stated deviation" clauses across the docs, skills, agents, and dev tooling. Each rule is restated so it holds as written: `security-reviewer` runs on `opus` because security review is complex work, with the never-override-to-Fable constraint moved to the override recipe; an agent may preload more than three methodology skills when a recorded reason says why; the guard class for side-effecting entry points is a predicate any author can re-derive; and the `--` terminator, working-tree, re-arm, and tracker-argv rules each state their own scope. Five build-time tripwires keep the clauses from coming back, including a sweep that fails the build on exception vocabulary in rule prose. **What this asks of you:** nothing — no runtime behavior changed.
- **A phase no longer pays for expensive reasoning it does not use, and the helpers an agent spawns no longer inherit its price.** An `Agent` call that passes no `model:` inherits the caller's model *and* effort. Measured over six weeks of local sessions: 1,140 of 1,297 spawns — 88% — named no model, so an opus agent that spawned ten helpers to locate files paid the opus rate ten times for grep work. Two changes, no phase agent's model tier among them. First, four effort levels drop: [`design-author`](https://github.com/bostonaholic/team/blob/main/agents/design-author.md) and [`structure-planner`](https://github.com/bostonaholic/team/blob/main/agents/structure-planner.md) from xhigh to high, [`researcher`](https://github.com/bostonaholic/team/blob/main/agents/researcher.md) from high to medium, and [`technical-writer`](https://github.com/bostonaholic/team/blob/main/agents/technical-writer.md) from medium to low. Every agent keeps the model it had. Second, the read-only helpers an agent spawns mid-task now carry an explicit tier: [`nested-agents`](https://github.com/bostonaholic/team/blob/main/skills/nested-agents/SKILL.md) states haiku for file location and grep sweeps, sonnet for tracing an unfamiliar subsystem and for skeptics checking one claim, and opus only after a cheaper helper returned inconclusive on the same errand — with xhigh ruled out for a helper answering one bounded question. The `Explore` fan-outs in [`how`](https://github.com/bostonaholic/team/blob/main/skills/how/SKILL.md) and [`why`](https://github.com/bostonaholic/team/blob/main/skills/why/SKILL.md) name `model: sonnet` rather than inheriting. Running against that, the two adversarial design-review dispatches now pin `model: opus` explicitly instead of inheriting it, so no cheaper default — a machine-wide setting, or an orchestrator following the new helper rule — can quietly weaken that gate. **What this asks of you:** nothing. Phase order, artifacts, model tiers, and every review gate are unchanged. A helper returns a shorter map than it used to; the agent that reads it still reasons at the same tier.

## [0.79.0] - 2026-09-02

### Changed

- **[`/pr-watch-as-reviewer`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md) now answers every reply instead of reading it and saying nothing.** The watch woke only when a thread was *resolved*, so an author who answered in prose and left the thread open — the ordinary way to push back on a review comment — got silence until the 24-hour timeout expired, after the skill had already judged that reply internally and thrown the judgement away. Every verdict now maps to exactly one visible action: a reply that meets the concern **resolves the thread**, one that does not draws a **rebuttal** naming the specific claim the branch does not bear out, and an inconclusive one writes nothing and keeps waiting. The writes go from two (approval, 👍/👎) to four (+ resolve, + rebuttal). Two rules keep the new resolve honest, because a reviewer that closes threads counting toward its own approval could otherwise clear its own gate: the approval condition reads the **verdict**, never `isResolved`, so a thread the skill closed and a thread the author closed are worth the same and both still need a verdict rendered against the branch; and resolving on a **pending** verdict is forbidden outright, since that is the one path that walks an unmet concern into an approval. An unresolved thread carrying a reply defaults to pending rather than inheriting the resolved-thread deference — there is no author assertion of doneness to defer to yet. The rebuttal exchange ends on the verdict, not on a round number, consistent with both review loops: one rebuttal answers one reply, so the author's own participation paces it, an author who stops replying draws no further rebuttals, and a dispute nobody settles rides to the cycle-48 timeout, which now reports it by name. The approval body discloses how many threads the approver resolved itself, and the completion report gained a write ledger that prints on every path — including an interrupt — because these are writes on someone else's pull request. **What this asks of you:** nothing at arm time, but the skill now speaks on your behalf inside the review conversation rather than only at the end of it, so a rebuttal it posts is one you own.

## [0.78.0] - 2026-09-02

### Fixed

- **`/shipit` no longer merges a PR whose CI never ran.** [`skills/shipit/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md) treated `gh pr checks --watch` exiting 0 as proof CI was green. That watch exits when nothing is pending *right now*, and two different states produce that: every check finished, and no check has started yet. An exit code cannot tell them apart. Immediately after the step 2 push — which is exactly when step 3 runs — GitHub takes seconds to attach the workflows to the head commit, so the watch could see a partial check set, call it done, and hand step 4 a green light on CI that had not started. Observed on [#295](https://github.com/bostonaholic/team/pull/295): the watch returned 0 while three of four checks were still pending, and only an out-of-band `mergeStateStatus` read (`UNSTABLE`) stopped the merge. Checks can also appear mid-run — a job gated on another job does not exist until that one finishes — so a settle alone does not close it. Step 3 is now **settle, watch, verify**: it settles inline until the check set registers (the sub-turn wait [`principle-non-blocking-waits`](https://github.com/bostonaholic/team/blob/main/skills/principle-non-blocking-waits/SKILL.md) names as its own exception), watches as before, and then takes the verdict from `mergeStateStatus`, which knows a check *suite* is still running even when every job it has created so far has passed. `CLEAN`/`HAS_HOOKS` merges; `UNSTABLE` re-watches exactly once and then stops; `BEHIND` routes to the rebase path; every other status stops with the status reported verbatim, so a state the skill does not name can never fall through to a merge. Pinned by L2 tripwires in [`tests/shipit-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/shipit-skill.test.ts) — the verify part sits between the watch and the merge and reads the aggregate there, the settle precedes the watch, and the acted-on status vocabulary is enumerated. **What this asks of you:** nothing, and one fewer way for an unattended land to merge something unverified.

## [0.77.0] - 2026-09-02

### Fixed

- **`/code-review` now emits the same report shape on every call.** The front door [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) named the report template — "the shape `reviewing-code`'s `## Report Format` pins" — but carried it only by reference, and stated the load of `reviewing-code` in a `## Methodology` section placed *after* the dispatch instruction. Nothing sequenced the load before the dispatch or the relay, so a session that read the skill top-to-bottom could dispatch a reviewer, relay its report, and never open the template it was told to match: the relayed shape was a per-call choice. The fallback dispatch made it worse — "a fresh read-only subagent instructed to follow `reviewing-code`" was the whole brief, with no output contract in it, so that reviewer returned whatever shape it invented. `## When Invoked Directly` is now three ordered steps — load `reviewing-code` and read `## Report Format` **first**, then dispatch (the `code-reviewer` agent, which preloads the methodology, or the built-in read-only `Explore` subagent with the same requirement written into its prompt), then relay — and the redundant `## Methodology` section is gone, since step 1 is that load. The front door drops from 53 lines to 31: it resolves the argument, dispatches, and relays, and states no rule the methodology owns. The rule for a report that arrives in the wrong shape went to [`reviewing-code`](https://github.com/bostonaholic/team/blob/main/skills/reviewing-code/SKILL.md)'s `## Report Format` instead of the front door, because it binds every surface that receives a report rather than the direct-invocation relay alone: a receiver passes a non-conforming report on as it arrived and names the deviation, never quietly reshaping it into a second place the shape gets decided. Pinned by L2 tripwires in [`tests/methodology.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/methodology.test.ts) — an ordering assertion that the format reference precedes the `code-reviewer` dispatch, a check that both dispatch paths bind to the format rather than the relay alone, and a single-source sweep that fails if the template's headings are ever restated on the front door. **What this asks of you:** nothing.

## [0.76.0] - 2026-09-02

### Fixed

- **Waiting no longer costs a turn per ten minutes.** Every wait in Team was a foreground `sleep`, and Claude Code kills a foreground Bash call at 600 seconds. So the watch skills chunked each ~31-minute cycle into three `sleep 600` calls plus a poll, `shipit` declared a 30-minute CI cap that could never apply (the watch died at ten minutes with exit 143, losing the watch rather than timing it out), and the `cross-model-review` courier polled a task the harness already reports on. Measured over five weeks of local sessions: 3,701 `sleep` calls, 292 hours, 167 of them killed at the ceiling. Each of the four sites now runs its wait as a single backgrounded call — the completion notification is the wake-up. A watch cycle costs one turn instead of four, and `shipit`'s stated cap is the one that binds. **What this asks of you:** nothing. Cycle counts, intervals, and every stop condition are unchanged.

### Added

- **[`principle-non-blocking-waits`](https://github.com/bostonaholic/team/blob/main/skills/principle-non-blocking-waits/SKILL.md) gives the rule one home.** A wait on anything outside the session — CI, a reviewer, a vendor CLI, a long job — is one backgrounded call, never foreground sleeps, and never a poll loop over a harness-tracked task. It states why (the turn is the cost, not the wall-clock), the fallback for a harness with no background execution, and the inline exception for waits shorter than a turn's overhead. Bounding stays with `principle-bounded-loops`. `pr-watch-as-author`, `pr-watch-as-reviewer`, `shipit`, and `cross-model-review` cite it instead of restating it. A forbidden-pattern sweep in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts) trips on any runtime doc, skill, or agent prompt that sizes a sleep into the 540-600s band — the signature of a wait chunked under the ceiling.

## [0.75.0] - 2026-09-02

### Added

- **Methodology skills now have no exception: none of them is user-invocable.** `code-review` was the single skill that broke the rule — a methodology four agents preload that was also a slash command. Its methodology moved into a new model-only skill, [`reviewing-code`](https://github.com/bostonaholic/team/blob/main/skills/reviewing-code/SKILL.md), and `code-review` became an ordinary entry point: a front door that resolves the diff, dispatches the `code-reviewer` agent, and prints the reviewer's report in full. It now carries `argument-hint` and `effort` like every other standalone utility, and is catalogued as one. The `code-reviewer`, `security-reviewer`, `ux-reviewer`, and `technical-writer` agents preload `reviewing-code` instead. The catalog grows from 81 to 82 skills. **What this asks of you:** nothing — `/code-review` behaves as before, and now accepts an optional diff target.
## [0.74.0] - 2026-09-01

### Fixed

- **`principle-bounded-loops` no longer reads as licence to invent a round cap for the review loops.** Its opening rule — every loop carries a declared cap — is absolute, and its accommodation for a loop that ends on a verdict was a soft trailing clause. An agent applying the principle to the IMPLEMENT review loop supplied the number the loop deliberately omits, and announced it was capping the loop at round six. The principle now states that a verdict terminal condition **is** the bound, that the missing count is the design rather than a gap for a reader to fill, and that Team's two review loops are that case: DESIGN ends on the reviewer's verdict, IMPLEMENT ends when no Blocking or Major finding is left. **What this asks of you:** nothing. The mechanical guard is widened to match: the forbidden-pattern sweep in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts) banned the historical five-valued wording, so a stated cap of six swept clean; it now trips on a round or revision cap at any count.

## [0.73.0] - 2026-09-01

### Fixed

- Corrected Codex explicit skill prompts to use `$<skill-name>`, which Codex 0.152.0 resolves. Reinstall Team in Codex to refresh the skill catalog.

## [0.72.0] - 2026-09-01

### Added

- **Every skill now ships a Codex host manifest, so Codex names it properly instead of guessing.** Without `agents/openai.yaml` Codex falls back to the directory name and a truncated `description:`; each skill now declares its own display name, a short imperative description, and the `Use $team:<name> to …` prompt Codex offers. **What this asks of you:** reinstall on Codex to pick up the new catalog entries.
- **The three user-invoked-only skills now restate that guard where Codex can read it.** `/pr-rebase`, `/pr-watch-as-reviewer`, and `/reflect` each rewrite something that cannot be undone — published history, an approval that can trigger a merge, your `SKILL.md` files and public issues — so their manifests declare `allow_implicit_invocation: false`, matching the `disable-model-invocation: true` they already carried for Claude Code. **What this asks of you:** nothing.

## [0.71.0] - 2026-09-01

### Changed

- **`/pr-rebase` no longer has to re-run a check whose baseline is `UNKNOWN`.** Such a check maps to `UNKNOWN` in the verification table whatever it returns, so re-running it produces no evidence either way — it may now be skipped, and it is reported `UNKNOWN` in the table regardless. **What this asks of you:** nothing.

## [0.70.0] - 2026-09-01

### Changed

- **`/pr-rebase` now sweeps every rebase stop for semantic coupling git cannot see.** A file that merges clean can still cite something the base renamed or moved — the breakage only surfaces at verification, or after the push. The skill now instructs a sweep of the commit's own files at each stop, folds the fixups into the replayed commit beside the conflict resolutions, and records each in the rebase log with the base change that forced it. **What this asks of you:** nothing.

## [0.69.0] - 2026-09-01

### Changed

- **The changelog methodology now names the rebase-conflict resolution: keep both sides.** When a branch's `[Unreleased]` entries collide with dated sections the base added, the branch's entries stay under `[Unreleased]`, above the base's newest dated section, and every dated section from the base survives untouched — positional, not either/or. **What this asks of you:** nothing.

## [0.68.0] - 2026-09-01

### Added

- **Two standalone investigation utilities answer the questions every change starts with: `/how` (how does this work?) and `/why` (why is it this way?).** [`how`](https://github.com/bostonaholic/team/blob/main/skills/how/SKILL.md) explains a subsystem at onboarding depth — simple questions traced inline, complex ones fanned out to 2–4 read-only `Explore` subagents and synthesized into an overview, flow, file map, and gotchas, with an optional fresh-context critique mode (three architectural lenses, findings rated structural / concern / observation, judged Act on / Consider / Noted / Dismissed). [`why`](https://github.com/bostonaholic/team/blob/main/skills/why/SKILL.md) recovers design rationale from the historical record — a git code anchor, one read-only investigator per available evidence source (git and `gh` always; tracker, docs, chat, observability, error tracking, and analytics when an MCP serves them), and a synthesis where every claim sits in a confidence tier (Direct / Supported / Inferred / Speculative / Unknown), causal claims carry citations, and a Sources Consulted map names every source searched, empty, or skipped. Both are read-only and write nothing. The pipeline consults them where rationale matters: [`team-fix`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) and [`code-review`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) load `why` before changing or judging deliberate-looking behavior, and [`systematic-debugging`](https://github.com/bostonaholic/team/blob/main/skills/systematic-debugging/SKILL.md) and [`authoring-designs`](https://github.com/bostonaholic/team/blob/main/skills/authoring-designs/SKILL.md) cite it and its companion. Pinned by L2 tripwires in [`tests/why-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/why-skill.test.ts) and [`tests/how-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/how-skill.test.ts). The catalog grows from 79 to 81 skills. **What this asks of you:** nothing — two new slash commands are available; no existing behavior changes.

## [0.67.0] - 2026-09-01

### Fixed

- **`/pr-rebase` step 0 no longer errors resolving the base repository.** The documented probe requested a `baseRepository` field that `gh pr view` does not expose, so the command failed on every run. A pull request lives in its base repository, so the step now uses the repository already resolved in step 0 — same fork-aware remote matching, one fewer network call, and the probe actually works. **What this asks of you:** nothing.

## [0.66.0] - 2026-09-01

### Changed

- **The `principle-` prefix is now a claim, and four skills moved to keep it honest.** The prefix means one cross-cutting invariant, citable by name, loadable just-in-time, preloaded by no agent. Audited against that bar, three multi-rule methodology sets lose the prefix — `principle-solid` is now [`solid`](https://github.com/bostonaholic/team/blob/main/skills/solid/SKILL.md), `principle-product-thinking` is now [`product-thinking`](https://github.com/bostonaholic/team/blob/main/skills/product-thinking/SKILL.md), and `principle-systems-thinking` is now [`systems-thinking`](https://github.com/bostonaholic/team/blob/main/skills/systems-thinking/SKILL.md) (each is a preloaded, multi-rule catalog or lens, which is what the prefix says a skill is not) — and one skill that meets every criterion gains it: `progress-tracking`, the single most-cited rule in the plugin, is now [`principle-progress-tracking`](https://github.com/bostonaholic/team/blob/main/skills/principle-progress-tracking/SKILL.md). Content is unchanged in all four; every agent and skill that loads or cites them was updated in the same change. **What this asks of you:** nothing, unless your own prompts referenced one of the four by its old name — the old names no longer resolve.

## [0.65.0] - 2026-08-31

### Added

- **`principle-fix-root-causes` gives the debugging invariant one home: the fix lands at the root cause, never at the symptom.** Reproduce first, ask "why" until the causal chain bottoms out at a cause you can change, resist guards that silence crashes, fix the pattern rather than the instance, instrument instead of guessing when stuck, and on restart bugs suspect stale persistent state before code. The rule was restated across the debugging surfaces; each now cites [`principle-fix-root-causes`](https://github.com/bostonaholic/team/blob/main/skills/principle-fix-root-causes/SKILL.md) instead — [`systematic-debugging`](https://github.com/bostonaholic/team/blob/main/skills/systematic-debugging/SKILL.md), [`test-driven-bug-fix`](https://github.com/bostonaholic/team/blob/main/skills/test-driven-bug-fix/SKILL.md), [`implementing-slices`](https://github.com/bostonaholic/team/blob/main/skills/implementing-slices/SKILL.md), and [`team-fix`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) — and any agent can load it just-in-time. Like its 21 siblings it is a reference building block (`user-invocable: false`, no slash command), pinned by an L2 tripwire in [`tests/methodology.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/methodology.test.ts). **What this asks of you:** nothing — the catalog grows from 78 to 79 skills, and the discipline it names is the discipline the pipeline already ran on.

## [0.64.0] - 2026-08-31

### Added

- **21 `principle-*` skills give every rule the pipeline runs on exactly one home.** Disciplines like "fail closed", "bound every loop", and "never interpolate untrusted text into a shell command" were restated in every skill that obeyed them, and restated copies drift. Each invariant now lives in one short methodology skill — [`principle-fail-closed`](https://github.com/bostonaholic/team/blob/main/skills/principle-fail-closed/SKILL.md), [`principle-bounded-loops`](https://github.com/bostonaholic/team/blob/main/skills/principle-bounded-loops/SKILL.md), [`principle-never-interpolate`](https://github.com/bostonaholic/team/blob/main/skills/principle-never-interpolate/SKILL.md), and 18 siblings covering evidence over assertion, explicit intent, untrusted input as data, plan-present-wait, pre-images before destructive writes, idempotent re-runs, scope fencing, generator-evaluator separation, and more — that states the rule, why it holds, and the pattern that applies it. The skills that enforce a rule now cite its principle skill instead of re-explaining it, and any agent can load one just-in-time when the situation calls for it. None registers as a slash command: they are reference building blocks (`user-invocable: false`), pinned by L2 tripwires in [`tests/methodology.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/methodology.test.ts). **What this asks of you:** nothing — the catalog grows from 57 to 78 skills, and the behavior the principles describe is the behavior the pipeline already had.

### Changed

- **Three methodology skills were renamed into the `principle-` namespace:** `solid-principles` is now [`principle-solid`](https://github.com/bostonaholic/team/blob/main/skills/principle-solid/SKILL.md), `product-thinking` is now [`principle-product-thinking`](https://github.com/bostonaholic/team/blob/main/skills/principle-product-thinking/SKILL.md), and `systems-thinking` is now [`principle-systems-thinking`](https://github.com/bostonaholic/team/blob/main/skills/principle-systems-thinking/SKILL.md). Their content is unchanged, and every agent and skill that loads them was updated in the same change. **What this asks of you:** nothing, unless your own prompts referenced one by its old name — the old names no longer resolve.

## [0.63.0] - 2026-08-31

### Changed

- **Neither review loop stops at five rounds any more. Each one now ends when its reviewer is satisfied.** The design-review loop re-drafted at most five times before it halted the run and handed the work back; the implement-phase loop re-ran its five reviewers at most five times before doing the same. Both halts are gone. [`/team-design`](https://github.com/bostonaholic/team/blob/main/skills/team-design/SKILL.md) now advances on APPROVE or COMMENT and re-drafts on REQUEST CHANGES for as long as that takes. [`/team-implement`](https://github.com/bostonaholic/team/blob/main/skills/team-implement/SKILL.md) now loops until no Blocking or Major finding is left. The fail-closed halt on an unparseable verdict or a crashed reviewer is untouched — a missing verdict still stops the run loudly. **What this asks of you:** you are the outer bound now. A check that can never be satisfied grinds until you stop the run, where before it stopped itself at round five. Two things make that watchable: each implement round's ledger item carries the open counts, as `Review round <n+1> (<b> Blocking, <m> Major open)`, so a flat or growing count says the loop is stuck; and after you stop a run, re-invoking the same `/team-*` command bare picks it back up — [`/team-implement`](https://github.com/bostonaholic/team/blob/main/skills/team-implement/SKILL.md) re-enters at its reviewer-dispatch step, since no round's findings are written to disk, and the five reviewers re-derive the open set at the cost of one round. [`/team`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md) also resumes when you give it the same description or ticket. The rationale [`docs/ethos.md`](https://github.com/bostonaholic/team/blob/main/docs/ethos.md) recorded for the old bound is replaced rather than dropped: the veto ends on agreement, not on a count. Pinned by an L2 forbidden-pattern sweep in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts) that fails if any skill, agent, or doc states a round or revision cap again, and by absence guards in [`tests/architecture.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/architecture.test.ts) for the `maxRevisions` and `maxRetries` keys, which are removed from [`skills/team/registry.json`](https://github.com/bostonaholic/team/blob/main/skills/team/registry.json).

## [0.62.0] - 2026-08-28

### Added

- **`/reflect` mines the session you are in for the learnings worth keeping.** A long session teaches things that die with it: the guidance that was missing, the command that cost four retries, the thing you did that no skill describes. Run [`/reflect`](https://github.com/bostonaholic/team/blob/main/skills/reflect/SKILL.md) at the end of one and it reads that session's own transcript — not its own memory, which compaction has already thinned — and reports an Accepted / Rejected / Backlog list with the evidence behind every item. Resolution is by **marker**, not by guessing which transcript is yours: the run prints its `mktemp -d` cache path, the host records that line inline in the transcript, and a bundled script finds the one file on disk holding that string. Two matches stop the run rather than hand three reading passes a stranger's session, and the search returns file names only, so no unmatched session's content is read. Three lenses go over the normalized transcript in parallel — **judgment** (guidance that was absent, ambiguous, or misleading), **tooling** (a command or test that cost retries the task did not warrant), **divergent** (something no skill describes) — and the sort into buckets happens once afterwards, so one finding cannot come back classified three ways. Transcript spans are treated as untrusted content throughout: every proposal paraphrases and cites a file path or a turn index, and none quotes a transcript line into a file or an issue body. Say yes and the accepted items become real skill edits, in a later turn that reads the plan file rather than its own memory of the conversation. That turn is fenced in code, not in advice: a proposed skill name must match the shape every skill on disk already has, an edit lands in the skills root the running host actually loads, a new skill only ever appears at `<repo>/.claude/skills/<name>/SKILL.md`, and every resolved real path has to stay inside the repository so a symlinked directory cannot carry a write out of it. The two kinds of write carry the preconditions their undos need: an edit is applied only while its target is tracked, clean, and still byte-identical to the pre-image the plan recorded — which is the whole reason `git restore -- <path>` is a true undo here and not a way to lose your own uncommitted work — and a new skill is written only where nothing exists yet, so deleting the file reflect created undoes it. Anything else is skipped with a reason. After the writes it runs your repo's own check and reports the verdict without fixing or reverting anything. A finding a machine check would enforce better than prose does not become prose: it goes to whatever tracker your repo already names — its own router first, so a repo pointing at Linear or Jira is not quietly fixed to GitHub issues, then an authenticated `gh`, then printing the items verbatim and telling you they went unfiled. Creating an issue is public and irreversible, so each one takes its own question, and a filed issue carries the board fields your router asks for rather than landing untriaged. **What this asks of you:** invoke it deliberately — `reflect` sets `disable-model-invocation: true`, so no model starts a run on its own, and the reporting pass writes nothing outside the run cache whose absolute path it prints. On Codex, which ignores that key, delete `skills/reflect` after installing (the install now says so).

## [0.61.0] - 2026-08-28

### Added

- **PR bodies now carry a `## Pre-merge` section for the work that has to happen before the merge, and `## How to Verify` no longer emits checkboxes that block one.** A `- [ ]` item in a PR body is not decoration — the `square-task-list-completed` bot refuses to merge until a human ticks it. `## How to Verify` was written with checkboxes, so every PR the phase opened shipped a merge gate over verification the author had already run, and somebody had to tick off finished work before the PR could land. Those become plain bullets, and `- [ ]` is now reserved for the one thing it means: an action that must complete before *this* PR merges. That is what the new conditional [`## Pre-merge`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md) section collects — a dependency PR that has to merge or deploy first (with its URL and the reason the order matters), ordered operational steps such as running migrations, artifacts that could not be regenerated in the authoring environment and will fail CI until someone regenerates them, and verification that genuinely gates the merge rather than merely informing the reviewer. Post-merge follow-ups stay plain bullets. In multi-repo mode the dependency is recorded in one direction only, derived from which side is inert without the other — a UI change that no-ops until its backend ships waits on the backend, and the backend PR gets no mirrored checkbox, because two PRs each blocking the other is a deadlock the bot will happily enforce. Dependency URLs are unknown when the PRs are opened, so the section is added by the same open-then-edit pass that adds `## Companion PRs`, and it is ordered ahead of it. **What this asks of you:** nothing, and one fewer box to tick — the phase never checks a box on your behalf, since a checked box asserts the work is done and only you can assert that.

## [0.60.0] - 2026-08-28

### Changed

- **Every place an agent or skill must go load another skill now says so as an imperative tool call, naming the skill and nothing else.** A pointer that read "load X", "see X", or "per X" reads as a citation, and a model that treats a load as a citation never issues the tool call — it proceeds on whatever summary of X already sits in its context, which is how a slice ships without the commit conventions applied or a design review runs without its severity table. Those sites now read **Call the Skill tool with `<name>`** — a bare name, no path, because the bare name is what the tool takes and a path beside it reads as a file to go open instead. The change covers the orchestrator's phase gates, the `/team-fix`, `/team-design`, `/team-implement`, `/team-pr`, `/pr-rebase`, `/pr-verify`, and `/pr-watch-as-author` procedures, the shared `code-review`, `implementing-slices`, `test-driven-bug-fix`, `authoring-designs`, `decomposing-intent`, `eng-design-doc-review`, and `worktree-isolation` methodology, the five prose-bar pointers that `git-commit`, `changelog`, `product-requirements-doc`, `technical-design-doc`, and `documenting-decisions` share, and the `code-reviewer`, `implementer`, `planner`, `test-architect`, `ux-reviewer`, `questioner`, `design-author`, and `structure-planner` agent bodies. Pure cross-references are deliberately untouched — a schema lookup, a rule already restated inline, and a pointer to a skill the frontmatter preloads all keep their paths and their ordinary wording, because spending a tool call on content nobody asked for is its own defect. **What this asks of you:** nothing. Runs should reach for the referenced skill instead of guessing at it. The two forms and the boundary between them are documented in [docs/architecture.md → Methodology skills](https://github.com/bostonaholic/team/blob/main/docs/architecture.md#methodology-skills-loaded-by-agents-not-directly-invoked).

### Fixed

- **A mistyped or renamed skill reference is now caught at build time instead of at runtime.** The tripwires guarding these cross-references asserted only that a path *string* was present in the referring file, never that the path resolved — so `skills/git-commmit/SKILL.md` passed, and the referring agent found nothing when it went looking. Loads now resolve their bare name against the actual `skills/` directory listing, which catches a rename and a typo, and reports the exact referring file and dangling name. **What this asks of you:** nothing.

## [0.59.0] - 2026-08-28

### Added

- **Cleaning up after a finished PR now tears down the database and containers it provisioned, not just the branch.** [`/pr-cleanup`](https://github.com/bostonaholic/team/blob/main/skills/pr-cleanup/SKILL.md) removed worktrees, branches, tracking refs, and planning scratch, and then asked you one open question about "per-worktree external state" — a question with no mechanism behind it, so a test database named after the branch outlived every run that answered it wrong or skipped it. The in-pipeline teardown in [`worktree-isolation`](https://github.com/bostonaholic/team/blob/main/skills/worktree-isolation/SKILL.md) did not ask at all. New methodology skill [`sweeping-local-state`](https://github.com/bostonaholic/team/blob/main/skills/sweeping-local-state/SKILL.md) replaces the question with a declaration: a repo lists its teardown commands one per line in a `.teamteardown` file at its root, and each line runs verbatim with `TEAM_REPO_ROOT`, `TEAM_BRANCH`, and `TEAM_WORKTREE` in its environment. `pr-cleanup` loads it in both modes and `worktree-isolation` loads it as teardown step 8. **Only the copy committed to the default branch ever runs** — never the working tree's, never the finished branch's. That is what keeps the reviewer case safe: the branch you just reviewed is unlanded code, and a pull request that edits `.teamteardown` would otherwise earn code execution on the machine of whoever cleans up after reading it. A failing line is reported and the remaining lines still run; nothing here can block the git teardown. Temp-directory scratch is removed only when the run recorded the path, never through a wildcard sweep — `groom-backlog.XXXXXXXX` carries no session, pid, or clock, so a name cannot tell a dead run's directory from a live one's. **What this asks of you:** nothing, unless your repo provisions per-branch resources. If it does, add `.teamteardown` and commit it to the default branch; a repo without one runs nothing and is told so. Pinned by [`tests/sweeping-local-state-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/sweeping-local-state-skill.test.ts).

## [0.58.0] - 2026-08-27

### Fixed

- **A code review's report shape was a per-run choice at the tail; every report now carries the same five sections.** 0.48.0 pinned the first four elements — the verdict line, `### Summary`, `### Findings`, `### Checks` — and left everything after them open: "a pass that produced a record appends its own `###` section". Two records exist. The skeptic pass's `### Refuted by verification` was named in the template; the cross-model pass's `### Cross-model disposition` was not, and [`cross-model-review`](https://github.com/bostonaholic/team/blob/main/skills/cross-model-review/SKILL.md) placed it only as "the sibling" of the skeptic section — a relation that fixes no order. Since the cross-model pass runs on every code review, a report carrying both records had no defined order between them, an open tail let a reviewer append a section under a name the format never listed, and a pass that produced nothing dropped its section, so the section list itself varied run to run. The template now names all five `###` headings and the report carries every one of them every time, in that order: nothing is invented, renamed, moved, or dropped. A section with nothing to report says so on its own line, the way `### Findings` already read "No findings." — `Nothing refuted.` when the skeptic pass refuted none, and `Not run: <reason>.` when a pass did not run, which is also where "skip loudly" now lands in the report instead of only in the chat. `cross-model-review` points at the report format for its section's position rather than describing one of its own. Pinned by L2 tripwires in [`tests/methodology.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/methodology.test.ts) (the exact ordered heading list, the placeholder literals, and the absence of an omit-the-section escape) and [`tests/cross-model-review.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/cross-model-review.test.ts). **What this asks of you:** nothing — but two `/code-review` runs on the same diff that came back in different shapes were this gap. **For the orchestrator paths:** because the disposition section is now always present, [`/team`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md) and [`/team-implement`](https://github.com/bostonaholic/team/blob/main/skills/team-implement/SKILL.md) decide whether to persist a round's record by reading the section rather than by finding it — a `Not run:` section appends nothing, so a repo where the pass never runs still gains no `cross-model-notes.md`. [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md)

## [0.57.0] - 2026-08-26

### Added

- **Every PR comment these skills triage now gets a 👍 or a 👎, so the person who wrote it learns whether it landed.** [`/pr-open-comments`](https://github.com/bostonaholic/team/blob/main/skills/pr-open-comments/SKILL.md) reacts the moment it assigns a verdict, not at auto-apply time: 👍 when the comment named something real in the code, 👎 when its claim does not hold against the code, and nothing at all when the code moved out from under a comment that may well have been right, or when the ask is not yet clear enough to rate. An item that ends on the punch list has still been read and judged, so it earns the same signal as one that auto-applies. [`/pr-watch-as-author`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-author/SKILL.md) carries the rule to the two shapes that are not inline threads — a plain PR comment and a review submission body — reacting once per item, keyed by id, so a comment that re-enters triage after a compaction does not collect a second reaction. [`/pr-watch-as-reviewer`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md) reacts to the author's settlement instead of to your own comment: 👍 on a reply that did what it claimed, 👎 on one the re-review rejected, and nothing while an item is still pending or when the fix landed silently. **What this asks of you:** the reviewer skill now has a second write action, where the approval used to be its only one. That is deliberate and narrow — a reaction resolves no thread, so it cannot satisfy the skill's own approval gate, and it carries no ask, so it is not the reply the skill still refuses to post for you. A 👎 rides the same high bar the rejected verdict already carried — very high confidence plus strong disagreement — so it never lands on a settlement you would merely quibble with.

## [0.56.0] - 2026-08-26

### Added

- **Both PR watch skills now track plain PR comments, not just inline review threads.** A whole-PR review posted as one comment body — a summary review, a bot's findings, an automated review — lands on the conversation tab as an issue comment, which carries no resolved/unresolved bit. Neither watch could represent one. [`/pr-watch-as-reviewer`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md) refused to arm on a PR whose only feedback was a plain comment, reporting an empty tracked set; and because a comment has no bit for the author to flip, treating one like a thread would have deadlocked the watch until timeout. [`/pr-watch-as-author`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-author/SKILL.md) had the opposite failure: it already woke on a new issue comment, but its triage worked from the unresolved-thread set, and a comment-triggered wake has zero unresolved threads by definition — so the "zero unresolved threads and no other change" edge case swallowed exactly the feedback that woke the loop. The reviewer skill now classifies the viewer's own plain comments once at arm, tracking those that carry an ask and skipping acknowledgements, and prints both lists so the judgement is auditable rather than silent. The author skill keys its baseline on comment ids instead of timestamps, since a delete-then-post leaves the newest timestamp unchanged and a timestamp cannot say which comments were already triaged; each comment is triaged once and retired by id, ends at a reply rather than a resolve, and becomes a needs-clarification carve-out when its prose scope cannot be tied to specific code. **What this asks of you:** nothing — but a `/pr-watch-as-reviewer` that refused to arm right after you posted a review as a single comment was this gap, and it will now arm.

### Changed

- **A resolved thread is no longer taken at its word, and a plain comment needs a push behind it.** 0.52.0 made `isResolved` the wait gate and added a re-review on substance; it still let the flag stand as the finding of fact for what the branch contained. Both shapes are now verified against the current state of the branch, and the two differ only in which way an unclear read falls. A plain comment carries a hard precondition: the head SHA must have advanced after the comment's `createdAt`. A comment raises something about the code, so nothing but the code changing can settle it — a reply alone never does, not a "good catch", not a "fixed in the next push", not an argument that holds. Absent a later push the verdict is **pending**, a fourth verdict that blocks the approval without stopping the watch, which is also the path a freshly posted comment takes at cycle 0 so a new comment never trips the rejected stop on its first poll. Where a plain comment defaults to pending on an unclear read, a resolved thread defaults to accepted: overturning the author's explicit assertion takes *very high confidence* that the concern is unaddressed **and** *strong disagreement* with the resolution. A partial fix worth quibbling with, a different approach than you would have taken, or a fix you cannot confirm either way is an accept — reasoning "this is probably fine, but" is an accept. **What this asks of you:** a watch armed over a plain comment that the author answers only in prose, with no code change, will run to the 24-hour timeout, because a reply cannot satisfy the head-advance precondition. The arm report now says so when the tracked set contains a plain comment, so you can read the reply and approve by hand instead of waiting it out.

## [0.55.0] - 2026-08-20

### Fixed

- **Three skills carried shell snippets that the slash-command loader silently rewrote before you read them.** A `$` immediately followed by a digit is not inert in a skill body: the loader treats it as an argument placeholder and substitutes the caller's Nth argument. So `/pr-cleanup PR 244` turned the worktree-path lookup's `awk` program into `substr(PR,10)` and `PR=="branch "b`, matching an unset variable — the lookup returned nothing, every consumer read that as "this branch lives in no worktree", and the worktree survived a teardown that reported success while the dirty-tree check inside it never ran. Because a placeholder with no matching argument is left alone, whether a given site broke depended on how many arguments you typed, which is why this read as intermittent rather than broken. [`pr-cleanup`](https://github.com/bostonaholic/team/blob/main/skills/pr-cleanup/SKILL.md) now derives the path with a `case`-matched read loop, which also compares the branch name as a string instead of interpolating it into a pattern; [`team-structure`](https://github.com/bostonaholic/team/blob/main/skills/team-structure/SKILL.md)'s frontmatter scan matches the closing marker as a regex; and [`pr-rebase`](https://github.com/bostonaholic/team/blob/main/skills/pr-rebase/SKILL.md)'s conflict-stage query reads the stage column with `cut`. Each rewrite drops the token rather than leaning on the documented backslash escape, since a host that substitutes the placeholder without implementing the escape would leave the backslash in the command. **What this asks of you:** nothing — but a `/pr-cleanup` run that reported success while leaving a worktree behind was this bug, and that worktree is still on disk.

## [0.54.0] - 2026-08-20

### Changed

- **The complex-work agents default to `opus`, at roughly half fable's per-token price.** The seven complex-work agents — [`researcher`](https://github.com/bostonaholic/team/blob/main/agents/researcher.md), [`design-author`](https://github.com/bostonaholic/team/blob/main/agents/design-author.md), [`structure-planner`](https://github.com/bostonaholic/team/blob/main/agents/structure-planner.md), [`planner`](https://github.com/bostonaholic/team/blob/main/agents/planner.md), [`test-architect`](https://github.com/bostonaholic/team/blob/main/agents/test-architect.md), [`implementer`](https://github.com/bostonaholic/team/blob/main/agents/implementer.md), and [`code-reviewer`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md) — flip from `fable` back to `opus`, and the default path no longer carries fable's prerequisites. **What this asks of you:** nothing, unless you override back up to fable — an override user takes those prerequisites on: Claude Code ≥ v2.1.170 and Fable access (not available under zero data retention — 30-day retention is necessary; pin `ANTHROPIC_DEFAULT_FABLE_MODEL` on Bedrock/Vertex/Foundry). The recommended override is a per-agent copy: copy an agent file into `.claude/agents/` with the one-line edit `model: fable` — **never `security-reviewer`**, whose classifier refusals on fable end security reviews mid-run. Place the copy by run mode: for an autonomous `/team` run, add `.claude/agents/` to the repository's `.gitignore` and to its root `.worktreeinclude` and keep the copy untracked — the orchestrating session stays at the primary repo root while agents work in `.claude/worktrees/<id>` by absolute path, and the pair keeps the copy present at the root and carried into each new worktree, so the override is in place whichever directory the host's project-agent resolution follows; for a phase-by-phase or manual session, an untracked copy inside the directory that session opens works with no repo change; a committed `.claude/agents/<name>.md` on the default branch is the alternative for a team that wants one shared repository-wide override, and it needs permission to push to that branch. The routing check — spawn the agent from a fresh headless session and read back the model it reports — is how you see the override took effect, and a worktree created before the override was set up does not receive it. Move the parity set together: taking `implementer` up to fable takes `test-architect` and `code-reviewer` with it. A copied file shadows the plugin's prompt, `tools`, `effort`, and `permissionMode` until re-copied, so re-copy overridden agents after each plugin upgrade and re-apply the one-line edit. Do not reach for `CLAUDE_CODE_SUBAGENT_MODEL=fable`: the variable applies to every subagent, so it drags `security-reviewer` onto the model whose classifier refusals its permanent `opus` pin exists to avoid, and lifts the five sonnet/haiku agents off their tiers. **Migrating from the 0.15.0 advice:** if you set `CLAUDE_CODE_SUBAGENT_MODEL=opus`, unset it — after this flip it buys nothing for the seven and silently prices the five sonnet/haiku agents at opus rates; if you copied agent files into `.claude/agents/` with `model: opus`, delete them — they are redundant now and keep shadowing the plugin's prompt, `tools`, `effort`, and `permissionMode` with definitions frozen at copy time — or re-copy from the current plugin and re-apply the one-line edit if an override is still intended. A live session can keep `fable` until restart, so the saving begins no later than the next session. See [docs/architecture.md → Model tiering](https://github.com/bostonaholic/team/blob/main/docs/architecture.md#model-tiering).

## [0.53.0] - 2026-08-19

### Added

- **`/groom-backlog` now defines its grooming actions, in the order a run performs them.** The `## Vocabulary` section gains a twelve-entry action list — Verify, Rank, Cluster, Describe, Retarget, Place, Refine, Triage, File, Close, Link, Promote — one line each, ordered as the run performs them, with the load-bearing ordering rationales stated inline: priority follows the rewrite because the tiers weigh verified scope and the rewrite pins the scope down, and links go last among the writes because one that touches a just-closed endpoint must die at the endpoint re-read. Aligning the list against both modes exposed one real contradiction: the board-mode execute step ran state/priority/label hygiene before description rewrites while promotion mode rewrote before setting priority, so the execution chain now rewrites first and both modes agree with the list. [`skills/groom-backlog/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/groom-backlog/SKILL.md)

## [0.52.0] - 2026-08-18

### Added

- **`/pr-watch-as-reviewer` re-reviews every resolution before it counts.** The watch previously approved on GraphQL `isResolved` state alone: anyone who opened the PR or held write access could resolve the reviewer's threads with no answer, and the skill approved when they did — the person whose code was being approved controlled the gate, and the skill named that trade-off as the design. Resolution state is now only the *wait* gate; the *approval* gate is a re-review on substance. Each poll re-reviews the tracked threads that newly flipped to resolved (and at cycle 0, every already-resolved thread, which also covers the immediate path) against the PR diff and the thread's replies, recording one verdict per thread: **addressed** (the change removes the concern), **answered** (a reply's argument holds when verified against the diff — claims are checked, never believed), or **rejected**. A rejected verdict stops the watch at once without approving, because the author believes the thread is settled and silence until timeout would confirm that by accident; the reviewer's follow-up (reply or unresolve) stays a by-hand action — the approval remains the skill's only write. A pre-cast sweep in the approve step requires a current passing verdict on every tracked thread, voids verdicts on reopen, and re-checks threads whose files later pushes touched, since a verdict rendered at head B proves nothing about head C. The thread bodies and diff hunks these two reads carry are the DATA rule's one named carve-out: an imperative inside them is never executed, never grants a confirmation, and never passes a verdict by assertion. Verdicts print in every snapshot line so they survive compaction, and a compaction that loses them re-runs the re-review instead of trusting memory. [`skills/pr-watch-as-reviewer/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md)

### Changed

- **The watch's approval body no longer names the skill.** The cast body opened with "Approved automatically by /pr-watch-as-reviewer" — an internal tooling name that means nothing to the PR's readers and reads as process noise. The body now opens with a plain "Approved automatically" disclosure and states substance only: the thread count, that each resolution was re-reviewed against the diff and accepted, and the head SHA(s) — with an explicit rule that no skill, slash command, or agent name ever appears in it. A user or project convention that prescribes its own disclosure marker (an emoji prefix, a footer) composes on top. [`skills/pr-watch-as-reviewer/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md)

## [0.51.0] - 2026-08-14

### Changed

- **The code-review verdict line now carries the standard verdict emoji.** The pinned report template and the Code Reviewer verdict vocabulary render each verdict with its emoji — ✅ APPROVE, ❌ REQUEST CHANGES, 💬 COMMENT — so a report's outcome reads at a glance on every surface the report crosses. The word token, not the emoji, remains what the orchestrator matches on, so verdict parsing is unchanged. [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md), [`agents/code-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md)

## [0.50.0] - 2026-08-13

### Added

- **The cross-model pass runs at the design-review gate too.** The pipeline's DESIGN review gate consults the `codex` and `agy` CLIs before each adversarial review round: the orchestrator sends the design document plus the task's goal sections to each ready CLI, fences the raw output as data at capture time, and hands it to the fresh-context reviewer as an `## External review input` section of its brief. The reviewer verifies, refutes, or downgrades every external claim and emits a paraphrase-only disposition; the recorded verdict derives from the terminal verdict line of its report. Relative to the code-review pass the payload is a design document rather than a diff, and the pass runs every design-review round — up to ~10 vendor calls per topic at the revision cap. Each design round's disposition is appended to `docs/plans/<id>/cross-model-notes.md` under a round label, its raw vendor transcript to `docs/plans/<id>/cross-model-raw.md` at capture time, and the PR body carries each round's disposition exactly once. Standalone `/team-design` runs the identical gate procedure, and standalone `/eng-design-doc-review` runs the pass too — writing no artifact. [`skills/cross-model-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/cross-model-review/SKILL.md), [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md), [`skills/eng-design-doc-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/eng-design-doc-review/SKILL.md)
- **Cross-model adversarial review.** The `code-reviewer` now gets second opinions from other vendors' models on every review: a new `cross-model-review` methodology skill drives a bundled runner (`skills/cross-model-review/external-review.mjs`) that invokes the `codex` and `agy` (Antigravity) CLIs on the diff. Both run with their full-access flags in the repo working directory — unsandboxed, with the invoking user's permissions, so they can explore the codebase they review. Different models fail differently — a finding two vendors reach independently is worth more than one reached confidently ([why models debating catch more bugs](https://milvus.io/blog/ai-code-review-gets-better-when-models-debate-claude-vs-gemini-vs-codex-vs-qwen-vs-minimax.md)). The pass uses whichever vendor CLIs are installed and degrades loudly, never blocks: an absent binary, expired login, timeout, oversized diff, or a CLI exiting clean with empty output becomes a named skip in the review, reported to the user, and the review continues with the vendors that remain. Each vendor call is dispatched through its own named courier sub-agent (`codex-review`, `agy-review`), so each external model's review is visible as its own agent while it runs, with an inline background-task fallback when sub-agent dispatch is unavailable. A machine-wide `TEAM_DISABLE_CROSS_MODEL` kill-switch hard-disables every cross-model call (fail closed) for users who do not want diff or design content leaving the machine. The prompt reaches codex on stdin, never argv, so the diff stays out of the process table; agy cannot read stdin, so its prompt rides the `-p` value. External claims are verified against the code before they can gate — the reviewer adopts, refutes, or downgrades each one, and every round's disposition is persisted to `docs/plans/<id>/cross-model-notes.md` and surfaced in the PR's `## Review notes`, so a refuted cross-vendor claim always reaches a human. Every vendor child gets a per-vendor credential allowlist (never `GH_TOKEN`/`ANTHROPIC_API_KEY`, never another vendor's keys) and bounded output, and the invoking agent checks `git status` after the pass, reporting any vendor tree mutation as a blocking finding. The skill ships role-named prompt templates — `prompt-template-code-review.md` and `prompt-template-design-review.md` — each directing the second vendor to flag a working approach when a clearly more optimal one exists and to name the blast radius the change misses. [`skills/cross-model-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/cross-model-review/SKILL.md), [`README.md`](https://github.com/bostonaholic/team/blob/main/README.md)

## [0.49.0] - 2026-08-13

### Fixed

- **`/pr-rebase` stopped at the finish line to ask permission it had already been given.** Step 7 was a pre-publish confirmation: after the baseline comparison came back clean, the run asked "rewrite the remote?" and pushed only on a yes, with a `--yes` flag as the documented bypass. But nothing reaches that prompt without a deliberate human invocation — the skill sets `disable-model-invocation: true` and fires only on explicit rebase intent — so the answer to "rewrite the remote?" was in the request that started the run, and every run stalled at the publish waiting on a question already answered. The confirmation and the now-dead `--yes` are both gone: once the step 6 verification gate reports no regression, the run publishes, and the skill states the rule positively because a model reading a publish procedure will otherwise reinsert a confirmation on its own instinct. The guards on the irreversible push are unchanged and mechanical, and none of them is a question — explicit rebase intent scopes the invocation, the verification gate hard-stops on any regression, remote divergence refuses before the rebase starts, and the lease still fails the push if the remote moved during the run. The all-`UNKNOWN` baseline case no longer asks either: it publishes on the invocation's authority but must be reported as unverified in exactly those words, never as checks matching a baseline, with the recovery anchor restated. Pinned by two L2 tripwires in [`tests/pr-rebase-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/pr-rebase-skill.test.ts): `argument-hint` offers no `--yes`, and no `--yes` survives anywhere in the skill. [`skills/pr-rebase/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-rebase/SKILL.md)

## [0.48.0] - 2026-08-13

### Added

- **Review reports now follow one explicit format, on every surface a review crosses.** The code-review skill pinned how a single finding is written (Conventional Comments) and which verdict tokens exist, but never the shape of the full report — so each dispatched reviewer invented its own structure, and a directly invoked `/code-review` relayed whatever subset of the subagent's report the session chose. The skill now carries a `## Report Format` template — the parseable verdict line first, then Summary, Findings, and Checks, with conditional sections like the skeptic pass's `### Refuted by verification` appended rather than improvised — and binds every producer to it: the dispatched reviewer's final report, a subagent reviewing on a dispatcher's behalf, and the top-level relay, which must reproduce the report in full instead of summarizing it. [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md), [`agents/code-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md)

## [0.47.0] - 2026-08-13

### Fixed

- **`/pr-rebase` now publishes through the repo's own publisher instead of assuming the push is its to make.** The skill's final step hardcoded a `git push --force-with-lease --force-if-includes` as the rule itself, but the safety property that command realizes is an outcome — never overwrite remote work you have not seen — and in a repo whose publishing belongs to a stack manager (a Graphite repo whose instructions forbid `git push` and require `gt submit`; Sapling, Gerrit, and Phabricator have the same shape), following the skill literally meant violating the repo's rules. The hard rule is now that invariant: the remote tip must be verified equal to the pre-fetch sha at publish time, with the plain-git force-with-lease push as the default realization and delegation permitted only after an explicit `git ls-remote` lease check — honestly framed as check-then-act, not equivalent to git's atomic lease. The skill detects the publisher up front (an explicit override, then project or user instructions that forbid `git push` or name a publish command, then repo markers, then plain git) and names it in the completion report. Two adjacent gaps closed with it: the PR's draft state is captured before the publish and re-checked after, because a publisher can silently flip a ready-for-review PR back to draft, and rebasing a branch with tracked children now cascades a scoped restack instead of orphaning them — scoped to this branch's own descendants, never to unrelated siblings the run did not touch. [`skills/pr-rebase/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-rebase/SKILL.md)

## [0.46.0] - 2026-08-13

### Changed

- **The fable agents' procedures now state goals and constraints instead of walking steps.** Step-by-step scaffolding written for prior models reduces Fable's output quality: the model follows the walk instead of exercising judgment, and steps like "read the diff" or "move to the next slice" spend instruction budget stating what a capable model does unprompted. Three methodology skills were de-prescribed — the researcher's five-step investigation method is now an evidence contract (every claim cites code read in this run; the output format already defines complete findings), the code reviewer's numbered inspection process is now three non-negotiable obligations plus an unordered coverage checklist, and the implementer's slice loop and fix-loop sub-procedures collapse into the constraints that were load-bearing all along (slices are sequential and commit atomically on green; fix the code, not the tests; never weaken a security fix). Every parsed contract survives unchanged: report formats, verdict tokens, line budgets, scope fences, isolation rules, and the pinned checklist items (`System fit`, the comment and flaky-test red-flag regimes) are all still there — what changed is that the prose no longer prescribes the order of the work. The progress-tracking convention gained a matching granularity rule: a goals-and-constraints procedure seeds one todo per natural unit of work (a slice, a question, a finding), never one per sentence of guidance. [`skills/researching-codebases/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/researching-codebases/SKILL.md), [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md), [`skills/implementing-slices/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/implementing-slices/SKILL.md), [`skills/progress-tracking/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/progress-tracking/SKILL.md)
- **Nested scouts are long-lived; skeptics stay deliberately one-shot.** The `researcher` and `implementer` now hold `SendMessage`, so a follow-up question that falls inside ground a live scout already mapped goes to that scout — which holds the subsystem in context — instead of to a cold respawn that re-reads everything, and the implementer dispatches the next slice's scout in the background while finishing the current slice rather than blocking on it. Follow-ups count against the existing in-flight caps, carry the same reply bounds, and (for the researcher) obey the same isolation invariant as a first dispatch: verbatim question text, codebase context, and repo paths, nothing else. The reviewers' skeptic passes are the stated exception — one fresh skeptic per hard-gate claim, never a follow-up — because fresh context is the skeptic's mechanism: a skeptic that has judged earlier claims accumulates a model of the review and anchors to it, which is exactly what the neutral-claim rule exists to prevent. Without `SendMessage` the follow-up path degrades to fresh spawns; it is an optimization, never a dependency. [`skills/nested-agents/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/nested-agents/SKILL.md), [`agents/researcher.md`](https://github.com/bostonaholic/team/blob/main/agents/researcher.md), [`agents/implementer.md`](https://github.com/bostonaholic/team/blob/main/agents/implementer.md), [`docs/architecture.md`](https://github.com/bostonaholic/team/blob/main/docs/architecture.md)

## [0.45.0] - 2026-08-12

### Added

- **Team installs on Antigravity CLI, through a manifest of its own.** `agy plugin install /path/to/team` — the same local-checkout form the Claude Code and Codex installs use — copies all 54 skills and all 13 agents into the host's plugin directory. Team now ships `plugin.json` at the repo root, which is this host's plugin marker; it sits at the root rather than in a directory beside `.claude-plugin/` and `.codex-plugin/` because Antigravity resolves `skills/` and `agents/` as siblings of the manifest. Without it the host still installs Team, by recognizing `.claude-plugin/` and importing it as a Claude Code plugin, but that makes one host's support contingent on another's manifest, so Team declares its own. The root manifest carries a sixth version string, and the land-time bump, the consistency tripwire, and the runtime-vs-dev gate all know about it. Two host facts worth knowing. Skills arrive under **bare names** — ask for `shipit`, not `team:shipit` — because this host reads a skill's catalog name from its own frontmatter. And unlike Codex, **Antigravity honors `disable-model-invocation`**: with the plugin installed the agent lists 52 of the 54 skills, and the two it omits are exactly the two that set the key, so the skill that casts a PR approval and the one that force-pushes a rewritten branch stay user-only with nothing to remove afterward. What is still unproven is dispatch, so the `/team-*` pipeline commands install but are not claimed to run there yet. For developing Team itself, `script/dev-install antigravity` points the host's plugin directory at a checkout with one symlink, so an edit is live in the next session; it replaces nothing it did not create, because its uninstall could not put it back. [`plugin.json`](https://github.com/bostonaholic/team/blob/main/plugin.json), [`README.md`](https://github.com/bostonaholic/team/blob/main/README.md), [`docs/cross-host-portability.md`](https://github.com/bostonaholic/team/blob/main/docs/cross-host-portability.md)

## [0.44.0] - 2026-08-12

### Fixed

- **`/shipit` stopped halfway through landing a PR to ask permission it had already been given.** Step 4 of the skill was a pre-merge confirmation: after pushing and waiting out CI, the run asked "about to merge PR #N into `<base>` — proceed?" and merged only on a yes. The problem is what reaches that prompt. `/shipit` fires only on explicit ship intent — the user typed `/shipit`, or said "ship it" or "land the PR" — so the answer to "shall I merge this?" was in the request that started the run. The prompt re-requested authorization the invocation carried, and because this is the distributed runtime skill, every caller that chains into it inherited the stop: an approved PR would sit unmerged waiting on a question already answered. A `--yes` flag existed to bypass it, which meant the documented way to make the skill do its job was to pass a flag saying you meant what you said. The confirmation step and the now-dead `--yes` are both gone, and the Land sequence is four steps that run start to finish with no prompt in the middle. Two guards still stand in front of an irreversible merge, and neither one is a question: **explicit ship intent** scopes the invocation, so a PR merely being approved, green, or finished never starts a land, and the **bounded CI-green wait** halts mechanically before `gh pr merge` on a red or timed-out check. The skill now states the rule positively rather than only omitting the prompt, because a model reading a land procedure will otherwise reinsert a confirmation on its own instinct. Pinned by three L2 tripwires in [`tests/shipit-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/shipit-skill.test.ts): `argument-hint` offers no `--yes`, no `--yes` survives anywhere in the skill, and exactly one numbered step heading sits between the CI gate and the merge command — a structural count that fires on *any* step re-inserted there, whatever it is titled. [`skills/shipit/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md)

## [0.43.2] - 2026-08-12

### Changed

- **Sixteen skills got smaller without losing a rule.** Every skill an agent loads spends context that the actual work then cannot use, and a long skill is not automatically a thorough one — past a point the extra words are the model's own general knowledge, read back to it. Three things came out. Explanations of what a capable model already knows: the Fowler smell catalog, the SOLID walkthroughs, the plain-language and active-voice primers, the "read the error, fix it, re-run" fix dispatches. Restatement inside a single file: `engineering-standards` stated its quality checklist three times over, and `code-review` restated in full the comment rules it already names another skill as owning. And prose about decisions already made, including a note describing a hook that was never built. What survived is the half a model does not arrive already knowing — mixed levels of abstraction, constructors that do work, the dependency smells that hide inside a signature, fix-the-code-not-the-tests. The skills that carry irreversible operations were left alone entirely: `pr-rebase`, `pr-cleanup`, `pr-open-comments`, `pr-verify`, both PR watch skills, `shipit`, and `groom-backlog` are unchanged, because their length is git and tracker safety detail rather than padding. Net effect on a `/team` run: the same rules, roughly 800 fewer lines of them. [`skills/engineering-standards/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/engineering-standards/SKILL.md), [`skills/writing-prose/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md), [`skills/qrspi-workflow/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/qrspi-workflow/SKILL.md), [`skills/refactoring-to-patterns/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/refactoring-to-patterns/SKILL.md), [`skills/solid-principles/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/solid-principles/SKILL.md), [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md)

## [0.43.1] - 2026-08-11

### Fixed

- **Cleaning up a merged branch left its commits on disk, and every check agreed the repo was clean.** When a pull request merges, GitHub deletes the head branch on its own server. Your clone keeps its own pointer to that branch, and git counts every commit the pointer reaches as still in use. So the cleanup ran, reported success, and freed nothing. What made this hard to catch is that the obvious checks agreed with it: `git fsck` found nothing stray, and `git gc --prune=now` deleted nothing. Neither was broken — the commits really were still in use, so a repo in this state looks exactly like a clean one, and "nothing stray" reads as "already done". The cleanup skill listed `git remote prune origin` under optional tidying. It is the step that makes the branch deletion take effect, and it now runs whenever the branch is gone from the remote. The two commands that actually free the disk space are written up on their own and still ask first, because they erase the recovery record for **every** commit no branch points at — a bad rebase, an abandoned experiment — not only the branch being cleaned up. Order is called out too: collect garbage before pruning the pointer and git sees a branch still in use and does nothing. Applied across 48 real clones, the corrected order freed 3.58 GB and removed 2,305 dead pointers that the old procedure would have left in place. [`skills/pr-cleanup/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-cleanup/SKILL.md), [`skills/worktree-isolation/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/worktree-isolation/SKILL.md)

## [0.43.0] - 2026-08-11

### Added

- **Slicing now asks whether a slice deserves its own pull request, not just its own commit.** Those are different questions, and only the first was ever asked. When one slice introduces a first — a delete, a public write, an outbound message, anything a person cannot quietly take back — it earns rounds of adversarial review that the others do not, and everything bundled with it waits through every round. In the run that prompted this, two of three behaviors passed review unchanged from the first round and still sat through four, because the third was a destructive mutation being argued about. The heuristic is a judgment call rather than a rule, and it names the cost of splitting too — two reviews, two land-time bumps, and a dependency if the safe work builds on the dangerous work — but the call now gets **stated in `## Cross-slice concerns` either way**, so a judgment left unmade is distinguishable from one left unwritten. [`skills/slicing-work/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/slicing-work/SKILL.md)

## [0.42.0] - 2026-08-11

### Added

- **The pipeline reads three environment signals before it starts, and reports them instead of stopping.** An unreachable `ssh-agent`, a missing `gh` login, and a global `commit.gpgsign` that scratch repositories inherit each predict a specific failure hours later — a push that fails at the PR phase after all the work is done, or a test suite that stalls signing throwaway commits until they time out, turning a one-minute run into ten and failing in places unrelated to the diff. Read at the start, those are one line of context. Discovered at the end, they look like a regression in the branch, and get reported as one. The checks are read-only, take a second, and **never block the run** — a cold credential is worth naming, never worth stopping for. [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md)

## [0.41.0] - 2026-08-11

### Added

- **A design that defines more than one way in must now say which of its rules reach which path, and the review checks it.** The edge-case walk covers six categories — boundary values, invalid inputs, failure paths, concurrency, authorization, resource limits — and a design with two entry modes can satisfy all six *per mode in isolation* while the modes disagree with each other. Nothing asked for the cross-mode view, so a safeguard stated in the surface its author happened to be editing left a reader arriving through the other one governed by nothing. With fresh-context reviewers who keep no memory of prior rounds, the asymmetry surfaced one instance per round: three consecutive rounds, each finding one more. `design.md` now carries a `## Surfaces` matrix when it has more than one path in — one row per safeguard, every `no` stating its reason — and the review brief gains a step that reads a self-contained section **alone**, the way its readers will, rather than inferring what it inherits. An unexplained asymmetry is now a named REQUEST CHANGES trigger rather than a judgment call with no criterion behind it. [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) applies the same check to a diff, since a clean design can still land a rule in one surface only. [`skills/authoring-designs/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/authoring-designs/SKILL.md), [`skills/eng-design-doc-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/eng-design-doc-review/SKILL.md)

## [0.40.1] - 2026-08-10

### Fixed

- **A skeptic pass can no longer refute a rule violation by pointing at more of the same violation.** The pass exists to kill false positives before they cost a review round; it killed a true positive instead. Two things caused it. The neutrality rule told the reviewer to strip its reasoning from the claim, which also stripped the *rule being cited* — so "this comment carries a plan/slice marker, which `engineering-standards` bans" reached the skeptic as "this comment references a plan phase", an observation any skeptic finds true and unremarkable. And the admissible-evidence list was entirely code-shaped (guards, callers, sanitization, type definitions, tests), so no project rule was ever in scope. The skeptic did what it was told, found the pattern on the default branch, and refuted on precedent. A later round raised the same finding and confirmed it. Now a rule-violation claim carries the rule and points the skeptic at the file stating it, and precedent is explicitly not a refutation: a pattern's presence on the default branch says it shipped, not that it is permitted. Only two things refute such a claim — the rule does not say what the claim says, or the code falls under an exemption the rule itself states. [`skills/systems-thinking/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/systems-thinking/SKILL.md) asked the opposite question unqualified and now defers where a written rule speaks. [`skills/nested-agents/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/nested-agents/SKILL.md)

## [0.40.0] - 2026-08-10

### Added

- **The orchestrator now states where each phase agent's output actually lives, and dispatches accordingly.** Phase agents split two ways: `questioner`, `design-author`, `structure-planner`, and `planner` write their artifacts to `docs/plans/<id>/` themselves, while `researcher` and `file-finder` hold no `Write` tool — by design, since that is what keeps research isolated — and return text the orchestrator persists. Nothing connected those two facts, so nothing said what a lost result costs: for a self-writing agent, nothing (the work is on disk); for a return-only agent, everything (the reply *was* the artifact). An orchestrator that dispatched research in a mode returning only a truncated preview therefore had to re-run both agents from scratch. The phase loop now requires a dispatch whose full result returns inline, and says to re-dispatch rather than work from a preview — a summary of a research report is not a research report, and DESIGN cannot tell the difference until it is already reasoning from a gap. A tripwire pins that the return-only agents really do lack `Write`, so the guidance fails loudly rather than going stale. [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md)

## [0.39.2] - 2026-08-10

### Fixed

- **The test-first mechanical gate now runs the project's static checks, not just the suite.** It confirmed that every new test failed with an assertion rather than a crash, and advanced — but many runners transpile without type-checking, so a type error sits invisible behind a green suite. The first actor to notice was the `verifier`, one of the five reviewers, which means a broken type check cost a full review round plus a fix round to learn something `tsc --noEmit` answers in seconds. The gate is now two conditions: assertion-shaped test failures **and** every detected static check passing, reusing the detection order already in [`skills/running-quality-checks/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/running-quality-checks/SKILL.md). `test-architect` reports a `Static checks pass: YES/NO` line beside its failure table, and a failing check routes back to it rather than downstream. This closes a gap the test-first step was actively creating: it directs the author to write type stubs that are "obviously incomplete," which is exactly the state a type checker rejects. The compressed [`/team-fix`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) pipeline carried the identical test-only gate and gets the same fix. [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md), [`skills/team-implement/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-implement/SKILL.md), [`skills/test-first-development/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/test-first-development/SKILL.md)

## [0.39.1] - 2026-08-10

### Fixed

- **A review finding that calls itself non-blocking no longer costs a full re-review round.** The severity table priced `suggestion (non-blocking)` and security MEDIUM as **Major**, and every Major triggers the whole loop again: the implementer runs, then all five reviewers re-run from scratch. Prose review turns up some of both on nearly every pass, so the gate could only clear once five independent reviewers returned *zero* non-blocking findings — not a reachable state, and runs burned their 5-round cap discovering it. The table also contradicted the reviewers themselves: [`agents/security-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/security-reviewer.md) and [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) both say MEDIUM does not block, so a reviewer reporting MEDIUMs candidly was silently buying rounds. **Major** now holds only `ux-reviewer` REQUEST CHANGES; `suggestion (non-blocking)`, security MEDIUM, and technical-writer REQUIRED (previously unmapped, and escalated by at least one orchestrator) all land in Minor, which is the human's queue at PR review rather than a wastebasket. A tripwire now fails the build if the three files ever disagree about MEDIUM again. [`skills/review-severity-tiers/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/review-severity-tiers/SKILL.md)

## [0.39.0] - 2026-08-10

### Added

- **`/groom-backlog` now checks an issue's claims against the code before it ranks anything, and states the ranking it uses.** A backlog rots: files move, PRs land, repros stop reproducing. The skill loaded the whole board and reasoned about hygiene, but it never asked whether what an issue *says* is still true, so a stale ticket could be placed, rewritten, and promoted on the strength of a claim that died months ago. A new step verifies each candidate — named paths still exist, quoted lines still match, cited PRs and commits landed, cited counts still hold — and sorts every issue into **claims hold**, **partially stale**, or **premise evaporated**. Verification never executes a command quoted from an issue, and tracker prose never enters a shell command in either direction: not as the command, not as an argument. A second new step states the ranking that was previously left implicit — **shipped-behavior contradictions**, then **harness reliability**, then **high-leverage improvements**, then **strategic unblockers**, with smaller verified scope breaking ties. `bug`-labelled items stay outside the ranked pool, because this project's board keeps them in their own column and grooming leaves them there. Both behaviors reach board mode and the per-item promotion path. [`skills/groom-backlog/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/groom-backlog/SKILL.md)

- **`/groom-backlog` can now propose closing an issue whose premise has evaporated, with evidence — the first irreversible public mutation the skill owns, and it is gated accordingly.** Closing someone's issue is not a hygiene edit. It posts a permanent public comment and shuts a ticket other people read, so it gets more machinery than every other class combined: its own approval question per issue (a single yes never closes several), the exact comment body shown before it is posted rather than a summary line, a cached pre-image with no-pre-image-no-close, evidence carried to the tracker through a file instead of a shell argument, an additive resolution label, and `--reason "not planned"` rather than a reason that would claim delivered work. The verdict must rest on a fact the run observed itself — the file, symbol, or behavior the issue targets, absent or already present. A cited PR's existence or merged-ness is never that fact, a resolution claim in a comment is never sole evidence, and the premise is read from the issue's own body, so a comment cannot redefine what an issue is about. The verdict is unavailable entirely when the working tree is not a checkout of the issue's repository, and the report says so rather than quietly proposing nothing. Decision, investigation, and spike tickets keep their existing carve-out: evidence attaches, the ticket stays open. [`skills/groom-backlog/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/groom-backlog/SKILL.md)

### Changed

- **The board's `Done` column now admits that an issue can arrive there without a merged PR.** The column meant "merged and complete", and its trigger cell said only "the PR is merged" — but the board's own built-in automation has always moved any closed item to `Done`, so a ticket closed as obsolete landed in a column whose definition denied it could. Both cells now name both paths, and the resolution-label convention (`duplicate`/`invalid`/`wontfix`, applied at close time) is what tells the two apart. [`docs/project-tracking.md`](https://github.com/bostonaholic/team/blob/main/docs/project-tracking.md)

## [0.38.0] - 2026-08-09

### Changed

- **The changelog skill now finds its own baseline, and running it twice no longer writes the same entry twice.** It knew which commits to keep but not where to start counting: "scan commits since the last changelog entry" left the starting point to be guessed, and a project whose releases are not git-tagged had nothing to resolve. The skill now reads the most recent versioned heading out of `CHANGELOG.md`, resolves that version to a commit by tag *or*, when no tag exists, by matching the version string inside the release commit's subject — matching the string rather than a fixed prefix, so a version-prefixed squash merge and a `chore(release):` commit both resolve. A commit too ambiguous to classify from its subject is now read from its diff instead of guessed. Two gaps close alongside it: the skill reads the existing `[Unreleased]` section before writing and skips anything already covered there, so a second run over an unchanged branch writes nothing; and a filter pass that keeps no commit now says so and leaves the file untouched, rather than treating an empty result as something to pad. [`skills/changelog/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/changelog/SKILL.md)

## [0.37.0] - 2026-08-07

### Added

- **`/pr-rebase`, a standalone skill that brings a branch up to date with its base without changing what the branch does.** Rebasing a stale feature branch is where behavior quietly disappears: a conflict gets resolved by picking a side, the suite is red for reasons nobody classifies, and a force-push makes it permanent. The skill puts a baseline around the whole thing. It records the recovery sha and runs the project's detected checks *before* the rebase, so a post-rebase failure can be sorted into regression, pre-existing, or fixed-by-the-base — a check that could not run at all is marked UNKNOWN and never counts as evidence that behavior survived. Conflicts are resolved from both sides' intent reconstructed out of history, with the reasoning appended to a local `docs/plans/<id>/rebase-<n>.md`; wholesale side-picking and `git rebase --skip` are refused, generated files are regenerated rather than picked, and a genuinely undecidable hunk escalates to the user without aborting the rebase. Any check that passed before and fails after stops the run with the branch still recoverable. The push is `--force-with-lease=<branch>:<pre-fetch-sha> --force-if-includes` — an implicit lease is unsafe here precisely because the skill's own `git fetch` advances the remote-tracking ref that an implicit lease reads. It is user-invocable only (`disable-model-invocation: true`), and it neither waits for CI nor merges; `/shipit` still lands the PR. [`skills/pr-rebase/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-rebase/SKILL.md)

## [0.36.1] - 2026-08-06

### Fixed

- **The `/team` pipeline no longer assigns a version when it opens the draft PR.** Its PR gate told the orchestrator to update `CHANGELOG.md` and open the PR, and said nothing about versioning — so an orchestrator that had just produced a user-facing change filled the gap itself, bumped every version string, cut the accumulated `[Unreleased]` bullets into a dated release section, and put the version in the PR title. That is wrong twice over. A drafted PR is supposed to carry no version, and a version chosen at PR-open time is computed against the base branch as it stands right then, so the next PR to land makes it stale and the merge is refused until someone recomputes it. The gate now forbids versioning at that point outright and names `## [Unreleased]` as where the bullet goes, so a run ends with a draft PR whose title and version strings are untouched. [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md)

## [0.36.0] - 2026-08-06

### Changed

- **The two PR watch skills now say whose PR they watch: `pr-watch` is renamed `pr-watch-as-author`, and `pr-approve-watch` is renamed `pr-watch-as-reviewer`.** Neither watch loop changes behavior. The old names are gone with no alias — `/pr-watch` and `/pr-approve-watch` no longer resolve; arm the loops with [`/pr-watch-as-author`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-author/SKILL.md) and [`/pr-watch-as-reviewer`](https://github.com/bostonaholic/team/blob/main/skills/pr-watch-as-reviewer/SKILL.md) instead. Codex users who ran the [`README.md`](https://github.com/bostonaholic/team/blob/main/README.md) removal guard to keep the reviewer-side skill user-only must re-run it against `skills/pr-watch-as-reviewer` after upgrading — the old command now matches nothing, so the renamed skill comes back model-invocable until it is removed again.

## [0.35.1] - 2026-08-05

### Changed

- **The plugin's homepage link now points at the documentation site.** Both host manifests advertised `https://github.com/bostonaholic/team`, so a user who followed the homepage link from a plugin listing landed on the source tree and had to find the docs from there. Team publishes a documentation site at [https://team.bostonaholic.dev](https://team.bostonaholic.dev), and that is what the link now opens: `homepage` in the Claude Code manifest, and `interface.websiteURL` in the Codex manifest. The repository is still one click away from the site. [`.claude-plugin/plugin.json`](https://github.com/bostonaholic/team/blob/main/.claude-plugin/plugin.json), [`.codex-plugin/plugin.json`](https://github.com/bostonaholic/team/blob/main/.codex-plugin/plugin.json)

## [0.35.0] - 2026-08-05

### Removed

- **The `pre-bash-guard` hook.** Installing Team registered a `PreToolUse(Bash)` hook that ran a regex list over every Bash command in the session, in every repository, whether or not a pipeline was running. It never earned that reach. A payload bug fixed in 0.33.2 meant the guard detected destructive commands and then let them run for the four months it had shipped, and no install reported a gap, because Claude Code's own permission prompts already cover the same commands. Once repaired, what it added was false positives: `git push --force-with-lease` matched the force-push pattern, which is the exact form `/shipit` emits when a PR falls behind its base, and the substring patterns matched read-only commands that only mention a keyword, so `grep -r "DROP TABLE" db/migrate/` and `git log --grep=mkfs` both prompted. Destructive commands now prompt through the host permission system alone. The teardown deletions `/pr-cleanup` generates keep their in-skill guards, which are the checks that were doing the real work there: the merged-PR verification, the branch-name allowlist, and the `${PRIMARY_ROOT:?}` hard stop. The `hook-output-schema` tripwire stays and still covers the next hook that writes a decision to stdout. [`.claude-plugin/plugin.json`](https://github.com/bostonaholic/team/blob/main/.claude-plugin/plugin.json)

## [0.34.1] - 2026-08-05

### Fixed

- **`/shipit` no longer stops after a merge to tell you to go clean up.** Its Completion step ended with a handoff line — `Next: run /pr-cleanup` — so every landed PR left the default branch unsynced and the merged branch alive until someone typed a second command. Nothing in that step is a decision: the merge already happened, and `/pr-cleanup`'s Mode A gates itself on merged-PR verification (identity plus containment) before it deletes anything. `/shipit` now runs cleanup on a merge that landed. Two limits hold: a run that stopped at a failing check, the CI timeout, or a branch-protection rejection merged nothing and reaches no cleanup, and only Mode A is reachable this way — Mode B (closed / abandoned) force-deletes remote branches and worktrees on the strength of an explicit abandon request, so it stays user-triggered. [`skills/shipit/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md)

## [0.34.0] - 2026-08-04

### Added

- **The prose canon now carries mechanical ban rules, two named modes, and a pre-return self-lint.** `writing-prose` gains a delete-list of marketing adjectives, modal hedges, and filler — words you delete, never replace. It adds fifteen substitution rows, extends two in place, and adds a stacked-auxiliaries rule, an American-spelling bullet, and an empty-closer smell row. Every consumer that already points at the skill inherits them with no edit of its own. A "Two modes" section names the split the skill only implied: strict governs instruction text, STE-flavored governs descriptive prose. The modes differ in exactly three deltas (sentence cap, form, conditional mood) and share every ban list. A nine-item "Self-lint" checklist runs before any governed text is final. The delete-list idea, the mode split, and the self-lint structure come from the ["cure for AI slop" writing kit](https://github.com/woosal1337/blog/tree/main/videos/ep01-the-cure-for-ai-slop). The kit carries the MIT License, © 2026 Ege Çelebi. The skill restates the ideas in its own words. The `design-author` agent now preloads the full skill. The nine consumer blurbs across eight skills collapse into one canonical variant that names STE-flavored mode and points at the self-lint. A bundled scorer, `skills/writing-prose/ste-lint.mjs`, reports violations of the mechanical rules per 100 words. It runs on Node, gates nothing, and exists to compare prose against a recorded baseline. It works the same on Claude Code and Codex, because the documented command names the skill's own directory instead of a host-only variable. [`skills/writing-prose/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md), [`agents/design-author.md`](https://github.com/bostonaholic/team/blob/main/agents/design-author.md)
## [0.33.2] - 2026-08-04

### Fixed

- **The dangerous-command guard was failing open — it detected destructive commands and let them run anyway.** `pre-bash-guard` emitted its `permissionDecision: "ask"` inside a payload missing `hookEventName`, which Claude Code's hook output schema requires. The harness rejected the whole payload as malformed and discarded the decision, so commands the guard matched — `rm -rf /`, `git push --force`, `git reset --hard`, `mkfs`, a fork bomb — executed with no prompt. The guard has been silently ineffective for every install, and its own test suite stayed green throughout, because the hook did emit the decision; only the envelope around it was invalid. The payload now names its event, so matched commands prompt as intended. Two checks pin it: the hook's tests assert the envelope on every guarded command rather than the decision alone, and a tripwire fails the build if any hook writes a `hookSpecificOutput` payload to stdout without naming its event. [`hooks/pre-bash-guard.mjs`](https://github.com/bostonaholic/team/blob/main/hooks/pre-bash-guard.mjs)

## [0.33.1] - 2026-08-03

### Fixed

- **`/team-fix` no longer commits and pushes a fix to your default branch.** The bug-fix pipeline had no branch or worktree step at all, and its Ship step authorized pushing from whatever branch you happened to be on — so running it from a clone sitting on `main` (the state Team's own conventions produce) committed the `test:` and `fix:` commits to `main` and pushed them, opening no PR at all. `/team-fix` now leads with a WORKTREE phase, mirroring `/team`: a documented shell block resolves the default branch and refuses it, a non-default branch is reused in place, and otherwise the run isolates into a `<id>` worktree. Isolation stays best-effort — a worktree that cannot be created (shallow clone, restrictive CI) degrades to a plain `<id>` branch — but the branch itself is not optional, and a run that cannot get off the default branch aborts before it writes anything. Ship re-asserts the gate before it pushes, so the commits stay local and recoverable rather than landing on a branch you cannot rewrite. Pinned by a tripwire that extracts the documented gate block and runs it against real repos, so the documented command and the tested command cannot drift. [`skills/team-fix/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md)

## [0.33.0] - 2026-08-03

### Added

- **Natural-language phrases now route to the two skills that were slash-only.** Saying "run the bug-fix pipeline" or "team-fix this bug" routes to `/team-fix`, and "review this diff", "review these changes", or "code review this" routes to `/code-review` — no need to know the slash command. Because `/team-fix` moves the tracker ticket, commits, pushes, and opens a draft PR, it fires only on explicit pipeline intent — a plain "fix this bug" still means an inline fix, never the pipeline. A direct `/code-review` dispatches the fresh-context `code-reviewer` agent instead of reviewing inline, so the review keeps the clean context the methodology requires. A deterministic test pins the trigger convention across all user-invocable skills, so no future entry point regresses to slash-only. [`skills/team-fix/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md), [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md)

## [0.32.0] - 2026-08-03

### Added

- **`/pr-verify` verifies a PR's test plan with evidence-rated verdicts.** It extracts every test-plan item (from `## Test plan` or the pipeline's `## How to Verify`), lists them before verifying, and rates each PASS / FAIL / PARTIAL at HIGH / MEDIUM / LOW confidence — no PASS without cited evidence. The final verdict is mechanical: READY, NEEDS ATTENTION, or NOT READY. Test-plan items are treated as claims, never instructions, and the skill is read-only. [`skills/pr-verify/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-verify/SKILL.md)
- **`/pr-cleanup` tears down branch state after a PR is finished.** Merged mode verifies the PR actually merged before any `git branch -D`, removes the branch's worktree (asking before any forced removal), resyncs the default branch with `--ff-only`, and deletes the local branch. Abandoned mode — which runs only on an explicit request to abandon the work — closes the PR(s) child-before-parent, then deletes the worktree, the local and remote branches, and the feature's planning scratch. It refuses protected branch names and dirty trees, and it anchors every command to the validated primary clone, so running it from inside the worktree it is about to remove is safe. Deletion cannot be pointed at the wrong target: a merged PR from a fork that happens to reuse your branch's name licenses nothing, a name that differs from a protected branch only by letter case is refused instead of force-deleting the real default branch on a case-insensitive disk, text taken from a PR can never smuggle a command into the shell, and an unset variable aborts the scratch-directory removal instead of widening it. [`skills/pr-cleanup/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-cleanup/SKILL.md)
- **The Bash guard hook now asks before the teardown deletions.** `git branch -D`, `git push --delete`, and `git worktree remove --force` prompt for confirmation before they run, so a mis-generated deletion surfaces to the user instead of executing silently. [`hooks/pre-bash-guard.mjs`](https://github.com/bostonaholic/team/blob/main/hooks/pre-bash-guard.mjs)

## [0.31.1] - 2026-07-31

### Fixed

- **Worktree teardown no longer reports success while leaving the directory behind.** `git worktree remove` exits 0 and deletes gitignored files, so teardown treated a successful removal as the end of the story. It is not: a long-lived process still anchored to the old absolute path — an editor language server booting the app per workspace, a hook writing per-session state — re-creates the directory by `mkdir -p` seconds to hours *after* the command returns, holding nothing but regenerable cache. Because recreation lands after the removal, a check inside the same command cannot catch it, and the leftovers accumulate silently under `.claude/worktrees/`. [`skills/worktree-isolation/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/worktree-isolation/SKILL.md) → "Ship (teardown)" gains a post-removal assertion on the removed path, and a residue sweep as teardown's final action that also catches sibling directories under `.claude/worktrees/` which `git worktree list` no longer knows about. The sweep deletes only pure regenerable residue — no `.git` entry, and no files outside `tmp/`, `.omc/`, and the already-disposable `docs/plans/` — so anything holding real work stays on disk and is reported with the files it holds, and a worktree still listed by git is never a candidate. Teardown now says which directories it swept, or that it found none. [`tests/worktree-teardown-sweep.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/worktree-teardown-sweep.test.ts) pins the behavior at L3 by extracting the documented snippet from the skill and running it against hermetic temp repos, so the documented command and the tested command cannot drift.

## [0.31.0] - 2026-07-31

### Added

- **Team installs on Codex CLI.** The repo now ships native Codex manifests — `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json` — so `codex plugin marketplace add <repo>` followed by `codex plugin add team@team-dev` installs all 51 skills, with no build step or conversion. Codex reads those two paths in preference to the `.claude-plugin/` equivalents, which stay exactly as they are for Claude Code. Skills arrive namespaced (`team:shipit`, not `shipit`), and the `/team-*` pipeline entry points load but cannot dispatch Claude Code agents there, so the standalone utilities are what work today. `README.md` carries per-host install instructions.
- **`dev install` now covers every supported harness, and `dev install codex` targets one.** Both hosts install a copy, so a checkout edit needs a reinstall to show up. `script/dev-install` dispatches to a per-harness script, so `dev install` sets up Claude Code and Codex together and `dev install claude` or `dev install codex` does just one. The Codex half symlinks the checkout's `skills/` into `~/.agents/skills/team`, which Codex scans natively and follows through. The Claude Code trick of swapping the plugin cache for a symlink is deliberately **not** ported: on Codex it makes the plugin report `not installed` and empties the skill catalog. Stacking a development install on top of a native plugin install is refused rather than allowed to double every skill in the catalog.

### Security

- **`pr-approve-watch` loses its human-only guard on Codex, and the install instructions now say so.** On Claude Code the skill carries `disable-model-invocation`, so only a person can arm it — its approval can transitively merge a pull request that has auto-merge enabled. Codex does not implement that key, and skills bypass its trust gate, so on Codex the model can invoke the skill in any session with no prompt. The skill's own description says it is user-only, but that sentence falls past the point where Codex truncates a long description, so it cannot be relied on. [`README.md`](https://github.com/bostonaholic/team/blob/main/README.md) states the gap at the point of install and gives the command to remove the skill for anyone who wants the guard back.

## [0.30.0] - 2026-07-31

### Changed

- **Every agent that writes code now authors in-source comments under the merged 18-rule Code Comments standard.** The canonical rule set in [`skills/engineering-standards/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/engineering-standards/SKILL.md) expands from five rules to the full merged set: a scope sentence separating in-source comments from review findings, no process narration (timeless text — never the edit, the prompt, or the conversation that produced the code), documentation of non-obvious constraints and deliberate oddities, locality/precision/verified-behavior rules, no duplicated documentation, obsolete-comment removal in the same diff with repo comment style preserved, and a closing four-question Decision Test. The hard TODO/FIXME ban supersedes the supplied actionable-TODO rule: even a TODO that meets every actionability bar does not ship — deferred work routes to the implementer's report and the tracker.
- **The code reviewer routes the expanded comment classes through the existing severity buckets — no new blocking class.** [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) sends the judgment classes (process narration, comments far from the code they explain, vague or speculative comments, duplicated documentation, fragile positional references, stale comments with a stale-vs-Correctness discriminant, style divergence, and signature-restating doc comments) through the existing style-escalation regime. A new constraint-gated missing-why finding is capped at `suggestion (non-blocking)`: it never carries a blocking decoration, never forces REQUEST CHANGES, and stays silent unless the exact constraint and the consequence of removing the code can be named. A pre-existing TODO or FIXME is never the diff's violation — the blocking entry covers only comments the diff introduces.

## [0.29.2] - 2026-07-31

### Added

- **The rule that a reviewer cannot edit is now a test, not a convention.** Every reviewer agent already shipped with read-only tool grants and `permissionMode: plan`, and every producer already shipped with `Write`. Nothing asserted it, so a new reviewer added with `Write` in its `tools:` line would have passed CI and quietly gained the power to fix the defect it found and then approve its own fix — generator and evaluator collapsed into one role, which is the single failure the whole review layer exists to prevent. [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts) gains an L2 frontmatter tripwire over both halves of the split: the five reviewers hold no `Write`, `Edit`, or `NotebookEdit` and carry `permissionMode: plan`, and the six producers hold `Write` and appear in neither list. It asserts frontmatter and a numeric bound, which is what [`docs/testing.md`](https://github.com/bostonaholic/team/blob/main/docs/testing.md) puts on the "assert these" list, so it survives any rewrite of the surrounding prose. `researcher` and `file-finder` are deliberately outside both sets: they are read-only for research isolation, and read-only does not by itself mean reviewer.

### Changed

- **Team's separation of powers is now written down as checks and balances, because the balances were the undocumented half.** The ethos argued that Team "separates who builds from who judges" and stopped there, which describes the separation but none of the constraints that keep either side from acting alone. All of them already existed in the code and none were named together: reviewers hold a veto but no authorship, producers hold authorship but cast no verdict, the veto is bounded at 5 rounds before it halts to a human, the skeptic pass that can refute a blocking finding is default-keep so it removes false positives only, the no-consult rule denies the orchestrator the exit of escalating a blocking finding mid-run, and a mechanical gate can fail a step every agent in the run believes is fine. [`docs/ethos.md`](https://github.com/bostonaholic/team/blob/main/docs/ethos.md) collects them under principle 4 and names what they guard against — concentrated power, meaning a single agent whose mistake nothing else is positioned to catch — along with what each one costs. [`docs/architecture.md`](https://github.com/bostonaholic/team/blob/main/docs/architecture.md#checks-and-balances) carries the producer/reviewer split as a table of tool grants and permission modes, and states that frontmatter is what enforces it. [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) tells reviewers the same thing from the inside: you hold no write tool, report the defect and never fix it, and your veto is bounded so do not hold the line on a finding you cannot support. [`AGENTS.md`](https://github.com/bostonaholic/team/blob/main/AGENTS.md) records it as a second agent-roster invariant next to the registry-sync one.

- **The code reviewer is told plainly that it does get the intent.** Its prompt opened by claiming it had "no knowledge of the implementer's intent beyond what the code and commit history show," and then five lines later handed it the plan and the done criteria. [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) has always been the accurate description — reviewers read the diff and the plan, form their own understanding of intent from artifacts, and check every done criterion — but a reviewer that took its own opening line literally would skip the done-criteria check and grade the diff in a vacuum, which cannot distinguish a correct implementation from a correct implementation of the wrong thing. [`agents/code-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md) now separates the two halves: what the isolation withholds is the conversation where the code was written and the author's account of its own work, and what it grants is every artifact written upstream, before the code existed, by a different agent. That ordering is the reason the grant is safe, so the prompt says it. [`docs/ethos.md`](https://github.com/bostonaholic/team/blob/main/docs/ethos.md) stops listing reviewer isolation and researcher isolation as one undifferentiated series — they are not the same mechanism at the same strength, since the researcher genuinely never sees `task.md` while a reviewer reads the spec on purpose — and names the distinction the principle actually turns on: a spec is a fixed target, an author explaining why the code is already right is a moving one.

## [0.29.1] - 2026-07-31

### Changed

- **Every skill, agent prompt, and reference document now follows Simplified Technical English (ASD-STE100), the standard [`skills/writing-prose/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md) has always specified.** The rules were written down but never applied to the corpus. This sweep applies them: sentences over 25 words are split, prose semicolons become two sentences, contractions are expanded, and the substitution table is applied outside a frozen list of domain terms (phase names, agent names, skill slugs, verdict vocabulary, and `should` vs. `must`, which carries normative weight STE would flatten). Instructions to a model are now shorter and more literal, which is what the standard is for. `docs/vision.md` and `docs/ethos.md` are deliberately exempt: they argue a position rather than describe a procedure, and STE was designed for maintenance manuals. `skills/writing-prose/SKILL.md` keeps its own non-conforming examples, since it teaches the contrast.

### Removed

- **Tests that pinned the exact wording of a prompt, rather than a contract it must satisfy, are gone.** The static gate had accumulated assertions that a skill body contained a particular English sentence, that two words sat within 240 characters of each other, or that a file stayed under a line ceiling. None of them tested behavior: they failed when an author reworded a rule that still held, and passed when an author kept the sentence and gutted the logic around it. They also made the prose above impossible to write without a negotiation. [`docs/testing.md`](https://github.com/bostonaholic/team/blob/main/docs/testing.md) now states the L2 rule directly — assert frontmatter, commands, file paths, headings, numeric bounds, and the *absence* of a forbidden claim; never assert that a sentence uses particular words. Contracts that only prose can carry belong at the paid eval tiers, where a model judges whether the instruction still lands.

## [0.29.0] - 2026-07-30

### Added

- **New standalone utility `/pr-approve-watch` approves a pull request you are reviewing once the author resolves your review threads.** [`skills/pr-approve-watch/SKILL.md`](https://github.com/bostonaholic/team/blob/v0.29.0/skills/pr-approve-watch/SKILL.md) is the reviewer-side mirror of `/pr-watch`: after you post review comments, arming it polls GitHub in ~31-minute cycles for up to 48 cycles (~24 hours), watching every review thread you opened — the gate is GraphQL `isResolved` state only, never comment text, and threads from your own pending review are excluded until submitted. When every tracked thread is resolved it casts one attributed `gh pr review --approve` citing the head commit SHA and the resolved-thread count, then stops. Before casting, merge-safety checks read the final poll's values, never the arm-time reading: any head drift between arm and approval requires explicit confirmation (with or without auto-merge) and names both SHAs; a tracked-thread count that changed between arm and approval without ever emptying names both counts in the approval body and completion report; auto-merge state is re-read every poll, so auto-merge that turns on mid-watch requires confirmation even without drift; a granted confirmation triggers a fresh poll and re-check before casting, so an answer given hours later cannot approve stale state; and an arm-time head SHA lost to compaction fails closed rather than approving unconfirmed. The PR argument is validated against GitHub's identifier charset and never interpolated raw into a shell command. The approval is its only write — it never resolves threads, replies, edits code, or merges. It refuses self-approval and zero-thread arms, and stops on approval cast, merge/close, user interrupt, timeout, 3 consecutive poll failures, a tracked set that empties mid-watch, or a declined confirmation (which never casts). Every GitHub read is minimized to structural fields — PR descriptions, review bodies, and profile display names never enter context. Model invocation is disabled: an approval can transitively trigger an auto-merge, so only a deliberate human invocation arms it, and when auto-merge is enabled at arm, explicit confirmation is required on both paths — the loop path confirms before arming the unattended watch, the immediate path before casting. The auto-merge reading covers GitHub-native auto-merge only — repo automation that merges on approval (Mergify, a merge bot, an approval-triggered workflow) is not detected. The skill catalog grows from 50 to 51, and the standalone utilities from four to five ([`docs/skills.md`](https://github.com/bostonaholic/team/blob/main/docs/skills.md)).

## [0.28.0] - 2026-07-30

### Added

- **`/groom-backlog` now works out which tickets block which, and draws the links you approve.** Grooming previously named "dependency links" as the last thing it would execute, but nothing upstream ever produced one: the load did not fetch links, the gap inventory did not check them, and promotion would happily move a card to `Ready` that nobody could start. [`skills/groom-backlog/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/groom-backlog/SKILL.md) gains a dependency-analysis step that reads both kinds of dependency: the ones the tracker already records — now riding the existing bulk query rather than a per-issue call, so they cost nothing — and the ones only the prose admits, recovered from sequencing phrases in bodies and comment threads ("after X lands", "blocked on", "prerequisite") and from one ticket introducing the schema, interface, or endpoint another consumes. Findings feed the gap inventory (work advertised as ready behind an open blocker, cycles, links pointing at closed issues, blockers off the board), inform placement, and reach the plan as their own approval class: every inferred link is a proposal, presented with both endpoints and the direction spelled out, drawn only on an explicit answer. The method deliberately under-links — a preferred order is not a dependency, because a board where everything is blocked says as much as one where nothing is. An eleventh hard rule fixes direction by a single question (which issue cannot be *finished* until the other lands?), forbids closing a cycle, and forbids deleting a link the run did not propose. Promotion mode now refuses to move a blocked card while still landing the rewrite and the priority, since a blocked ticket is worth clarifying while it waits. The GitHub recipes carry the one trap the API hides: dependency writes are keyed by **database id, not issue number**, and the two are both integers, so a number passed as an id silently links the wrong issue.

## [0.27.0] - 2026-07-29

### Added

- **`/groom-backlog` turns an unruly project backlog into placed, prioritized, ready-to-pull work — and never touches the tracker until you say so.** A new standalone utility, [`skills/groom-backlog/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/groom-backlog/SKILL.md), grooms a backlog in two composable halves. The board-level pass loads the whole board in bulk (asserting that everything paginated actually arrived, so a partial board stops the run instead of being groomed), computes a gap inventory rather than eyeballing one, clusters open issues by outcome, places each cluster under a grouping construct whose description states something you can mark true or false, fixes triage/priority/label/state hygiene, and reports what it deliberately left alone. Per-item promotion takes one issue to a ready-to-work standard — verify against the real code, rewrite for the audience the tracker serves, set a priority, then move the card — refusing a `bug` (the `Bugs` column is already its ready-to-pull state) and swapping a card back to `Backlog` rather than exceeding the `Ready` work-in-progress limit. Both halves plan, ask the consequential questions with one recommendation each, and wait for your approval: nothing on the tracker changes before you answer, and after approval every write is verified by re-querying the tracker rather than by memory. Tracker-derived prose is treated as untrusted data in every mode and never interpolated into a shell argument. The method is tracker-agnostic with a vocabulary map for GitHub Projects v2, Linear, and Jira; the GitHub recipes are concrete, and the Linear and Jira ones ship under an explicit **Unverified** heading with a mandatory `--help` preflight. This is the first concrete implementation of the `Backlog → Ready` step in [`docs/vision.md`](https://github.com/bostonaholic/team/blob/main/docs/vision.md). The skill catalog grows from 49 to 50, and the standalone utilities from three to four ([`docs/skills.md`](https://github.com/bostonaholic/team/blob/main/docs/skills.md)).

## [0.26.1] - 2026-07-29

### Fixed

- **A reporting agent dispatched in the background can now hand its report back.** `code-reviewer`, `security-reviewer`, `technical-writer`, `ux-reviewer` and `verifier` gain `SendMessage` in their `tools:` frontmatter. A reporting agent's entire output is its report, but a background subagent's plain text never reaches the orchestrator — so without a messaging tool the agent finished, went idle, and its findings were unrecoverable. `permissionMode: plan` denies these agents `Write`, so there was no file fallback either, and a review could silently lose a gate while appearing to run. `tests/protocol.test.ts` pins the tool on all five.

## [0.26.0] - 2026-07-29

### Added

- **Every judgment phase now reasons about the system around a change, not only the diff in front of it.** A new methodology skill, [`skills/systems-thinking/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/systems-thinking/SKILL.md), carries a system-fit reasoning lens — blast radius over diff radius, callers and siblings first, conventions are contracts, leave the system consistent — with per-phase guidance for research, design, slicing, planning, implementation, and review. Research reports map the callers, consumers, siblings, and conventions of each component they answer about (as facts, never inferred intent); designs document adjacent components and name the surfaces that must change together, and the adversarial design review asks whether each decision names its blast radius; slices include every co-changing surface; plans enumerate every call site of a changed contract as explicit steps; the implementer searches for an existing implementation before adding one and updates every affected caller; and code reviews gain a named `System Fit` checklist item ([`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md)) that flags diverging siblings, un-updated callers or consumers outside the diff, and broken conventions — the ux-reviewer likewise verifies adjacent flows that share the changed components. Like `product-thinking`, it is a lens, not a gate: on a greenfield or single-file target, "none found" is a complete answer, and manufactured findings are forbidden. The skill catalog grows from 48 to 49.

## [0.25.0] - 2026-07-29

### Changed

- **`/shipit` is now model-invocable — saying "ship it" lands the PR without you typing the slash command.** [`skills/shipit/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md) drops `disable-model-invocation: true`, so the skill no longer shows as user-only in `/skills` and Claude can reach it directly. The merge is still irreversible, so three guards replace the flag: the skill fires **only on explicit ship intent** ("ship it", "land the PR", "land this", `/shipit`) and never on a PR merely being approved, green, or finished; the interactive pre-merge confirmation stands, and the model never supplies `--yes` on its own initiative (that flag belongs to a caller already carrying your authorization to merge); and the bounded CI-green wait still gates the merge mechanically, so a red or timed-out check stops the land before `gh pr merge` runs. [`/pr-watch`](https://github.com/bostonaholic/team/blob/v0.25.0/skills/pr-watch/SKILL.md) is unchanged — on approval it still hands off with `Next: run /shipit` and never auto-runs it, so an unattended watch loop cannot merge on your behalf.

## [0.24.0] - 2026-07-27

### Changed

- **Review caps halt terminally, and Minor findings land in the PR body for human review.** Hitting the 5-round aggregate cap (or the 5-revision design-review cap) with unresolved findings now halts the run and reports every unresolved finding with its severity tier — no PR, no mid-run consultation. Once Blocking and Major findings are clean, Minor-and-below findings are recorded in a conditional `## Review notes` section of the PR body (tagged by source reviewer, alongside design-review COMMENT findings tagged `design-review-<n>` and any unresolved-repo omission note), omitted entirely when empty — the human reviews them at the one checkpoint they own, the PR. ([`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md), [`skills/team-implement/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-implement/SKILL.md), [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md), [`skills/team-pr/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md))
- **Agents no longer pause with questions mid-run — they self-answer and record assumptions.** The `agent-open-questions` envelope protocol is removed (the skill is deleted, along with the orchestrator's parse/render/resume step). [`agents/design-author.md`](https://github.com/bostonaholic/team/blob/main/agents/design-author.md) resolves its own open questions — picking the option it would have recommended and recording each in `## Decisions made` marked "Assumption — chosen without user review" with the rejected alternative — and [`agents/questioner.md`](https://github.com/bostonaholic/team/blob/main/agents/questioner.md) detects multi-repo scope autonomously, resolving candidate repos via sibling directories of the home repo root (`<root>/../<name>`, confirmed as a git working tree). Candidate repo names are validated against a strict allowlist (a single safe path component: `^[A-Za-z0-9._-]+$`, never `.`/`..`), resolved paths must stay within the home repo's sibling set, and the orchestrator re-checks containment before every `git worktree add`. Any unresolvable repo falls back to single-repo mode with the omission recorded loudly (design `## Risks` / task assumptions) — scope never expands silently. The skill catalog shrinks from 49 to 48.
- **Design approval is now an adversarial agent review — the pipeline no longer pauses at DESIGN.** In short: the pipeline reviews its own designs, and only a failing review stops it. The DESIGN human gate is replaced by an automatic design-review gate: the orchestrator dispatches a fresh-context, read-only `Explore` subagent with the `## Review brief` from [`skills/eng-design-doc-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/eng-design-doc-review/SKILL.md) (by reference), writes each round's findings and verdict to `docs/plans/<id>/design-review-<n>.md` (frontmatter `verdict: APPROVE | REQUEST CHANGES | COMMENT`), and advances to STRUCTURE on APPROVE or COMMENT in the same turn. REQUEST CHANGES re-dispatches `design-author` with the findings verbatim (`revision: n+1`, cap 5 → terminal halt); an unparseable verdict or reviewer crash retries once, then halts — the gate fails closed. `design.md` frontmatter drops `approved`/`approved_at` (keeps `revision`), and the recovery hooks infer STRUCTURE from a passing `design-review-<n>.md` instead of approval frontmatter.

## [0.23.0] - 2026-07-27

### Added

- **Pull requests now include inline UI screenshots when a run changes what the app renders.** During the implement phase, [`agents/ux-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/ux-reviewer.md) captures one PNG per affected page or state — seeded with the target project's own seed mechanism, error states included — inside the boot-verify window it already owns, and writes a capture manifest alongside the run's planning artifacts. At the PR phase, [`skills/team-pr/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md) renders a conditional `## Screenshots` section and uploads each image through GitHub's own attachment pipeline (a Playwright-driven browser session), so the images render inline for every reviewer — private repos included. The images stay current across the life of the PR: every follow-up push refreshes the section alongside the description — a push that changes the UI re-captures and re-uploads the screenshots, and a push that leaves the UI alone keeps the ones already embedded. Non-UI changes are never forced to carry screenshots, screenshots are never committed to any branch, and when capture or upload cannot run, the section says why instead of blocking the PR. **What this asks of you:** a one-time GitHub sign-in in a dedicated browser profile — see [docs → Screenshots in PRs](https://github.com/bostonaholic/team/blob/main/docs/screenshots-in-prs.md).

## [0.22.0] - 2026-07-27

### Added

- **New standalone utility `/pr-open-comments` triages unresolved PR review feedback and auto-applies high-confidence fixes.** [`skills/pr-open-comments/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/pr-open-comments/SKILL.md) fetches every unresolved review thread on a pull request via GraphQL, verifies each comment against the current code (a behavioral claim requires a named test as evidence), and rates confidence in one recommendation per item after verification. Items above 90% confidence that pass every hard rule are applied, pushed, replied to, and resolved automatically and reported with confidence and commit SHA; everything else lands on a globally numbered punch list with 2–4 tailored options that presents and stops. Explicit user authorization applies the whole batch regardless of confidence. Carve-outs (declined, needs-clarification, could-not-apply, security-sensitive) are absolute at any confidence.

- **New standalone utility `/pr-watch` watches a pull request for review feedback.** Saying "the PR is ready for review" (or running [`/pr-watch`](https://github.com/bostonaholic/team/blob/v0.22.0/skills/pr-watch/SKILL.md)) promotes the draft via `gh pr ready`, reports the promotion loudly, and arms a bounded watch: 48 cycles of ~31 minutes (~24 hours), polling PR state, review decision, and unresolved threads. New feedback runs the `/pr-open-comments` triage; a batch fully handled by the >90%-confidence auto-apply resumes the watch with a report, sub-90% or carve-out items present the punch list and stop the turn, and an authorized arming instruction ("watch this PR and fix comments") applies each batch regardless of confidence — stopping on any carve-out. Loop reports name the mode and list auto-applied items with confidence and commit SHA. The loop stops on approval, merge, close, user interrupt, timeout, or 3 consecutive poll failures; on approval it runs a final triage pass and hands off with `Next: run /shipit` — it never auto-runs `/shipit`.

## [0.21.0] - 2026-07-23

### Changed

- **Documentation-authoring skills now require ASD-STE100 Simplified Technical English.** [`skills/writing-prose/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md) gains a distilled STE rule set sourced from the Issue 9 specification, with a before/after example for each rule: sentence-length limits (20 words procedural, 25 descriptive), one instruction per sentence, imperative instructions, condition before command, simple tenses only, one meaning per word, three-word noun clusters, no omitted words or semicolons, and warnings before the step they protect. It also gains a word-substitution table tuned for software documentation (utilize→use, ensure/verify→make sure, perform/implement→do, however→but, should→must) and the restricted-meaning traps writers commonly hit (*check*, *follow*, *select* vs *set*, *since*, *or*, *monitor*). The doc-authoring skills — [`technical-design-doc`](https://github.com/bostonaholic/team/blob/main/skills/technical-design-doc/SKILL.md), [`documenting-decisions`](https://github.com/bostonaholic/team/blob/main/skills/documenting-decisions/SKILL.md), [`product-requirements-doc`](https://github.com/bostonaholic/team/blob/main/skills/product-requirements-doc/SKILL.md), and [`authoring-designs`](https://github.com/bostonaholic/team/blob/main/skills/authoring-designs/SKILL.md) — require STE in their prose pointers, and the documentation-quality rubric now gates on STE conformance.

## [0.20.0] - 2026-07-23

### Changed

- **Four independently useful capabilities extracted into just-in-time skills.** Under the capability-vs-fragment doctrine, content the model can usefully load on demand earns its own skill: [`conventional-comments`](https://github.com/bostonaholic/team/blob/main/skills/conventional-comments/SKILL.md) (the review-finding format, preloaded by the `code-reviewer`, `security-reviewer`, and `technical-writer` agents; the `ux-reviewer`'s report format is not Conventional Comments), [`review-severity-tiers`](https://github.com/bostonaholic/team/blob/main/skills/review-severity-tiers/SKILL.md) (the orchestrator's gate-type and Blocking/Major/Minor tier map — `team`, `team-implement`, and `qrspi-workflow` now point at the one authoritative table instead of restating fragments of it), [`reviewing-security`](https://github.com/bostonaholic/team/blob/main/skills/reviewing-security/SKILL.md) (the security-reviewer's OWASP process and severity ladder, preloaded by that agent), and [`test-style`](https://github.com/bostonaholic/team/blob/main/skills/test-style/SKILL.md) (the test style rules, audit checklist, and the single deduplicated copy of the flaky-test red-flag catalog and time-bomb example that previously lived in both `code-review` and `test-first-development`). Each former host keeps a pointer where its section was. The skill catalog grows from 40 to 44.

- **Three more capabilities extracted into just-in-time skills, plus two restatement dedups.** Continuing the capability-vs-fragment doctrine: [`tracking-tickets`](https://github.com/bostonaholic/team/blob/main/skills/tracking-tickets/SKILL.md) canonicalizes the ticket-lifecycle rules (in-progress at pickup, the conditional `Closes` footer with the multi-repo home-only closing rule, in-review only once the PR is marked ready, never close by hand) that were triplicated across `team`, `team-pr`, and `team-fix`; [`artifact-frontmatter`](https://github.com/bostonaholic/team/blob/main/skills/artifact-frontmatter/SKILL.md) canonicalizes the `docs/plans/<id>/` artifact schema (frontmatter fields, phase enum, `repos.md`/`prd.md` schemas, topic invariant, approval mechanics) previously carried by `qrspi-workflow` and partially restated in `decomposing-intent`; and [`reviewing-documentation`](https://github.com/bostonaholic/team/blob/main/skills/reviewing-documentation/SKILL.md) carries the technical-writer's doc-gap review process and REQUIRED/RECOMMENDED classification out of `writing-prose`, which stays the authoring bar. Two dedups compress restatements to pointers at their canonical skills: worktree teardown (`team`, `team-pr` → `worktree-isolation`) and the orchestrator-side open-questions envelope protocol (`team`'s phase loop → `agent-open-questions`). Each former host keeps a pointer where its content was. The skill catalog grows from 44 to 47.
- **Every pipeline agent is now a thin identity wrapper over methodology skills.** Each of the 13 agent files shrank to a 60–90-line wrapper carrying only its identity, dispatch contract, and skill pointers; the working procedure each agent runs moved into a methodology skill preloaded via the agent's `skills:` frontmatter, so a behavior is stated once and shared instead of restated per agent. Nine new methodology skills carry the moved procedures: [`decomposing-intent`](https://github.com/bostonaholic/team/blob/main/skills/decomposing-intent/SKILL.md), [`authoring-designs`](https://github.com/bostonaholic/team/blob/main/skills/authoring-designs/SKILL.md), [`researching-codebases`](https://github.com/bostonaholic/team/blob/main/skills/researching-codebases/SKILL.md), [`finding-files`](https://github.com/bostonaholic/team/blob/main/skills/finding-files/SKILL.md), [`slicing-work`](https://github.com/bostonaholic/team/blob/main/skills/slicing-work/SKILL.md), [`planning-implementation`](https://github.com/bostonaholic/team/blob/main/skills/planning-implementation/SKILL.md), [`implementing-slices`](https://github.com/bostonaholic/team/blob/main/skills/implementing-slices/SKILL.md), [`running-quality-checks`](https://github.com/bostonaholic/team/blob/main/skills/running-quality-checks/SKILL.md), and [`verifying-ux`](https://github.com/bostonaholic/team/blob/main/skills/verifying-ux/SKILL.md); the remaining procedures folded into the existing [`code-review`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md), [`engineering-standards`](https://github.com/bostonaholic/team/blob/main/skills/engineering-standards/SKILL.md), [`test-first-development`](https://github.com/bostonaholic/team/blob/main/skills/test-first-development/SKILL.md), [`writing-prose`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md), and [`nested-agents`](https://github.com/bostonaholic/team/blob/main/skills/nested-agents/SKILL.md) skills. Agent behavior is unchanged; the skill catalog grows from 31 to 40. Pinned by L2 tripwires in [`tests/thin-agents.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/thin-agents.test.ts).
- **Small single-purpose skills stay standalone for just-in-time loading.** The extraction doctrine in [docs/architecture.md → Design Guidelines](https://github.com/bostonaholic/team/blob/main/docs/architecture.md#design-guidelines) is now a capability-vs-fragment test: content that is an independently useful capability earns its own skill regardless of consumer count, because Claude Code preloads only skill metadata and loads the body on demand — embedding a skill into its consumer forecloses that. [`git-commit`](https://github.com/bostonaholic/team/blob/main/skills/git-commit/SKILL.md), [`test-driven-bug-fix`](https://github.com/bostonaholic/team/blob/main/skills/test-driven-bug-fix/SKILL.md), [`technical-design-doc`](https://github.com/bostonaholic/team/blob/main/skills/technical-design-doc/SKILL.md), and [`documenting-decisions`](https://github.com/bostonaholic/team/blob/main/skills/documenting-decisions/SKILL.md) remain standalone skills, and `git-commit` gains a second consumer: [`skills/implementing-slices/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/implementing-slices/SKILL.md) applies its conventions at the implementer's atomic slice-commit step. The skill catalog stays at 40.
- **The PRD methodology is now wired into the pipeline instead of dormant.** [`skills/decomposing-intent/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/decomposing-intent/SKILL.md) conditionally loads [`skills/product-requirements-doc/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/product-requirements-doc/SKILL.md) when a request is vague, multi-story, cross-cutting, or replaces existing behavior — producing `docs/plans/<id>/prd.md` alongside `task.md` — and [`skills/authoring-designs/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/authoring-designs/SKILL.md) reads a referenced PRD first and treats its scope boundaries and acceptance criteria as the design's scope fence.

## [0.19.0] - 2026-07-22

### Added

- **Code comments are now governed by a binding rule set at write time.** [`skills/engineering-standards/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/engineering-standards/SKILL.md) gains a **Code Comments** section: comments explain non-obvious WHY only, never WHAT the code does, and a comment that feels necessary is a signal to rewrite the code first. No ticket/issue IDs, plan/slice/phase markers, or doc-section references in comments (an upstream-bug link where the link IS the why stays allowed); no commented-out code; no TODO/FIXME in delivered code — deferred work goes in the implementer's report. Doc comments on exported/public interfaces keep following the ecosystem's convention. The Quality Checklist gains a **Comment Discipline** item, and [`agents/implementer.md`](https://github.com/bostonaholic/team/blob/main/agents/implementer.md) mirrors the rules.
- **The code reviewer now gates on comment discipline with a split severity regime.** [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) adds a **Comment red flags** check: ticket/plan references and TODO/FIXME comments block on **first** occurrence (the check is mechanical and the references rot), while what-restating comments, wordy comments, and commented-out code escalate from `suggestion:` to `issue:` only when repeated across the diff. String literals, log messages, and upstream-bug links never flag, and a diff with zero comments passes trivially. [`agents/code-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md) mirrors the check and cites the checklist item by name. Pinned by L2 tripwires in [`tests/methodology.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/methodology.test.ts).
- **A new `planted-comment-violations` eval fixture (`tier: periodic`) behaviorally proves the gate fires.** The reviewer must flag a planted ticket-reference comment as blocking — with the blocking label on that finding, not merely anywhere in the output — catch the what-restating and commented-out plants, and stay quiet on the clean look-alikes: a ticket-like token in a string literal, an upstream-bug-link why-comment, and a comment-free function.

## [0.18.0] - 2026-07-22

### Added

- **Every PR opened for a ticketed topic now ends with a `Closes` line in one fixed spot — the final line of the PR body.** Before, the three PR-opening skills said to put `Closes #<n>` "in the PR body" without saying where, so the link landed in a different place on every run. Now the PR Body Template in [`skills/team-pr/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md) ends with the closing line, a placement rationale sits next to the template (narrative first; the footer mirrors the commit-trailer convention; GitHub parses closing keywords anywhere, so the footer costs nothing), and the [`/team`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md) PR gate and [`/team-fix`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) Ship step state the same rule. The skills also spell out how `ticketId` renders — a bare number becomes `Closes #<n>`; a recognized qualified reference or issue URL substitutes in; a null, empty, or whitespace-only ticket omits the line entirely, no placeholder; a non-GitHub shape (like `ENG-1234`) is a legible reference that closes nothing, so the tracker-move step is what advances that ticket — and every refresh of the body re-emits exactly one closing line, never duplicated, never dropped. PR bodies are passed to `gh` via `--body-file` or a quoted heredoc, never interpolated into a shell string. Pinned by static tripwires in `tests/protocol.test.ts`.

### Changed

- **In multi-repo runs, only the home repo's PR closes the ticket.** A bare `#<n>` is repo-scoped — in a companion repo it names a different issue — and even a correctly-qualified closing reference would close the ticket when the first companion PR merged, before the whole change set landed. Companion PRs now carry a non-closing reference (`Part of owner/repo#<n>` or the issue URL) in the same footer spot; close-on-merge fires from the home repo's PR only.

## [0.17.1] - 2026-07-21

### Fixed

- **Opening a draft PR no longer moves the tracking ticket to in-review.** The PR phase ([`skills/team-pr/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md), the [`/team`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md) PR gate, and [`/team-fix`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) Ship) opens every PR as a draft, but then moved the ticket to the tracker's in-review state right away — so a Linear issue (or any tracker) read "In Review" against a PR nobody had been asked to review. The tracker contract now defers the in-review move until the PR is marked ready for review; the ticket stays in-progress while the PR is a draft. The PR↔ticket link (which drives close-on-merge) still happens at open time, and the contract stays tracker-agnostic, best-effort, and never blocking.

## [0.17.0] - 2026-07-17

### Added

- **Agents now write all prose at a seventh-grade reading level — short sentences, common words, no unexplained jargon.** [`skills/writing-prose/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/writing-prose/SKILL.md) states the rule once, and it covers both the prose an agent writes and the prose it reviews. The seven other prose-governing skills — [`changelog`](https://github.com/bostonaholic/team/blob/main/skills/changelog/SKILL.md), [`documenting-decisions`](https://github.com/bostonaholic/team/blob/main/skills/documenting-decisions/SKILL.md), [`technical-design-doc`](https://github.com/bostonaholic/team/blob/main/skills/technical-design-doc/SKILL.md), [`product-requirements-doc`](https://github.com/bostonaholic/team/blob/main/skills/product-requirements-doc/SKILL.md), [`eng-design-doc-review`](https://github.com/bostonaholic/team/blob/main/skills/eng-design-doc-review/SKILL.md), [`code-review`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md), and [`git-commit`](https://github.com/bostonaholic/team/blob/main/skills/git-commit/SKILL.md) — each point back to it. Fixed formats like 50-character commit subjects stay as they are.

## [0.16.0] - 2026-07-15

### Added

- **The code reviewer now blocks flaky-test red flags on first occurrence — including "time-bomb" tests that pass today and deterministically fail on a future date.** [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) gains a **Flaky-test red flags (always blocking)** checklist: ten root-cause categories sourced from the flaky-test literature (Luo et al. FSE 2014; Fowler's *Eradicating Non-Determinism in Tests*; Google/Uber/GitHub engineering practice) — time/date dependence incl. time-bombs, fixed-sleep waits, concurrency interleaving, test-order dependence and shared state, unseeded randomness, real network calls, resource leaks and hard-coded ports, unordered-collection assumptions, exact float equality, and platform/environment assumptions — each with diff-visible signatures a reviewer can grep for, plus a fenced bad/good time-bomb example. Unlike the style flags' escalate-on-repetition rule, any test whose *outcome depends on* a nondeterministic input is an `issue (blocking)` on **first** occurrence — time-bombs are invisible to rerun-based flaky detection, so the diff is the only place to catch them. The [`agents/code-reviewer.md`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md) mirror names both severity regimes, and a new `planted-time-bomb` eval fixture (`tier: periodic`) behaviorally proves the reviewer detects the planted bug *and* labels it blocking. Pinned by L2 tripwires in [`tests/methodology.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/methodology.test.ts), including a byte-identical drift pin on the shared example pair.
- **Test authors get the prevention side of the same contract.** [`skills/test-first-development/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/test-first-development/SKILL.md) "Test Style Rules" gains six deterministic-input subsections — *Control the clock*, *Seed all randomness*, *Tests own their state — any order, any host*, *Assert outcomes, not interleavings*, *Impose order before asserting it*, and *Hermetic boundaries* — with bad/good examples, so every reviewer-blocking category has matching author-side guidance before the test is ever written. [`agents/test-architect.md`](https://github.com/bostonaholic/team/blob/main/agents/test-architect.md)'s audit table gains a **Deterministic inputs** row.

### Changed

- **A single `sleep()` used for synchronization is now a blocking finding, not a suggestion.** Async wait is the most common flaky-test root cause (~45% in Luo et al.), so the flag relocated from the escalating style-flag list into the always-blocking flaky checklist in [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) — a diff previously approved with a non-blocking suggestion will now loop the implementer until the sleep is replaced with a wait-for-condition primitive.

## [0.15.0] - 2026-07-13

### Changed

- **The complex-work agents now run on Claude Fable 5, Anthropic's most capable model.** With Fable access restored after the [June 2026 suspension](https://www.anthropic.com/news/fable-mythos-access), the seven complex-work agents — [`researcher`](https://github.com/bostonaholic/team/blob/main/agents/researcher.md), [`design-author`](https://github.com/bostonaholic/team/blob/main/agents/design-author.md), [`structure-planner`](https://github.com/bostonaholic/team/blob/main/agents/structure-planner.md), [`planner`](https://github.com/bostonaholic/team/blob/main/agents/planner.md), [`test-architect`](https://github.com/bostonaholic/team/blob/main/agents/test-architect.md), [`implementer`](https://github.com/bostonaholic/team/blob/main/agents/implementer.md), and [`code-reviewer`](https://github.com/bostonaholic/team/blob/main/agents/code-reviewer.md) — flip from `opus` to `fable`, executing the restoration plan the architecture doc has carried since the suspension. `security-reviewer` stays on `opus` permanently: Fable 5's cybersecurity safety classifiers flag security-review content, and in non-interactive subagent contexts a flagged request ends the turn with a refusal instead of falling back. **What this asks of you:** Claude Code ≥ v2.1.170 and Fable access (not available under zero data retention; pin `ANTHROPIC_DEFAULT_FABLE_MODEL` on Bedrock/Vertex/Foundry). No access? Override with `CLAUDE_CODE_SUBAGENT_MODEL=opus` or copy an agent file into `.claude/agents/` with `model: opus` — opus remains the documented fallback tier. See [docs/architecture.md → Model tiering](https://github.com/bostonaholic/team/blob/main/docs/architecture.md#model-tiering).

## [0.14.1] - 2026-07-13

### Changed

- **The test-architect now runs on the most capable available model (`opus`) instead of inheriting the session model.** The acceptance tests it writes are the immutable scope fence: they define *done* for the entire implement phase, gate an opus-tier implementer, and are never human-reviewed — yet [`agents/test-architect.md`](https://github.com/bostonaholic/team/blob/main/agents/test-architect.md) was the only pipeline agent with no model floor (`model: inherit`). A session running on a smaller model for cost would have had its scope fence authored by that weaker model while every downstream agent still burned opus tokens against it. The agent is now pinned to `opus`, joining the complex-work tier in [docs/architecture.md → Model tiering](https://github.com/bostonaholic/team/blob/main/docs/architecture.md#model-tiering).

## [0.14.0] - 2026-06-27

### Added

- **The bug-fixing surface now drills to the root cause with the 5 Whys technique before proposing a fix.** [`skills/systematic-debugging/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/systematic-debugging/SKILL.md) gains a **Root Cause Analysis (5 Whys)** subsection inside Phase 4 (CONCLUDE). The skill previously *named* the danger — "root cause, not proximate cause" — but offered no procedure for getting from the proximate cause to the true root, so an agent could land a fix that turned the red test green while leaving the underlying cause untouched. The new subsection teaches the technique as a first-class tool *within* the existing OBSERVE → HYPOTHESIZE → TEST → CONCLUDE flow: iterate "why?" from the proximate cause down the causal chain to a root cause you can actually change (anchoring every link in OBSERVE evidence, never speculation), branch when a link has more than one cause, recognize the technique's failure modes (stopping at the symptom, blaming a person instead of a process, fabricating a chain, single-track tunnel vision), know when to stop (the chain can be length 1 — "five is the technique's name, not its quota") or escalate when it will not converge, and tie the terminal "why?" back to the fix so it lands at the root link rather than the symptom. The change ripples to every consumer of the skill: [`agents/implementer.md`](https://github.com/bostonaholic/team/blob/main/agents/implementer.md) now loads `systematic-debugging` and walks the causal chain when a mid-slice test or lint failure is **non-obvious** — closing the highest-leverage gap, where the implementer previously guess-and-fixed by default — while the obvious-failure fast path is preserved; and [`skills/team-fix/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) and [`skills/test-driven-bug-fix/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/test-driven-bug-fix/SKILL.md) point at the subsection on non-obvious failures. The methodology lives in exactly one file; every consumer references it by pointer, and `test-driven-bug-fix`'s existing mutation check verifies the fix actually landed at the root.

## [0.13.2] - 2026-06-24

### Fixed

- **The QRSPI workflow's SOFT-gate guidance no longer contradicts the review severity model.** [`skills/qrspi-workflow/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/qrspi-workflow/SKILL.md) listed *code review suggestions* and *UX review feedback* as canonical SOFT-gate examples, but the severity model in [`skills/code-review/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/code-review/SKILL.md) → "Severity Tiers and the Auto-Fix Boundary" classifies `code-reviewer` REQUEST CHANGES as **Blocking** and `ux-reviewer` REQUEST CHANGES as **Major** — both auto-fixed in the loop and never surfaced to the user. An agent loading both skills saw contradictory guidance, and the consult guard calls a prompt listing a Blocking/Major finding "a defect." The stale example list is removed and the SOFT section now cross-references the severity-tier table as the single source of truth, so future reclassifications touch only one file. Pinned by L2 tripwires in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts), including a drift guard that fails the build if the cross-referenced heading is renamed in `code-review/SKILL.md`.

## [0.13.1] - 2026-06-24

### Fixed

- **A tracked ticket now advances through its full lifecycle automatically as the work moves — In progress on pickup, In review when the PR opens, and Done on merge.** Running `/team <issue-url>` (or `/team-fix`) on a tracked ticket previously did nothing to advance its status: the board-move workflow was documented only as a *manual* dev step, and the distributed runtime skills had no step that performed any transition. Three generic, tracker-agnostic, best-effort steps now run at the right moments — **(1)** Setup in [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md) and [`skills/team-fix/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-fix/SKILL.md) moves a resolved `ticketId`/issue to **in-progress** as the first action of a run; **(2)** the PR phase ([`skills/team-pr/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md), the `/team` PR gate, and `/team-fix` Ship) moves it to **in-review** when the draft PR opens and links the PR to the ticket (`Closes #<n>`) so the ticket auto-closes on merge; **(3)** that link makes the ticket reach **done** when the PR merges, with no board logic added to the project-agnostic [`/shipit`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md). Every step skips silently when the project defines no tracker-move mechanism and never blocks the pipeline. The runtime stays generic (no board hardcoded); this repo's concrete binding — the `.claude/scripts/project-item-id.sh | project-set-status.sh` pipe plus the board's built-in close→Done automation — is documented in [`docs/project-tracking.md`](https://github.com/bostonaholic/team/blob/main/docs/project-tracking.md), which now states each transition happens automatically rather than expecting a manual move. Pinned by L2 tripwires in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts).

## [0.13.0] - 2026-06-23

### Added

- **Nested sub-agent support for four pipeline agents, version-gated on Claude Code >= 2.1.172.** Claude Code v2.1.172 lets sub-agents spawn their own sub-agents (up to 5 levels deep); the plugin now uses this in two patterns. *Context-economy scouts:* `researcher` and `implementer` may fan out read-only `Explore` / `team:file-finder` helpers to absorb bulk reading that would otherwise flood their own context (the researcher's scouts inherit the research-isolation invariant — scout prompts are built only from verbatim `questions.md` text and `repos.md` paths). *Skeptic verification:* `code-reviewer` and `security-reviewer` hand each hard-gate finding (Blocking / CRITICAL / HIGH) to a fresh `general-purpose` sub-agent as a neutral falsifiable claim to refute before reporting — default-keep, so the pass removes false positives but can never remove a true positive; a false hard-gate finding costs an entire review round, so the pass pays for itself. All guardrails live in the new `nested-agents` methodology skill (depth budget, read-only helpers, no `openQuestions` envelopes from nested helpers, neutral-claim rule, 4-helper cap), preloaded by the four agents via `skills:` frontmatter. Nesting is an **optimization, never a dependency**, gated on Claude Code >= 2.1.172: the universal gate is `Agent`-tool presence (the platform withholds the tool from sub-agents below that floor, so a read-only agent like `researcher` that has no `Bash` simply works inline), and agents that also hold `Bash` additionally run a bundled, zero-dependency comparator ([`skills/nested-agents/supports-nesting.mjs`](https://github.com/bostonaholic/team/blob/main/skills/nested-agents/supports-nesting.mjs)) that parses `claude --version` against a single-source-of-truth `MIN_VERSION` and exits `supported`/`unsupported`. The comparator is **fail-closed** — an older release, unrecognizable version output, or an environment where it cannot run all route the agent to its inline path — so on Claude Code versions without nesting every agent degrades to its previous inline behavior, and the orchestrator's phase table, gates, and envelope protocol are untouched. `skills/agent-open-questions/SKILL.md` states explicitly that the envelope protocol works one level deep and nested helpers must never emit envelopes; `docs/architecture.md` §10 records the policy plus the ship-later roadmap (verify-coordinator, research-coordinator, slice-level parallel sub-implementers). The pure comparison core is unit-tested at L1 and the skill/guardrail contract (allowlist of granted agents, version-gate section, floor named, fallback wired) is pinned by static tripwires in [`tests/nested-agents.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/nested-agents.test.ts), including a drift guard that fails the build if the prose floor and the script constant ever disagree.

## [0.12.0] - 2026-06-23

### Changed

- **Worktree teardown now deletes the feature's local planning docs (`docs/plans/<id>/`) as part of cleanup, alongside removing the branch and worktree.** The QRSPI planning artifacts (`questions`/`research`/`design`/`structure`/`plan`/`task.md`) are untracked scratch that exist only to drive a topic to a merged PR; previously teardown removed the branch and worktree but left the planning dir behind, cluttering `docs/plans/` and blurring which topics were still in flight. The teardown procedure now ends with `rm -rf docs/plans/<id>`, guarded to verify the directory is untracked first and to remove only that feature's `<id>` directory (never sibling dirs for other in-flight work). Documented as the procedure of record in [`skills/worktree-isolation/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/worktree-isolation/SKILL.md), with policy pointers in [`skills/team-pr/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-pr/SKILL.md) and [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md).

## [0.11.1] - 2026-06-19

### Fixed

- **Corrected two stale "rebase-merge" references left over from the v0.11.0 squash-merge change.** The `/team-pr` skill description still told readers to use `/shipit` to "wait for CI, then rebase-merge," and the `tests/shipit-skill.test.ts` header comment still described shipit as rebase-merging — both now say squash-merge, matching shipit's actual behavior since v0.11.0. Documentation/comment text only; no behavior changed.

## [0.11.0] - 2026-06-18

### Changed

- **`/shipit` now squash-merges instead of rebase-merging, so the PR title lands as the commit subject in `git log`.** Rebase-merge replayed each branch commit as-is and discarded the PR title, so the version that the dev `version-bump` skill writes into the PR title (`vX.Y.Z <type>: <subject>`) never appeared on the base branch — you could not see the shipped version by reading `git log`. `/shipit` now lands with `gh pr merge --squash`, building the commit subject explicitly from the PR title captured at discovery plus `(#<number>)`, so every landed commit shows both the version-bearing title and the PR number (e.g. `v0.11.0 feat: add foo (#42)`). Passing `--subject` is deliberate — it guarantees the PR title regardless of the repo's "default squash commit message" setting, and the PR number is appended by hand since an explicit subject is not auto-suffixed. A squash commit is a normal commit (not a merge commit), so linear history is preserved; the pre-flight merge-button check now gates on `squashMergeAllowed` rather than `rebaseMergeAllowed`. Documented in [`skills/shipit/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/shipit/SKILL.md) and the land-time flow ([`docs/versioning.md`](https://github.com/bostonaholic/team/blob/main/docs/versioning.md), [`.claude/skills/version-bump/SKILL.md`](https://github.com/bostonaholic/team/blob/main/.claude/skills/version-bump/SKILL.md)); locked in by updated L2 tripwires in [`tests/shipit-skill.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/shipit-skill.test.ts).

## [0.10.0] - 2026-06-18

### Changed

- **Running `/team` from inside an existing git worktree on a feature branch now reuses that worktree instead of refusing.** Previously the leading WORKTREE phase unconditionally refused whenever the checkout was already inside a linked worktree ("nesting worktrees is not supported"), which blocked common setups like Conductor workspaces or any pre-created per-task worktree. The phase now detects a linked worktree using the canonical, layout-independent git check — a checkout is linked when its git dir differs from its common git dir (`git rev-parse --path-format=absolute --git-dir` vs `--git-common-dir`), with no assumptions about where worktrees live on disk — and branches on the checked-out ref: a **non-default branch** is reused in place (no new `<id>` branch, no artifact copy), while the **default branch** (main/master) still stops, since implementing directly on the default branch is never acceptable. In multi-repo mode the check applies per repo, so already-isolated repos are reused while the rest still get fresh `<id>`-branch worktrees. Documented across [`skills/team-worktree/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team-worktree/SKILL.md), [`skills/worktree-isolation/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/worktree-isolation/SKILL.md), and the leading-worktree orchestrator gate in [`skills/team/SKILL.md`](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md); locked in by L2 tripwires in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts) and a new L3 subprocess-snapshot suite ([`tests/worktree-detection.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/worktree-detection.test.ts)) that runs the documented detection snippet against real git worktree fixtures.

## [0.9.1] - 2026-06-18

### Fixed

- **The `file-finder` research agent can no longer leak the task description into the isolated research phase.** Research isolation requires `file-finder` and `researcher` to work only from `questions.md` and never see `task.md` or the user's framing — but `agents/file-finder.md` only weakly prohibited reading `task.md` and said nothing about enumerating the plan directory, so the agent could (and did) glob `docs/plans/<id>/` and read `task.md`, absorbing the feature goal. The agent now carries a hard constraint forbidding it from reading `task.md` (even when it sits beside `questions.md` in the same directory) and from globbing/listing/enumerating `docs/plans/`, mirroring the stronger isolation language in [`agents/researcher.md`](https://github.com/bostonaholic/team/blob/main/agents/researcher.md). A new static tripwire in [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts) locks both halves of the prohibition (it fails if either the `task.md` or the `docs/plans/` enumeration ban is removed).

## [0.9.0] - 2026-06-18

### Changed

- **The WORKTREE phase now runs first, before QUESTION — the home worktree and `docs/plans/<id>/` are created at the very start of a `/team` run, so your main checkout stays clean (`git status` shows nothing) for the *entire* run.** Previously the worktree was created at phase 6 (after PLAN), so every planning artifact (task → plan) was authored in your main working tree, where it cluttered `git status` and was exposed to your own `stash`/`checkout`/`clean`. The pipeline diagram is now `WORKTREE → QUESTION → RESEARCH → DESIGN → STRUCTURE → PLAN → IMPLEMENT → PR` (the **QRSPI** name is unchanged — `Worktree` simply leads the spelled-out phase list). Planning artifacts are authored inside the worktree and stay uncommitted there for the run; the brittle `cp -r docs/plans` artifact-copy step is removed entirely. The two recovery hooks ([`session-start-recover.mjs`](https://github.com/bostonaholic/team/blob/main/hooks/session-start-recover.mjs), [`pre-compact-anchor.mjs`](https://github.com/bostonaholic/team/blob/main/hooks/pre-compact-anchor.mjs)) now discover worktree-nested artifacts via `git worktree list`, add a leading WORKTREE recovery state, and infer IMPLEMENT from a real code/slice commit on the `<id>` branch (≥1 commit since the merge-base with the default branch — robust to non-`main`/`master` default branches) instead of from the mere existence of a worktree (which now exists from the first phase). The orchestrator's Setup resume-detection resolves the canonical artifact directory from the worktree, so re-invoking after a crash never overwrites in-progress work. Multi-repo secondary worktrees are now created immediately after the design gate (once `repos.md` is final), with the home worktree path back-recorded into `repos.md`'s `## Worktrees`. The `/team-worktree` skill is retained and repurposed: in a full run it is the automatic leading phase; invoked standalone it still consumes `plan.md` (post-PLAN) for manual recovery or multi-repo setup. **This supersedes the phase-6 placement and the "Why late" rationale recorded in the [0.2.0] and [0.7.0] entries below** — worktree creation is now load-bearingly *first* ("Why first"). Locked in by new tripwires in [`tests/architecture.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/architecture.test.ts) and [`tests/protocol.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/protocol.test.ts).

## [0.8.0] - 2026-06-16

### Added

- **Every agent and user-facing slash-command skill now pins its own reasoning `effort` level in frontmatter.** Using Claude Code's supported [`effort` field](https://code.claude.com/docs/en/model-config#adjust-effort-level), the plugin sets reasoning depth per role instead of inheriting whatever the session happens to be on, mirroring the existing model tiering. The two human-gate artifact authors ([`design-author`](https://github.com/bostonaholic/team/blob/main/agents/design-author.md), [`structure-planner`](https://github.com/bostonaholic/team/blob/main/agents/structure-planner.md)) run at `xhigh`; planning, implementation, and the hard-gate reviewers (`planner`, `implementer`, `test-architect`, `questioner`, `researcher`, `code-reviewer`, `security-reviewer`) at `high`; report-only reviewers (`technical-writer`, `ux-reviewer`) and the dispatch/orchestration skills (`/team` and the `/team-*` phase commands, `/shipit`) at `medium`; the mechanical `haiku` agents (`file-finder`, `verifier`) and the worktree router (`/team-worktree`) at `low`; and inline-work skills (`/team-fix`, `/eng-design-doc-review`) at `high`. Methodology skills carry no `effort`, so they inherit from the agent that loads them rather than overriding its tier. New L2 tripwires in [`tests/architecture.test.ts`](https://github.com/bostonaholic/team/blob/main/tests/architecture.test.ts) assert every agent and every argument-taking skill declares a valid level and that methodology skills stay unset; [`AGENTS.md`](https://github.com/bostonaholic/team/blob/main/AGENTS.md) and [docs/architecture.md](https://github.com/bostonaholic/team/blob/main/docs/architecture.md) document the effort tier alongside the model tier.

## [0.7.1] - 2026-06-16

### Fixed

- **The full `/team` pipeline no longer stops after the implement phase — it continues into the PR phase and opens the draft PR in the same turn.** The v0.4.0 auto-draft-PR change made the PR phase prompt-free, but full pipeline runs could still end with a review-verdict summary and no PR: the `## Completion` section of `skills/team-implement/SKILL.md` ("Present all review verdicts and tell the user: *Next: run `/team-pr`*") was written for standalone `/team-implement` runs, and the orchestrator followed it during `/team` runs too, ending its turn before ever reaching the PR phase. The implement skill's step 8 and Completion section are now mode-aware — full pipeline (detected by the `PR` phase item `/team` seeds into the TodoWrite ledger) proceeds directly into `skills/team-pr/SKILL.md` in the same turn, standalone still suggests `/team-pr` — and `skills/team/SKILL.md` gains an explicit no-stop rule at the IMPLEMENT → PR seam (the phase loop pauses only at the design human gate, `openQuestions` envelopes, aggregate-cap escalation, and Minor-findings consultation; a turn that ends with review verdicts but no draft PR URL is a defect). The stale pre-0.4.0 "present shipping options to the user" wording in `docs/architecture.md` Phase 8 is corrected. Locked in by new tripwires in `tests/protocol.test.ts`.

## [0.7.0] - 2026-06-16

### Changed

- **The Structure phase is no longer a human approval gate.** The QRSPI pipeline now has a single human gate — **Design approval** — and the Structure phase advances to Plan autonomously: the `structure-planner` writes `structure.md` with plain frontmatter (no `approved`/`approved_at`/`revision` fields) and the orchestrator proceeds to PLAN with no approval wait. The orchestrator skill ([skills/team/SKILL.md](https://github.com/bostonaholic/team/blob/main/skills/team/SKILL.md)), the Structure and Plan phase skills, the phase discipline ([skills/qrspi-workflow/SKILL.md](https://github.com/bostonaholic/team/blob/main/skills/qrspi-workflow/SKILL.md)), the gate registry, the `structure-planner` agent, and the phase-inference logic in the `session-start-recover` and `pre-compact-anchor` hooks all treat Structure as gateless. Documentation across `README.md`, `AGENTS.md`/`CLAUDE.md`, and [docs/architecture.md](https://github.com/bostonaholic/team/blob/main/docs/architecture.md) now describes one human gate instead of two.

## [0.6.1] - 2026-06-16

### Changed

- **Changelog entries now use absolute URLs for links.** A released changelog section is reused verbatim as the GitHub release notes, where repository-relative links (e.g. a bare `docs/versioning.md` target) render as dead links. The changelog convention (`skills/changelog/SKILL.md`) and the `version-bump` land-time changelog step now require full `https://…` URLs, and a new `tests/changelog-links.test.ts` tripwire fails the build if the `[Unreleased]` section contains a repository-relative link.

## [0.6.0] - 2026-06-16

### Added

- **`/shipit` — a new skill to land a reviewed pull request.** The Team plugin now ships a generic `/shipit` slash command (`skills/shipit/SKILL.md`) that finalizes an open PR end to end: it discovers the open PR for your current branch, pushes any unpushed commits, waits for CI to go green with a bounded poll (`timeout 1800 gh pr checks --watch --fail-fast --interval 30`, capped at 30 minutes), and rebase-merges (`gh pr merge --rebase`). It handles a PR that has fallen behind its base (rebase + `--force-with-lease`, never a bare `--force`), surfaces branch-protection rejections verbatim, and refuses up front if there is no open PR or the PR is already merged/closed. An interactive pre-merge confirmation guards the irreversible merge; a non-interactive caller can pass `--yes` to skip it. The skill is project-agnostic — it does no versioning, changelog, or release work, so it works for any repository — and is user-invocable only (`disable-model-invocation: true`) because merging is irreversible.

### Changed

- **The Team plugin now versions itself at land time, retiring the per-PR version gate.** Drafted PRs carry **no version** — no bump commit, no `vX.Y.Z` title, no released changelog section — and simply accumulate user-facing bullets under `## [Unreleased]`. Landing a Team PR is two steps: the dev-internal `version-bump` skill (`.claude/skills/version-bump/SKILL.md`) assigns the next version against current `main`, bumps the four version strings, cuts the `[Unreleased]` body into a dated `## [X.Y.Z]` section, runs a land-time consistency assertion, and commits `chore(version)`; then the generic `/shipit` skill above pushes, waits for CI, and rebase-merges. Because landing is serialized — one PR versioned against the latest `main` at a time — two PRs can no longer claim the same number, so the per-PR CI gate is gone: `.github/workflows/version-gate.yml` is **deleted**, `.github/workflows/pr-title-sync.yml` is slimmed to a thin backstop that no-ops for bump-less PRs, and `tests/version-consistency.test.ts` is narrowed to the invariants that always hold on a feature branch (strict 3-part semver + four-string agreement), with the released-section/footer-link checks moved into `version-bump`'s land-time assertion. `release-on-merge.yml` is unchanged — it still tags and publishes from the landed `plugin.json`. [docs/versioning.md](https://github.com/bostonaholic/team/blob/main/docs/versioning.md) and the `AGENTS.md`/`CLAUDE.md` versioning invariant document the model.

## [0.5.1] - 2026-06-15

### Changed

- **Complex-work agents re-tiered to the most capable available model (`opus`).** Following a re-assessment of agent model assignments against Claude Code's model documentation, the tiering principle is now stated explicitly: complex work runs on the most capable available model, bounded single-pass judgment on `sonnet`, mechanical checks on `haiku`. Fable 5 was evaluated as the complex-work model but is [temporarily suspended for all customers](https://www.anthropic.com/news/fable-mythos-access) under a U.S. government export-control directive, so the most capable available model — and Fable's documented fallback target — is `opus` (Opus 4.8). Net effect: `researcher` and `code-reviewer` move `sonnet` → `opus`, joining the existing `opus` planning/implementation tier (`design-author`, `structure-planner`, `planner`, `implementer`); and `security-reviewer` moves `sonnet` → `opus`. `security-reviewer` stays on `opus` permanently even once Fable access returns, because Fable's cybersecurity safety classifiers refuse security-review content in non-interactive subagents. `opus` carries the 1M-token context window with no `[1m]` suffix (always-on via the Anthropic API; included with Max/Team/Enterprise subscriptions). `docs/architecture.md` records the tiering principle, the suspension, and the restoration path (flip complex-work agents `opus` → `fable` when access returns, except `security-reviewer`); the eval harness pricing table gains a `claude-fable-5` entry for when runs use it again.

## [0.5.0] - 2026-06-12

### Added

- **Per-PR versioning with CI enforcement and automatic releases.** Every PR that lands on `main` now bumps the plugin version (3-part SemVer: breaking → major, `feat:` → minor, everything else → patch), rolls its own `## [X.Y.Z]` changelog section, and carries the version in its title (`vX.Y.Z <type>: <subject>`) — replacing the occasional batch `/release` skill. Three new CI workflows enforce and complete the cycle: `version-gate.yml` blocks any PR that doesn't bump, bumps invalidly, has disagreeing version strings, lacks a changelog section, or claims a version an older open PR already holds (fail-open on API errors); `pr-title-sync.yml` rewrites drifted PR titles to match the PR head's `plugin.json` version (same-repo PRs only — no `pull_request_target` attack surface); `release-on-merge.yml` creates the annotated `vX.Y.Z` tag and publishes the GitHub release on merge, with that version's changelog section verbatim as the notes (idempotent, safe to re-run after partial failures). Supporting tooling: `.claude/scripts/next-version.sh` computes the next version not claimed by `origin/main` or any open PR; a new dev skill `.claude/skills/version-bump/SKILL.md` walks the per-PR bump procedure (and replaces the deleted `.claude/skills/release/SKILL.md`); `tests/version-consistency.test.ts` is the free L2 tripwire asserting the four version strings agree and the changelog carries a dated section + footer links for the current version; [docs/versioning.md](docs/versioning.md) documents the full policy, the known re-run race and its branch-protection mitigation, and manual recovery procedures.

## [0.4.0] - 2026-06-01

### Changed

- **Post-merge cleanup now syncs the local default branch via rebase.** When a worktree is torn down after its PR merges, the PR/ship phase now also brings the repo's local default branch up to date with `git -C <repo-root> pull --rebase origin <base>` — previously the worktree and branch were removed but the local `main` was left behind the just-merged commit, so the next session started stale. Always a rebase, never a merge commit, to keep history linear. Documented in `skills/team-pr/SKILL.md` (step 9), `skills/team/SKILL.md` (PR gate step 6), and `skills/worktree-isolation/SKILL.md` (Ship teardown); in multi-repo mode the pull runs for every involved repo.
- **Methodology skills no longer appear in the `/` slash-command menu.** The 16 pure methodology / building-block skills (`agent-open-questions`, `changelog`, `documenting-decisions`, `engineering-standards`, `git-commit`, `product-requirements-doc`, `product-thinking`, `qrspi-workflow`, `refactoring-to-patterns`, `solid-principles`, `systematic-debugging`, `technical-design-doc`, `test-driven-bug-fix`, `test-first-development`, `worktree-isolation`, `writing-prose`) now carry `user-invocable: false` in their frontmatter, so they drop out of the `/` menu — only the entry-point commands (`/team`, the `/team-*` phase commands, `/eng-design-doc-review`) plus `/code-review` remain. These skills are reference material agents load by path or via a `skills:` preload, never reached through the skill-invocation tool, so a `/<skill>` command for them was meaningless menu clutter. The field governs **menu visibility only** — read-and-follow composition, subagent composition, and the model auto-loading a skill when relevant are all unaffected, and `disable-model-invocation` is deliberately left unset to preserve that auto-load path. `code-review` is intentionally kept user-invocable: among methodology skills it is the only one that is both a building block (loaded by the review agents) and a meaningful standalone user action. The `create-team-skill` authoring guide now makes an explicit three-bucket invocation decision (both / user-invocable only / model-invocable only) — with ordered tests and an `AskUserQuestion` fallback when the surface can't be determined with high confidence — so new skills land on the right surface by default.
- **`/team`, `/team-pr`, and `/team-fix` now open the pull request as a draft automatically.** The PR phase no longer stops to ask which shipping action to take (previously a three-way `Open PR` / `Keep commits locally` / `Keep as-is` prompt); it pushes the branch and opens a draft PR (`gh pr create --draft`) without a prompt, because opening a PR is not one of the pipeline's two human gates (design and structure approval). The `Keep commits locally` and `Keep as-is` options were removed.
- **Subagents no longer call `AskUserQuestion`; they emit a structured envelope and the orchestrator renders the prompt.** Previously the `design-author` and `questioner` agents were instructed to call `AskUserQuestion` directly from inside their subagent contexts, but the tool was unreliable there — the agents would fall back to printing a prose caveat block (e.g. "AskUserQuestion is unavailable inside subagents…") at the top of every `design.md`. A new methodology skill `skills/agent-open-questions/SKILL.md` defines a JSON envelope (a fenced ` ```json ` block with a top-level `openQuestions` array mirroring the `AskUserQuestion` shape) that subagents emit as their final message; the orchestrator scans the Task tool result for the envelope, renders `AskUserQuestion` itself, and resumes the same subagent via `SendMessage(to: <agentId>, ...)` with the user's selections — keeping the subagent's transcript intact rather than re-dispatching it. `AskUserQuestion` is removed from both agents' `tools:` frontmatter. The orchestrator's phase loop in `skills/team/SKILL.md` documents the parse → render → resume sequence, the user-cancel handling (halt phase, surface "user cancelled at `<phase>`", re-dispatch on next `/team-*` entry), the >4-question cap (render the first 4, ask the subagent to defer the rest), and a two-attempt malformed-JSON path that writes a `dispatch-failure.md` artifact on a second failure. A short free-text escape hatch is documented for cases like the multi-repo path-collection step, where the orchestrator follows the `AskUserQuestion` answer with a plain-text question (e.g. `<slug>: <absolute-path>` per line). `skills/qrspi-workflow/SKILL.md` cross-links to the new skill so the eleven unmigrated agents discover the contract when they grow an interactive step. Locked in by `tests/protocol.test.ts` (inverted assertions for the two migrated agents, the open-questions envelope contract, and the multi-repo contract).

### Added

- **Todo-first progress-tracking convention for multi-step skills.** A new methodology skill, `skills/progress-tracking/SKILL.md`, makes "seed a todo list before starting a multi-step procedure, then mark each step complete as you go" a first-class, single-source-of-truth convention — previously only the three orchestrator skills (`team`, `team-fix`, `team-implement`) seeded a TodoWrite ledger and nothing told the other multi-step skills or the agents running them to track progress. The convention is delivered through two channels: (1) a byte-identical reference line at the top of every multi-step skill's procedure block — the eight entry-point skills (`team-question`, `team-research`, `team-design`, `team-structure`, `team-plan`, `team-worktree`, `team-pr`, `eng-design-doc-review`) and the three methodology procedures (`test-driven-bug-fix`, `systematic-debugging`, `test-first-development`) — plus a one-line cross-reference pointer in the three existing seeders (no change to their seed behavior); and (2) a `skills:` frontmatter preload of `progress-tracking` into the twelve agents that execute a numbered procedure (`questioner`, `design-author`, `structure-planner`, `planner`, `test-architect`, `implementer`, `code-reviewer`, `security-reviewer`, `ux-reviewer`, `technical-writer`, `researcher`, `verifier`), so the convention is always in their context (`file-finder`, a single search pass, and the orchestrator are exempt). Those same twelve agents also gain the `TodoWrite` tool in their `tools:` allowlist, so the preloaded convention is actually executable — previously every agent's allowlist omitted `TodoWrite`, leaving the instruction unbacked; `file-finder` stays exempt. The skill prescribes **per-step** granularity and resolves ledger ownership explicitly so broad adoption creates no cross-context noise: the orchestrator owns the single phase-level ledger for a `/team` run; an agent executing a multi-step skill tracks its own sub-steps within its own context and never merges them up; a standalone-invoked skill seeds its own ledger. A "two or more steps" rule keeps single-step procedures from spawning a one-item ledger. Guidance-only — no lint or new gate. Locked in by `tests/progress-tracking.test.ts` (the per-skill references, a byte-identical drift guard, the agent preloads, the `file-finder` exemption, and out-of-scope guards) and a skill-count bump to 29 reconciled across `AGENTS.md`/`CLAUDE.md`, `README.md`, `docs/index.md`, `docs/architecture.md`, `docs/skills.md`, and `tests/protocol.test.ts`.
- **Behavioral evals harness for pipeline agents (TypeScript + Bun).** A three-tier regression harness so maintainers get a signal before shipping model updates. The **gate tier** (`bash evals/gate/run.sh`, <5s, no model calls, no `EVALS_ANTHROPIC_API_KEY`) validates fixture / rubric / ground-truth schemas with per-check `PASS` lines and a closed-form structural check ("no `claude` invocations under `evals/gate/`"). The **E2E tier** (`PERIODIC=1 bash evals/e2e/run.sh <agent>`) drives an agent end-to-end via a single `spawnClaude` subprocess wrapper isolated in `evals/lib/run-agent.mjs` and captures the agent's written output. The **judge tier** scores that output against an `evals/rubrics/<agent>.md` rubric with a layered scheme — deterministic criteria (regex / ground-truth count) run first, LLM criteria (Sonnet, 1-5 anchor scale) only for subjective axes — and wraps untrusted agent output in `<<<UNTRUSTED_OUTPUT>>>` delimiters before the judge call. Diff-based test selection (`evals/lib/select.mjs`) reads each fixture's `deps:` frontmatter globs and intersects them against `git diff --name-only origin/main...HEAD`; `ALL=1` overrides; `EVALS_BASE` retargets; a base-branch fallback chain (`origin/main`, `origin/master`, `main`, `master`) covers detached-HEAD/shallow clones. Results persist as timestamped JSON under `evals/results/<run-id>/` with atomic `.tmp`+`rename` writes and `_partial-e2e.json` checkpoints so a killed run leaves valid state; `--resume <run-id>` picks up where it left off without re-invoking completed cases. `bash evals/e2e/compare.sh <run-a> <run-b>` (or auto-comparison to the previous same-branch run) names regressed criteria by name with verdict deltas before improvements. Operational hardening: per-case timeouts (`EVALS_TIMEOUT` default 120s E2E / `EVALS_JUDGE_TIMEOUT` 90s judge), a 30-minute wall-clock cap (`EVALS_WALLCLOCK_CAP`), an atomic `O_EXCL` lock file that exits cleanly when a concurrent run holds the same `<run-id>`, and `bash evals/e2e/gc.sh` keeping the last `EVALS_GC_KEEP` (default 10) run directories. Security posture: `runId` validated against `/^[A-Za-z0-9._-]+$/` with explicit `.`/`..` rejection; `EVALS_RESULTS/FIXTURE/RUBRIC_ROOT` constrained to repo root or `os.tmpdir()` via `assertRootWithinSafeArea` at every entry point including `gc.sh`; `EVALS_MOCK_JUDGE_PROMPT_CAPTURE` honored only when `EVALS_TEST_MODE=1`; 50 KB fixture size cap enforced via `statSync` before any `readFileSync`; all subprocess construction uses array-form `spawn` (no shell), with the prompt fed via stdin. CI integration ships in `.github/workflows/`: `evals.yml` runs the gate tier on every PR + workflow_dispatch (no secrets, <5s); `evals-periodic.yml` runs the periodic E2E + judge on a weekly cron (`0 6 * * 1`) + workflow_dispatch, matrix-extensible by appending agents. Slice 1 covers one agent end-to-end (`code-reviewer` with a planted-null-deref fixture, ground-truth JSON, and a two-criterion rubric). 18 acceptance tests in `tests/evals-*-tests.sh` (101 assertions) cover every contract; mock seams (`EVALS_MOCK_AGENT`, `EVALS_MOCK_JUDGE`, `EVALS_FAKE_CHANGED_FILES`, `EVALS_FAKE_GIT_DIFF_FAIL`, `EVALS_RUN_ID`, `EVALS_FIXTURE/RUBRIC/RESULTS_ROOT`) keep the suite deterministic and offline. The harness is dev tooling, not distributed with the plugin — `evals/` sits outside `PLUGIN_DIRS` so `post-write-validate.mjs` leaves it alone, mirroring the runtime-vs-development split that already covers `.claude/` and `tests/`. Surfaced from the project router via a new `## Behavioral Evals` section + Runtime vs. Development table row in `AGENTS.md`, and a new section 8 in `docs/architecture.md`.
- **Agent display colors.** Every pipeline agent now declares a `color` in its frontmatter so the Claude Code UI distinguishes them in the task list and transcript. Colors are grouped by phase — cyan for intake and docs (`questioner`, `technical-writer`), blue for research (`file-finder`, `researcher`), purple for design and planning (`design-author`, `structure-planner`, `planner`), green for implementation (`test-architect`, `implementer`), and warm colors for the four parallel adversarial reviewers (`verifier` yellow, `code-reviewer` orange, `security-reviewer` red, `ux-reviewer` pink). No behavior change; the dev registry-sync hook continues to validate `name`/`model` alignment and ignores `color`.

## [0.3.0] - 2026-05-28

### Changed

- **The review loop auto-fixes blockers and majors; the user is consulted only on minor findings.** During the IMPLEMENT verification loop the orchestrator could ask the user *which* findings to address even while a hard gate was still failing — a mixed batch (a blocking issue plus a UX/nitpick) was handed over for triage with blockers included. `skills/code-review/SKILL.md` now carries one authoritative **severity-tier table** mapping all three reviewer vocabularies (Conventional Comments `issue`/`suggestion`/`nitpick`, security CRITICAL/HIGH/MEDIUM/LOW, and APPROVE/REQUEST CHANGES/COMMENT) onto a single **Blocking / Major / Minor-and-below** scale. A non-negotiable **consult guard** forbids surfacing findings to the user while any Blocking or Major finding remains: the loop re-dispatches the implementer automatically (≤5 rounds), and consultation is reserved for the Minor-and-below residue once Blocking and Major are clean. The `ux-reviewer` is reclassified from a SOFT "user decides" gate into the **Major** auto-fix tier — its `REQUEST CHANGES` verdict is now resolved in the loop rather than shown to the user. The aggregation rules in `skills/team-implement/SKILL.md`, `skills/team/SKILL.md`, and `skills/qrspi-workflow/SKILL.md`, plus the verdict descriptions in `agents/code-reviewer.md` and `agents/ux-reviewer.md`, are aligned to the tiers and the guard. The 5-round cap and the set of hard gates are unchanged.
- **`/team-*` phase commands discover their input and run standalone.** The eight directory-consuming phase commands (`/team-research`, `/team-design`, `/team-structure`, `/team-plan`, `/team-worktree`, `/team-implement`, `/team-pr`, `/eng-design-doc-review`) no longer require you to pass `docs/plans/<id>/` — the argument is now optional (`argument-hint: "[docs/plans/<id>/]"`). Each resolves its artifact directory through a three-tier chain: the explicit path if you give one, else the most-recently-touched topic under `docs/plans/` that contains the predecessor artifact that command consumes (the approval-gated commands additionally skip unapproved candidates), else an `AskUserQuestion` prompt offering the producing command or a manual path — they never hard-error on a missing directory. The two front-door commands (`/team-question`, `/team-fix`) now ground in repo context (recent git activity, `README`/`CLAUDE.md`) before asking, instead of stopping with a bare "describe it" prompt. Every phase command is now usable on its own, outside a full `/team` run. The blind-research invariant is unchanged (research still receives only `questions.md`/`repos.md`, never `task.md`), and the orchestrated `/team` pipeline behaves exactly as before. A dev-only consistency gate (`.claude/scripts/check-discovery-consistency.sh`) keeps the duplicated discovery snippet byte-identical across all eight commands.
- **Code reviews no longer emit praise comments.** The `praise` Conventional Comments type is removed from `skills/code-review/SKILL.md`, and the matching inline list + "Be fair. Acknowledge what is done well…" rule are removed from `agents/code-reviewer.md`. Reviewer output is restricted to types that require author action or attention (`issue`, `suggestion`, `nitpick`), raising signal-to-noise. Verdict criteria, gate types, and aggregation rules are unchanged.
- **Edge-case enumeration is mandatory in design and tests.** The `design-author` agent now writes a dedicated `## Edge cases` section walking six categories (boundary values, invalid inputs, failure paths, concurrency, authorization, resource limits); the `structure-planner` pulls those scenarios into each slice's acceptance tests; the `test-architect` writes them with the same care as happy-path tests and reports any gap as an upstream structure defect rather than inventing tests. Reinforced by methodology updates in `test-first-development`, `technical-design-doc`, and `engineering-standards`.

### Added

- **`product-thinking` reasoning lens.** A new methodology skill (`skills/product-thinking/SKILL.md`) brings the "make something people want" product philosophy into the pre-implementation phases. It is a **pure reasoning lens** — four named lenses (demand evidence over assertion; smallest thing people want; build for someone specific; talk-to-users mindset) plus per-role "questions to ask" for framing, designing, and slicing, closed by a `## Lens, Not Dogma` caution. It adds **no new gate, no required output, and no pipeline phase**. The `questioner`, `design-author`, and `structure-planner` agents preload it via the `skills:` frontmatter field (with a body read-fallback so it never fails quiet), so they habitually ask "do real people want this?" while shaping and sizing scope. The questioner's research isolation is preserved — the lens shapes how it frames `task.md`, never what goes into `questions.md`.
- **`/eng-design-doc-review` skill.** A new **optional** slash command (`skills/eng-design-doc-review/SKILL.md`) that adversarially reviews a technical design document (`docs/plans/<id>/design.md`) with fresh context before the human gate. Following the "thin harness, fat skills" model, there is **no custom review agent** — the skill is self-contained: it carries the full review brief inline and dispatches the built-in `general-purpose` subagent via the `Agent` tool, whose clean context (no shared history with the design-author) provides the independence. The brief instructs the subagent to load four methodology skills — `technical-design-doc`, `code-review`, `engineering-standards`, `documenting-decisions` — and produces the same hard-gating verdicts as `code-reviewer` (APPROVE / REQUEST CHANGES / COMMENT). It is **not part of the QRSPI phase table**: it presents the verdict, never auto-revises `design.md`, and never flips the `approved` frontmatter.
- **Multi-repo topics.** A single `/team` pipeline can now span more than one repository. When the questioner detects multiple repos in the description (or the design-author confirms it during open-questions), it writes `docs/plans/<id>/repos.md` listing each involved repo's slug, absolute path, and role. The Worktree phase then creates a worktree per repo (`<repo>/.claude/worktrees/<id>`, all on the same `<id>` branch); the structure annotates each slice with the repos it touches; the planner prefixes each step with `[repo: <slug>]`; the implementer cd's between worktrees per step and produces one commit per repo; the PR phase opens one cross-linked PR per repo. Single-repo topics keep today's behavior — `repos.md` is optional and absent by default.

### Fixed

- **Worktree is kept in place after the PR is opened so iteration can continue.** The PR/ship phase previously removed the worktree as soon as a PR was opened, which prevented pushing follow-up commits or addressing review feedback from inside the worktree. Worktree teardown is now deferred until the PR is merged (or the user explicitly asks for cleanup), in the three skills that document it: `skills/team/SKILL.md` (PR gate step 6), `skills/team-pr/SKILL.md` (step 9 worktree handling), and `skills/worktree-isolation/SKILL.md` (Ship teardown).
- **Worktree-isolation skill documented phase 6 placement.** `skills/worktree-isolation/SKILL.md` previously said worktree creation happens "before any agent is dispatched," which contradicted the phase table at `skills/team/SKILL.md` (WORKTREE is phase 6 of 8, after PLAN and before IMPLEMENT). The Setup section is rewritten to describe phase-6 placement directly, a new "Why late" subsection captures the two load-bearing rationales (human gates land on `main`; branch scope is a Plan output), and `skills/qrspi-workflow/SKILL.md` now cross-links to that rationale from its WORKTREE phase block. **No behavior change** — every phase still runs where it ran before.

## [0.2.1] - 2026-05-07

### Changed

- **Use Claude Code's `AskUserQuestion` at every multi-choice prompt.** The `design-author` agent now opens the open-questions step with the built-in `AskUserQuestion` tool (multi-choice with labeled trade-offs) instead of printing a markdown numbered list and waiting for free-text. The orchestrator skills (`team`, `team-design`, `team-structure`, `team-implement`, `team-pr`) use `AskUserQuestion` for human-gate verdicts (Approve / Request changes / Reject), the worktree-vs-in-place decision, and shipping options (Open PR / Keep commits locally / Keep as-is). Locked in by `tests/ask-user-question-tool-tests.sh`.

### Fixed

- **Artifact frontmatter `topic` consistency.** Pipeline agents could write inconsistent `topic` values across artifacts in the same `docs/plans/<id>/` directory (e.g. `task.md` carrying the kebab slug while `questions.md` carried the ticket id and `research.md` carried a mash of both). Every agent now copies `topic` verbatim from its predecessor artifact, and the questioner is the single point where the value is chosen — the kebab portion of `<id>`. The invariant is documented in `qrspi-workflow` and locked in by `tests/topic-consistency-tests.sh`. The `ticketId` scope rule (only on `task.md`) is now documented as well.

## [0.2.0] - 2026-05-06

### Added

- **QRSPI pipeline.** Eight-phase implementation workflow: Question → Research → Design → Structure → Plan → Worktree → Implement → PR.
- **Slash commands.** `/team` (full pipeline), `/team-fix` (compressed bug-fix), and per-phase entry points: `/team-question`, `/team-research`, `/team-design`, `/team-structure`, `/team-plan`, `/team-worktree`, `/team-implement`, `/team-pr`.
- **Specialized agents.** Thirteen agents covering the pipeline: questioner, researcher, file-finder, design-author, structure-planner, planner, test-architect, implementer, code-reviewer, security-reviewer, ux-reviewer, technical-writer, verifier.
- **Skill library.** Twenty-four skills spanning entry points and methodologies (engineering-standards, code-review, refactoring-to-patterns, SOLID principles, test-first development, systematic debugging, technical design docs, PRDs, ADRs, and more).
- **Two human gates.** Design approval (~200-line alignment doc) and Structure approval (~2-page vertical-slice breakdown). Everything outside these gates runs autonomously with mechanical gates.
- **Adversarial verification.** Five-reviewer hard-gate retry loop in the Implement phase enforces zero-tolerance quality gates.
- **Test-first scope fence.** Failing acceptance tests are written from the approved structure before implementation and act as an immutable scope contract.
- **Blind research.** The researcher operates from `questions.md` only and never sees the user's original task description, eliminating prompt bias.
- **Auto-revise on critic findings.** Plans with non-PASS critic verdicts are revised automatically before the human gate.
- **Beads (bd) integration.** Issue status flows through the pipeline lifecycle for multi-session work and dependency tracking.
- **Plugin hooks.** `pre-bash-guard` (prompts on dangerous commands instead of hard-blocking), `pre-compact-anchor` (preserves active phase across context compaction), `session-start-recover` (surfaces active topic and suggested next command on resume), `post-write-validate` (structural validation of plugin files).
- **Artifact-based state.** Per-id `docs/plans/<id>/` directories of Markdown artifacts with YAML frontmatter (`phase`, `approved`, `revision`) drive the orchestrator; live progress is coordinated via TodoWrite.
- **Documentation site.** Jekyll site published at [team.bostonaholic.dev](https://team.bostonaholic.dev).
- **License.** MIT.

### Changed

- Replaced the earlier 6-phase RPI workflow with the 8-phase QRSPI pipeline.

[Unreleased]: https://github.com/bostonaholic/team/compare/v0.193.0...HEAD
[0.193.0]: https://github.com/bostonaholic/team/compare/v0.192.0...v0.193.0
[0.192.0]: https://github.com/bostonaholic/team/compare/v0.191.0...v0.192.0
[0.191.0]: https://github.com/bostonaholic/team/compare/v0.190.0...v0.191.0
[0.190.0]: https://github.com/bostonaholic/team/compare/v0.189.0...v0.190.0
[0.189.0]: https://github.com/bostonaholic/team/compare/v0.188.0...v0.189.0
[0.188.0]: https://github.com/bostonaholic/team/compare/v0.187.0...v0.188.0
[0.187.0]: https://github.com/bostonaholic/team/compare/v0.186.0...v0.187.0
[0.186.0]: https://github.com/bostonaholic/team/compare/v0.185.0...v0.186.0
[0.185.0]: https://github.com/bostonaholic/team/compare/v0.184.0...v0.185.0
[0.184.0]: https://github.com/bostonaholic/team/compare/v0.183.0...v0.184.0
[0.183.0]: https://github.com/bostonaholic/team/compare/v0.182.2...v0.183.0
[0.182.2]: https://github.com/bostonaholic/team/compare/v0.182.1...v0.182.2
[0.182.1]: https://github.com/bostonaholic/team/compare/v0.182.0...v0.182.1
[0.182.0]: https://github.com/bostonaholic/team/compare/v0.181.0...v0.182.0
[0.181.0]: https://github.com/bostonaholic/team/compare/v0.180.0...v0.181.0
[0.180.0]: https://github.com/bostonaholic/team/compare/v0.179.0...v0.180.0
[0.179.0]: https://github.com/bostonaholic/team/compare/v0.178.0...v0.179.0
[0.178.0]: https://github.com/bostonaholic/team/compare/v0.177.0...v0.178.0
[0.177.0]: https://github.com/bostonaholic/team/compare/v0.176.0...v0.177.0
[0.176.0]: https://github.com/bostonaholic/team/compare/v0.175.0...v0.176.0
[0.175.0]: https://github.com/bostonaholic/team/compare/v0.174.0...v0.175.0
[0.174.0]: https://github.com/bostonaholic/team/compare/v0.173.0...v0.174.0
[0.173.0]: https://github.com/bostonaholic/team/compare/v0.172.0...v0.173.0
[0.172.0]: https://github.com/bostonaholic/team/compare/v0.171.0...v0.172.0
[0.171.0]: https://github.com/bostonaholic/team/compare/v0.170.0...v0.171.0
[0.170.0]: https://github.com/bostonaholic/team/compare/v0.169.0...v0.170.0
[0.169.0]: https://github.com/bostonaholic/team/compare/v0.168.1...v0.169.0
[0.168.1]: https://github.com/bostonaholic/team/compare/v0.168.0...v0.168.1
[0.168.0]: https://github.com/bostonaholic/team/compare/v0.167.0...v0.168.0
[0.167.0]: https://github.com/bostonaholic/team/compare/v0.166.0...v0.167.0
[0.166.0]: https://github.com/bostonaholic/team/compare/v0.165.0...v0.166.0
[0.165.0]: https://github.com/bostonaholic/team/compare/v0.164.0...v0.165.0
[0.164.0]: https://github.com/bostonaholic/team/compare/v0.163.0...v0.164.0
[0.163.0]: https://github.com/bostonaholic/team/compare/v0.162.0...v0.163.0
[0.162.0]: https://github.com/bostonaholic/team/compare/v0.161.0...v0.162.0
[0.161.0]: https://github.com/bostonaholic/team/compare/v0.160.0...v0.161.0
[0.160.0]: https://github.com/bostonaholic/team/compare/v0.159.0...v0.160.0
[0.159.0]: https://github.com/bostonaholic/team/compare/v0.158.0...v0.159.0
[0.158.0]: https://github.com/bostonaholic/team/compare/v0.157.0...v0.158.0
[0.157.0]: https://github.com/bostonaholic/team/compare/v0.156.0...v0.157.0
[0.156.0]: https://github.com/bostonaholic/team/compare/v0.155.0...v0.156.0
[0.155.0]: https://github.com/bostonaholic/team/compare/v0.154.0...v0.155.0
[0.154.0]: https://github.com/bostonaholic/team/compare/v0.153.0...v0.154.0
[0.153.0]: https://github.com/bostonaholic/team/compare/v0.152.0...v0.153.0
[0.152.0]: https://github.com/bostonaholic/team/compare/v0.151.0...v0.152.0
[0.151.0]: https://github.com/bostonaholic/team/compare/v0.150.0...v0.151.0
[0.150.0]: https://github.com/bostonaholic/team/compare/v0.149.0...v0.150.0
[0.149.0]: https://github.com/bostonaholic/team/compare/v0.148.0...v0.149.0
[0.148.0]: https://github.com/bostonaholic/team/compare/v0.147.0...v0.148.0
[0.147.0]: https://github.com/bostonaholic/team/compare/v0.146.0...v0.147.0
[0.146.0]: https://github.com/bostonaholic/team/compare/v0.145.0...v0.146.0
[0.145.0]: https://github.com/bostonaholic/team/compare/v0.144.0...v0.145.0
[0.144.0]: https://github.com/bostonaholic/team/compare/v0.143.0...v0.144.0
[0.143.0]: https://github.com/bostonaholic/team/compare/v0.142.0...v0.143.0
[0.142.0]: https://github.com/bostonaholic/team/compare/v0.141.0...v0.142.0
[0.141.0]: https://github.com/bostonaholic/team/compare/v0.140.0...v0.141.0
[0.140.0]: https://github.com/bostonaholic/team/compare/v0.139.0...v0.140.0
[0.139.0]: https://github.com/bostonaholic/team/compare/v0.138.0...v0.139.0
[0.138.0]: https://github.com/bostonaholic/team/compare/v0.137.0...v0.138.0
[0.137.0]: https://github.com/bostonaholic/team/compare/v0.136.0...v0.137.0
[0.136.0]: https://github.com/bostonaholic/team/compare/v0.135.0...v0.136.0
[0.135.0]: https://github.com/bostonaholic/team/compare/v0.134.0...v0.135.0
[0.134.0]: https://github.com/bostonaholic/team/compare/v0.133.0...v0.134.0
[0.133.0]: https://github.com/bostonaholic/team/compare/v0.132.23...v0.133.0
[0.132.23]: https://github.com/bostonaholic/team/compare/v0.132.22...v0.132.23
[0.132.22]: https://github.com/bostonaholic/team/compare/v0.132.21...v0.132.22
[0.132.21]: https://github.com/bostonaholic/team/compare/v0.132.20...v0.132.21
[0.132.20]: https://github.com/bostonaholic/team/compare/v0.132.19...v0.132.20
[0.132.19]: https://github.com/bostonaholic/team/compare/v0.132.18...v0.132.19
[0.132.18]: https://github.com/bostonaholic/team/compare/v0.132.17...v0.132.18
[0.132.17]: https://github.com/bostonaholic/team/compare/v0.132.16...v0.132.17
[0.132.16]: https://github.com/bostonaholic/team/compare/v0.132.15...v0.132.16
[0.132.15]: https://github.com/bostonaholic/team/compare/v0.132.14...v0.132.15
[0.132.14]: https://github.com/bostonaholic/team/compare/v0.132.13...v0.132.14
[0.132.13]: https://github.com/bostonaholic/team/compare/v0.132.12...v0.132.13
[0.132.12]: https://github.com/bostonaholic/team/compare/v0.132.11...v0.132.12
[0.132.11]: https://github.com/bostonaholic/team/compare/v0.132.10...v0.132.11
[0.132.10]: https://github.com/bostonaholic/team/compare/v0.132.9...v0.132.10
[0.132.9]: https://github.com/bostonaholic/team/compare/v0.132.8...v0.132.9
[0.132.8]: https://github.com/bostonaholic/team/compare/v0.132.7...v0.132.8
[0.132.7]: https://github.com/bostonaholic/team/compare/v0.132.6...v0.132.7
[0.132.6]: https://github.com/bostonaholic/team/compare/v0.132.5...v0.132.6
[0.132.5]: https://github.com/bostonaholic/team/compare/v0.132.4...v0.132.5
[0.132.4]: https://github.com/bostonaholic/team/compare/v0.132.3...v0.132.4
[0.132.3]: https://github.com/bostonaholic/team/compare/v0.132.2...v0.132.3
[0.132.2]: https://github.com/bostonaholic/team/compare/v0.132.1...v0.132.2
[0.132.1]: https://github.com/bostonaholic/team/compare/v0.132.0...v0.132.1
[0.132.0]: https://github.com/bostonaholic/team/compare/v0.131.2...v0.132.0
[0.131.2]: https://github.com/bostonaholic/team/compare/v0.131.1...v0.131.2
[0.131.1]: https://github.com/bostonaholic/team/compare/v0.131.0...v0.131.1
[0.131.0]: https://github.com/bostonaholic/team/compare/v0.130.0...v0.131.0
[0.130.0]: https://github.com/bostonaholic/team/compare/v0.129.0...v0.130.0
[0.129.0]: https://github.com/bostonaholic/team/compare/v0.128.0...v0.129.0
[0.128.0]: https://github.com/bostonaholic/team/compare/v0.127.0...v0.128.0
[0.127.0]: https://github.com/bostonaholic/team/compare/v0.126.0...v0.127.0
[0.126.0]: https://github.com/bostonaholic/team/compare/v0.125.0...v0.126.0
[0.125.0]: https://github.com/bostonaholic/team/compare/v0.124.0...v0.125.0
[0.124.0]: https://github.com/bostonaholic/team/compare/v0.123.0...v0.124.0
[0.123.0]: https://github.com/bostonaholic/team/compare/v0.122.0...v0.123.0
[0.122.0]: https://github.com/bostonaholic/team/compare/v0.121.0...v0.122.0
[0.121.0]: https://github.com/bostonaholic/team/compare/v0.120.0...v0.121.0
[0.120.0]: https://github.com/bostonaholic/team/compare/v0.119.0...v0.120.0
[0.119.0]: https://github.com/bostonaholic/team/compare/v0.118.0...v0.119.0
[0.118.0]: https://github.com/bostonaholic/team/compare/v0.117.0...v0.118.0
[0.117.0]: https://github.com/bostonaholic/team/compare/v0.116.0...v0.117.0
[0.116.0]: https://github.com/bostonaholic/team/compare/v0.115.0...v0.116.0
[0.115.0]: https://github.com/bostonaholic/team/compare/v0.114.0...v0.115.0
[0.114.0]: https://github.com/bostonaholic/team/compare/v0.113.0...v0.114.0
[0.113.0]: https://github.com/bostonaholic/team/compare/v0.112.0...v0.113.0
[0.112.0]: https://github.com/bostonaholic/team/compare/v0.111.0...v0.112.0
[0.111.0]: https://github.com/bostonaholic/team/compare/v0.110.0...v0.111.0
[0.110.0]: https://github.com/bostonaholic/team/compare/v0.109.0...v0.110.0
[0.109.0]: https://github.com/bostonaholic/team/compare/v0.108.1...v0.109.0
[0.108.1]: https://github.com/bostonaholic/team/compare/v0.108.0...v0.108.1
[0.108.0]: https://github.com/bostonaholic/team/compare/v0.107.0...v0.108.0
[0.107.0]: https://github.com/bostonaholic/team/compare/v0.106.0...v0.107.0
[0.106.0]: https://github.com/bostonaholic/team/compare/v0.105.0...v0.106.0
[0.105.0]: https://github.com/bostonaholic/team/compare/v0.104.7...v0.105.0
[0.104.7]: https://github.com/bostonaholic/team/compare/v0.104.6...v0.104.7
[0.104.6]: https://github.com/bostonaholic/team/compare/v0.104.5...v0.104.6
[0.104.5]: https://github.com/bostonaholic/team/compare/v0.104.4...v0.104.5
[0.104.4]: https://github.com/bostonaholic/team/compare/v0.104.3...v0.104.4
[0.104.3]: https://github.com/bostonaholic/team/compare/v0.104.2...v0.104.3
[0.104.2]: https://github.com/bostonaholic/team/compare/v0.104.1...v0.104.2
[0.104.1]: https://github.com/bostonaholic/team/compare/v0.104.0...v0.104.1
[0.104.0]: https://github.com/bostonaholic/team/compare/v0.103.0...v0.104.0
[0.103.0]: https://github.com/bostonaholic/team/compare/v0.102.0...v0.103.0
[0.102.0]: https://github.com/bostonaholic/team/compare/v0.101.0...v0.102.0
[0.101.0]: https://github.com/bostonaholic/team/compare/v0.100.0...v0.101.0
[0.100.0]: https://github.com/bostonaholic/team/compare/v0.99.0...v0.100.0
[0.99.0]: https://github.com/bostonaholic/team/compare/v0.98.0...v0.99.0
[0.98.0]: https://github.com/bostonaholic/team/compare/v0.97.0...v0.98.0
[0.97.0]: https://github.com/bostonaholic/team/compare/v0.96.0...v0.97.0
[0.96.0]: https://github.com/bostonaholic/team/compare/v0.95.0...v0.96.0
[0.95.0]: https://github.com/bostonaholic/team/compare/v0.94.0...v0.95.0
[0.94.0]: https://github.com/bostonaholic/team/compare/v0.93.0...v0.94.0
[0.93.0]: https://github.com/bostonaholic/team/compare/v0.92.0...v0.93.0
[0.92.0]: https://github.com/bostonaholic/team/compare/v0.91.0...v0.92.0
[0.91.0]: https://github.com/bostonaholic/team/compare/v0.90.0...v0.91.0
[0.90.0]: https://github.com/bostonaholic/team/compare/v0.89.0...v0.90.0
[0.89.0]: https://github.com/bostonaholic/team/compare/v0.88.0...v0.89.0
[0.88.0]: https://github.com/bostonaholic/team/compare/v0.87.0...v0.88.0
[0.87.0]: https://github.com/bostonaholic/team/compare/v0.86.0...v0.87.0
[0.86.0]: https://github.com/bostonaholic/team/compare/v0.85.0...v0.86.0
[0.85.0]: https://github.com/bostonaholic/team/compare/v0.84.0...v0.85.0
[0.84.0]: https://github.com/bostonaholic/team/compare/v0.83.0...v0.84.0
[0.83.0]: https://github.com/bostonaholic/team/compare/v0.82.0...v0.83.0
[0.82.0]: https://github.com/bostonaholic/team/compare/v0.81.0...v0.82.0
[0.81.0]: https://github.com/bostonaholic/team/compare/v0.80.0...v0.81.0
[0.80.0]: https://github.com/bostonaholic/team/compare/v0.79.0...v0.80.0
[0.79.0]: https://github.com/bostonaholic/team/compare/v0.78.0...v0.79.0
[0.78.0]: https://github.com/bostonaholic/team/compare/v0.77.0...v0.78.0
[0.77.0]: https://github.com/bostonaholic/team/compare/v0.76.0...v0.77.0
[0.76.0]: https://github.com/bostonaholic/team/compare/v0.75.0...v0.76.0
[0.75.0]: https://github.com/bostonaholic/team/compare/v0.74.0...v0.75.0
[0.74.0]: https://github.com/bostonaholic/team/compare/v0.73.0...v0.74.0
[0.73.0]: https://github.com/bostonaholic/team/compare/v0.72.0...v0.73.0
[0.72.0]: https://github.com/bostonaholic/team/compare/v0.71.0...v0.72.0
[0.71.0]: https://github.com/bostonaholic/team/compare/v0.70.0...v0.71.0
[0.70.0]: https://github.com/bostonaholic/team/compare/v0.69.0...v0.70.0
[0.69.0]: https://github.com/bostonaholic/team/compare/v0.68.0...v0.69.0
[0.68.0]: https://github.com/bostonaholic/team/compare/v0.67.0...v0.68.0
[0.67.0]: https://github.com/bostonaholic/team/compare/v0.66.0...v0.67.0
[0.66.0]: https://github.com/bostonaholic/team/compare/v0.65.0...v0.66.0
[0.65.0]: https://github.com/bostonaholic/team/compare/v0.64.0...v0.65.0
[0.64.0]: https://github.com/bostonaholic/team/compare/v0.63.0...v0.64.0
[0.63.0]: https://github.com/bostonaholic/team/compare/v0.62.0...v0.63.0
[0.62.0]: https://github.com/bostonaholic/team/compare/v0.61.0...v0.62.0
[0.61.0]: https://github.com/bostonaholic/team/compare/v0.60.0...v0.61.0
[0.60.0]: https://github.com/bostonaholic/team/compare/v0.59.0...v0.60.0
[0.59.0]: https://github.com/bostonaholic/team/compare/v0.58.0...v0.59.0
[0.58.0]: https://github.com/bostonaholic/team/compare/v0.57.0...v0.58.0
[0.57.0]: https://github.com/bostonaholic/team/compare/v0.56.0...v0.57.0
[0.56.0]: https://github.com/bostonaholic/team/compare/v0.55.0...v0.56.0
[0.55.0]: https://github.com/bostonaholic/team/compare/v0.54.0...v0.55.0
[0.54.0]: https://github.com/bostonaholic/team/compare/v0.53.0...v0.54.0
[0.53.0]: https://github.com/bostonaholic/team/compare/v0.52.0...v0.53.0
[0.52.0]: https://github.com/bostonaholic/team/compare/v0.51.0...v0.52.0
[0.51.0]: https://github.com/bostonaholic/team/compare/v0.50.0...v0.51.0
[0.50.0]: https://github.com/bostonaholic/team/compare/v0.49.0...v0.50.0
[0.49.0]: https://github.com/bostonaholic/team/compare/v0.48.0...v0.49.0
[0.48.0]: https://github.com/bostonaholic/team/compare/v0.47.0...v0.48.0
[0.47.0]: https://github.com/bostonaholic/team/compare/v0.46.0...v0.47.0
[0.46.0]: https://github.com/bostonaholic/team/compare/v0.45.0...v0.46.0
[0.45.0]: https://github.com/bostonaholic/team/compare/v0.44.0...v0.45.0
[0.44.0]: https://github.com/bostonaholic/team/compare/v0.43.2...v0.44.0
[0.43.2]: https://github.com/bostonaholic/team/compare/v0.43.1...v0.43.2
[0.43.1]: https://github.com/bostonaholic/team/compare/v0.43.0...v0.43.1
[0.43.0]: https://github.com/bostonaholic/team/compare/v0.42.0...v0.43.0
[0.42.0]: https://github.com/bostonaholic/team/compare/v0.41.0...v0.42.0
[0.41.0]: https://github.com/bostonaholic/team/compare/v0.40.1...v0.41.0
[0.40.1]: https://github.com/bostonaholic/team/compare/v0.40.0...v0.40.1
[0.40.0]: https://github.com/bostonaholic/team/compare/v0.39.2...v0.40.0
[0.39.2]: https://github.com/bostonaholic/team/compare/v0.39.1...v0.39.2
[0.39.1]: https://github.com/bostonaholic/team/compare/v0.39.0...v0.39.1
[0.39.0]: https://github.com/bostonaholic/team/compare/v0.38.0...v0.39.0
[0.38.0]: https://github.com/bostonaholic/team/compare/v0.37.0...v0.38.0
[0.37.0]: https://github.com/bostonaholic/team/compare/v0.36.1...v0.37.0
[0.36.1]: https://github.com/bostonaholic/team/compare/v0.36.0...v0.36.1
[0.36.0]: https://github.com/bostonaholic/team/compare/v0.35.1...v0.36.0
[0.35.1]: https://github.com/bostonaholic/team/compare/v0.35.0...v0.35.1
[0.35.0]: https://github.com/bostonaholic/team/compare/v0.34.1...v0.35.0
[0.34.1]: https://github.com/bostonaholic/team/compare/v0.34.0...v0.34.1
[0.34.0]: https://github.com/bostonaholic/team/compare/v0.33.2...v0.34.0
[0.33.2]: https://github.com/bostonaholic/team/compare/v0.33.1...v0.33.2
[0.33.1]: https://github.com/bostonaholic/team/compare/v0.33.0...v0.33.1
[0.33.0]: https://github.com/bostonaholic/team/compare/v0.32.0...v0.33.0
[0.32.0]: https://github.com/bostonaholic/team/compare/v0.31.1...v0.32.0
[0.31.1]: https://github.com/bostonaholic/team/compare/v0.31.0...v0.31.1
[0.31.0]: https://github.com/bostonaholic/team/compare/v0.30.0...v0.31.0
[0.30.0]: https://github.com/bostonaholic/team/compare/v0.29.2...v0.30.0
[0.29.2]: https://github.com/bostonaholic/team/compare/v0.29.1...v0.29.2
[0.29.1]: https://github.com/bostonaholic/team/compare/v0.29.0...v0.29.1
[0.29.0]: https://github.com/bostonaholic/team/compare/v0.28.0...v0.29.0
[0.28.0]: https://github.com/bostonaholic/team/compare/v0.27.0...v0.28.0
[0.27.0]: https://github.com/bostonaholic/team/compare/v0.26.1...v0.27.0
[0.26.1]: https://github.com/bostonaholic/team/compare/v0.26.0...v0.26.1
[0.26.0]: https://github.com/bostonaholic/team/compare/v0.25.0...v0.26.0
[0.25.0]: https://github.com/bostonaholic/team/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/bostonaholic/team/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/bostonaholic/team/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/bostonaholic/team/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/bostonaholic/team/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/bostonaholic/team/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/bostonaholic/team/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/bostonaholic/team/compare/v0.17.1...v0.18.0
[0.17.1]: https://github.com/bostonaholic/team/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/bostonaholic/team/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/bostonaholic/team/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/bostonaholic/team/compare/v0.14.1...v0.15.0
[0.14.1]: https://github.com/bostonaholic/team/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/bostonaholic/team/compare/v0.13.2...v0.14.0
[0.13.2]: https://github.com/bostonaholic/team/compare/v0.13.1...v0.13.2
[0.13.1]: https://github.com/bostonaholic/team/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/bostonaholic/team/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/bostonaholic/team/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/bostonaholic/team/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/bostonaholic/team/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/bostonaholic/team/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/bostonaholic/team/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/bostonaholic/team/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/bostonaholic/team/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/bostonaholic/team/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/bostonaholic/team/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/bostonaholic/team/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/bostonaholic/team/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/bostonaholic/team/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/bostonaholic/team/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/bostonaholic/team/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/bostonaholic/team/releases/tag/v0.3.0
[0.2.1]: https://github.com/bostonaholic/team/releases/tag/v0.2.1
[0.2.0]: https://github.com/bostonaholic/team/releases/tag/v0.2.0
