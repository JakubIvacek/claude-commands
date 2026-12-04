---
description: "Turn a rough idea into a detailed, project-grounded prompt you can copy into /implement, /fix, or any other command. Asks you clarifying questions on real forks first. Does not do the task itself."
argument-hint: "<rough idea, e.g. \"redesign my landing page\">"
---

Turn this rough idea into a detailed prompt: $ARGUMENTS

This command never implements anything — it only researches enough to ask the right questions and write a sharp, specific prompt, then hands it back for you to paste elsewhere (e.g. `/implement <prompt>`, `/fix <prompt>`, or run as-is). Write the questions and the final prompt in English, even if the idea above is in another language. Follow these steps:

1. **Parse the intent.** Figure out what kind of task this is (new feature, redesign, bug fix, refactor, etc.) — that shapes which command the output prompt is meant for, and what detail matters.

2. **Explore the project just enough to ground the prompt.** Don't do the work — look for the specifics that turn a vague ask into a concrete one:
   - Relevant files/components/pages already touching this area (e.g. for "redesign my landing page," find the actual landing page file(s), current layout, styling approach/framework)
   - Existing conventions to preserve (design system, component patterns, naming, tech stack)
   - Anything that constrains the request (existing tests to keep green, related open TODOs, adjacent code that will be affected)

3. **Ask about the real forks.** List the decision points where two readings would mean materially different work — scope, approach, which files/areas, visual vs. structural, which command the prompt is for, etc. Trivial choices with an obvious default are not decision points: just state them as assumptions in the final prompt.
   - **Nothing genuinely ambiguous?** Skip the questions entirely and go straight to step 4. Don't ask just to look thorough.
   - **Otherwise, call `AskUserQuestion` once, with at most 4 questions.** Each question gets 2–4 concrete, mutually exclusive options drawn from what exploration found (real paths, component names, conventions — not generic choices).
   - Put the recommended option first, with "(Recommended)" at the end of its label. Give every option a short description of what it means or what it trades off.
   - Don't add an "Other" option — the tool already lets the user type their own answer.
   - Use `multiSelect` only when the options really aren't exclusive (e.g. "which pages are in scope"). Use the `preview` field when the user is comparing concrete things like layouts or code shapes.
   - Make each question self-contained — the user may see only the question dialog, not your earlier output.
   - If the answers open up a new real decision, you may ask **one** follow-up round. No more — don't loop.

4. **Write the detailed prompt.** It should read as a self-contained instruction someone (or another Claude session) could execute without needing this conversation's context. Include:
   - A clear one-line statement of the goal
   - The specific files/areas in scope (with paths)
   - Concrete requirements pulled from the project's actual conventions (not generic advice)
   - The user's answers from step 3, written as firm requirements — not as open questions
   - Explicit constraints (what must not change/break)
   - A short "Assumptions" line at the end listing any choices you made without asking

5. **Output only the prompt**, in a copy-pasteable block, prefixed with a one-line note on which command it's meant for (e.g. "Paste into `/implement`:"). Don't pad it with your own commentary about the project or a recap of the Q&A outside of what belongs in the prompt itself.
