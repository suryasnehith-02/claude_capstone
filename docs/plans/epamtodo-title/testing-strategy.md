# Testing Strategy — epamtodo-title

## Goal
Ensure the browser tab title is set to `EPAMTODO` for the main UI page.

## Manual Test (required)
1. Start backend.
2. Start frontend server.
3. Navigate to `http://127.0.0.1:8000/`.
4. Validate the browser tab title reads `EPAMTODO`.
5. Refresh and confirm it remains.

## Optional Automation
If there is an existing browser-based test harness under `frontend/public/tests/`, add a small test that checks:
- `document.title === 'EPAMTODO'`

(Only do this if it is already consistent with the project’s current testing approach—no new frameworks/tools required.)
