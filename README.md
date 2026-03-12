# SaaS Pricing Analyzer

A Claude Code skill that analyzes your real subscription pricing data and produces tier effectiveness diagnostics, concentration risk assessments, and optimization recommendations with projected revenue impact.

Built by [Cadboro Labs](https://cadborolabs.com) — a product studio that builds AI-powered tools for SaaS builders.

## What It Does

Feed it your pricing tiers and customer counts — from a quick verbal summary to a full billing platform export — and get back a diagnostic that tells you which tiers are driving revenue, which are dead weight, and where you're leaving money on the table.

**Quick analysis** (basic input): Pricing structure table, tier effectiveness ratings, concentration risk score, and top 3 optimization opportunities. Delivered as Markdown in your terminal.

**Full report** (detailed input): Comprehensive `.docx` pricing strategy report with tier scorecards, price gap analysis, 12-month scenario projections (status quo / conservative / aggressive), benchmark comparisons, and prioritized recommendations with projected revenue impact.

## Install

```bash
claude skill install saas-pricing-skill
```

## What You Get

### Quick Analysis (Tier 1)
- Current pricing structure with computed metrics (ARPU, MRR, ARR, margin)
- Tier effectiveness rating — each tier classified as Driver, Workhorse, Aspirational, or Zombie
- Concentration risk score (HHI index + top-tier dependency)
- Top 3 pricing opportunities with projected revenue impact

### Full Pricing Strategy Report (Tier 2)
- Executive summary
- Tier effectiveness scorecard with customer-revenue skew analysis
- Revenue composition waterfall
- Concentration risk assessment with single-tier failure scenario
- Price gap analysis with upgrade friction identification
- 5-7 optimization opportunities ranked by projected revenue impact
- 12-month scenario projections (3 scenarios)
- Annual vs monthly billing analysis
- Stage-matched benchmark comparison
- Prioritized recommendations (quick wins / medium-term / strategic)
- Assumptions log

## Metrics Computed

| Metric | Formula |
|--------|---------|
| Blended ARPU | Σ(tier price × customer share) |
| Effective ARPU | Adjusted for annual discount adoption |
| Revenue Concentration | Each tier's revenue as % of total |
| Customer-Revenue Skew | Customer % vs revenue % per tier |
| Price Gap Ratios | Tier N+1 price / Tier N price |
| HHI (concentration) | Sum of squared revenue shares |
| Est. LTV | ARPU × 24mo or ARPU / churn |
| Break-even | Fixed costs / (ARPU - variable cost) |

## Benchmarks

Pricing health is rated against stage-appropriate ranges:

| Stage | ARPU (SMB) | Gross Margin | Revenue Concentration | Annual Adoption |
|-------|-----------|-------------|----------------------|----------------|
| Early (<$1M ARR) | $25-50/mo typical | 65-75% | <50% top tier | 25-40% |
| Growth ($1-10M) | $40-75/mo typical | 70-80% | <55% top tier | 30-45% |
| Scale ($10M+) | $200-500/mo typical | 75-82% | <60% top tier | 35-50% |

## Data Formats Accepted

- CSV / spreadsheet uploads
- Pasted tables (Markdown or tab-separated)
- Verbal descriptions
- Stripe, Chargebee, Paddle exports

## Try the Free Calculator

Not ready for a full analysis? Try our [SaaS Pricing Calculator](https://cadborolabs.com/tools/pricing-calculator/) — a free interactive tool to model pricing tiers, analyze margins, and project revenue at any customer scale.

## Related

- [SaaS Metrics Analyzer](https://github.com/brandonsgitstub/saas-metrics-skill) — Financial health analysis from MRR, churn, and growth data
- [MRR Calculator](https://cadborolabs.com/tools/mrr-calculator/) — Quick MRR calculations with component breakdowns

## License

GPL-3.0
