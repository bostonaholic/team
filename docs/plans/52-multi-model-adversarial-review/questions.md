---
topic: multi-model-adversarial-review
date: 2026-06-24
phase: questions
---

# Research Questions: multi-model-adversarial-review

## Codebase context
- Scope: `agents/code-reviewer.md`, `agents/security-reviewer.md`, `skills/code-review/SKILL.md`,
  `skills/team-implement/SKILL.md`, `skills/nested-agents/SKILL.md`
- Vocabulary:
  - **Review fan-out**: the parallel dispatch of 5 reviewer agents (`code-reviewer`,
    `security-reviewer`, `ux-reviewer`, `technical-writer`, `verifier`) that occurs in the
    IMPLEMENT phase
  - **Aggregate gate**: the severity-tier sorting and loop logic that decides whether the
    pipeline retries or advances after a review round
  - **Blocking / Major / Minor**: the three severity tiers defined in `skills/code-review/SKILL.md`
    that govern the auto-fix boundary and user-consult guard
  - **Skeptic pass**: the optional nested sub-agent dispatch in `code-reviewer` and
    `security-reviewer` that attempts to refute CRITICAL/blocking findings before reporting
  - **Bash tool**: the mechanism reviewers use to run shell commands (e.g. `git diff`, test suite)

## Topology

1. Where exactly in `skills/team-implement/SKILL.md` and `skills/team/SKILL.md` are the 5
   reviewers dispatched — which step numbers, and which artifact paths are passed to them?

2. Which agents hold the `Bash` tool and could therefore invoke an external CLI?
   Cross-check `agents/*.md` frontmatter.

3. What is the full call path from a reviewer agent returning its verdict to the aggregate
   gate decision — which skill or orchestrator section reads and sorts the verdicts?

4. Where does the corroboration / reconciliation logic need to live for the aggregate gate to
   consume it transparently — inside `code-reviewer` before it returns its verdict, or in the
   orchestrator's aggregate-gate step?

## Conventions

5. What output format do the existing reviewers produce (Conventional Comments structure,
   verdict keywords) that any external reviewer would need to match for the aggregator to
   parse uniformly?

6. How does the skeptic pass in `code-reviewer` and `security-reviewer` dispatch nested
   sub-agents — what prompt template, result format, and guard conditions does it use?
   (`skills/nested-agents/SKILL.md`, agent files)

7. What is the existing pattern for detecting optional capabilities and degrading gracefully —
   does the codebase have a prior example of "check if tool is present, skip if absent"?
   (Look in `hooks/`, `skills/`, or agent files.)

## Constraints

8. What types, interfaces, or verdict keywords defined in `skills/code-review/SKILL.md`
   must any new reconciliation logic consume without modification — specifically the severity
   tier table and the consult guard rule?

9. What configuration mechanisms exist in the plugin today (environment variables, config
   files, plugin.json fields) that an opt-in feature flag could reuse or extend?

10. What is the `Bash` tool's availability and permission model inside reviewer agents —
    are there any hook-level restrictions (`hooks/pre-bash-guard.mjs`) that would block
    calling an external CLI?

## Reference points

11. What is the most similar existing feature in the codebase to "dispatch an external process
    and incorporate its output into a verdict" — is there a prior Bash-based external tool
    invocation in any agent or skill that can serve as a structural template?

12. Where in `skills/team-implement/SKILL.md` is the round-count tracked and the 5-round cap
    enforced — and what data structure carries the per-round state?
