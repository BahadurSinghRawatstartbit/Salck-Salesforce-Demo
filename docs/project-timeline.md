# Project Timeline — Slack-Salesforce Generic Demo (50-Hour Estimate)

## Summary

| | |
|---|---|
| **Total budget** | 50 hours |
| **Spent so far** | ~49 hours (98% of total) |
| **Remaining** | ~0–1 hours |
| **Internal target** | Fri 2026-12-18 |
| **Commit to manager** | Mon 2026-12-21 (one buffer day kept on top of the internal target, skipping the weekend) |

This is a **client demo, not a full-fledged project** — happy-path build only, no error handling beyond what's listed, no end-of-project documents or scripts (no user guide, no handover doc, no written demo script, no reset-to-clean-state procedure).

**Deviation from the original 50h plan:** that plan assumed `force-app/` was still an empty scaffold. Since then, Phase 2's `Employee_Request__c` object build (3h line item) was actually completed early, offset by a scope change on Workflow 4: after review, Daily Status Update was upgraded from a 2h "reuse the Task object" build into a dedicated `Daily_Status_Update__c` object (11 fields, Employee lookup, per-day dedupe logic, plus a stretch "Flows in Slack" screen-flow build) — a deliberate decision, not scope creep, but it cost ~5h against a 2h budget. The 3h overrun is absorbed from the project's 4h contingency, leaving ~1h of buffer instead of 4h. Total project hours stay at 50h.

## The hours table

