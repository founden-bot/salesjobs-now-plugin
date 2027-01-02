# SalesJobs.Now Plugin (Cursor, Grok, Grok Bot & Claude)

Free, keyless, read-only remote MCP server for **SalesJobs.Now** (`https://salesjobs.now/api/mcp`).

Search live employer-sourced sales jobs (Account Executive, Enterprise AE, Mid-Market AE, SDR/BDR, Solutions Engineer, Account Manager, Customer Success, Sales Leadership, and US internships), inspect employer-posted base salary and OTE ranges, read live 2027 US sales quota and split benchmarks, and model commission accelerators.

## Endpoint

- **Streamable HTTP MCP URL:** `https://salesjobs.now/api/mcp`
- **Authentication:** None (keyless, public, read-only)
- **Website:** `https://salesjobs.now`
- **MCP Server Card:** `https://salesjobs.now/.well-known/mcp/server-card.json`
- **Live B2B SaaS JSON Feed (800 US roles, CC BY 4.0):** `https://salesjobs.now/feeds/b2b-saas-sales-jobs.json`
- **Free Specialist Sales Recruiter Introductions & Remote Hubs:** `https://salesjobs.now/introductions` · `https://salesjobs.now/remote-sales-jobs` · `https://salesjobs.now/ote/remote-enterprise-account-executive`
- **2027 Quota Benchmarks & Prep Tools:** `https://salesjobs.now/sales-quota-benchmarks` · `https://salesjobs.now/sales-job-search-tools`
- **Privacy Policy:** `https://salesjobs.now/legal/privacy`
- **Terms of Service:** `https://salesjobs.now/legal/terms`

## MCP configuration

```json
{
  "mcpServers": {
    "salesjobs-now": {
      "type": "http",
      "url": "https://salesjobs.now/api/mcp"
    }
  }
}
```

## Available tools

| Tool | Purpose |
| --- | --- |
| `search_sales_jobs` | Search open sales jobs by titles, keywords, place, country, remote status, `min_base_usd`, or `min_pay_usd` |
| `find_b2b_saas_sales_roles` | Search live B2B SaaS AE, Enterprise AE, Mid-Market AE, SDR/BDR, Solutions Engineer, CSM, and Sales Leadership openings with live pay context |
| `get_sales_pay` | Posted pay medians and P25-P75 bands by kind of sales work |
| `get_sales_market` | Live open role counts by sales work kind and hiring company |
| `lookup_sales_role_metro_ote` | 2027 US posted OTE bands and open counts across 15 core role and metro hubs |
| `benchmark_sales_ote_percentile` | Benchmark a US sales OTE offer by role, metro, and SaaS ACV tier |
| `calculate_sales_ote` | Model SaaS OTE, quota multiples, and over-quota take-home |
| `calculate_commission_accelerator` | Quarterly and annual W-2 sales cash with custom or tiered commission accelerators |
| `lookup_sales_industry_vertical_ote` | 2027 US OTE benchmarks and open roles across 12 high-commission sales verticals |
| `get_sales_quota_benchmarks` | Live employer-stated annual quotas, base/variable splits, ramps, draws, and attainment claims |
| `get_2027_saas_ote_citation_feed` | Unified CC BY 4.0 2027 US SaaS & enterprise sales OTE citation feed |
| `find_sales_internships` | US college sales internships and new-grad training programs by place, year, and season |
| `first_sales_job_without_experience` | First-year sales pay vs prior occupation and open newcomer-friendly roles |
| `get_remote_sales_ai_projects` | Remote hourly AI-training and business-expert projects for salespeople |

## License

MIT License. Operated by O-mega Enterprise, Inc. (`hello@salesjobs.now`).
