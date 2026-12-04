# Functional Test Cases — IssueDesk

**Priority:** P1 = critical workflow; P2 = important workflow; P3 = supporting workflow.  
**Result tracking:** Mark each result Pass, Fail, Blocked, or Not Run during execution.

| ID | Scenario | Steps | Expected result | Priority |
|---|---|---|---|---|
| TC-001 | Initial dashboard | Open application | Demo issues load and counters match issue list | P1 |
| TC-002 | Create valid issue | Create; enter title and description; save | New issue appears with unique BUG ID | P1 |
| TC-003 | Required title | Leave title empty; fill description; submit | Submission is blocked and no issue is created | P1 |
| TC-004 | Required description | Fill title; leave description empty; submit | Submission is blocked and no issue is created | P1 |
| TC-005 | Trim whitespace | Enter surrounding spaces in title/description | Saved values have no leading/trailing whitespace | P2 |
| TC-006 | Edit issue | Change title, status, and assignee | Updated values display and update date changes | P1 |
| TC-007 | Delete issue | Select delete and confirm | Issue is removed and counters/list update | P1 |
| TC-008 | Cancel deletion | Select delete and cancel | Issue remains unchanged | P2 |
| TC-009 | Search title | Search a unique title word | Only matching issue(s) display | P1 |
| TC-010 | Search ID | Search a known BUG ID | Matching issue displays | P2 |
| TC-011 | Search assignee | Search an assignee name | Assigned issues display | P2 |
| TC-012 | Status filter | Select Open | Only Open issues display | P1 |
| TC-013 | Priority filter | Select Critical | Only Critical issues display | P1 |
| TC-014 | Severity filter | Select Major | Only Major issues display | P2 |
| TC-015 | Combined filters | Select status and priority | Only records matching both display | P2 |
| TC-016 | Clear filters | Apply filters and clear | Search and filters reset | P2 |
| TC-017 | Quick filter | Select Critical priority | Only critical-priority issues display | P2 |
| TC-018 | Assigned-to-me | Select Assigned to me | Only issues assigned to QA Workspace display | P3 |
| TC-019 | Persistence | Create/edit issue; refresh page | Change remains in same browser profile | P1 |
| TC-020 | JSON export | Select Export JSON | JSON file downloads with current issue records | P2 |
| TC-021 | Restore demo | Change data; restore and confirm | Original sample records replace current records | P2 |
| TC-022 | Cancel restore | Restore and cancel | Current data remains unchanged | P2 |
| TC-023 | Close modal | Open form; press Escape or click backdrop | Modal closes without saving | P3 |
| TC-024 | Mobile layout | Open at 375 px; use navigation and form | Controls remain usable without page overflow | P1 |
| TC-025 | XSS-safe rendering | Use `<script>alert(1)</script>` as issue text | Input is displayed as text; script does not execute | P1 |
| TC-026 | Long field values | Enter title at 100 chars and description near 1200 chars | Allowed values save and layout remains usable | P3 |

## Execution record

| Run date | Tester | Browser / device | Passed | Failed | Blocked | Notes |
|---|---|---|---:|---:|---:|---|
| Pending | Pending | Pending | — | — | — | Complete after deployment |

**Note:** These are planned test cases, not a claim that every case has already been executed.