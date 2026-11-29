---
name: lirantal-seo
description: >-
  Audit and improve a website's organic search visibility, crawlability, content,
  accessibility, and mobile performance. Use for SEO audits, Search Console
  queries or indexing reports, canonical and redirect fixes, sitemap and metadata
  reviews, Core Web Vitals, or optional discovery for AI search and agents.
metadata:
  author: lirantal
  version: "1.0.0"
---

# Website SEO

## Establish the baseline

1. Identify the production origin, aliases, hosting and rendering paths, and priority templates. Sample the homepage, a hub, an article or service page, an image-heavy or interactive page, a known redirect, and a genuine missing URL as applicable.
2. Capture the exact URL, host, device, date, HTTP status and headers, rendered HTML, and sitemap membership. Compare scanner and Search Console evidence with fresh production checks. Use public checks when account reports are unavailable and label provisional findings.
3. Prioritize verified issues by affected pages, user impact, evidence, and effort. Give independent fixes their own work items. Document reproduction and acceptance checks. For edge changes, record hostname scope, activation, and rollback.
4. Preserve working URLs and primary user flows. Use the site's existing rendering, metadata, and asset pipelines. Verify the build or preview and then repeat the relevant checks after production rollout.

## Choose the checks that match the evidence

| Area | What to do |
| --- | --- |
| Crawlability and indexing | Trace the exact URL through redirects, status, canonical, robots directives, sitemap, and crawlable links. Read [Crawlability and indexing](references/crawlability.md) for Search Console exports and routing decisions. |
| Search intent, content, and accessibility | Confirm query-to-page attribution where possible. Improve the page's answer, metadata, links, and accessibility. Read [Content and metadata](references/content.md) for CTR analysis, consolidation, and local service pages. |
| Mobile and loading performance | Identify the expensive resource or interaction in a browser trace. Compare equivalent runs and use field data for real-user outcomes. Read [Mobile performance](references/performance.md) for responsive assets, critical CSS and JavaScript, fonts, caching, and mobile interaction. |
| Discovery for AI and agents | Verify public HTML and crawler policy first. Read [Agent discovery](references/agent-discovery.md) when the site needs alternate formats, catalogs, or hosted retrieval. |

Treat scanner findings as leads. Reproduce generic mobile and DOM findings on the affected template. Review an empty image alternative in its context. Base locale annotations on existing localized equivalents and write descriptions that fit the page. Evaluate link-spam evidence, reader needs, and relevant standards before acting on vendor scores, link ratios, or character counts. Use a sitemap modification date only when it reflects a significant change to that URL.

## Verify and report

- For routing changes, test the canonical page, affected variants, old URL and destination, intentional exclusions, and one genuine 404. Check both the deployment artifact and production edge when their routing differs.
- For content changes, inspect the rendered answer, headings, title, description, canonical, contextual links, applicable structured data, and social card.
- For performance changes, record the browser-selected resource, loading and interaction behavior, and comparable measurements. Exercise dependent tools and user flows on mobile and desktop.
- For discovery changes, fetch the public endpoints and alternate representations with the deployed caching behavior, then check representative retrieval queries where relevant.

For each finding report the URL or template, evidence and date, expected behavior, change or recommendation, and verification result. Identify the tested revision and environment. Track publication, recrawl, indexing, clicks, citations, and field performance as separate milestones where relevant. Keep raw account exports and private report screenshots in the audit workspace.
