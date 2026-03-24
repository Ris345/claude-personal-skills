---
name: comment-remover
description: Remove all comments from code files while preserving logic and formatting. Use when asked to strip comments, clean up commented-out code, or remove documentation comments.
argument-hint: [file-or-directory] [--keep-docs]
allowed-tools: Read, Edit, Glob, Bash
---

Remove comments from: $ARGUMENTS

Parse the arguments:
- The first token is the file or directory path
- If `--keep-docs` flag is present, preserve JSDoc/docstring-style comments but remove inline and block comments

## Rules

### What to remove
- Single-line comments: `//`, `#`, `--`, `%` (language-appropriate)
- Multi-line block comments: `/* ... */`, `<!-- ... -->`, `=begin...=end` (Ruby)
- Inline trailing comments on code lines
- Commented-out code blocks (lines that are entirely a comment containing what looks like code)

### What to preserve (unless --keep-docs is NOT passed)
- Shebangs: `#!/usr/bin/env ...` (always keep — required for executables)
- License headers (first comment block if it contains "license", "copyright", "MIT", "Apache", etc.) — always keep
- If `--keep-docs` flag is present: JSDoc (`/** ... */`), Python docstrings (`"""..."""`), and similar API documentation comments

### Process

1. Identify the file(s) to process:
   - If a single file: process it directly
   - If a directory: use Glob to find all source files (exclude `node_modules`, `.git`, `dist`, `build`, `vendor`)
   - If no argument: ask the user which file(s) to process

2. For each file:
   - Read the file
   - Detect the language from the extension
   - Apply the appropriate comment-stripping rules for that language
   - Remove blank lines left behind by removed comments (collapse multiple blank lines to one)
   - Use Edit to write the cleaned version back

3. Report a summary:
   - Files processed
   - Lines removed per file
   - Any files skipped (e.g., binary, unrecognized extension) and why

## Language Comment Syntax Reference

| Language | Single-line | Block |
|---|---|---|
| JS/TS/Java/Go/Rust/Swift | `//` | `/* */` |
| Python/Ruby/Shell/YAML | `#` | `"""` (Python docstrings) |
| HTML/XML | — | `<!-- -->` |
| CSS/SCSS | — | `/* */` |
| SQL | `--` | `/* */` |
| Lua | `--` | `--[[ ]]` |

## Safety

- Never remove comments from minified files (filename contains `.min.`)
- Never remove comments from generated files (first line contains `generated` or `auto-generated`)
- If unsure about a comment's purpose, preserve it and flag it to the user
