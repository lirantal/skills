# Mobile usability and performance

## Measure the affected template

Use the 75th percentile of field LCP, CLS, and INP when available. Record the device, reporting window, and whether the data describes a URL or the origin. Repeat comparable mobile lab runs using the same path, server, throttling, and cache conditions. Keep waterfalls and medians for diagnosis. A failed run has no measurement, and a Lighthouse load run cannot measure real-user INP. Test the actual interactions separately. [Web Vitals](https://web.dev/articles/vitals)

## Diagnose oversized images

1. Group flagged URLs by asset while retaining host, scheme, and exact URLs for reproduction. Fetch the reported asset and locate it in the referring page's rendered HTML. Inspect `src`, `srcset`, and `picture` sources. Check `currentSrc`, dimensions, and the waterfall at representative widths and pixel densities. A crawler can flag a fallback that the browser rarely selects. [Responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
2. Trace the asset to its pipeline or original. Size generated variants and the HTML fallback to the layout. Use suitable modern encodings and efficient fallbacks. Reserve dimensions. Keep the observed LCP image eager and lazy-load offscreen images. If preloading the LCP image, match the rendered responsive candidates, sizes, and type and check for a single fetch. [LCP optimization](https://web.dev/articles/optimize-lcp)
3. Keep URLs stable or provide relevant replacements. Add a reviewable compression step or role-specific size budget when appropriate. Verify decoding, intended dimensions, readability, transparency, and animation frames where applicable.
4. Check production headers, transfer bytes, and browser selection. Use a fresh crawl to see whether the finding recurs. Track repository savings, the fallback's response size, and measured browser transfer separately.

## Reduce first-load work and verify interactions

- Trace render-blocking work to its initiator. Remove unused shared CSS and JavaScript. Compare inlined CSS with external delivery using initial HTML size, first paint, and repeat navigation.
- Ship complete, styled HTML for critical content and use client code where interactions need it. Consider prerendering stable routes. Exercise links between rendering modes, interactive routes, optional service failure, and critical content with JavaScript disabled.
- Measure font changes against the LCP request. Self-host compressed fonts where helpful, keep fallback text visible with comparable metrics, and verify glyph coverage after subsetting. If testing font preloads, check contention with the hero and confirm reuse, including matching CORS mode. [Dependency-tree guidance](https://developer.chrome.com/docs/performance/insights/network-dependency-tree)
- Use immutable caching for fingerprinted assets. Check actual deployment headers and vary or bypass shared caching when a URL serves multiple representations.
- Test focus, Escape, navigation history, and touch targets on narrow viewports during and after loading. Exercise deferred embeds after activation under deployed headers. Report the cost of later actions alongside the initial load when relevant.
