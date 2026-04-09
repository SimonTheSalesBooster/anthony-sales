# Anthony Sales Advisor

## What This Is
AI sales coach for Claude Code. Scores calls, sets priorities, manages 5 strategy agents.

## How to Use
1. Copy `SKILL.md` to `~/.claude/commands/anthony-advisor.md`
2. Copy `.env.example` to `~/.claude/.env` and fill in your values
3. Run `/anthony-advisor` in Claude Code

## Architecture
- **Layer 1 (Advisor):** Anthony reads data, thinks, coaches, delegates via task files
- **Layer 2 (Agents):** 5 strategy agents pick up tasks and execute
- Anthony never executes.. he only thinks, scores, coaches, and delegates

## Key Files
- `SKILL.md` -- The full skill definition (sanitized for public sharing)
- `.env.example` -- Required environment variables
- `README.md` -- Overview and quick start

## Writing Style
- No em dashes.. use `..` and `...`
- Every recommendation backed by pipeline math
- Specific deal names and actions, not vague advice
- Short paragraphs. One coaching point per paragraph.
