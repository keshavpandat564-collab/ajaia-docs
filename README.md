# ajaia-docs
# Ajaia Docs

A lightweight collaborative document editor inspired by Google Docs, built as a full-stack exercise using **Flask**, **SQLite**, **Tailwind CSS**, and **Quill.js**.

## Features

- **Document Creation & Editing:** Create, rename, edit, save (`Save` button or `Ctrl+S`), reopen, and delete documents with rich-text formatting (H1–H3 headings, Bold, Italic, Underline, Ordered & Bulleted lists).
- **File Upload:** Import `.txt`, `.md`, and `.docx` files (up to **5 MB**) directly into new editable documents.
  - **Supported file types:** `.txt`, `.md`, `.docx` only. Unsupported file types return HTTP `400` with a clear error message in the UI.
- **Document Sharing & Access Control:**
  - Switch between seeded user accounts using the **Active User** dropdown in the top bar.
  - Clear visual separation between **My Documents** (owned) and **Shared with Me**, plus Owner / Shared badges inside the editor.
  - Owners can grant or revoke `edit` access for other users. Only the owner can share, revoke access, or delete a document (enforced on the backend with HTTP `403`).
- **Persistence:** SQLite stores users, documents (HTML rich-text content), and share permissions across page refreshes and server restarts (note: free-tier ephemeral hosting resets SQLite on redeploy).
- **Bonus — PDF Export:** Click **Export PDF** to print or save a clean document view using print-specific CSS (`@media print`).

## Seeded Test Accounts

No password or sign-up is required; switch users directly from the top-right **Active User** dropdown (requests pass `X-User-Id`):

| ID | Name | Email | Pre-seeded Data |
| --- | --- | --- | --- |
| `1` | Alice Sharma | `alice@ajaia.com` | Owns `"Welcome to Ajaia Docs"` (shared with Bob) |
| `2` | Bob Verma | `bob@ajaia.com` | Has edit access to Alice's welcome document |
| `3` | Charlie Patel | `charlie@ajaia.com` | No shared docs initially (useful to verify 403 isolation) |

## Tech Stack

- **Backend:** Python, Flask, `python-docx`, Gunicorn
- **Database:** SQLite (`docs.db`, auto-initialized and seeded on startup)
- **Frontend:** HTML, Tailwind CSS (CDN), Quill.js 1.3.7 (CDN), Vanilla JS
- **Testing:** `pytest`

## Local Setup & Run Instructions

### 1. Clone or extract the project

```bash
cd ajaia-docs
