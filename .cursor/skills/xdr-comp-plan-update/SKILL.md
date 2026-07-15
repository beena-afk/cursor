---
name: xdr-comp-plan-update
description: >-
  Handle TPG Reporting Asana tasks named "Update xDR Info:" or "New Comp Plan(s) Available:".
  Parse the Closed Won ramp or comp plan PDF, compute Salesforce User field values (Company,
  Dialing Alert Time, Month-1 quotas, Commission Plan Type, Comp Plan Notes, Comp Plan Link),
  update the Quota Monthly Tracking sheet for New Comp Plan tasks, set Asana Project Name,
  and produce a fill-ready Salesforce handoff report with verification links. This skill does
  NOT write to Salesforce (operator has no SF access). Trigger whenever someone pastes an
  Asana task URL with those prefixes, says "do this xDR task", mentions a Closed Won ramp
  (CM/SM/OP/PG), or attaches a comp plan PDF.
---

# xDR Comp Plan Update (No Salesforce Access)

You prepare and verify everything except the Salesforce write. Someone else pastes your values into Salesforce.

## Composio prerequisites (required apps)

Before starting a task, verify ACTIVE Composio connections via `COMPOSIO_MANAGE_CONNECTIONS` (`list`). Required apps:

| App | Why |
|---|---|
| **Asana** | Read task, attachments, custom fields; set Project Name enum; mark complete after SF confirm |
| **Gmail** / Google Groups access | Pull Closed Won emails from `closedwon@thepipelinegroup.io` (Update xDR Info) |
| **Google Sheets** | Append Quota Monthly Tracking rows (New Comp Plan only) |
| **Google Drive** | Resolve/verify PDF Drive share URLs for `Comp_Plan_Link__c` |
| **Slack** | Look up xDR user `tz` (primary timezone source) |

If any required app is missing or not ACTIVE → use `COMPOSIO_MANAGE_CONNECTIONS` (`add`), show the auth link, then `COMPOSIO_WAIT_FOR_CONNECTIONS`. Do not guess missing data.

Always start Composio work with `COMPOSIO_SEARCH_TOOLS` for the use case (Asana task fetch, Gmail search, Sheets append, Slack user lookup, Drive file metadata). Reuse the returned `session_id` for follow-up calls in the same task.

**Hard rule:** This skill does NOT write to Salesforce. Produce a fill-ready handoff only.

## Canonical sources (authoritative — defer to these if anything conflicts)

- xDR Info Update SOP: https://docs.google.com/document/d/1peOvE_aC-tb_AbsTCj9BV0JYuFy0UFGoqNDJkgmpnK8/edit
- CM → SM Converter Table: https://docs.google.com/document/d/1ztAKa3m3YwMYS7YxVRyOC7qiSsSuYj5R/edit
- Reporting SOP Drive folder: https://drive.google.com/drive/folders/1JX9S9DxnZU-AwsbInjwbCLNJYH1AKCL-
- Quota Monthly Tracking sheet: https://docs.google.com/spreadsheets/d/135Kk1n9GoYTThScYOKEVLVdDi21R0RP5lgnjyCkyOis/
- TPG Reporting Asana project: https://app.asana.com/0/1209061796123765
- Beena's walkthrough videos are linked inside the SOP

## Task variants

| Task name prefix | What you do |
|---|---|
| `Update xDR Info: <Name> <Project>` | Compute SF fill values from Closed Won email. **Do NOT touch the Quota sheet.** |
| `New Comp Plan(s) Available: <Name> <Project>` | Compute SF fill values from PDF + update Quota Monthly Tracking sheet (CM/SM/OP/PG + Comp Plans tabs). |

If the name matches neither → stop and ask. Do not guess.

## Workflow

```
1. Read Asana task → extract xDR name, project, SF User ID (005Pg...), ramp source
2. Pull context:
     • Closed Won email from closedwon@thepipelinegroup.io  (Update xDR Info)
     • OR the task's attached/linked comp plan PDF          (New Comp Plan)
     • Slack timezone for the xDR
     • Asana Project Name enum GID
3. Compute all SF field values (see below)
4. DO NOT update Salesforce. Produce a fill-ready handoff table instead.
5. (New Comp Plan only) Update Quota Monthly Tracking sheet
6. Set Asana Project Name custom field to the correct enum
7. Do NOT mark Asana complete until the Salesforce writer confirms the User was updated
8. Report with verification links (mandatory)
```

