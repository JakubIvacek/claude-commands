# Changelog

## Unreleased

- New `/do` command — like `/prompt`, but instead of handing back a prompt it does the work: explores the project, asks clarifying questions only on real forks, writes a TODO plan, and starts immediately with no approval gate, following `/implement`'s, `/fix`'s, or `/refactor`'s method depending on the task type. When asked to use agents, it splits the plan into subtasks and hands each to the best-fitting agent and model with the matching command.

- New `/readme` command — turns a project's README into a showcase README (logo with light/dark variant, badges, live demo, screenshots, features) while preserving all existing setup detail in `<details>` blocks.

- `/release` now creates a minimal `CHANGELOG.md` when documenting a change in a repo that has no backlog/todo file and no changelog yet, instead of silently skipping documentation.

- `/prompt` now asks clarifying questions (interactive picker, recommended option first, pick or write your own) when the idea leaves a real fork in approach, and builds the answers into the final prompt as firm requirements plus an "Assumptions" line. Skips the questions when nothing is ambiguous; at most one follow-up round.

- Claude is never added as a co-author: a new global rule in `CLAUDE.md` forbids `Co-Authored-By: Claude …` commit trailers and "Generated with Claude Code" PR footers in every repo, and `/release` and `/commit` state it explicitly.

- `CLAUDE.md` gains global preference sections: how to respond (always English, concise), subagent delegation with explicit model choice, scope and autonomy, and workflow preferences.
