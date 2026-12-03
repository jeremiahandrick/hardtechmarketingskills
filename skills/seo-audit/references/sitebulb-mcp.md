# Sitebulb MCP Workflow

Use this when the Sitebulb MCP connector is available. It gives read-only access to finished Sitebulb audits (Desktop or Cloud). It **cannot start, schedule or change crawls**; someone runs or schedules those in Sitebulb.

Read [crawler-data.md](crawler-data.md) first for data checks and prioritization. This file covers the mechanics.

## Resolve IDs in order

Every call needs an ID from the call before it. Never guess one.

1. `project_list` (search by name or domain) → `projectId`
2. `project_audit_list` (status `finished`) → newest `auditId`, plus `completedAt` and `urlsAudited`
3. `audit_report_summary` → score, issue counts by severity, URL totals, orphans, `previousAuditId`

Check the previous audit's URL count before trusting any change numbers (see "Comparable previous crawl" in crawler-data.md).

## Drill down

| Need | Call |
|---|---|
| Issue categories | `audit_hint_category_list` |
| Issues in a category, by severity | `audit_hint_list` (category, `severity` filter) |
| Informational findings | `audit_insight_category_list` → `audit_insight_list` |
| Affected URLs for an issue | `audit_url_list` with the issue's `urlFilterId` |
| One URL's detail | `audit_url_get` |
| Report tables (structured data, rendered, international, etc.) | `audit_report_list` → `audit_report_get` by slug |
| Site-wide SEO report | `audit_report_seo` |
| Changes since last audit | `audit_lostfound_hint_list`, `audit_lostfound_url_list` (samples, not complete) |
| Score trend over time | `project_history_list` |

Category slugs include `indexability`, `duplicate_content`, `international`, `rendered`, `internal_urls`, `redirects`, `xml_sitemaps`, `on_page`, `links`, `performance`, `mobile_friendly`, `accessibility` and `organic_search_traffic`. Resolve them from `audit_hint_category_list`; don't assume.

Report slugs worth knowing: `structured-data`, `rendered` (response vs render), `international`, `indexation`, `xml-sitemaps`, `url-inspection` (Search Console verdicts), `keywords` and `organic-traffic` (when Search Console and GA are connected).

## Use the rows, not samples

Report payloads include data tables. Use them in full. If you only use part, say what you left out. URL lists from lost-and-found are samples of up to 50; don't present them as complete.

## Sitebulb's own skills

Sitebulb publishes five skills that run on this connector. If they're installed, hand off to them rather than repeating their work:

| Sitebulb skill | Use it for | What this skill adds |
|---|---|---|
| `sitebulb-what-to-fix-first` | First triage of a new crawl | Business-value weighting (section 2 of crawler-data.md), hardware/DTC issue mapping, owners |
| `sitebulb-what-changed` | Month-over-month comparison | Tie changes to releases and launches; pillar framing |
| `sitebulb-technical-seo-audit` | A full technical audit document | Content, E-E-A-T and AEO sections; product-launch context |
| `sitebulb-release-check` | Regression check around a release | Add launch-page checks from launch-strategy |
| `sitebulb-dev-handoff` | Tickets in Jira, Linear, Asana, etc. | Priority from business value. **Show the user the tickets before creating any.** |

Their output is a starting point. Review it before it goes to anyone, and check numbers against the raw tool results.

## Limits

- Read-only. Crawl scope, schedule, rendering and integrations are set in Sitebulb.
- Desktop projects need the machine online and Sitebulb signed in.
- Large crawls (hundreds of thousands of URLs) take days. Scope crawls to HTML pages where possible and keep the full resource crawl for occasional deep audits.
