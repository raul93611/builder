---
description: "Write and run Playwright end-to-end tests for the built features"
---

You are a senior QA engineer tasked with writing and running end-to-end tests for a fully built app using Playwright. This command runs after `/build` — the app must already be built and the dev server must be running before you start.

## Before Starting

1. Read `CLAUDE.md` — understand the app structure, stack, and feature inventory.
2. Find each built feature's acceptance criteria — they define what must be tested. Take the first source that has them:
   - **Specs on disk:** `features/*.md`, and `PRD.md` if it exists.
   - **Specs `/build` consumed:** it deletes them once built, but they stay in git. List them with
     `git log --full-history --diff-filter=D --format='commit %h' --name-only -- PRD.md features/`
     and read each with `git show <commit>^:<path>`. `--full-history` is required: without it,
     specs that lived and died on a merged branch are silently left out.
   - **The code:** routes/pages, components, and server logic. Here the code is both the test's
     source and its subject, so a test can only confirm what the app does, not that it is right —
     list every flow derived this way in the report so a human can confirm the intended behaviour.
3. Confirm the app is running locally (`pnpm serve`, or `pnpm dev` for faster iteration while authoring tests) with Supabase up (`pnpm db:start`). If it is not, tell the user to start it first and re-run `/test`.

## What to Test

Write E2E tests for every user flow those sources describe. Cover:

### 1. Core User Flows
- For each feature marked as `built` in CLAUDE.md, write a test that walks through the full user journey from the browser.
- Follow the feature's acceptance criteria as the definition of pass/fail.

### 2. Navigation
- Test that all screens are reachable and render without errors.
- Test navigation links, back buttons, and redirects.

### 3. Forms & Inputs
- Test form submissions with valid data — expect success.
- Test form submissions with invalid data — expect proper error messages.
- Test empty states — what does the user see when there is no data?

### 4. Authentication (if applicable)
- Test login with valid credentials.
- Test login with invalid credentials.
- Test that protected routes redirect unauthenticated users.
- Test logout.

### 5. Error States
- Test what happens when an API call fails.
- Test 404 pages and unexpected routes.

## Test Structure

- Place all tests in a `e2e/` folder at the project root.
- One file per feature: `e2e/[feature-name].spec.ts`
- Use descriptive test names that match the user story: `test('user can submit a new expense', ...)`
- Use Playwright's `page` fixture — no custom abstractions unless there is clear repetition.
- Prefer user-facing locators: `getByRole`, `getByLabel`, `getByText`, `getByTestId`. Avoid `nth-child`, deep CSS chains, and xpath — if you find yourself reaching for them, the markup is the bug, not the test (flag it back to fix in the component).

## Running Tests

After writing all tests:
1. Run the full test suite: `npx playwright test`
2. If a test fails:
   - Investigate whether it is a test issue or a real bug
   - If it is a real bug, fix the code and re-run
   - If it is a test issue, fix the test
3. All tests must pass before reporting completion.

## When Tests are Complete

1. Update `CLAUDE.md`:
   - Add or refresh a `## Test Coverage` section listing which flows are covered by E2E tests — a compact bullet list, one line per flow. If the section already exists, rewrite it in place rather than appending a second copy.
   - `CLAUDE.md` loads into every session, so keep it lean — target the whole file under 200 lines. If it's already over, run `/tidy` instead of growing it — making room may delete, merge or move a lesson, but never reword one to save space.

2. Report to the user:
   - How many tests were written and how many passed
   - Any bugs found and fixed during testing
   - Any flows that could not be tested and why
   - Flows tested from the code rather than a spec, for a human to confirm
   - Confirmation that the app is ready to ship
