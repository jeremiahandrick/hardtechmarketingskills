# Working From Crawler Data

Use this when a site crawler's data is available, either through an MCP connector or an export. Measured crawl data beats sampling a handful of pages. Tool-specific workflows live in their own files (for Sitebulb, see [sitebulb-mcp.md](sitebulb-mcp.md)).

## 1. Check the data before you use it

State these in the report before any finding:

| Check | Why it matters |
|---|---|
| **Crawl date** | Data older than ~45 days is stale for an ecommerce site. Say how old it is, and flag findings that may already be fixed. |
| **Scope** | URLs crawled, subdomains and locales included, whether JavaScript rendering was on. A crawl that skipped regional storefronts or rendering can't support claims about them. |
| **Comparable previous crawl** | Change-since-last-crawl numbers only mean something when both crawls had similar scope. A test crawl of a few URLs is not a baseline. If scope differs by an order of magnitude, ignore the deltas and say so. |
| **Resource noise** | Crawls that follow scripts, images and API endpoints inflate URL counts and error totals. Separate HTML page issues from resource issues before quoting totals. |
| **Connected sources** | Whether Search Console and analytics were joined to the crawl. Without them, the crawl tells you what's broken, not what it costs. |

Never invent project IDs, audit IDs or numbers. If the connector errors, report it and fall back to sampling.

## 2. Prioritize by business value, not issue count

Crawlers rank by severity and URL count. A thousand broken links on dead blog tags matter less than one canonical error on a top product page. Join crawl issues with value signals:

| Signal | Source |
|---|---|
| Organic clicks and impressions | Search Console |
| Revenue, add-to-cart, sessions | Analytics (GA4 or equivalent) |
| AI citations and AI referral traffic | Your AEO / GEO tool, if installed |
| Launch status (new, current, end of life) | `.claude/product-marketing-context.md` |

Then assign:

| Priority | Rule |
|---|---|
| **P0** | Critical or high-severity issue on pages that earn revenue, organic clicks or AI citations, or on a product launching in the next 90 days |
| **P1** | High-severity issue on a template (all product pages, all category pages): one fix, many URLs |
| **P2** | Medium issues on valuable pages; high issues on low-value pages |
| **P3** | Everything else. Batch it; don't let it crowd the action plan |

Fix templates before pages. One product-page template fix beats a hundred URL-level fixes.

## 3. What to look for on hardware and DTC sites

Map crawler issue categories to the problems that hurt physical-product stores most:

| Crawler area | Hardware / DTC problem to check |
|---|---|
| **Indexability** | Color and size variants canonicalized wrongly; discontinued or out-of-stock products noindexed by accident; faceted filter URLs indexable |
| **Duplicate content** | Variant pages with identical copy; regional storefronts duplicating each other without hreflang |
| **International** | Missing or non-reciprocal hreflang across regional stores; wrong language or currency served |
| **Rendered (response vs render)** | Specs, prices, stock, reviews or structured data injected by JavaScript and missing from the raw HTML |
| **Internal URLs / orphans** | Products reachable only via sitemap or search; support articles and manuals not linked from product pages; end-of-life products left orphaned |
| **Redirects** | Chains after relaunches; discontinued products redirected to the home page instead of the successor product or category |
| **XML sitemaps** | Non-indexable URLs in sitemaps; live product pages missing from them |
| **Structured data** | Invalid or missing Product, Offer, AggregateRating, BreadcrumbList; price or availability that doesn't match the page |
| **Performance** | Heavy product media on product pages; slow mobile templates |
| **Status codes** | 4xx on live product or support URLs; 5xx responses on internal endpoints the crawler (and AI crawlers) waste time on |

## 4. Orphans and crawl waste

Large orphan counts on ecommerce sites usually come from sitemap-only product variants, old campaign pages, or internal API and search URLs. Before calling orphans a problem, sample them:

- Valuable pages (products, support articles) with no internal links → add links. P1.
- Dead or duplicate pages → remove from sitemaps, redirect or retire.
- Endpoints that aren't pages → block from crawling if search and AI crawlers are wasting requests on them. Check with your AEO tool's crawler logs if you have one.

## 5. Regression tracking

When there are two comparable crawls, report what changed: new issues, fixed issues, URLs that appeared or disappeared. Tie regressions to the release calendar when you can ("canonical errors on product pages appeared after the November release").

Recommend a crawl cadence: **monthly** for the full site, plus a **targeted crawl before and after major releases and product launches**.
