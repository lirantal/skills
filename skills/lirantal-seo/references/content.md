# Search intent, content, and accessibility

## Find and measure content opportunities

1. In Search Console **Performance → Search results**, record the property, date range, search type, device, and country filters. Export queries with impressions, clicks, CTR, and average position. Apply promising query filters and open **Pages** to identify the earning URLs. If only query exports are available, label candidate URLs found through public search as provisional. [Performance report](https://support.google.com/webmasters/answer/7576553)
2. Group spelling and phrasing variants that need the same answer. Divide total clicks by total impressions for group CTR. Prioritize meaningful impressions, weak CTR at comparable positions, and clear page fit. Investigate relevance and indexing when the position is weak or shifted. Treat small samples cautiously.
3. Estimate opportunity as `impressions × (assumed CTR − observed CTR)` when it helps prioritize. Use a comparable query as a baseline or label the assumption. Use property-level totals for demand when multiple URLs rank because URL-level impressions can overlap. [Search Console aggregation](https://support.google.com/webmasters/answer/17011259)
4. Improve an existing section when it answers the question. Add a heading or visible FAQ entry for a distinct question. Put the definition, decision, or first steps near the heading, then add prerequisites or examples. Adjust page-specific titles and descriptions to reflect the visible answer. Search engines can generate their own title links and snippets. [Title links](https://developers.google.com/search/docs/appearance/title-link) · [Snippets](https://developers.google.com/search/docs/appearance/snippet)
5. After recrawl, compare equivalent periods using the same query, page, device, and country filters. Examine impressions, clicks, CTR, and position together, accounting for query mix. An initial 28-day comparison may help when volume permits. Use a longer comparable window for sparse data.

## Verify what the page promises

- Review real overlap before consolidating. Move useful material to the strongest relevant destination, update inbound links, and redirect in one hop. Cross-link distinct guides where the reader needs the other information.
- Inspect rendered Open Graph and Twitter card metadata. Fetch the images and verify they are public, decode, match the expected dimensions, and represent the page. Validate structured data against visible content and check eligibility for the intended search feature. [Structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- Inspect informative images before describing what they add. Place essential detail nearby if a short alternative is insufficient. Use empty alt text for decorative or redundant images and verify image-only links and controls have accessible names. Check semantic markup, keyboard navigation, and focus. [Alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/)
- Exercise embedded tools through the real customer journey. A landing page's successful response says little about an editor, quote form, or export hosted elsewhere. Test the action from each relevant entry point on desktop and mobile.

## Apply the same checks to service and location pages

Use a descriptive primary heading, visible service details, and working mobile actions. Keep business information, availability, estimates, and coverage consistent across visible copy, structured data, and conversion flows. Pilot one location before scaling. Give it useful local details, genuine availability, contextual links and breadcrumbs, and its own canonical and sitemap entry when indexable. Connect informational guides to relevant service pages.

Test native call or text links even when analytics or optional services fail. When measuring conversions, collect the necessary action and placement data under the site's analytics policy. Compare taps with qualified inquiries or bookings before inferring business impact.
