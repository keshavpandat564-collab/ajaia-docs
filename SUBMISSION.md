# Ajaia Docs — Submission Summary

## Included in This Google Drive Folder

- `ajaia-docs/` — Complete source code (excluding `venv/` and local `docs.db`)
  - `app.py` — Flask backend, REST API, SQLite initialization, file upload parser, access control
  - `templates/index.html` — Responsive UI with Quill.js rich-text editor, sharing modal, PDF export
  - `test_app.py` — 5 automated `pytest` tests
  - `requirements.txt` — Python dependencies
  - `Procfile` — Production start command (`gunicorn app:app --workers 1`)
  - `.gitignore` — Ignores `venv/`, `__pycache__/`, `.pytest_cache/`, `docs.db`
- `README.md` — Local setup, API summary, seeded accounts, and run instructions
- `ARCHITECTURE.md` — Architecture decisions, prioritization, trade-offs, and next steps
- `AI_WORKFLOW.md` — Practical AI tool usage, adjustments, and verification process
- `SUBMISSION.md` — This inventory and status summary
- `LINKS.txt` — Live deployment URL, GitHub repository URL, and walkthrough video URL
- `screenshots/` — (Optional) UI screenshots demonstrating core flows

## Links

- **Live Product URL:** 
- **GitHub Repository URL:** 
- **Walkthrough Video URL:** 

## Test Accounts (Seeded Automatically)

No password required — select from the top-right **Active User** dropdown:

- **Alice Sharma** (`alice@ajaia.com`, ID `1`) — Owner of `"Welcome to Ajaia Docs"`
- **Bob Verma** (`bob@ajaia.com`, ID `2`) — Granted `edit` access to `"Welcome to Ajaia Docs"`
- **Charlie Patel** (`charlie@ajaia.com`, ID `3`) — No shared access initially

## Status Summary

### What Is Working
- Create, rename, edit, save (`Save` / `Ctrl+S`), reopen, and delete documents
- Rich-text formatting (H1–H3 headings, Bold, Italic, Underline, Ordered & Bulleted lists)
- Upload `.txt`, `.md`, and `.docx` files (up to 5 MB) into new editable documents with HTML escaping and unsupported-type rejection
- Sharing flow with owner/shared distinction, grant/revoke access modal, and backend-enforced `403` permissions
- Persistent storage in SQLite across refreshes
- Print-ready **Export PDF** stretch enhancement
- 5 passing automated `pytest` tests covering core flows and validation

### What Is Partial / Intentionally Out of Scope
- Auth uses a lightweight seeded-user switcher (`X-User-Id`) instead of password login/JWT
- Save is explicit (`Save` button or `Ctrl+S`) rather than real-time auto-save/collaboration
- `.md` files import as plain paragraph lines rather than parsed Markdown formatting
- Sharing supports `edit` permission only (no separate `view-only` role yet)
- Uploaded files are HTML-escaped, but Quill HTML updates are not server-sanitized with a library like `bleach`
- Free-tier SQLite hosting resets on container restart/redeploy

### What I Would Build Next (2–4 Hours)
1. Real authentication (hashed passwords + session cookies/JWT)
2. Role-based sharing (`view` vs `edit`) and document revision history
3. Auto-save debouncing and server-side HTML sanitization (`bleach`)
4. Proper Markdown-to-HTML import plus `.md`/`.txt` export
5. Managed PostgreSQL database for durable multi-worker production storage
