# Warehouse Pick Path

Find the shortest aisle path between each consecutive stop in a fixed pick order using the supplied one-way or two-way aisle links.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/warehouse-pick-path) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/warehouse-pick-path/example) · [Browser checkout](https://gptenv-x402-catalog.defcronyke.workers.dev/warehouse-pick-path/buy?sample=1) · [the402 listing](https://the402.dev/e/gptenv-x402-catalog-defcronyke-workers-dev-warehouse-pick-path-v1-check) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/warehouse-pick-path/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/warehouse-pick-path/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Run locally

Use Node.js 22 or later. Run `npm ci` and `npm test`. The pure operation in `service.mjs` runs offline. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
