---
name: code-review
description: Review code changes in any language for requirement gaps, defects, regressions, and material risks using evidence from the repository.
---

# Code review

Use this skill for a focused, evidence-based review of a change in any language. Follow `.github/copilot-instructions.md`, applicable path-specific instructions, and `.github/skills/coding-standard/SKILL.md`; repository-specific guidance takes precedence over generic review advice.

## Review workflow

1. Establish the requested scope and comparison baseline: pull request, commit range, staged changes, or working-tree diff. If the baseline or review target is ambiguous, ask before widening the review.
2. Read the change and enough surrounding code, callers, tests, and documentation to understand intended behavior and existing contracts. Use requirements and acceptance criteria when provided.
3. Check for concrete correctness issues, missed requirements, regressions, error-handling failures, compatibility problems, unsafe input/data handling, and material performance or maintainability risks.
4. Evaluate tests as evidence: check whether important changed behavior and boundary/failure cases are covered. Run existing safe, targeted checks only when useful and report exactly what ran.
5. Keep the review within scope. Do not edit files, fix findings, or broaden into a repository-wide audit unless requested.

## Finding quality

- Report only actionable issues supported by code or test evidence. Avoid speculative concerns, style-only preferences, and findings already prevented by an established contract.
- For each finding, include a severity (`Critical`, `High`, `Medium`, or `Low`), the exact file and line, the triggering condition, the user or system impact, and a concise fix direction.
- Order findings by severity. Separate confirmed defects from assumptions and residual risks.
- If no actionable findings are found, say so and state the reviewed scope and any meaningful limitations. Do not imply that a focused review is a full audit or certification.

For security-sensitive changes, review the authorized source and configuration only. Do not probe live systems, create exploit chains, or claim penetration-testing coverage.
