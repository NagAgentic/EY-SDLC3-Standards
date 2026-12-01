---
name: coding-standard
description: Apply repository-specific, language-appropriate coding practices to implement clear, safe, maintainable, and verifiable changes.
---

# Coding standard

Use this skill for code changes in any language. Repository instructions, architecture, and existing conventions take precedence over generic examples here.

## Before changing code

- Read `.github/copilot-instructions.md` and the path-specific instructions applicable to the files being changed.
- Identify the language, framework, dependency manager, formatting and lint rules, type-checking setup, and test/build commands from the repository. Do not infer them from filenames alone.
- Inspect the relevant implementation, callers, tests, and nearby examples. Follow established boundaries and naming conventions.
- Translate the request into observable acceptance criteria. Clarify ambiguity that could change behavior, data handling, compatibility, security, or user experience.

## Implementation practices

- Make a focused change in the layer that owns the behavior; reuse existing helpers and APIs.
- Prefer idiomatic, readable code and the repository's formatter, type system, and naming rules. Do not impose conventions from another language or introduce a new toolchain without need and approval.
- Preserve existing interfaces and behavior unless the requirement explicitly changes them. Keep call sites, tests, and directly related documentation consistent.
- Validate untrusted input at the appropriate trust boundary and preserve domain invariants. Handle failures explicitly; avoid swallowed exceptions, silent defaults, and success-shaped fallbacks.
- Minimize data collection, exposure, and logging. Never add credentials, personal/customer records, or production data to source, tests, or examples.
- Consider accessibility, performance, concurrency, and backwards compatibility when relevant to the requested behavior.
- Avoid unrelated refactoring, unnecessary comments, speculative features, and unrequested dependency changes.

## Tests and review

- Add or update focused tests that demonstrate the requested behavior and important boundary or failure cases.
- Run the narrowest relevant existing tests first, then applicable build, type-check, lint, or broader suite checks based on risk and repository guidance.
- Review the final diff against every acceptance criterion. Confirm that documentation describes actual behavior and distinguish existing capabilities from proposals.
- Report exact commands and observed results. State clearly what could not be verified and why.