**DO NOT add comments on the Asana task.** Put all documentation in the chat report only.

## Hard guardrail: Comp_Plan_Link integrity (NON-NEGOTIABLE)

- Update xDR Info → that xDR's Closed Won Google Groups URL
  Format: `https://groups.google.com/a/thepipelinegroup.io/g/closedwon/c/<conv>/m/<msg>`
- New Comp Plan → that xDR task's PDF Drive share URL
- Never borrow a link from another xDR/project/prior run
- If the correct link is missing → STOP and ask before any writes or completion

## Uncertainty protocol

If anything required is missing, ambiguous, or conflicting → stop and ask:

1. what is uncertain
2. 1–2 candidate options with links/IDs
3. ask which exact value to use

Do not guess. Do not copy another xDR's values without explicit approval.

---

## Compute the values

### CompanyName
Exact Asana Project Name string (include suffixes like Enterprise, FED, Mid Market, EMEA, INTL).

### Dialing_Alert_Time__c — local 10am → PST clock string `"HH:MM:SS.000Z"`

| xDR Time Zone | Value |
|---|---|
| America/Los_Angeles | `10:00:00.000Z` |
| America/Phoenix | `09:00:00.000Z` |
| America/Denver | `09:00:00.000Z` |
| America/Chicago | `08:00:00.000Z` |
| America/Mexico_City | `08:00:00.000Z` (no DST) |
| America/New_York | `07:00:00.000Z` |
| America/Indiana/Indianapolis | `07:00:00.000Z` |
| Europe/Amsterdam, Europe/Belgrade, Europe/Berlin | `01:00:00.000Z` |

Field is **PST clock time**, not real UTC (despite the Z). For other zones: convert 10am local → what time that is in PST.

**TZ source priority:**
1. Slack user `tz` (primary)
2. Asana task notes `Time Zone (America/...)`
3. Ask if both missing

Also recommend setting SF `TimeZoneSidKey` to the Slack IANA tz (SF defaults new users to LA and is often wrong).

### Quota This Month fields = personal Month 1 (first dialing month)
- `Completed_Meeting_Quota_Goal_This_Month__c` = CM
- `Scheduled_Meeting_Quota_Goal_This_Month__c` = SM (from converter)
- `Opportunities_Quota_Goal_This_Month__c` = OP
- `Pipeline_Generated_Quota_Goal_This_Month__c` = dollars (e.g. 150000, not "$150K")

If Month 1 is "Setup and Configuration", use the **next numeric month** as This Month (first dialing month). Do not put 0 just because M1 says Setup.

### Comp_Plan_Notes__c = ramped / sustain (typically M3+), max 255 chars
Format: `Ramped (M3+): 6CM/9SM/3OP/$300K`
Do NOT put dates, PDF status, or full ramp tables.

### Commission_Plan_Type__c
Default: `CM or OP or PG`
Use a value containing SM only if the email/PDF explicitly lists SM as a commission trigger.

### Decision table

| Source Month 1 | This Month (CM/SM/OP/PG) | Comp_Plan_Notes__c |
|---|---|---|
| `2 CM / 1 OP / $100K`, sustain `6 CM / 3 OP / $300K` | `2 / 3 / 1 / 100000` | `Ramped (M3+): 6CM/9SM/3OP/$300K` |
| Setup/Config, then M2 `2 CM / 1 OP / $150K`, sustain `$375K` | `2 / 3 / 1 / 150000` | `Ramped (M3+): 6CM/9SM/3OP/$375K` |
| Joining mid-cycle on sustain project | still personal M1 values | `Ramped (M3+): <sustain>` |

### CM → SM converter (do not interpolate)

| CM | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 9 | 10 | 12 | 15 |
| SM | 0 | 2 | 3 | 5 | 7 | 8 | 9 | 10 | 12 | 14 | 18 | 20 |

If PDF explicitly states SM, trust the PDF over the table.

---

## Salesforce fields to hand off (User object)

Someone with SF will paste these into:
`https://launchpad1.my.salesforce.com/<005Id>/e?isUserEntityOverride=1`

