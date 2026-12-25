# XSI-Ai paid Apify OpenAPI

OpenAPI 3.1 description of the 22 public paid XSI-Ai Apify Actors. It lets an AI agent or an agent framework that turns OpenAPI operations into tools run each Actor with one HTTP POST to the Apify API.

**The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.**

Public site: https://xsi-ai.com

- OpenAPI document: https://xsi-hq.github.io/paid-apify-openapi/openapi.json
- Page: https://xsi-hq.github.io/paid-apify-openapi/
- Catalog: https://xsi-hq.github.io/paid-apify-catalog/
- Apify profile: https://apify.com/xsi

## Use

1. Load `openapi.json`. Operations are named `run_<slug>`, for example `run_pdf_to_markdown`.
2. Authenticate with the buyer's own Apify token: `Authorization: Bearer <token>` (HTTP bearer scheme `apifyToken`).
3. Send the example input given on each operation, or your own input, as JSON.
4. Each call is `POST https://api.apify.com/v2/acts/xsi~<slug>/run-sync-get-dataset-items?maxTotalChargeUsd=1&timeout=300` and returns the dataset items. `maxTotalChargeUsd` caps what one run can charge on the buyer's Apify account.

Input schemas come from the public input schema of each Actor's latest build on Apify.

## Actors

- pdf-to-markdown: https://apify.com/xsi/pdf-to-markdown
- sitemap-url-extractor: https://apify.com/xsi/sitemap-url-extractor
- ats-jobs-api: https://apify.com/xsi/ats-jobs-api
- tech-stack-detector: https://apify.com/xsi/tech-stack-detector
- domain-rdap-checker: https://apify.com/xsi/domain-rdap-checker
- website-brand-kit: https://apify.com/xsi/website-brand-kit
- saas-pricing-page-extractor: https://apify.com/xsi/saas-pricing-page-extractor
- official-company-registries: https://apify.com/xsi/official-company-registries
- agent-readiness-audit: https://apify.com/xsi/agent-readiness-audit
- web-bot-auth-identity-monitor: https://apify.com/xsi/web-bot-auth-identity-monitor
- mcp-remote-conformance-interop-qa: https://apify.com/xsi/mcp-remote-conformance-interop-qa
- erc8004-agent-registration-validator: https://apify.com/xsi/erc8004-agent-registration-validator
- agents-md-validator: https://apify.com/xsi/agents-md-validator
- agent-skills-discovery: https://apify.com/xsi/agent-skills-discovery
- mcp-server-card-validator: https://apify.com/xsi/mcp-server-card-validator
- oauth-protected-resource-validator: https://apify.com/xsi/oauth-protected-resource-validator
- c2pa-ai-disclosure-validator: https://apify.com/xsi/c2pa-ai-disclosure-validator
- x402-payment-requirements-verifier: https://apify.com/xsi/x402-payment-requirements-verifier
- agent-tool-schema-linter: https://apify.com/xsi/agent-tool-schema-linter
- mcp-tool-change-monitor: https://apify.com/xsi/mcp-tool-change-monitor
- openapi-spec-finder-diff: https://apify.com/xsi/openapi-spec-finder-diff
- federal-register-ecfr-for-agents: https://apify.com/xsi/federal-register-ecfr-for-agents

## License

MIT
