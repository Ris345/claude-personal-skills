---
name: pr-review
description: Review a GitHub pull request — examines diff, logic, security, test coverage, and style. Use when asked to review a PR or check a pull request.
argument-hint: [PR-number or URL]
allowed-tools: Bash, Read, Glob, Grep
---

Review the pull request: $ARGUMENTS

## Steps

1. **Fetch the PR diff and metadata**
   ```
   gh pr view $ARGUMENTS
   gh pr diff $ARGUMENTS
   ```
   If $ARGUMENTS is empty, use the current branch's open PR.

2. **Analyze each changed file** across these dimensions:

   ### Correctness
   - Logic errors, off-by-one errors, null/undefined dereferences
   - Edge cases not handled
   - Incorrect assumptions about input or state

   ### Security
   - Injection vulnerabilities (SQL, command, XSS)
   - Secrets or credentials hardcoded
   - Improper auth/authz checks
   - Unsafe deserialization or file operations

   ### Design & Maintainability
   - Functions doing too much (single responsibility)
   - Unnecessary complexity or premature abstraction
   - Naming clarity
   - Duplication that should be extracted

   ### Test Coverage
   - Are new code paths tested?
   - Are edge cases covered?
   - Are tests actually asserting the right thing?

   ### Performance
   - N+1 queries, unnecessary loops, expensive operations in hot paths

3. **Output a structured review** with:

   - **Summary** — 2-3 sentences on overall quality and intent
   - **Must Fix** — blocking issues (bugs, security holes)
   - **Should Fix** — non-blocking but important (design, coverage gaps)
   - **Nits** — minor style/naming suggestions (mark clearly as optional)
   - **Praise** — what was done well (always include at least one)

Keep feedback specific: quote the exact line or function, explain *why* it's an issue, and suggest a concrete fix where possible.
