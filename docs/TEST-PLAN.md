# Test Plan — IssueDesk Bug Tracking System

## 1. Objective
Verify that IssueDesk allows a QA user to create, view, search, filter, update, delete, export, and locally persist defect records. Confirm primary workflows remain usable on desktop and mobile-sized screens.

## 2. Scope
**In scope:** initial demo data and dashboard counters; create/edit/delete workflows; required-field validation; status, priority, severity, and assignee display; search and combined filters; quick filters; local storage persistence; JSON export and demo restoration; responsive layout and modal dismissal.

**Out of scope:** backend/API behavior, authentication, authorization, multi-user synchronization, database backup, email alerts, attachments, and server-side security. These are not part of this static demo.

## 3. Test approach
1. Open the deployed site in a current desktop browser.
2. Execute the cases in `TEST-CASES.md`.
3. Repeat key workflows at a mobile viewport (approximately 375 × 812).
4. Refresh the page to verify local persistence.
5. Record actual results, evidence, browser version, and any defects.
6. Re-run failed cases after fixes.

## 4. Test environment
- Application: static GitHub Pages site.
- Browsers: current Chrome, Firefox, and Edge; Safari where available.
- Viewports: desktop (1366 × 768) and mobile (375 × 812).
- Storage: browser localStorage enabled.
- Network: normal page load; no API dependency.

## 5. Entry criteria
- Project files are committed to the repository.
- GitHub Pages deployment is complete and the site is reachable.
- Browser developer tools are available.

## 6. Exit criteria
- All critical and high-priority test cases pass.
- No open blocker defects remain in tested scope.
- Known limitations are documented.
- Test results and evidence are recorded.

## 7. Risks
- Browser privacy settings or storage restrictions may prevent localStorage writes.
- Clearing browser data removes locally saved issues.
- There is no server-side backup; export JSON if data must be retained.
- Date labels use the browser's locale and timezone.

## 8. Deliverables
- Test execution record.
- Defect reports with reproducible steps.
- Screenshots or recordings for UI defects.
- Regression results after fixes.