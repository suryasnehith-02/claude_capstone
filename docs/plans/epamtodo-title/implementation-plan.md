# Plan: epamtodo-title

## Project Overview
Update the frontend browser tab title to **EPAMTODO**.

## Scope
### In scope
- Set the HTML document `<title>` for the main Todo UI page to `EPAMTODO`.

### Out of scope
- Backend, API, database changes
- Any UI layout/text changes beyond the browser tab title
- New tooling or framework changes

## Technology Stack
- Frontend: static HTML/CSS + vanilla JS (ES modules)
- Frontend server: Java `FrontendServer` serving static files and proxying `/todos`
- Backend: Spring Boot + SQLite (unchanged)

## Approved Jira Stories / Tasks
(Jira keys not provided; use your project’s naming when creating issues.)
- Story: Set browser tab title to `EPAMTODO`
- Task: Update `index.html` `<title>`
- Task: Verify runtime title in browser

## Implementation Sequence
1. Update `<title>` in `frontend/public/index.html`.
2. Run the frontend and verify the browser tab title is `EPAMTODO`.

## Dependencies
- None.

## Affected Files and Modules
- **Modify:** `frontend/public/index.html`
- **No new files**

## Database Changes
- None.

## API Changes
- None.

## Frontend Changes
- Change `<head><title>` value to `EPAMTODO`.

## Testing Strategy
### Manual smoke test (required)
1. Start backend + frontend server per README.
2. Open `http://127.0.0.1:8000/`.
3. Confirm the browser tab title displays **EPAMTODO**.
4. Refresh to ensure it persists.

### Optional lightweight automated check (only if an existing harness exists)
- Add/extend a frontend test that asserts: `document.title === 'EPAMTODO'`.

## Risks and Mitigations
- **Risk:** Editing the wrong HTML entrypoint.
  - **Mitigation:** Confirm runtime value in browser.
- **Risk:** Title is overridden by JavaScript.
  - **Mitigation:** Search for `document.title` usage and confirm runtime title.

## Definition of Done
- `frontend/public/index.html` contains `<title>EPAMTODO</title>`.
- Manual verification completed (browser tab title shows EPAMTODO).
- No non-doc files changed in this plan PR.
