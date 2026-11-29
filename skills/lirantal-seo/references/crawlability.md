# Crawlability and indexing

## Reconcile reports with live responses

1. In the production Search Console property, export each relevant reason separately from **Indexing → Pages → Why pages aren't indexed**. Start with **Not found (404)**, **Crawled – currently not indexed**, and **Discovered – currently not indexed**. Category totals describe the issue and can differ from the example table. [Page indexing report](https://support.google.com/webmasters/answer/7440203)
2. In **Settings → Crawl stats → Crawl requests breakdown → By response**, export 404 examples and investigate actionable 5xx or redirect patterns. Check host status for DNS, server connectivity, and robots.txt availability. Preserve fetch counts for trends and deduplicate exact URLs for testing. [Crawl stats report](https://support.google.com/webmasters/answer/9679690)
3. For each example, record the exact requested URL, initial status, redirect chain, final status and content, rendered canonical, robots meta and headers, sitemap membership, and internal links. Compare variants with their intended canonical before normalizing. Group by cause, such as retired slugs, obsolete asset fingerprints, and unconfigured endpoints.
4. Use URL Inspection to compare what Google last saw with the live test and review Google's selected canonical when the indexed report provides it. After confirmed live 404 repairs, start **Validate fix** when available and within scope. Use fresh exports after recrawl to check for recurrence. [URL Inspection](https://support.google.com/webmasters/answer/9012289)

For a known redirect, capture the initial response and then follow the chain with GET. Check HEAD separately where clients depend on it.

```sh
url='https://example.com/blog/old-slug'
curl -sS -D - -o /dev/null "$url"
curl -sS -L -o /dev/null -w '%{http_code} %{num_redirects} %{url_effective}\n' "$url"
```

## Repair the routing or indexing signal

- Test plain HTTP separately from HTTPS and test aliases, static files, and dynamically rendered pages. Use a permanent one-hop redirect for stable moves. Preserve path and query when appropriate, and scope edge rules to the intended hosts.
- Restore content or an exact asset URL when it still belongs on the site. Find the original bytes or a relevant successor before repairing old assets. Redirect moved pages to their closest equivalent. Return a true 404 or 410 for removals without a relevant replacement. Investigate 5xx responses at the host or application. [HTTP status guidance](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes)
- Derive canonical, social URLs, and sitemap entries from the confirmed production origin and a shared route inventory where feasible. Include successful canonical indexable URLs in the sitemap and link to them internally. Exclude noncanonical copies and intentionally nonindexable URLs. Keep public noindex URLs crawlable so the directive can be seen, and use `X-Robots-Tag` for non-HTML resources when needed. [Canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) · [Noindex guidance](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
- Inspect actual archive or facet contents before changing directives. Keep useful unique listings discoverable. A redundant filter can stay navigable and out of the sitemap, with a canonical to the equivalent unfiltered page where appropriate.
- Check the exact URL used in a PageSpeed indexing warning. Compare the preview and production URL using GET, headers, rendered robots meta, and robots.txt. Retain intentional preview protections. Use preview for markup and performance testing and production for indexing checks.
- Check generated links and assets in the deployment output, including alternate representations, static search UI assets, and social cards. Repeat at the edge where host rules or transformations can change the response.
