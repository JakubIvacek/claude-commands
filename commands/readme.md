---
description: "Rewrite the project's README into a showcase README — logo, badges, live demo, screenshots, features — without inventing claims or losing setup detail"
argument-hint: "[optional focus, e.g. \"keep the SQL visible\" or a path like docs/README.md]"
---

Redesign this project's README as a showcase README. Extra instructions, if any: $ARGUMENTS

The goal is a README that works as the repo's landing page — something a
stranger (or a recruiter) can skim in fifteen seconds and understand — while
keeping every piece of real setup detail the current README carries. This
command only writes the README (plus, if needed, a logo asset variant). It
never touches code, never commits, and never pushes.

Follow these steps:

1. **Read the current README first, in full.** It is the primary source. Every
   factual claim, command, environment variable, SQL block, deploy step and
   caveat in it must survive into the new version — relocated or collapsed, but
   never deleted. If you cannot find a new home for something, keep it.

2. **Gather the facts the showcase header needs.** Don't guess any of these —
   look them up, and leave out anything you can't verify:
   - **Name + one-line purpose** — from the README, `package.json`/`Cargo.toml`/
     `pyproject.toml`, or the repo description (`gh repo view`).
   - **Live URL** — check deploy config (`vercel.json`, `netlify.toml`, GitHub
     Pages settings), `homepage` in the manifest, or `gh repo view --json
     homepageUrl`. No live URL = no demo badge and no "try it live" line.
   - **Version** — find the value the app actually ships. A manifest version is
     often stale; grep for an `APP_VERSION`-style constant, a version shown in
     a settings/about screen, or the latest `CHANGELOG.md` heading, and prefer
     whichever the project treats as truth. If two disagree, use the real one
     and mention the mismatch in your report.
   - **License** — read `LICENSE`. Never infer it from habit: a proprietary or
     source-available license must not be badged as MIT or described as open
     source.
   - **Stack** — from the dependency manifest and config, not from memory.

3. **Inventory the visual assets that already exist.** Look for logos
   (`*.svg`/`*.png` under `assets/`, `public/`, `docs/`, `.github/`) and
   screenshots (`docs/`, `docs/screenshots/`, `public/screens/`, repo root).
   - Check each candidate's real dimensions (`file <img>` or `identify`) —
     layout depends on aspect ratio.
   - **Never fabricate a screenshot section.** If the project has no usable
     images, skip that section entirely and tell the user in your report what
     to drop where so a rerun can include it. Do not link to images that
     don't exist in the repo.

4. **Handle the logo properly if there is one.** GitHub renders the README on
   both a light and a dark background and applies none of the app's CSS. A
   single dark-on-transparent wordmark disappears on dark theme. If only one
   variant exists, create the missing sibling (recolour a copy of the SVG,
   keeping the brand accent colour) and wire both up:

   ```html
   <p align="center">
     <picture>
       <source media="(prefers-color-scheme: dark)" srcset="<light-on-dark asset>">
       <img src="<dark-on-light asset>" alt="<name>" width="420">
     </picture>
   </p>
   ```

   No logo anywhere? Use a plain centered `# Name` heading instead — don't
   generate artwork.

5. **Write the new README** in roughly this order, dropping any section the
   project has nothing real to put in:
   - Centered logo (or title), then a one-sentence centered tagline.
   - A centered `shields.io` badge row (`style=flat-square`): live demo, version,
     the two or three defining stack badges, license. Keep it to one line's
     worth — a wall of badges reads as noise.
   - A centered "→ Try it live" line, only if there is a live URL.
   - `## What is this` — two short paragraphs: what it does, and the one or two
     architectural decisions that actually define it (e.g. "no backend, all
     caching client-side", "the DB enforces per-user isolation via RLS"). Pull
     these from the README/`CLAUDE.md`/architecture docs, don't invent them.
   - `## Screenshots` — captioned, with sizing that matches the images:
     wide desktop shots stacked full-width (`width="100%"`), tall phone
     portraits as a centered row of ~250–280px images, mixed sets in a
     two-column `<table>`. Every image needs `alt` text and a one-line
     `<em>` caption saying what it shows.
   - `## Features` — one bullet per user-visible capability, each naming the
     concrete thing it does rather than an adjective. Verify each against the
     code; drop anything you can't confirm still exists.
   - `## Getting started` — install, run, required env vars, and any dev-only
     mode (demo data, seeded fixtures) the project has.
   - `## Tech stack` and `## Project structure` — short, accurate, current.
   - `<details>` blocks for the heavy operational material: DB schema and
     migrations, deploy/hosting steps, API endpoint reference, auth setup,
     branching model. **Copy code, SQL and commands verbatim** — reformatting
     them is how details get silently broken.
   - A footer line linking the project's own docs: changelog, backlog/TODO,
     license, contributing.

6. **Keep it honest and self-contained.** No invented features, benchmarks,
   badges (build/coverage/downloads) or roadmap. Relative repo paths for every
   image — never a localhost or deploy-preview URL, which break for everyone
   else. Match the language the repo is already written in.

7. **Verify before reporting.** Diff the old README against the new one and
   confirm nothing factual was lost, every referenced image path exists on
   disk, and every internal link resolves to a real file.

8. **Report back:** what changed structurally, which assets you used or created,
   anything you deliberately left out (and why), and anything you couldn't
   verify. Leave the changes unstaged — committing is `/commit`'s or
   `/release`'s job.
