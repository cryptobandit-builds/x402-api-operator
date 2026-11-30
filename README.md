# x402 API operator

The operating workflow for a pay-per-call API that AI agents pay for with [x402](https://docs.x402.org/) (HTTP 402, USDC, no signup).

This is not a product and not a niche. You bring your own API. The workflow is how an assistant keeps that API up, notices real paying customers, and helps it get found, without babysitting.

## What you get

| File | What it is |
|---|---|
| [getting-started.md](getting-started.md) | First conversation. Asks for *your* product, URLs, routes, wallet, and approval rules, then turns the routines on. |
| [docs/standing-rules.md](docs/standing-rules.md) | Never-break rules. |
| [routines/health-check.md](routines/health-check.md) | Every few hours. 200s on discovery, 402s on unpaid paid routes, spend alerts that never kill traffic, on-chain payer classification, silent when green. |
| [routines/daily-discovery.md](routines/daily-discovery.md) | Daily. How you show up in x402/agent/MCP directories, fix discovery metadata, submit to free directories only with care. Silent when nothing changed. |

There is also a Grok Bot template that runs this same workflow. Import it, answer the setup questions, and it uses only the product you describe.

## How to use it

1. Have (or build) your own x402 API. Unpaid paid-routes must return HTTP 402, `PAYMENT-REQUIRED`, and `accepts[]`. A valid payment is verified and settled before the handler runs.
2. Fill in your URL, discovery paths, paid routes, wallet, and thresholds.
3. Put the two routine texts into scheduled jobs. Name them after your product.
4. Keep `plan.md`, `handoff.md`, and `standing-rules.md`. Update them as you go.
5. Do not copy another operator's product, routes, vendors, or niche sources into any of this.

## Rules that matter most

- Never log personal data or request bodies.
- Never name your upstream vendors in public.
- Never shut off paid routes because of spend. Alert instead.
- Spend, wallet actions, and anything outbound in your name wait for your yes.
- Directory-probe bots that pay once are not customers. A second payment from a non-bot payer is.
