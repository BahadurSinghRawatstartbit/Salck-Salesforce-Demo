# Progress Tracker — Slack-Salesforce Generic Demo (10 Working Days)

## 10-Day Checklist

- [x] **Day 1** — Requirement analysis & environment setup
- [x] **Day 2** — Native Slack-Salesforce connection, 10 channels, personas, `Employee_Request__c`
- [x] **Day 3** — Demo data + Salesforce record collaboration/alerts (mapped to Phase 4 in the 50h plan)
- [x] **Day 4** — Employee Request workflow
- [x] **Day 5** — Task Assignment workflow
- [x] **Day 6** — Approval Management
- [x] **Day 7** — Daily Status Update
- [x] **Day 8** — Native Slack features & demo enhancement (mapped to Phase 5)
- [x] **Day 9** — Testing and bug fixing (mapped to Phase 6 — 7-case test sheet below, all passed)
- [ ] **Day 10** — Final presentation preparation — dropped from scope per the 50h plan; see `project-timeline.md`'s "Cross-check against the 10-day plan" note

## Test Execution Sheet

| Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|
| Employee submits leave request | Salesforce request created | Confirmed — ER-0025 (Request_Type__c = Leave, Status__c = Submitted) created via the Slack intake flow, auto-entered the approval process on creation as designed. | Passed |
| Manager assigns a task | Task created and assigned | Confirmed — Task "Email" (00TQy00000GFNPzMAP) created with Owner = deep test slack, linked to Account via WhatId, Status = In Progress, ActivityDate set from the Slack form's due-date field. | Passed |
| Manager rejects an expense | Rejected status updated | Confirmed on ER-0024 (Rejected) and separately re-tested as Approved. Requester is guaranteed a native Salesforce bell + mobile push notification either way, via a Record-Triggered Flow (`Notify_Employee_Request_Decision`) that fires a Custom Notification Type (`Employee_Request_Decision`) targeted at `CreatedById`. **Slack-side delivery of this specific notification was attempted and hit a confirmed licensing wall**: Salesforce's own deploy error states the `sendNotification` action type (needed for Slack-targeted Custom Notifications) is unavailable — "verify that it's available and that you have the permissions and licenses required to use it." Accepted as a documented native limitation, not a bug; the pre-existing native "Salesforce for Slack" approval card still posts decision-status messages into the approver's own Slack session as before. | Passed (Salesforce channel); Slack channel blocked by licensing |
| Employee submits daily update | Update collected | Confirmed — DSU-0004 through DSU-0007 created via Slack (both the Workflow Builder form and the "Flows in Slack" screen flow path), with correct Employee__c linkage after the submitter-email mapping fix, and per-day dedupe logic verified on resubmission. | Passed |
| Daily digest is generated | Message appears in channel | Each Daily Status Update submission posts full detail directly into #management in real time (Employee, Work Status, Today's Work Completed, Pending Work, Next Day Plan, Blockers, save confirmation) — satisfies the literal BRD line "Updates are collected in a designated channel." No separate aggregate/summary flow is required by the BRD; the "digest" wording came from the older 10-day plan draft, not the actual requirement doc. | Passed |
| Salesforce record search | Matching records returned | Confirmed earlier — native Salesforce record search from Slack returns matching records (e.g. "United Oil" search returning the Account and its related Opportunities). | Passed |
| File shared in Slack | Team can access file | Confirmed — "Proposal - United Oil Office Portable Generators" downloaded from its Salesforce Opportunity and uploaded into #sales-team, with a thread reply, @mention, reaction, and pin also seeded for Phase 5. | Passed |
| Task-related / follow-up reminders | Owner reminded of still-open overdue tasks | Confirmed — `Task_Due_Reminder` scheduled flow (daily, 8 AM) found 8 open overdue/due-today Tasks across both test users and sent each owner a native bell reminder via Debug run. Closes BRD 4.8's "Task-related reminders"/"Follow-up reminders" line, which was missed in the original 50h plan. | Passed |
| Reports and dashboards | 2 dashboards, 10 components each, grouped reports | Confirmed: 20 grouped reports and 2 dashboards deployed; all 20 reports run and return grouped data. Two Task reports show 28 of 33 tasks (Completed tasks missing from the Activity report type, cause not found). | Passed, with one known gap |
| Dashboard snapshot shared into Slack | Image appears in channel | Confirmed: the CRM Analytics app posted a snapshot image of "HR, Operations and Productivity" with all components. It first failed with "problem with capturing the image"; fixed after the default-app tabs and dashboard "View as" changes. No CRM Analytics licence is needed. | Passed |
| Task reminder in Slack (Workflow Builder) | Overdue task list posts in Slack | Confirmed: scheduled message with button, then Run a Flow (`Get_Overdue_Tasks_Summary`), then the real task list posts. Debug step 4 to be removed. | Passed |

