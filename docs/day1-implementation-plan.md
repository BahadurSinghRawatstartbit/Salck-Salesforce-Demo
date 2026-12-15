# Day 1 — Requirement Analysis & Environment Setup: Findings

## Environment Confirmed

- **Salesforce CLI:** 2.156.8 (update to 2.161.16 available — optional, not blocking)
- **Default org alias:** `Slack-Salesforce-demo`
- **Confirmed genuine Trailhead Playground:**
  - Instance URL: `https://cunning-panda-89fwez-dev-ed.trailblaze.my.salesforce.com`
  - `OrganizationType`: Developer Edition, `IsSandbox`: false, no trial expiration
  - Installed package: **Trailhead Playground** (namespace `trlhdtips`), Summer 2024
  - Org Id: `00DQy000015JXjKMAW`, Org Name: "Startbit IT Solutions"
- **Storage limits:** Data Storage 5 MB max, File Storage 20 MB max — demo data and sample files must stay small (typical Trailhead DE limits). No API request concerns (15,000/day, plenty for a demo).
- **Project state:** `force-app/main/default/*` folders exist but are all empty — confirmed greenfield, nothing built yet.

## Slack ↔ Salesforce Native Integration — Verified Setup Path

Based on current official Slack/Salesforce help docs (checked live, not assumed from memory):

1. In Salesforce **Setup → Initial Slack Setup**, a System Admin accepts the terms & conditions.
2. The **"Salesforce for Slack"** app is installed from the Slack App Directory into the Slack Enterprise workspace (done from the Slack side).
3. In Slack, under **Manage Salesforce Organizations**, a Slack admin requests a connection to this org using its My Domain URL (`cunning-panda-89fwez-dev-ed.trailblaze.my.salesforce.com`).
4. In Salesforce Setup, a System Admin approves the pending connection request.
5. Back in Slack, someone with the Owner/Admin role activates the connection.
6. Grant relevant Salesforce users the permissions: *Connect Salesforce with Slack*, *Manage Slack app organization connections*, *Manage Slack user mappings*.
7. Each demo persona/user links their own Slack ↔ Salesforce identity (per-user OAuth) via the Salesforce app's Home tab inside Slack.
8. Approval notifications are auto-enabled once the app is installed — verify under **Notification Delivery Settings → Approval requests** that Slack delivery is checked.

No Government Cloud restriction applies (standard Developer Edition). Group/Essentials editions lack API access and would block this — not a concern, since this org has full API access confirmed.

## Deep Check — Actual Org State (re-verified)

A second, deeper pass against live org data (`SetupAuditTrail`, `PermissionSetAssignment`, `UserLicense`, `User`) found that **the org-to-workspace connection already happened today**, via Salesforce's newer one-click "Seamless Auth" flow — not the older multi-step "request from Slack → approve in Salesforce" dance described above. Timeline from `SetupAuditTrail` (all today, 2026-12-11, ~10:18–10:23 UTC):

| Time (UTC) | Event |
|---|---|
| 10:18:44 | `slackInfraTOSOffOn`, `slackBetaTOSOffOn`, `slackButtonEnabledOffOn` turned On |
| 10:18:45 | **`SlackSeamlessAuthAutoConnection` — "Slack connection automatically created for team ID: E0CRNLA32JW"** |
| 10:18:45 | `SlackSeamlessAuthUserExport` — Slack user export started |
| 10:19:45 | `SlackSeamlessAuthUserProvisioning` set to Enabled; `slackUserSyncOffOn` changed |
| 10:21:28 | `slackSalesEnabledOffOn` → On (Sales Cloud for Slack feature enabled) |
| 10:21:58 | `slackServiceEnabledOffOn` → On (Service Cloud for Slack feature enabled) |
| ~10:18:34–38 | A **"Slack Integration User"** permission set was auto-created and assigned to the **Platform Integration User** (not a human) |
| — | A dedicated **Slackbot** user was created (`005Qy00001jRX0f`, type `AutomatedProcess`) |

Permission sets confirming the Slack feature set is licensed/available on this Trailhead Playground: `sfdc_slack` (Slack Integration User), `SlackServiceUser`, `SlackSalesCloud` (Sales Cloud for Slack), `SlackElevateUser` (Slack Sales Home User), `SlackAccess`.

