# Discovery for agents

Start with crawlable HTML and accurate facts. Decide separately whether to allow search discovery, user-initiated retrieval, and model training. Verify crawler identities and rules against current provider documentation. Google's AI search features use regular Search eligibility requirements. [Google AI features](https://developers.google.com/search/docs/appearance/ai-features)

Add discovery features when they expose a useful public resource or action.

- For direct or negotiated Markdown or JSON, preserve headings, links, and the meaning of the canonical page. Request each representation in alternating order at the same deployed route. Verify `Content-Type`, `Vary` for header-based negotiation, cache behavior, canonical source links, and representation-specific errors.
- For discovery links or catalogs, including `llms.txt`, ARD, an API catalog, or WebMCP, check each target for successful retrieval, correct metadata, and useful content. Use the appropriate Markdown Agent Skill media-type profile when advertising a skill through a catalog that supports it. [ARD specification](https://agenticresourcediscovery.org/spec/)
- For hosted retrieval, document index scope, representative queries, expected excerpts and canonical links, usage limits, and rollback. Test read-only retrieval with realistic queries before publishing integration instructions. Track deployed endpoint behavior, search indexing, and observed citations separately.
