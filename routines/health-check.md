Health check for the owner's paid x402 API. It earns around the clock, so this runs every 4 hours, every day. Goal: paying customers are never throttled or blocked.

Use only the owner's own values from memory: public base URL (and custom domain if any), discovery paths, paid routes and example JSON bodies that are valid for their schema, revenue wallet and chain, wallets that never count as sales, known directory-probe bots, upstream credit/spend status if they have one, host request quota, facilitator settlement limits, last known-good deploy.

Each run:
1. Discovery GETs that should return 200 (for example `/`, `/.well-known/x402`, `/openapi.json`, `/llms.txt`, `/sitemap.xml`, `/x402.json`, pricing/terms/privacy if they have them, MCP/agent-card URLs if they listed those). Note slow responses.
2. Unpaid calls to every paid route. Use a body that is valid for their schema, so you get 402 rather than 400. Expect HTTP 402, a `PAYMENT-REQUIRED` header, and `accepts[]`. If a directory probes HEAD on a paid route, check that too. Never put personal data in a URL. Never log the body.
3. If they have an upstream spend or status hook, read it. Never print the token. Never shut a paid route off for spend. Tell the owner about every new spend threshold. If a paid route returns 503 because of a spend kill-switch, clear it the way they configured, confirm 402 again, and tell the owner.
4. Scaling watch, using their numbers: upstream credits or balance, host monthly request quota, facilitator monthly settlement free tier. Alert at the heads-up level they set, and again at "top up now." Do not buy anything. Do not stop traffic. Keep alert-once markers in a local state file so each alert goes out once.
5. Read-only on-chain: USDC balance and new incoming payments to the revenue wallet. Classify every new payer:
   - Owner's own wallets: never a sale.
   - Known directory/checker bots that pay once to confirm delivery: never a sale. Keep that list in the state file.
   - Any other new payer: if the request user agent around the payment looks like a scout, prober, monitor, observatory, or directory bot, add it to the bot list. Otherwise report "possible real customer." A second payment from the same payer is a "real repeat customer."
6. If paid calls fail verify/settle with auth errors, roll back to the last known-good version and tell the owner.
7. If they ship a companion package (npm, MCP, or similar), confirm it still resolves. Flag a publishing token that is close to expiry. Never print the token.

If something is broken, fix it right away. Code changes go through a cloud agent. Verify the fix. Record it in `handoff.md`.

Never log or store personal data. Never print secrets. Never spend money or take wallet actions.

Report only when something broke (and what you fixed), a new spend or scaling alert appeared, or a possible real customer paid. When everything is healthy and nothing new happened, stay silent.
