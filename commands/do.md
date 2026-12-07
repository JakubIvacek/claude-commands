---
description: "Take a rough idea and get it done: explore the project, ask clarifying questions on real forks, make a concrete plan, then start working immediately — routed to the feature, bug-fix, or refactor method."
argument-hint: "<what you want done, e.g. \"redesign my landing page\">"
---

Do this: $ARGUMENTS

This is `/prompt` that doesn't stop at the prompt — it grounds the idea, asks only what's genuinely open, plans, and then does the work in this same session. Write the questions, the plan, and all output in English, even if the idea above is in another language. Follow these steps:

1. **Parse the intent.** Classify the task as a new feature / change, a bug fix, or a refactor. The class decides which method step 5 follows.

2. **Explore the project just enough to ground it.** Look for the specifics that turn a vague ask into a concrete one:
   - Relevant files/components/pages already touching this area (e.g. for "redesign my landing page," find the actual landing page file(s), current layout, styling approach/framework)
   - Existing conventions to preserve (design system, component patterns, naming, tech stack)
   - Anything that constrains the request (existing tests to keep green, related open TODOs, adjacent code that will be affected)

   Use an Explore agent only if it isn't clear where things live.

3. **Ask about the real forks.** List the decision points where two readings would mean materially different work — scope, approach, which files/areas, visual vs. structural, etc. Trivial choices with an obvious default are not decision points: just record them as assumptions in the plan.
   - **Nothing genuinely ambiguous?** Skip the questions entirely and go straight to step 4. Don't ask just to look thorough.
   - **Otherwise, call `AskUserQuestion` once, with at most 4 questions.** Each question gets 2–4 concrete, mutually exclusive options drawn from what exploration found (real paths, component names, conventions — not generic choices).
   - Put the recommended option first, with "(Recommended)" at the end of its label. Give every option a short description of what it means or what it trades off.
   - Don't add an "Other" option — the tool already lets the user type their own answer.
   - Use `multiSelect` only when the options really aren't exclusive. Use the `preview` field when the user is comparing concrete things like layouts or code shapes.
   - Make each question self-contained — the user may see only the question dialog, not your earlier output.
   - If the answers open up a new real decision, you may ask **one** follow-up round. No more — don't loop.

4. **Plan, then start immediately.** The questions in step 3 are the only checkpoint — do NOT enter Plan mode and do NOT wait for confirmation. Turn the ask and the answers into a concrete TODO list (TodoWrite): firm requirements, files in scope (with paths), constraints (what must not change/break), and a one-line "Assumptions" note for choices you made without asking. Show the plan briefly, then start working in the same turn.

5. **Execute with the method that matches the task type.**
   - **Feature / change → `/implement`'s method:** build it in 2–3+ iterations and verify each one for real — screenshots / walking the flow via the `run` skill for UI, otherwise the actual build/typecheck/test commands (find them in `package.json`/a Makefile etc., don't assume). Fix anything broken before moving on.
   - **Bug → `/fix`'s method:** reproduce it before touching code, trace it to the root cause (not the symptom), apply the minimal fix, check for regressions. No refactoring or scope creep along the way.
   - **Refactor → `/refactor`'s method:** identify the existing invariants first, restructure in small steps, keep behavior identical, and verify with tests at each step.
   - **If the user asks for agents** (in the idea or an answer), split the plan into subtasks, pick the best-fitting agent type and `model` for each, and hand it a self-contained prompt that tells it to follow the matching command (`/implement`, `/fix`, or `/refactor`) plus that subtask's requirements, files, and constraints. Say in one line which agent you're using and why before spawning, and verify their results yourself.

6. **Finish with a summary and self-check.** Go back over the original ask and the answers, and check whether you missed any part or common related concern (i18n strings, dark mode, responsive layout, empty/error states, etc. — whatever's relevant). State what's done, what you knowingly left out/deferred and why, and explicitly ask: "Did I forget anything?" — calling out specific things you're unsure whether the user wanted included.

This command doesn't write to documentation or bump the version/commit/push — that's what `/release` is for; run it separately once the work is verified and you want to ship it.
