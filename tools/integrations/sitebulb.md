# Sitebulb

Technical SEO crawler (Desktop and Cloud) with an official, read-only MCP connector and a set of companion skills.

## Capabilities

| Integration | Available | Notes |
|-------------|-----------|-------|
| API | - | Data access is through the MCP |
| MCP | ✓ | Read-only. Reads finished audits; cannot start or schedule crawls |
| Dashboard | ✓ | Desktop app or Sitebulb Cloud |
| Skills | ✓ | what-to-fix-first, what-changed, technical-seo-audit, release-check, dev-handoff |

## Authentication

- **Type**: OAuth through the MCP connector, signed in to a Sitebulb Cloud workspace or a Desktop machine
- **Setup**: Sitebulb support site → "Sitebulb MCP: Start Here", then the guide for your AI client
- Desktop data is only available while the machine is online and Sitebulb is signed in

## Data Model

Projects → Audits → results (hints, insights, reports, URLs, lost and found). Every call needs an ID from an earlier call. See `skills/seo-audit/references/sitebulb-mcp.md` for the call order.

| Data | What it covers |
|---|---|
| Hints | Issues by category and severity (critical, high, medium, low) with affected URL counts |
| Insights | Informational findings |
| Reports | Structured data, response vs render, international, indexability, sitemaps, performance, Search Console URL Inspection and more |
| Lost and found | Issues and URLs that changed since the previous audit |
| Project history | Score trend across audits |

## Common Agent Operations

- **Latest health check**: project_list → project_audit_list (finished) → audit_report_summary
- **Issue triage**: audit_hint_category_list → audit_hint_list (severity critical/high) → audit_url_list
- **Structured data validation**: audit_report_get with slug `structured-data`
- **JavaScript rendering check**: audit_report_get with slug `rendered`
- **Regression since last crawl**: audit_lostfound_hint_list

## Used By Skills

- **seo-audit**: crawl-based findings and prioritization
- **schema-markup**: validate structured data coverage across templates
- **programmatic-seo**: check orphans, duplicates and indexation before and after scaling pages
- **launch-strategy**: pre- and post-launch crawl of new product pages

## Notes

- Schedule crawls in Sitebulb (monthly for the full site is a good default). The MCP only reads what has already been crawled.
- Change-since-last-audit numbers are only meaningful when both crawls used similar scope.
