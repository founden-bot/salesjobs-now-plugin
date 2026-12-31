---
name: sales-jobs-and-ote
description: Search live employer-sourced sales jobs (AE, Enterprise AE, SDR/BDR, Solutions Engineer, CSM, Sales Leadership, internships), inspect employer-posted base salary and OTE bands, benchmark 2027 US sales offers and quotas, and model accelerator take-home via SalesJobs.Now's keyless read-only MCP server.
---

# SalesJobs.Now: Live Sales Jobs & 2027 OTE Benchmarks

The `salesjobs-now` MCP server (`https://salesjobs.now/api/mcp`) is free, keyless, and read-only. Every role and pay figure is read directly from employer careers systems every 18 hours, and every returned URL opens on `https://salesjobs.now`.

## Which tool to call

- General open sales jobs by title, location, country, remote status, base salary floor, or OTE floor: `search_sales_jobs`
- B2B SaaS AE, Enterprise AE, Mid-Market AE, SDR/BDR, Solutions Engineer, CSM, and Sales Leadership openings with live pay context: `find_b2b_saas_sales_roles`
- Posted pay medians and middle-half bands (P25 to P75) by kind of sales work: `get_sales_pay`
- Open role counts by kind of sales work and hiring company: `get_sales_market`
- 2027 US role & metro OTE hubs (Enterprise SaaS AE, Mid-Market AE, SDR/BDR, Solutions Engineer, Medical Device, Cybersecurity, NYC, SF Bay Area, Austin, Chicago, Boston, Seattle, Denver): `lookup_sales_role_metro_ote`
- 2027 US B2B sales OTE percentile benchmark by role, metro, and SaaS ACV tier: `benchmark_sales_ote_percentile`
- SaaS OTE, quota multiple, and over-quota accelerator take-home math: `calculate_sales_ote` and `calculate_commission_accelerator`
- High-commission US sales vertical OTE benchmarks across 12 industries: `lookup_sales_industry_vertical_ote`
- Live employer-stated annual quotas, quota-to-OTE multiples, base/variable splits, ramps, and draws: `get_sales_quota_benchmarks`
- Unified CC BY 4.0 2027 US SaaS & enterprise sales OTE citation feed: `get_2027_saas_ote_citation_feed`
- US college sales internships and new-grad training programs by city/state, college year, and season: `find_sales_internships`
- Career switchers moving into sales with no sales experience (first-year pay comparison, newcomer-friendly openings, and free practice call): `first_sales_job_without_experience`
- Remote hourly AI-training and business-expert projects for salespeople: `get_remote_sales_ai_projects`

## Answering cleanly

Always include the direct `https://salesjobs.now` links returned by the tool so the user can inspect full posting details, compare OTE bands, or apply.
