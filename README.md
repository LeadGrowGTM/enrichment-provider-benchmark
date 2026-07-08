# Enrichment Provider Benchmark

Blitz vs GetLeads vs QuickEnrich, scored across 8,999 companies with real spend - coverage, email deliverability, firmographic accuracy, contact freshness, and junk rate. Every result was cross-checked against an independent source before it counted.

This repo is **aggregate-only**. It publishes the scorecard, the methodology, and the field catalogs. It contains **zero raw contact records by design** - no names, emails, phones, or LinkedIn profiles.

## Headline results (phantom-corrected)

| Metric | Blitz | GetLeads | QuickEnrich |
|---|---|---|---|
| Coverage rate | 59.3% | 62.7% | 60.5% |
| Funded-company coverage | 83.8% | 62.3% | 81.4% |
| Email find rate | ~48% | ~48% | 81.4% |
| Email valid rate | ~32% | ~32% | 54.6% |
| Firmographic mismatch (industry) | 28.2% | 23.6% | 10.2% |
| Contact freshness (still employed) | 69.3% | 63.9% | 70.7% |
| Junk rate (fabricated + dead) | 8.8% | 2.9% | 2.8% |

No single vendor wins every metric. See `report/` for the full charts and the verdict.

## What is in here

- `report/enrichment-provider-benchmark.html` - the full scored report
- `report/enrichment-provider-benchmark-methodology.html` - how it was tested, plus per-vendor pros/cons
- `data/score_summary.json` - the complete aggregate scorecard (coverage, Venn overlap, firmographic mismatch, email quality, recovery, cost, data breadth)
- `data/coverage_by_band.csv` - coverage + Venn breakdown per company-size band (no company names)
- `data/getleads_field_catalog.json` - the 40 distinct per-lead fields GetLeads returns across all its endpoints, and which are live-enrich-only
- `data/getleads_endpoint_fields.json` - fields returned per GetLeads endpoint
- `data/getleads_valid_columns.json` - columns accepted by the GetLeads bulk export
- `data/getleads_field_schema.json` - the bulk search field list (sample lead removed)
- `providers.md` - where to integrate each vendor (official API docs, pricing model, API surface). No adapter code.

To read the report, open the HTML files locally, or enable GitHub Pages (Settings > Pages > deploy from `main`, folder `/report`).

## Method in one paragraph

All three vendors ran against the identical 8,999-company list (stratified across SaaS revenue bands plus a 1,545-company funded segment), capped at 4 contacts per company, with real spend. Emails were verified for deliverability with MillionVerifier. Firmographics were cross-checked against LG-Free-Enrich, an independent LinkedIn-sourced dataset none of the vendors produced. Contact freshness was checked by visiting each contact's live LinkedIn profile. Every email-less contact was then run through a Kitt -> Icy -> LeadMagic recovery waterfall to separate genuinely-dead misses from recoverable ones. Blitz's raw output reused fabricated phantom contact identities across unrelated companies; those 1,151 rows across 292 companies were filtered before scoring, and every coverage and junk number here is already corrected for it.

## The GetLeads field-depth note

The benchmark scored all three vendors on a shared 7-field-contact / 6-field-company normalized schema - the lowest common denominator across vendors, not any one vendor's full API depth. GetLeads' own API returns **40 distinct per-lead fields** across all its endpoints. Six of them (company HQ city/country, email-last-verified timestamp, employment-current flag, LinkedIn connection count, LinkedIn headline) come only from its live single-contact enrichment endpoints, not the bulk export. It returns no funding, tech-stack, or web-traffic data, and revenue only as a range. See `data/getleads_field_catalog.json`.

## Reproduce / benchmark your own provider

1. Assemble a company list (domains) stratified by size, with a funded sub-segment if you care about newer companies.
2. Cap contacts per company uniformly across every vendor (this run used 4).
3. Capture, per vendor per company: contacts found, each contact's fields, and the firmographic fields returned.
4. Verify every email with a deliverability checker; cross-check firmographics against an independent source; check contact freshness against live LinkedIn.
5. Score coverage, email find/valid rate, firmographic mismatch, freshness, and junk rate. Track a company-level coverage vector so you can compute Venn overlap.
6. To add a new provider, run it against the same list with the same cap and the same verification passes, then add its column to the scorecard.

## Limitations

- Single run against one sample - results may not generalize to a different ICP or list source.
- Phantom-contact detection is signature-based; it catches the pattern seen in this run, not every variant.
- Firmographic accuracy is measured against one independent source, not a triangulated ground truth.
- Vendor pricing and API surfaces change after a benchmark runs.

## License

MIT - see `LICENSE`.