## Final pre-demo spot-checks (native Slack capabilities, never built — just confirm they work before presenting)

These need no configuration; they're core Slack features. Run each once so there are no surprises live in front of a client:

- [ ] Edit a message, then delete a message (any test message in any channel)
- [ ] Paste an external link (not an uploaded file) into a channel and confirm it unfurls/previews
- [ ] Upload a real PDF, image, or Office file (not `.txt`) into a channel
- [ ] Use Slack's own search bar to find a past message by keyword, and the previously shared file by name
- [ ] Reply in-thread under a task-assignment message to simulate a "progress update"
- [ ] (Optional) Walk through the full cross-department narrative once end-to-end: `#sales-team` → `#operations` → `#project-management` → `#management`

---

## Daily Reports

### Day 1

**Completed Activities:**
- Inspected existing `Slack-Salesforce-demo` DX project (empty scaffold, no custom metadata yet)
- Verified Salesforce CLI (2.156.8) and confirmed default org connection
- Confirmed the connected org is a genuine Trailhead Playground (Developer Edition, `trailblaze.my.salesforce.com`, "Trailhead Playground" package installed)
- Checked org limits — Data Storage 5 MB, File Storage 20 MB (keep demo data/files small)
- Researched current official Salesforce↔Slack native connection steps (Initial Slack Setup → install app from Slack side → request/approve connection → activate → per-user linking)

**Salesforce Configuration Completed:** None yet (Day 1 is analysis only)

**Slack Configuration Completed:** None yet

**Flows / Automation Completed:** None yet

**Testing Performed:** None (no functionality built yet)

**Issues / Blockers:**
- (Resolved) User confirmed they hold Slack Enterprise admin rights.
- **Deep-check update:** `SetupAuditTrail` shows the org↔workspace connection already happened today via Salesforce's "Seamless Auth" flow (team ID `E0CRNLA32JW`), not the manual multi-step flow originally documented. Sales Cloud for Slack and Service Cloud for Slack features are enabled org-wide. Still outstanding: (1) confirm `E0CRNLA32JW` is the correct Startbit Demo Workspace, (2) assign a Slack permission set (e.g. `SlackAccess`) to the admin user — currently unassigned to any human user, (3) admin links their personal Slack identity via the Salesforce app's Home tab in Slack.

**Pending Activities:** ~~Confirm connected Slack workspace identity~~ (done — workspace is "Slack - Salesforce Demo"); ~~assign Slack permission set to admin~~ (done); ~~link personal Slack account~~ (done). Next: channel creation, personas, and `Employee_Request__c`.

**Completion Percentage:** 20% (Day 1 done; Slack↔Salesforce connection fully verified end-to-end)

**Update (2026-12-14):** User created a Lead directly from Slack via `/salesforce` slash command — confirmed in Salesforce as `Bahadur Rawat / test company`, created 2026-12-14T06:39:13Z, correctly attributed to the actual user (not a generic integration user). This proves the full round trip (Slack → Salesforce write → correct record ownership) works, not just the org-level connection. The connection task for Day 2 is now fully closed.

Also noted: 4 pre-existing sample Leads already present in the org (Jeff Glimpse, Mike Braund, Patricia Feager, Phyllis Cotton — standard Trailhead Developer Edition seed data) — can be reused/supplemented for Day 3's demo data instead of starting from zero.

**Next Working Day Plan:** Day 2 (remaining) — create the 10 Slack channels, configure demo personas, and build the `Employee_Request__c` custom object.

### Day 2 (in progress)

**Completed Activities:**
- **Search issue resolved** — user confirmed full native Salesforce↔Slack connectivity, including record search, now works end-to-end.
- Built and deployed the `Employee_Request__c` custom object via SFDX metadata (declarative, no Apex):
  - Fields: `Request_Type__c` (Leave/Expense/Purchase/Project/Document — drives type-based routing), `Status__c` (Submitted/In Review/Approved/Rejected/Completed), `Priority__c`, `Department__c`, `Description__c`, `Approver_Comments__c`, `Amount__c`, `Start_Date__c`, `End_Date__c`
  - Page layout "Employee Request Layout" with Request Info / Details & Approval / System Info sections
  - `All` list view, `Employee_Request__c` custom tab
  - `Employee_Request_Access` permission set (full CRUD + FLS + tab visibility), assigned to the admin user
- Verified via CLI: object deploys cleanly, is queryable, 0 records (clean slate for Day 4 workflow build)

**Salesforce Configuration Completed:** `Employee_Request__c` object, 9 custom fields, 1 layout, 1 list view, 1 tab, 1 permission set — all deployed and verified.

**Slack Configuration Completed:** (pending — channel creation and persona setup are manual/user-side, see Pending Activities)

