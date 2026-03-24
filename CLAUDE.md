# claude-skills-personal

A personal learning project for exploring Claude Code CLI features — subagents, skills, hooks, and the broader harness ecosystem.

## Project Goal

Build proficiency with Claude Code internals by experimenting with and documenting:
- **Subagents** — specialized agents launched via the `Agent` tool (Explore, Plan, general-purpose, etc.)
- **Skills** — user-invocable slash commands defined in `skills.md` or `.claude/skills/`
- **Hooks** — shell commands triggered by Claude Code events (configured in `settings.json`)
- **MCP servers** — tool extensions via the Model Context Protocol
- **Memory system** — persistent per-project memory at `~/.claude/projects/.../memory/`
- **Scheduled triggers** — cron-based remote agents via the `schedule` skill

## Key Concepts

### Subagents
Launched with the `Agent` tool. Types available:
- `general-purpose` — research, multi-step tasks, full tool access
- `Explore` — fast codebase exploration (read-only)
- `Plan` — architecture and implementation planning (read-only)
- `claude-code-guide` — answers questions about Claude Code itself

### Skills
User-invocable via `/skill-name`. Skills expand to full prompts. Defined in skill files. Can be project-local or global.

### Hooks
Configured in `settings.json` under `hooks`. Claude Code executes these shell commands on events like:
- `PreToolUse` — before a tool runs
- `PostToolUse` — after a tool runs
- `Stop` — when Claude finishes responding
- `UserPromptSubmit` — when the user submits a prompt

Use the `update-config` skill to configure hooks.

### Memory
Persistent file-based memory at `~/.claude/projects/<project-hash>/memory/`. Types: `user`, `feedback`, `project`, `reference`. Indexed by `MEMORY.md`.

## Notes
- This is a git-free sandbox for experimentation
- Feel free to create scratch files, test hooks, and iterate freely