**What this means:** Day 2's "connect Salesforce ↔ Slack" task is effectively already done at the org level — connected to Slack **team ID `E0CRNLA32JW`**. Two things still need your action:

1. **Confirm team identity** — I can't tell from Salesforce data which Slack workspace team ID `E0CRNLA32JW` actually is. In Slack, check **Settings & administration → Workspace settings** (or the URL of your workspace) and confirm it's your intended **Startbit Demo Workspace** / Enterprise workspace — not a different one connected by accident.
2. **No human user has Slack permissions yet** — I checked `PermissionSetAssignment` for your admin user (Bahadur Singh Rawat) directly: none of `SlackAccess`, `SlackSalesCloud`, `SlackElevateUser`, or `SlackServiceUser` are assigned to you personally yet (only the backend Platform Integration User has `sfdc_slack`). You won't see any Slack UI components, record channels, or Approve-in-Slack buttons until you assign yourself (and later each demo persona) the right Slack permission set and personally link your Slack account.

This changes the remaining manual steps — see the revised Part A–D below (shorter than the original guide, since the hard part is already connected).

## Blocker — Needs Your Action

Steps 2–6 above require hands-on access to **both** the Slack Enterprise admin console and the Salesforce Setup UI — interactive OAuth/consent flows that can't be scripted or deployed as metadata, and I don't have a browser/computer-control tool active in this session.

*(Superseded by the Deep Check above — steps 2–6 already happened via the Seamless Auth flow. Kept here for reference only, in case the Deep Check findings need to be redone from scratch on a different org.)*

## Revised Remaining Manual Steps (Parts A–D)

Given the deep check, most of the "connection" work is already done. What's actually left for you to do by hand:

**Part A — Confirm the connected workspace is the right one**
1. In Slack, go to **Settings & administration → Workspace settings**, note the workspace name/URL.
2. Tell me whether it's your intended Startbit Demo Workspace. (If wrong, that's a Salesforce Setup → Slack page action to disconnect/reconnect — tell me and I'll give those exact steps.)

**Part B — Give yourself Slack access in Salesforce**
3. Setup → Quick Find `Permission Sets` → open **Slack Access** (or **Sales Cloud for Slack** / `SlackSalesCloud`, whichever is visible) → **Manage Assignments** → **Add Assignment** → select your own user (Bahadur Singh Rawat) → **Assign**.

**Part C — Link your personal Slack identity**
4. Open Slack, find the **Salesforce** app in your sidebar (under Apps) → open its **Home** tab → look for **"Connect your account"** → log in with your Salesforce credentials and authorize.

**Part D — Verify it actually works**
5. In Salesforce, open any Opportunity record and look for a **Slack** panel/component on the page (or the "Add to Slack Channel" action, if the layout already has it). If nothing shows, that's expected until the page layout is updated — that's a Day 2/3 task, not a blocker.
6. Check **Setup → Notification Delivery Settings → Approval requests** and confirm Slack is checked as a delivery channel.

Once you've done Parts A–C and told me the workspace name checks out, Day 2 can move straight to creating the 10 channels, demo personas, and the `Employee_Request__c` object — the hardest part (org↔workspace connection) is already behind us.

## Sources

- [Connect Salesforce and Slack](https://slack.com/help/articles/360044038514)
- [Configure Salesforce for use with Slack](https://slack.com/help/articles/360044038514-Configure-Salesforce-for-use-with-Slack)
- [Automate This! — Boost User Productivity by Integrating Approvals and Flow in Slack](https://admin.salesforce.com/blog/2023/automate-this-boost-user-productivity-by-integrating-approvals-and-flows-in-slack)

## Day 1 Deliverable Status

- [x] Inspect existing DX project — empty scaffold confirmed
- [x] Check Salesforce CLI / org connection — confirmed, Trailhead Playground live and connected
- [x] Confirm Trailhead Playground access — confirmed via Organization query + installed Trailhead Playground package
- [ ] Confirm Slack Enterprise workspace admin access — **needs your confirmation** (do you have admin rights on the Enterprise workspace yourself, or does someone else need to be looped in for steps 2–6?)
- [x] Research current Slack-for-Salesforce setup — documented above with sources
- [x] Write Day 1 implementation plan (this document)
- [x] Set up progress tracker (see `docs/progress-tracker.md`)