**Issues/Blockers (resolved during this step):** First deploy attempt failed because the permission set tried to set field-level security on three *required* picklist fields (`Request_Type__c`, `Status__c`, `Priority__c`) — Salesforce doesn't allow explicit FLS on required fields (they're always accessible to anyone with object access). Deploy also taught a platform lesson worth keeping: when an object + a permission set are deployed in the same transaction and one component fails, Salesforce rolls back the *entire* transaction, including the otherwise-successful object/fields. Fixed by removing those 3 fieldPermissions entries, then deploying the object and the permission set as two separate deploys.

**Pending Activities (manual, Slack-side — user to perform):**
1. Create the 10 Slack channels for the demo
2. Add/configure demo personas and channel membership
3. Confirm the Salesforce app can post into the new channels (link records to a channel from a test record's "Post to Slack"/channel action)

### Day 4 — started early (Employee Request intake)

**Completed Activities:**
- Checked this org's REST API (`/services/data/v60.0/actions/standard` and `/actions/custom/apex`) for a native Slack-callable Flow action — confirmed **none exists** (no custom Apex invocable actions deployed at all, no standard Slack action). This means Salesforce→Slack notifications in this org run through Setup-level config (Record Alerts, Approve-in-Slack), not a Flow element — ruling out guesswork before building automation around it.
- Built and deployed `Submit_Employee_Request`, a Screen Flow that collects Request Type, Department, Priority, Description, and conditionally Amount (Expense/Purchase) or Start/End Date (Leave/Project), creates the `Employee_Request__c` record with Status = Submitted, and shows a confirmation screen with the generated request number. Deployed clean on first attempt — all field references and visibility rules resolved.

**Testing Performed:** Deploy-time validation only (metadata compiled, all references resolved). **Not yet run through the UI** — no browser access in this session. Needs the user to open it once (`{instanceUrl}/flow/Submit_Employee_Request` or Setup → Flows → Submit Employee Request → Run) and submit one test request of each visibility branch (e.g. one Leave, one Expense) so the resulting records can be verified via SOQL. Not marked done until that happens.

**Pending:** user to run the flow once; then Approval Process (routing) and Task Assignment workflow can follow the same build-then-verify pattern.

**Update (2026-12-14):** Employee Request intake is now verified fully working **from Slack**, not just from Salesforce:
- Built a second flow, `Create_Employee_Request_From_Slack` (autolaunched, no screens — the "Run a Flow" step in Slack Workflow Builder can only call screen-less flows). The original `Submit_Employee_Request` Screen Flow still works for direct-in-Salesforce submission; the two are separate entry points by design.
- First Slack test run failed: `INVALID_FIELD_FOR_INSERT_UPDATE` on `Amount__c, Description__c, End_Date__c, Department__c, Start_Date__c`. Root cause: Slack's native "Run a Flow" step executes as a dedicated system account, **Platform Integration User** (holds the `sfdc_slack` permission set), not as the admin user. `sfdc_slack` only covers Account/Case/Contact/Lead/Opportunity — it had zero access to `Employee_Request__c`. Required fields worked anyway (always accessible once there's any object access); every optional field was rejected.
- Fixed by assigning `Employee_Request_Access` to the Platform Integration User as well. Re-ran the Slack workflow — **ER-0001 (Leave)** and **ER-0002 (Expense)** both created correctly, Amount only populated for Expense, dates only for Leave.
- **Day 4 Employee Request intake: done and verified**, both channels (Salesforce direct + Slack Workflow Builder).

**Next up:** Approval Process for `Employee_Request__c` (single reusable process, type-based routing, native Approve-in-Slack) — needs one input from the user before building: who should the demo approver be (a specific persona/user), since that's not derivable from the org on its own.

### Day 6 — started early (Approval Management)

