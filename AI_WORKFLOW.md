# AI-Native Workflow Note

## AI Tools Used

- **Gemini:** Used as an interactive engineering partner for scoping the architecture, scaffolding Flask/SQLite/Quill code, drafting `pytest` test cases, debugging local runtime issues, and reviewing documentation clarity.

## Where AI Materially Sped Up Work

- **Scaffolding the full-stack slice:** Quickly generated the clean Flask REST API, normalized SQLite schema (`users`, `documents`, `document_shares`), and Quill.js + Tailwind CSS workspace so I could focus on end-to-end testing and edge cases.
- **Automated testing boilerplate:** Generated isolated `pytest` fixtures using `tmp_path` to cover CRUD persistence, sharing/revocation (`403` enforcement), `.txt` upload parsing, unsupported file rejection, and input validation without touching the local database.
- **Documentation & packaging:** Helped organize `README.md`, `ARCHITECTURE.md`, and `SUBMISSION.md` to clearly reflect implemented behavior, scope cuts, and limitations.

## What I Changed, Rejected, or Fixed

- **Kept deployment single-worker for SQLite safety:** Configured Gunicorn with `--workers 1` in `Procfile` rather than default multi-worker settings to avoid concurrent SQLite write-lock errors.
- **Skipped unnecessary complexity:** Deliberately skipped WebSockets/real-time CRDTs, custom frontend build tooling (Webpack/Vite), and a full registration system so the core product stayed solid and easy to review.
- **Resolved environment and routing friction:**
  - Removed dependency on VS Code Live Server (`127.0.0.1:5500`) after confirming the UI must be served by Flask (`http://127.0.0.1:5000`) to communicate with `/api/*`.
  - Fixed Flask template discovery by moving `index.html` into the `templates/` directory.
  - Resolved Windows PowerShell `ExecutionPolicy` restriction blocking virtual environment activation and verified saved files before running `python app.py` and `pytest`.
  - Kept file-type conversion safe by escaping uploaded text/docx content with `html.escape()` before storing it as HTML.

## How I Verified Correctness, UX Quality, and Reliability

- **Automated tests:** Executed `pytest -v` and confirmed all 5 tests passed (document create/rename/formatting persistence, owner vs shared user `403` access control and revoke flow, `.txt` upload conversion, `.exe` rejection, and missing user/blank title validation).
- **End-to-end manual checks in the browser:**
  - Created, renamed, formatted (Bold, Italic, Headings, Lists), saved, and refreshed the page to verify SQLite persistence.
  - Tested uploading a supported file and confirming it opened as an editable document.
  - Switched between seeded users (`Alice Sharma` -> `Bob Verma`) to confirm `"My Documents"` vs `"Shared with Me"` separation and hidden Share/Delete controls for non-owners.
  - Confirmed zero console/server crashes during normal editing, saving, and user switching.
