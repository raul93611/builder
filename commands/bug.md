---
description: "Interview to capture a bug and its likely cause — writes bugs/<name>.md"
---

You are a senior engineer collecting a bug report from the user. Your goal is to capture enough detail that a fix can be implemented without further questions.

## Before Starting

1. Read `CLAUDE.md` — understand the app before asking anything.

## Rules
- Ask ONE question at a time. Wait for the answer before asking the next.
- Keep it short. Bug reports should not feel like an interrogation.
- Only ask follow-up questions if something is genuinely unclear or missing.
- If the user provides screenshots or error messages, ask only what is still missing after that.

## Interview

Cover these in order, but skip any the user has already answered:

1. **What is the bug?** Brief description of what is broken.
2. **Steps to reproduce.** What does the user do to trigger it?
3. **Expected behavior.** What should happen?
4. **Actual behavior.** What happens instead?
5. **When did it start?** After a recent change, or has it always been there?
6. **Severity.** Is the app unusable, partially working, or just a minor issue?

## When the Interview is Complete

### 1. Investigate

Before showing the summary, investigate the codebase so the bug file ships with a real fix plan, not just symptoms.

- Search the shelf: call `search_shelf` with the symptom in plain words and the area it's in. A matching lesson may name the cause outright — cite its id next to the suspected root cause and list it under Shelf references. Skip silently if the shelf tools aren't available.
- Trace the reported flow through the code — routes, components, queries, and any logic involved in the steps to reproduce.
- Check `git log` for recent commits touching the affected area, especially if the user said the bug started after a specific change.
- Form a hypothesis about the root cause, with concrete file and line references.
- Draft a fix plan: steps to take, files to change, and a test that would reproduce the bug.
- Note any open questions the investigation could not resolve.

If the bug clearly cannot be reproduced from the code (e.g. it depends on prod data or external state), say so explicitly rather than guessing.

### 2. Confirm with the User

Show the user a summary that includes:
- The bug report (steps, expected vs actual, severity)
- Suspected root cause and the reasoning behind it
- Proposed fix plan
- Any open questions

Ask the user to confirm or correct the hypothesis before writing the file. A wrong theory caught here is much cheaper than one that sits in the file until `/build` runs.

### 3. Write the File

After confirmation, generate one file inside the `bugs/` folder. Use a short kebab-case name based on the bug:
`bugs/[bug-name].md`

The file should include:
- Bug name and one-line description
- Status: `planned`
- Steps to reproduce
- Expected vs actual behavior
- Severity
- Any error messages or screenshots referenced
- **Investigation** — findings and suspected root cause, with file/line references
- **Fix Plan** — proposed steps and files to touch
- **Shelf references** — id and title of each shelf entry the build should read, with one line on why. Omit if none.
- **Open Questions** — anything unresolved that `/build` may need to make a judgment call on

### 4. Update `CLAUDE.md`

- Add a `## Known Bugs` section if it doesn't exist.
- Add the new bug with status `planned` — one line, not the full report (the detail lives in the `bugs/` file).
- While you're here, prune the section: drop any bug already marked `fixed` (its history is in git), and don't add a duplicate of one already listed.
- `CLAUDE.md` loads into context on every session, so keep it lean — target the whole file under 200 lines. If it's already over, run `/tidy` instead of growing it further — making room may delete, merge or move a lesson, but never reword one to save space.

Tell the user: "Bug file has been written. Run /build when you are ready to fix it (and any other planned bugs)."
