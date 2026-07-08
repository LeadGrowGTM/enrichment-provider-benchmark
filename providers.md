# Providers

This benchmark deliberately ships **no adapter code**. Each vendor's API changes, and their own docs are the source of truth. Below is where to integrate each one, its pricing model as observed in this run, and notes on its API surface.

## Blitz
- API base: https://api.blitz-api.ai
- Pricing model: flat-rate (Unlimited Leads plan) - no marginal per-company or per-contact cost observed.
- API surface: contact search plus a separate company-enrichment call. Easiest of the three to stand up (built-in waterfall, simple skills).
- Benchmark caveat: raw output reused fabricated phantom contact identities across unrelated companies - filter before use.

## GetLeads
- API docs: https://app.getleads.io/api-docs
- Ships an MCP server (https://app.getleads.io/api/mcp) - the easiest of the three to wire into an agent workflow.
- Pricing model: credit-metered (~1 credit per row exported); no hard $/credit rate published.
- API surface: a static index (search / search-export) plus live single-contact enrichment (from-linkedin / from-email / from-person) and decision-maker / colleague lookups. Across all endpoints it returns 40 distinct per-lead fields (see data/getleads_field_catalog.json); no single endpoint returns all 40. No funding, tech-stack, or web-traffic data; revenue as a range only.

## QuickEnrich
- API base: https://app.quickenrich.io/api
- Pricing model: credit-metered; observed ~4.4 credits per company (higher than the vendor's own per-row estimate).
- API surface: dataset-search returns contacts with company firmographics inline. Best email quality and cleanest firmographics of the three in this run, and the fastest median latency. About 13% of returned LinkedIn URLs were an N/A placeholder.

## The verification stack (independent of the vendors)
- Email deliverability: MillionVerifier.
- Firmographic ground truth: LG-Free-Enrich (independent LinkedIn-sourced company data).
- Contact freshness: live LinkedIn profile check.
- Email recovery for email-less contacts: a Kitt -> Icy -> LeadMagic waterfall.
