# cursor

Cursor skills and agent configuration for TPG Reporting workflows.

## Skills

| Skill | Path | When to use |
|---|---|---|
| `xdr-comp-plan-update` | [`.cursor/skills/xdr-comp-plan-update/SKILL.md`](.cursor/skills/xdr-comp-plan-update/SKILL.md) | Asana tasks `Update xDR Info:` / `New Comp Plan(s) Available:` — compute SF handoff values (no SF write), update Quota sheet for New Comp Plan, set Asana Project Name |

Invoke with `/xdr-comp-plan-update` or paste an Asana task URL matching those prefixes.

## Composio connections required

Authenticate Composio in **Cursor Desktop** (MCP → Composio), then connect:

- **Asana** — TPG Reporting project tasks & custom fields
- **Gmail** — Closed Won emails (`closedwon@thepipelinegroup.io`)
- **Google Sheets** — Quota Monthly Tracking sheet
- **Google Drive** — Comp plan PDF share links
- **Slack** — xDR timezone (`tz`) lookup

Cloud Agents cannot complete interactive Composio OAuth; use Cursor Desktop for auth, then re-run the agent.
