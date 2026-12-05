# IssueDesk — Bug Tracking System

A responsive, single-user bug tracking workspace for QA practice and portfolio demonstration.

## Live deployment
https://kashan-qa-engineer227.github.io/-Bug-Tracking-System/

## Features
- Dashboard counters for total, open, in-progress, and resolved/closed issues.
- Create, edit, and delete issues with title, description, status, priority, severity, assignee, and environment.
- Automatically generated sequential issue IDs (BUG-001, BUG-002, ...).
- Search by issue ID, title, description, assignee, or environment.
- Combine status, priority, and severity filters; use quick filters for common queues.
- Export current issues as JSON or CSV.
- Restore the original demo dataset.
- Responsive layout and local browser persistence.

## Run locally
Open `index.html` in a modern browser. No build step, account, backend, or paid hosting is required.

## Data and limitations
IssueDesk stores records in this browser's `localStorage`. Data is private to this browser profile and is not shared across devices or users. Clearing site data can erase issues, so export JSON or CSV backups when needed. This is a portfolio demonstration, not a hosted team issue tracker.

## Project structure
- `index.html` — application structure and issue form.
- `styles.css` — responsive visual design.
- `app.js` — issue management, filtering, local persistence, and exports.
- `docs/TEST-PLAN.md` — test scope and approach.
- `docs/TEST-CASES.md` — functional test cases.
- `docs/BUG-REPORT-TEMPLATE.md` — reusable defect report template.

## QA notes
The test plan and cases are planned verification activities. Only report cases as passed after executing them in a browser.