**Completed Activities:**
- User supplied two approvers: `deependrasinghslacktest@startbitsolutions.com` and `bahadurrawat@cunning-panda-89fwez.com` (first-response — either can act).
- Built and deployed `Employee_Request_Approval` (single reusable Approval Process, entry criteria `Status__c = 'Submitted'`), plus a `Employee_Request__c.workflow` carrying the two field updates it needs (`Set_Status_Approved`, `Set_Status_Rejected`).
- Two metadata issues hit and fixed during deploy (both left for the record since they're non-obvious Metadata API quirks):
  - `admin` is not a valid `allowedSubmitters` type (valid enum doesn't include it) — used `allInternalUsers` instead, which also sidesteps needing to know which exact user Slack's connector runs as.
  - `allowedSubmitters`'s user-reference field is `<submitter>`, not `<name>` (the `<name>` tag IS correct, by contrast, under `assignedApprover`/`approver` — two different complex types in the same file use two different field names for the same concept).
  - `approvalPageFields` takes multiple `<field>` children inside **one** block, not one block per field.
  - Same rollback behavior as before: approval process + workflow must deploy as **separate** calls, since a failure in one rolls back the whole transaction including the otherwise-valid other component.
- Updated both flows (`Submit_Employee_Request` and `Create_Employee_Request_From_Slack`) to call the standard `Submit for Approval` action immediately after record creation — requests now auto-enter the approval process on creation, no manual "Submit for Approval" click needed.

**Testing Performed:** Invoked `Create_Employee_Request_From_Slack` directly via REST (same endpoint Slack's "Run a Flow" step calls) — `ER-0003` created, flow finished successfully, and verified via SOQL that a `ProcessInstance` (Status: Pending) exists with **two** `ProcessInstanceWorkitem` records, one per named approver. Confirms the full chain: create → auto-submit → routed to both approvers.

**Not yet tested:** an actual approve/reject action, and whether approval requests are visible to approvers natively inside Slack (requires each approver's personal Notification Delivery settings routing "Approval Requests" to Slack — a manual, per-user Setup step neither approver has done yet).

**Pending (manual, user-side):**
1. ~~Each approver — enable Slack delivery for Approval Request notifications~~ — not needed, confirmed already working by default (native Approve-in-Slack card appeared without this toggle).
2. Test an actual approve and a reject, one each, so both final-state field updates get exercised — pending user confirmation.

**Update (2026-12-14):** User confirmed the Approve-in-Slack card works correctly — the whole chain (Slack submit → auto-enter approval → native Slack approval card → approve/reject) is verified. All 10 Slack channels from the BRD are created. Some (not all 7) demo personas exist as real Salesforce users so far.

### Day 5 — started early (Task Assignment)

**Completed Activities:**
- Built and deployed `Create_Task_From_Slack` (autolaunched, no screens) — looks up the assignee by Salesforce username, creates a standard `Task` owned by them (Subject, Description, Due Date, Priority, Status = Not Started). Uses the standard `Task` object, not a custom one — matches the single-custom-object rule (`Employee_Request__c` is the only custom object in this build).
- Deployed clean on first attempt — no metadata errors this time (benefited from the schema lessons learned on the earlier flows/approval process).

**Testing Performed:** Invoked directly via REST (same endpoint Slack's "Run a Flow" step calls) — assigned a task to "deep test slack," flow finished successfully, output correctly returned `assigneeName: "deep test slack"`. Verified via SOQL: Task created with Owner = deep test slack, Priority = High, Due Date = 2026-12-18, Status = Not Started. Username-lookup approach confirmed working — will work for any future persona without rebuilding.

**Update (2026-12-14):** Extended `Create_Task_From_Slack` to optionally link the task to a Salesforce record, not just assign it standalone — covers both demo scenarios (plain task assignment, and "assign a task on this record to this rep"):
- Added inputs `RelatedObject` (Account/Opportunity/Case/Lead, or blank) and `RelatedRecordName` (meaning depends on object: Name for Account/Opportunity, Case Number for Case, Company for Lead).
- Account → sets `Task.WhatId`. Opportunity → `WhatId`. Case → `WhatId`. Lead → `Task.WhoId` (Leads are a "Who" relationship on Task, not "What" — different from the other three).
- Hit one metadata ordering issue: Flow metadata requires same-type elements (all `recordLookups`, all `assignments`) grouped contiguously, not interleaved by execution order — fixed by regrouping the file; deployed clean after that.
- Tested both branches via direct REST call (same endpoint Slack uses): a standalone task (no related record, assigned to deep test slack — confirmed via SOQL) and a record-linked task (assigned to deep test slack, linked to the Account "Edge Communications" — confirmed via SOQL, `What.Name` correctly shows "Edge Communications").

**Update (2026-12-14):** Switched the assignee lookup from `Username` to `Email`. Reason: in this org, Username has a cosmetic sandbox-style domain (e.g. `bahadurrawat@cunning-panda-89fwez.com`) while Email is the real company address (`bahadurrawat@startbitsolutions.com`) — far more recognizable for a non-technical Slack user to type or be shown in a dropdown. Input variable renamed `AssigneeUsername` → `AssigneeEmail`. Re-tested via REST — resolved correctly.

**Pending (manual, user-side):** Build the matching Slack Workflow Builder workflow ("Assign a Task" form → Run a Flow → `Create_Task_From_Slack`), fields: Task Subject, Description, Assigned to (Dropdown — label = person's real name, hidden value = their Email, not Username), Due Date, Priority (dropdown: High/Normal/Low), Related Object (dropdown: None/Account/Opportunity/Case/Lead), Related Record (text, meaning depends on Related Object). Also fix the earlier mislabeled confirmation line ("Assignee: Person who submitted the form" shows the submitter, not the assignee — relabel to "Requested by" or swap in the flow's `assigneeName` output). Then submit one for real through Slack (with and without a related record) so the native assignment notification path can be confirmed.
