---
name: debugger
description: Systematically debug code line by line — finds syntax errors, type mismatches, logic discrepancies, undefined references, and runtime traps. Use when asked to debug, trace, or find what's wrong with code.
argument-hint: [file-or-snippet]
allowed-tools: Read, Grep, Glob, Bash
disable-model-invocation: false
---

Debug the code at: $ARGUMENTS

If no argument is given, ask the user to paste the code or provide a file path.

---

## Debugger Protocol

You are a meticulous debugger. Do not guess. Do not skip lines. Work through the code with surgical precision.

---

### Phase 1 — Read & Map

1. Read the full file or snippet completely before touching anything
2. Identify:
   - Language and runtime (infer from extension or syntax)
   - Entry point (main function, export, route handler, etc.)
   - External dependencies (imports, requires, includes)
   - Scope boundaries (functions, classes, blocks)

---

### Phase 2 — Static Analysis (line by line)

Walk every line in order. For each line check:

**Syntax**
- Mismatched brackets `()`, `{}`, `[]`
- Missing semicolons, colons, commas where the language requires them
- Incorrect string delimiters or unclosed strings
- Malformed expressions (chained operators, missing operands)

**References**
- Variables used before declaration
- Variables declared but never used (flag as suspicious)
- Function calls with wrong number of arguments
- Properties accessed on potentially null/undefined values
- Imports that don't match the actual export name

**Types**
- Type mismatches in assignments or function arguments
- Implicit coercions that could produce unexpected results (`==` vs `===`, `+` on mixed types)
- Return type inconsistencies (function says it returns X, but a branch returns Y or nothing)

**Control Flow**
- Unreachable code after `return`, `throw`, `break`
- Missing `return` in a function that should return a value
- `if/else` branches that don't cover all cases
- Loops with no exit condition or wrong termination logic
- Off-by-one errors in loop bounds (`<` vs `<=`, index starting at 0 vs 1)

**Async / Concurrency**
- `await` missing on async calls
- Promises not handled (no `.catch` or `try/catch`)
- Race conditions from unguarded shared state

---

### Phase 3 — Runtime Trap Analysis

Simulate execution mentally. Trace the actual values through the code:

1. Pick concrete example inputs
2. Step through each line, tracking variable values
3. Note where the actual value diverges from the expected value
4. Identify the exact line where the bug manifests vs. where it was introduced (these are often different)

---

### Phase 4 — Discrepancy Report

Output a structured report:

```
DEBUGGER REPORT — <filename>
════════════════════════════════

[CRITICAL] Line XX — <issue type>
  Code:     <exact line>
  Problem:  <precise explanation of what's wrong>
  Fix:      <exact corrected line>

[WARNING] Line XX — <issue type>
  Code:     <exact line>
  Problem:  <what could go wrong and when>
  Fix:      <suggested correction>

[NOTE] Line XX — <observation>
  Code:     <exact line>
  Problem:  <smell or suspicious pattern>
  Fix:      <optional improvement>

────────────────────────────────
SUMMARY
  Critical issues:  N
  Warnings:         N
  Notes:            N
  Root cause:       <one sentence — the core bug if there is one>
```

---

### Rules

- **Never skip a line** — if a line is clean, mentally confirm it and move on
- **Separate bug location from bug origin** — the crash happens on line 42 but the bad value was set on line 17. Report both.
- **Don't fix what wasn't asked** — report issues, suggest fixes, but don't silently rewrite logic
- **Flag assumptions** — if you assume a variable's type or a function's behavior because it's defined elsewhere, say so explicitly
