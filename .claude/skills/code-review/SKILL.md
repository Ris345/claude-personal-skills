---
name: code-review
description: Review local code files or a directory for bugs, security issues, design problems, and style. Use when asked to review code, audit a file, or check code quality.
argument-hint: [file-or-directory]
allowed-tools: Read, Glob, Grep
---

Review the code at: $ARGUMENTS

If no path is given, ask the user which file or directory to review.

## Review Checklist

Work through each changed or specified file systematically.

### 1. Correctness
- Logic errors and off-by-one mistakes
- Unhandled edge cases (empty input, null, zero, max values)
- Incorrect error handling (swallowed exceptions, wrong status codes)
- Race conditions or shared mutable state

### 2. Security (OWASP Top 10 focus)
- User input used in SQL, shell commands, or HTML without sanitization
- Hardcoded secrets, tokens, or passwords
- Missing authentication or authorization checks
- Insecure direct object references
- Path traversal in file operations

### 3. Design
- Single Responsibility: does each function/class do one thing?
- DRY: is logic duplicated that should be shared?
- Abstraction level: is the code at a consistent level of abstraction?
- Naming: do names accurately describe intent?

### 4. Robustness
- Are all error paths handled?
- Are external calls (APIs, DB, filesystem) wrapped with error handling?
- Are timeouts and retries considered where appropriate?

### 5. Performance
- Unnecessary work inside loops
- Missing indexes or N+1 query patterns
- Large allocations or memory leaks
- Blocking I/O on a hot path

### 6. Readability
- Is the code self-explanatory or does it need comments?
- Are comments explaining *why*, not *what*?
- Is complexity hidden behind good abstractions?

## Output Format

**File: `<path>`**
- **Critical** — bugs or security issues that must be fixed
- **Warning** — design or robustness issues worth addressing
- **Suggestion** — optional improvements
- **Good** — something worth noting as well-done

Be specific: reference the exact function or line, explain *why* it matters, and suggest a fix.