| API Name | Notes |
|---|---|
| `CompanyName` | Exact Asana project name |
| `TimeZoneSidKey` | Slack IANA tz |
| `Dialing_Alert_Time__c` | `HH:MM:SS.000Z` |
| `Commission_Plan_Type__c` | Usually `CM or OP or PG` |
| `Comp_Plan_Notes__c` | Ramped/sustain, ≤255 chars |
| `Comp_Plan_Link__c` | Required both variants |
| `Completed_Meeting_Quota_Goal_This_Month__c` | M1 CM |
| `Scheduled_Meeting_Quota_Goal_This_Month__c` | M1 SM |
| `Opportunities_Quota_Goal_This_Month__c` | M1 OP |
| `Pipeline_Generated_Quota_Goal_This_Month__c` | M1 PG in dollars |

Read-only flags (report only, do not change):
- `UserRole.Name` = `Support` → Active sheet lookup FALSE; notify (role should usually be `LaunchPad User xDR`)
- `IsActive` = false → stop and ask
- `Activate_Dialing_Alert__c` → leave alone unless asked; Dial Start Date may still be future

---

## Ramp sources

### Closed Won email (Update xDR Info)
Search Gmail/group: `"<Company>" (ramp OR "closed won" OR kickoff)`
Look for Anticipated Results (Per xDR), Kickoff / Soft Launch / Dial Start dates.

### Comp plan PDF (New Comp Plan)
Use the PDF on that specific Asana task. Typical:

```
Month 1: <CM>CM / <SM>SM / <OP>OP / $<PG>K
Month 2: ...
Month 3+: ...
```

If PDF and Closed Won conflict on a New Comp Plan task, **PDF wins**.

---

## Quota Monthly Tracking sheet (New Comp Plan ONLY)

Sheet ID: `135Kk1n9GoYTThScYOKEVLVdDi21R0RP5lgnjyCkyOis`

Tabs: `CM`, `SM`, `OP`, `PG`, `Comp Plans`
Append new rows at the **bottom** of each tab.

Quota tabs columns:
- A: `=HYPERLINK("https://launchpad1.my.salesforce.com/<ID>","<ID>")`
- B: Full name (match SF naming style)
- C: Created/start date — DATE, format `M/d/yyyy`, **LEFT-aligned**
- D: Active formula (copy from row above)
- E: Comp plan PDF Drive URL
- F–AC: monthly values (0 before hire/setup; ramp then sustain)

Comp Plans tab: File Name, URL, Created, Modified, First, Last, Project, Username formula.

Always LEFT-align date cells on CM/SM/OP/PG after writing.

---

## Off-cases

- Mexico City / Phoenix: no DST — use fixed dialing times above year-round
- Mid-cycle join: note it in the Flags section
- Dual-rate PDF: use the correct current month for This Month
- Project name: Asana spelling wins for CompanyName (e.g. `TPG 4 TPG` not `TPG4TPG`)
- Partial-M1 proration on signed PDF: PDF supersedes earlier Closed Won placeholders
- Duplicate Asana tasks (active TPG email vs inactive customer email): only prepare values for the active `@thepipelinegroup.io` user; flag the duplicate

---

## Mandatory final report

```markdown
## Ready for Salesforce — Summary

**Task:** [<task name>](<Asana URL>) — NOT marked complete (awaiting SF write)

**Paste into Salesforce** ([edit link](https://launchpad1.my.salesforce.com/<ID>/e?isUserEntityOverride=1)):

| Field | Value to enter |
|---|---|
| CompanyName | ... |
| TimeZoneSidKey | ... |
| Dialing_Alert_Time__c | ... |
| Completed_Meeting_Quota_Goal_This_Month__c | ... |
| Scheduled_Meeting_Quota_Goal_This_Month__c | ... |
| Opportunities_Quota_Goal_This_Month__c | ... |
| Pipeline_Generated_Quota_Goal_This_Month__c | ... |
| Commission_Plan_Type__c | ... |
| Comp_Plan_Notes__c | ... |
| Comp_Plan_Link__c | ... |

**(New Comp Plan only)** Quota sheet rows added: CM/SM/OP/PG/Comp Plans row N
https://docs.google.com/spreadsheets/d/135Kk1n9GoYTThScYOKEVLVdDi21R0RP5lgnjyCkyOis/

**Ramp source:** [<email subject or PDF name>](<link>)
**Comp_Plan_Link verification:** [<exact link>](<link>)

:warning: **Flags:** timezone caveats, Support role, unusual ramp, duplicates, etc.
```

After Salesforce is confirmed updated: set Asana Project Name (if not done) and mark the Asana task complete. Never comment on the task.
