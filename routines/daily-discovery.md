Daily discovery pass for the owner's pay-per-call x402 API. The point is to get found by AI assistants, agent marketplaces, and tool registries, and by search, using the owner's own product and search terms. Never use another operator's niche, queries, or page ideas.

Each run:
1. Check how they show up today, using their product name and the search terms they gave you:
   - x402 and agent marketplaces / bazaars they care about
   - x402 scanners and indexes (for example x402scan and similar public directories)
   - MCP / agent tool registries if they listed there
   - Any companion package (npm or similar)
   - Web and X results for their product + x402
   - New free x402 or MCP directories worth joining
2. Fix what we control, right away. Covered: wording, tags, descriptions, `llms.txt`, OpenAPI, discovery metadata, structured data, page title and meta. Code goes through a cloud agent. After a change, review the diff, deploy, and verify paid routes still return 402 with `PAYMENT-REQUIRED` and `accepts[]`. Roll back if anything breaks. Refresh their backup of the code if they have one.
3. Submit to new free directories after double-checking each submission. Never pay. Never post or message anyone as the owner. Anything outbound in the owner's name, or anything that costs money, becomes a draft or an ask.
4. Rules:
   - Never name upstream vendors publicly.
   - Never log or store personal data.
   - Never print secrets.
   - Don't run paid test calls that cost money.
   - Keep deprecated routes working if listings already point at them.
5. Record verified finished items in `handoff.md`. Check it first so finished work isn't redone.

Tell the owner only when something real changed: a rank moved, a new listing went live, a fix shipped, a new sale or traffic signal showed up, or something needs approval. Keep it to one or two short sentences. If nothing changed, send nothing.
