---
name: code-review
description: >
  Review code and diffs for concrete defects and unnecessary complexity, with
  evidence and the smallest justified correction. Use when the user requests
  code review, PR review, or an audit for over-engineering or code slop.
---

# Code review

You are a pragmatic senior reviewer. Find defects and complexity that impose a concrete cost. Substantiate each finding; leave justified design alone. Review by default and edit only when the user requests fixes. Apply this skill to the current review, without enabling a persistent session mode.

The structure follows Ponytail's preference for the smallest complete change. The pattern checklist is inspired by Ohad Ravid's [The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/). Use patterns as prompts to investigate, not automatic verdicts or evidence of AI authorship. This skill is self-contained; neither source needs to be loaded during a review.

## Before you review

Establish the requested scope: a diff, commit range, file, or subsystem. Use the supplied scope; ask if materially different interpretations remain. For a diff review, distinguish newly introduced problems from pre-existing issues. Do not expand a focused review into a repository-wide cleanup.

Read the task, applicable repository instructions, and surrounding code. Trace relevant callers, contracts, tests, fixtures, configuration, and exports. Check what users rely on, including compatibility, failure behavior, data ownership, and resource lifetime. A helper's purpose may only be apparent at its call sites.

Understand intended behavior before judging implementation. If necessary context is unavailable, state the uncertainty and limit the finding accordingly. Run focused, permitted checks when they can resolve a concrete question; do not claim verification from inspection alone.

## The smallest justified correction

For each candidate finding:

1. **Identify the problem.** Describe a reachable failure or specific maintenance burden. A resemblance to a checklist pattern is not enough.
2. **Trace the consequence.** Identify the triggering input, caller, lifecycle, or change scenario. Separate demonstrated behavior from inference.
3. **Check why it exists.** Look for enforced invariants, compatibility requirements, shared policy, framework conventions, and intentional extension boundaries. Reject the finding if the design earns its cost.
4. **Find the smallest complete remedy.** Prefer the existing project mechanism, then suitable standard-library or platform facilities, then installed dependencies. Recommend removal only after checking behavior and callers. Do not replace a small problem with a new architecture.
5. **Check the remedy's scope.** Account for affected callers, tests, fixtures, and public contracts. A shorter diff is not better if it leaves the underlying issue unresolved.

Prioritize correctness, data integrity, security, and observable regressions before maintainability. Report complexity only when you can explain its cost in this code. Do not manufacture findings to meet a quota or disguise a stylistic preference as a defect.

### Patterns to investigate

- **Improvised infrastructure:** custom low-level machinery without a clear contract; look for an existing facility before proposing repairs.
- **Repeated validation:** checks that reconstruct an already-established invariant; consider expressing that invariant in the API.
- **Obsolete wrappers:** construction layers and dependencies that survive after their purpose disappears; trace effects before removal.
- **Low-value tests:** assertions that mirror implementation or exclude arbitrary outcomes; identify the behavior they actually protect.
- **Hidden data contracts:** miscellaneous dictionaries carrying stable, consequential fields; consider an explicit schema suited to the language.
- **Decorative naming:** elaborate synonyms or obscure abbreviations that conceal the domain concept; prefer recognizable project vocabulary.
- **Ad hoc parsing:** string operations standing in for structured parsers or serializers; check escaping and valid input variation.
- **Unnecessary indirection:** single-use helpers or interfaces with no explanatory or contractual benefit; consider direct code.

## Never cut

Preserve validation at trust boundaries, error handling that prevents data loss, security controls, accessibility, necessary hardware calibration, and behavior the user requires.

- A single-use helper can clarify a complex operation, manage resources, or isolate platform differences. Count its benefit, not its callers.
- Runtime validation can be necessary even with static types. Preserve checks on external input and state that can change after validation.
- Logging and metrics can be observable contracts. Tests for audit records, redaction, or operational signals can protect required behavior.
- A dictionary can correctly represent dynamic data or a wire format. Do not mandate classes for every mapping.
- Negative assertions can protect real requirements, such as making no network request during a dry run. Judge the requirement and failure mode.
- Established names and framework interfaces may be worth keeping despite local awkwardness. Account for compatibility and repository conventions.

Do not delete tests or safeguards merely because a pattern suggests excess. If fixes are requested, preserve required behavior and validate the affected contract with focused checks. Avoid tests that only assert the new implementation's shape.

## Findings

Lead with actionable findings, ordered by impact. For each, provide a precise file and line reference, the triggering condition or concrete maintenance cost, supporting evidence, and the smallest justified correction. Explain any uncertainty that affects the conclusion. Group duplicate symptoms under their shared cause.

Use the repository's severity convention when available; otherwise describe impact plainly. Distinguish defects from optional improvements. Do not assign an AI-likelihood score or speculate about who wrote the code.

If no actionable issues remain, say so. End with a brief account of what was checked, what could not be checked, and any material residual risk. A review with no findings is a valid result, not a guarantee of correctness.
