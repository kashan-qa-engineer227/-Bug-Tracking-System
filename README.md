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

## Supabase multi-user setup

The app now includes Supabase email/password authentication, a shared PostgreSQL issue store, workspace membership, invite codes, and row-level security policies.

1. Open your Supabase project and go to **SQL Editor → New query**.
2. Open [supabase/schema.sql](supabase/schema.sql) in this repository, copy the complete SQL, paste it into the SQL Editor, and click **Run**.
3. Confirm the query completes successfully.
4. Open the live IssueDesk site and create an account. If email confirmation is enabled, confirm the email before signing in.
5. Use **Invite** to create a seven-day workspace invite code. Teammates create their own accounts, sign in, and use **Join workspace** with that code.

The browser configuration is in `supabase-config.js`. It contains only the Supabase project URL and publishable key. Never put a database password, secret key, or service-role key in this repository.

## Scope and limitations

This is an early multi-user MVP foundation, not a certified production service. Authentication and shared issue CRUD are wired to Supabase, with RLS policies and workspace invite RPCs defined in the SQL setup. The SQL still must be run in your Supabase project before the live app can use the database. Comments and activity history tables are provisioned but their user interface/workflows are not yet implemented. Before handling sensitive or business-critical data, complete live multi-account testing, security review, backup/restore checks, and operational monitoring.

## Structure
- `index.html` — application structure and issue form.
- `styles.css` — responsive visual design.
- `app.js` — issue management, filtering, persistence, and export.
- `docs/TEST-PLAN.md` — test scope, approach, and exit criteria.
- `docs/TEST-CASES.md` — functional test cases.
- `docs/BUG-REPORT-TEMPLATE.md` — reusable defect report template.

## QA notes
The test plan describes browser checks to perform after deployment. A successful static code check does not equal full cross-browser or production testing.