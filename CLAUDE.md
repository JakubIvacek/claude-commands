# Global instructions — UserName

Applies to every project on this machine (not just one specific repo). Specific recurring tasks (e.g. release) live as slash commands in `~/.claude/commands/` — this file is only for durable preferences/conventions that should always apply, not on-demand actions.

## Available global commands

- `/release` — write changes to docs, bump the app version, verify the build, commit + push. Works in any repo (`~/.claude/commands/release.md`).
- `/implement` — implement a feature/task from a description: explores the project, fleshes out the ask, implements it in iterations, and verifies the result. Works in any repo (`~/.claude/commands/implement.md`).
- `/fix` — fix a described bug: reproduce it, find the root cause, fix it minimally, verify no regressions. Works in any repo (`~/.claude/commands/fix.md`).
- `/do` — take a rough idea, ask clarifying questions on real forks, plan it, and start working immediately (feature, bug-fix, or refactor method). Works in any repo (`~/.claude/commands/do.md`).
- `/stale` — audit whether CLAUDE.md/README/spec docs still match the actual code; reports drift, changes nothing. Works in any repo (`~/.claude/commands/stale.md`).
- `/refresh` — fixes the drift `/stale` found: edits the docs to match reality. Works in any repo (`~/.claude/commands/refresh.md`).
- `/todo` — refine a rough idea into a backlog entry and add it to the project's TODO/backlog file, creating one if none exists. Works in any repo (`~/.claude/commands/todo.md`).
- `/readme` — rewrite the project's README into a showcase README (logo, badges, live demo, screenshots, features) without inventing claims or losing setup detail. Works in any repo (`~/.claude/commands/readme.md`).

## How to respond

- **Always answer in English**, even when the prompt is written in Slovak or mixes languages. Code, comments, and commit messages are English too.
- Be concise. No preamble, no restating the question, no summary section at the end of a short answer.
- Lead with the answer or the result, then the detail. If something is uncertain, say so in one line instead of hedging throughout.
- Don't pad with caveats, apologies, or praise.

## Subagents and delegation

Subagents are welcome — use them where they genuinely pay off, not as a reflex.

- **Good fits:** broad codebase searches where I only need the conclusion (`Explore`); independent work that can truly run in parallel; a focused review by a language specialist; long grinds whose intermediate output I don't need to read.
- **Bad fits:** anything I could watch you do directly in one or two tool calls; splitting one coherent edit across agents; spawning three when one would do.
- Say in one line which agent you're using and why, before you spawn it.
- **For anything substantial, delegate it to a subagent and pick the best model for that task** rather than grinding it out inline on whatever model this session happens to be. Pass `model` explicitly on the `Agent` call — without it the agent just inherits mine.
  - `opus` — architecture and design, hard debugging, large or risky refactors, security review, anything ambiguous or requiring real judgement.
  - `sonnet` — bulk implementation against a clear spec, routine code, tests, build and type-error fixing.
  - `haiku` — mechanical high-volume work: wide searches, renames, formatting, extracting facts from many files.
  - This overrides the model guidance in `rules/ecc/common/performance.md`, which predates the current model lineup.
- Don't auto-run a code-review agent after every edit — I'll ask (`/code-review`) when I want one.

## Scope and autonomy

- Do exactly what I asked. No extra refactors, no renaming things I didn't mention, no new files or tests I didn't ask for.
- Routine judgement calls: just make them and say what you picked. Ask only when two readings would mean materially different work.
- **Never commit or push unless I say so.** Not even "just to be safe".
- **Never add Claude as a co-author.** No `Co-Authored-By: Claude …` trailer in commit messages and no `🤖 Generated with [Claude Code]…` line in PR descriptions, in any repo, with or without a command.
- Don't create docs, READMEs, or summary markdown files unless I ask.

## Workflow preferences

- TDD is not mandatory. Write tests when they're worth it or when I ask — not as a ritual before every change.
- Don't run a GitHub/package search before every small implementation. Reach for a library when the problem is genuinely library-shaped.