| # | Phase | What's in it | Hours | Status |
|---|---|---|---:|---|
| 1 | Analysis & setup | BRD study, org/CLI verification, connection proving | **8** | ✅ Done |
| 2 | Workspace & data foundation | ~~10 Slack channels (1.5)~~ ✅ done · ~~demo personas (2)~~ ✅ done · ~~`Employee_Request__c` object + fields + layout (3)~~ ✅ done · ~~demo data (2)~~ ✅ done · ~~small sample files (1.5)~~ ✅ done (3 files uploaded, attached to Opportunity/Lead records, ready for Phase 5 Slack sharing) | **10** | ✅ Done |
| 3 | Workflow automation | ~~WF1 Employee Request (5)~~ ✅ done & verified · ~~WF2 Task Assignment (4)~~ ✅ done & verified · ~~WF3 Approval Request (5)~~ ✅ done & verified, incl. decision-to-requester confirmed live (ER-0006: native "Salesforce for Slack" app DM'd the requester "Approval request for the employee request is approved" — no extra build needed) · WF4 Daily Status Update ✅ fully done & verified, incl. daily reminder (scheduled Workflow Builder trigger → "Daily Status Reminder" posts to #general with a "Submit Daily Update" button that opens the form workflow — tested live) | **19 actual** (budgeted 16, +3h via scope change) | ✅ Done |
| 4 | Record collaboration & notifications | ~~Slack panel on Opportunity/Case/Account/Contact layouts (2)~~ ✅ done & verified (tested on Account "United Oil & Gas Corp.", Opportunity "GenePoint Lab Generators", Contact "Aisha Rahman" — live channel panel working) · ~~Sales Cloud for Slack deal/lead alerts (2)~~ ✅ done & verified (via Sales Elevate — "New Deal to Watch" alert firing live in #deals-to-watch) · ~~notification delivery settings (1)~~ ✅ done & verified (Salesforce Notifications toggle on, bell confirmed firing) | **5** | ✅ Done |
| 5 | Native Slack scenarios | ~~Native record search~~ ✅ verified earlier · ~~seeded conversations~~ ✅ done (file shared in #sales-team, thread reply, @mention, reaction, pinned message all seeded) | **4** | ✅ Done |
| 6 | Testing & fixes | ~~Run the 7-case test sheet in the tracker~~ ✅ done — all 7 cases passed (see `progress-tracker.md`); plus two extra fixes built along the way: (1) `Notify_Employee_Request_Decision` flow + Custom Notification Type, guaranteeing the requester a Salesforce bell/mobile notification on both Approve and Reject outcomes, and (2) `Task_Due_Reminder` scheduled flow + Custom Notification Type, closing BRD 4.8's "Task-related reminders" / "Follow-up reminders" line — confirmed live, reminders delivered to both test users' bells for their open overdue tasks | **3** | ✅ Done |
| | **Spent so far** (Phase 1–6 done) | | **~49** | |
| | **Core remaining** | | **0** | |
| | **Contingency** | 3h consumed by the WF4 scope change; ~1h more consumed chasing the Slack-side decision-notification licensing wall | **0** | |
| | **Remaining / Total** | | **~0–1 / 50** | |

**Dates at 8 h/day starting Wed 2026-12-16 (Tue 12-15 fully consumed by Phase 3), ~16.5h remaining:**

| Day | Hours planned | Cumulative |
|---|---:|---:|
| Wed 12-16 | 8 | 8 |
| Thu 12-17 | 8 | 16 |
| Fri 12-18 | 0.5 | 16.5 (remaining complete) |

Internal target: **Fri 2026-12-18**. Manager commitment: **Mon 2026-12-21** as external buffer (skips the weekend).

## How it works

```
  SLACK WORKSPACE                AUTOMATION                 SALESFORCE ORG
  ───────────────                ──────────                 ──────────────
  #sales-team                                               Lead / Opportunity
  #hr-and-admin        ──form──▶  Slack Workflow   ──▶      Employee_Request__c
  #project-management  ──task──▶  Builder + Flow   ──▶      Task
  #customer-support                                         Case
  #management          ◀─approve/reject──  Approval Process
  7 personas (Admin,   ◀──notifications, @mentions, daily digest──
  Mgr, Sales, Mktg,
  HR, Ops, Support)
```

## Assumptions

1. 8 productive hours per working day, single developer, no parallel project.
2. **Demo-grade build**: happy-path only. No error handling, no edge cases, no production hardening.
3. Slack workspace stays on a plan that allows **Workflow Builder** and the required app installs — the main external risk to the 16h in Phase 3.
4. Demo personas are simulated accounts in the existing workspace; no new paid Slack seats.
5. Trailhead Playground storage (5 MB data / 20 MB files) is not exceeded.
6. **Client-specific industry customisation is out of scope** — the BRD asks for a generic base. Re-skinning per client is a separate ~6–8h follow-on; flagged now so it isn't a surprise later.
7. Manager review/feedback rounds are not costed; significant change requests add hours.

## Risk flagged (scope was cut here deliberately)

With no written demo script and no reset-to-clean-state procedure, the demo is **presentable but not cleanly repeatable** — after each client run, channels and records hold the previous run's data and need manual tidying. Budget ~2h later if repeat demos become frequent.

## Cross-check against the 10-day plan

The original [progress-tracker.md](progress-tracker.md) 10-day/80-hour plan is compressed into this 50-hour estimate as follows:
- Days 1–2 → Phases 1–2 (connection + foundation)
- Days 4–7 (the four workflows) → Phase 3, happy-path only, no edge-case testing rows
- Day 3 (record collaboration/alerts) → Phase 4
- Day 8 (native Slack polish) → Phase 5
- Day 9 (testing) → Phase 6
- **Day 10 (final presentation prep, dry run, sign-off, rehearsal) is dropped entirely** — out of scope per this plan's scope decision.

## Added after Phase 6 (reports, dashboards, task reminder in Slack)

- **Reports and dashboards:** 20 summary reports (all grouped, each with a chart) in folder "Slack Demo Reports", and 2 dashboards with 10 components each in "Slack Demo Dashboards": *Sales and Support Overview* and *HR, Operations and Productivity*. Source: `force-app/main/default/reports/` and `dashboards/`. Every report was run through the API and returns grouped data.
- **Task reminder in Slack:** `Get_Overdue_Tasks_Summary` flow plus a Slack Workflow Builder workflow ("Task Due Summary": scheduled message with a button, then Run a Flow, then post `FinalSummary`). Slack requires one button click before the Run a Flow step, so it is not fully silent. Confirmed working: the real overdue-task list posts in Slack. Remove the debug step 4 (it also prints the flow name, run ID and timestamps) and post to `#hr-and-admin` only.
- **Known data issue:** ER-0029 (100,000,000) and ER-0002 (10,000,000) are very large Expense amounts that dwarf the spend-by-department chart. Left unchanged; edit before presenting.
- **Known report gap:** the two Task reports return 28 of 33 tasks. The 5 Completed tasks do not appear in the Activity report type and the cause was not found.

## Dashboard snapshots into Slack (CRM Analytics app): working

The "CRM Analytics" Slack app posts a snapshot image of a Lightning dashboard (confirmed with "HR, Operations and Productivity", showing all components). It first failed with "problem with capturing the image". Changes made while troubleshooting: Reports and Dashboards tabs available in the users' default app (it was "Automation", which has neither tab; one user's default is now "Generic Slack - SF demo"), and the dashboards' "View as" set to a named person. It was **not** a licensing block: the org has no CRM Analytics licence (Analytics Cloud Builder and Explorer: 0, Disabled) and the snapshot works regardless. The exact fix was not isolated; the likely cause is that each user has to connect their own account to the CRM Analytics app and have the Reports and Dashboards tabs in their app.

## Noted, not in scope

[README.md](../README.md) still has an unresolved merge-conflict marker from an earlier merge — unrelated to this estimate, raised separately.
