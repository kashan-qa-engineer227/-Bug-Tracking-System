# IssueDesk — Bug Tracking System

A responsive, browser-based bug tracking workspace built as a portfolio project for practical QA and software testing. It runs as a static website and stores demo issue data in the browser's `localStorage`.

## Live deployment
After enabling GitHub Pages in **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/(root)`. The site URL will be:
`https://kashan-qa-engineer227.github.io/-Bug-Tracking-System/`

## Features
- Dashboard metrics for total, open, in-progress, and resolved issues.
- Create and edit defects with title, description, status, priority, severity, assignee, and environment.
- Delete issues with a confirmation prompt.
- Search by issue ID, title, description, and assignee.
- Filter by status, priority, and severity; quick filters for common queues.
- Export the issue dataset to JSON and restore original demo data.
- Responsive desktop/mobile layout and local persistence with browser `localStorage`.
- No account, server, package installation, or paid hosting required.

## Run locally
Open `index.html` in a modern browser. No build step is required. Or run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Scope and limitations
This is a front-end demonstration, not a multi-user production service. Data is stored in the current browser profile only; it does not synchronize between users or devices. Authentication, server-side authorization, database storage, attachments, email notifications, and real-time collaboration are not implemented. Do not enter confidential or production defect information.

## Structure
- `index.html` — application structure and issue form.
- `styles.css` — responsive visual design.
- `app.js` — issue management, filtering, persistence, and export.
- `docs/TEST-PLAN.md` — test scope, approach, and exit criteria.
- `docs/TEST-CASES.md` — functional test cases.
- `docs/BUG-REPORT-TEMPLATE.md` — reusable defect report template.

## QA notes
The test plan describes browser checks to perform after deployment. A successful static code check does not equal full cross-browser or production testing.