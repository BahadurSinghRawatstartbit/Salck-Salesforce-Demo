# Project Timeline — Slack-Salesforce Generic Demo (50-Hour Estimate)

## Summary

| | |
|---|---|
| **Total budget** | 50 hours |
| **Spent so far** | ~28.5 hours (57% of total) |
| **Remaining** | ~21.5 hours |
| **Internal target** | Fri 2026-12-18 |
| **Commit to manager** | Mon 2026-12-21 (one buffer day kept on top of the internal target) |

This is a **client demo, not a full-fledged project** — happy-path build only, no error handling beyond what's listed, no end-of-project documents or scripts (no user guide, no handover doc, no written demo script, no reset-to-clean-state procedure).

**Deviation from the original 50h plan:** that plan assumed `force-app/` was still an empty scaffold. Since then, Phase 2's `Employee_Request__c` object build (3h line item) was actually completed — object, 9 fields, page layout, list view, tab, and a permission set, all deployed and verified. That 3h is credited as spent, which moves the internal target up one day (Fri 2026-12-18 instead of the original Mon 2026-12-21 projection) — the extra day is kept as added buffer on the manager-facing date rather than pulled in.

## The hours table

| # | Phase | What's in it | Hours | Status |
|---|---|---|---:|---|
| 1 | Analysis & setup | BRD study, org/CLI verification, connection proving | **8** | ✅ Done |
| 2 | Workspace & data foundation | ~~10 Slack channels (1.5)~~ ✅ done · demo personas (2) — some created, not all 7 yet · ~~`Employee_Request__c` object + fields + layout (3)~~ ✅ done · demo data (2) — partially covered by test records + 4 seed Leads · small sample files (1.5) | **10** (6 done / 4 left) | 🔶 In progress |
| 3 | Workflow automation | ~~WF1 Employee Request (5)~~ ✅ done & verified (Slack + Salesforce intake) · ~~WF2 Task Assignment (4)~~ ✅ done & verified (standalone + record-linked, Email lookup, contains-match + link-not-found warning) · ~~WF3 Approval Request (5)~~ ✅ done & verified (native Approve-in-Slack confirmed working) · WF4 Daily Status Update (2) | **16** (14 done / 2 left) | 🔶 Nearly done |
| 4 | Record collaboration & notifications | Slack panel on Opportunity/Case layouts (2) · Sales Cloud for Slack deal/lead alerts (2) · notification delivery settings (1) | **5** | ⬜ Not started |
| 5 | Native Slack scenarios | ~~Native record search~~ ✅ verified earlier · seeded conversations — threads, @mentions, reactions, pins, bookmarks | **4** (0.5 done / 3.5 left) | 🔶 Barely started |
| 6 | Testing & fixes | Run the 7-case test sheet in the tracker, fix what breaks | **3** | ⬜ Not started |
| | **Spent so far** (Phase 1 + partial 2, 3, 5) | | **~28.5** | |
| | **Core remaining** | | **~17.5** | |
| | **Contingency** | ~10%, untouched so far | **4** | |
| | **Remaining / Total** | | **~21.5 / 50** | |

**Dates at 8 h/day, Mon–Fri from Mon 2026-12-14 (today):**

| Day | Hours done | Cumulative |
|---|---:|---:|
| Mon 12-14 | 8 | 8 |
| Tue 12-15 | 8 | 16 |
| Wed 12-16 | 8 | 24 |
| Thu 12-17 | 8 | 32 |
| Fri 12-18 | 7 | 39 (remaining complete) |

Internal target: **Fri 2026-12-18**. Manager commitment stays **Mon 2026-12-21** as external buffer.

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

## Noted, not in scope

[README.md](../README.md) still has an unresolved merge-conflict marker from an earlier merge — unrelated to this estimate, raised separately.
