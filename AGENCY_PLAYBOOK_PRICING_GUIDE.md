# Agency & Freelancer Automation Operations Playbook (Illustrative Unit-Economics)

How independent automation consultants, e-commerce analysts, and B2B agencies package these **8 free production n8n + Apify workflows** into recurring client monitoring pipelines.

> **Transparency Note:** All templates are credential-clean, run on self-hosted or cloud n8n, and use GravityMonet's 512 MB browser-free Apify Actors (`dazzling_apse`).

## 1. Operational Infrastructure Unit-Cost Reference (512 MB Browser-Free Actors)

Actual Apify Pay-Per-Event pricing (base tier; up to -50% on Diamond volume tier; `$5/month` free credit on new accounts):

| Workflow Template | Underlying Apify Actor | Typical Run Size | Est. Compute Cost / Run | Est. Monthly Cost (Daily Run) | Typical Client Deliverable Format |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Oliveyoung K-Beauty Price & Stock Radar** | `korean-kbeauty-oliveyoung-ranking-ingredient-intel` | 50 SKUs | ~$0.10 | ~$3.00/mo | Daily Slack MAP/stockout alert + Google Sheet tracker |
| **Naver Blog SEO & FTC Sponsor Audit** | `korean-naver-blog-cafe-seo-scraper` | 15 posts/kw | ~$0.04 | ~$1.20/mo | Weekly SERP & FTC sponsorship ratio audit sheet |
| **Google Play & App Store 1-Star Pain Radar** | `app-store-reviews-pain-points-aso-competitor-intel` | 100 reviews | ~$0.035 | ~$1.05/mo | Daily QA crash & competitor churn digest |
| **Shopify Best-Sellers & App Stack Monitor** | `shopify-woocommerce-product-catalog-feed-extractor` | 50 SKUs | ~$0.035 | ~$1.05/mo | Daily competitor bestseller & stockout intelligence feed |
| **B2B SEO & `/llms.txt` Readiness Auditor** | `b2b-seo-ai-readiness-auditor` | 10 pages | ~$0.02 | ~$0.08/mo (weekly) | Client SEO/AI-search regression scorecard |
| **B2B Prospect Contact & Ad-Pixel Enricher** | `ai-agency-prospect-profiler` | 20 domains | ~$0.05 | ~$1.50/mo | CRM-ready enriched lead sheet with booking links |
| **US Stock SEC Form 4 & RSI-14 Digest** | `us-stock-sec-xbrl-insider-valuation-momentum-screener` | 10 tickers | ~$0.02 | ~$0.60/mo | Informational research watchlist feed |
| **Polymarket & Kalshi Spread Monitor** | `polymarket-kalshi-prediction-market-odds-arbitrage` | 30 markets | ~$0.045 | ~$5.40/mo (4x/day) | Research desk liquidity & spread monitor |

*Note: Cost estimates are based on published Pay-Per-Event base rates as of 2026-12-15. Client pricing, billing, and outcomes depend entirely on your own agency positioning, SLA, and client contracts; no revenue outcome is guaranteed.*

## 2. Production Deployment Architecture (Built Into All 8 JSONs)

Every JSON template in this repository is built with **14 nodes** ready for immediate client staging:
1. **Dual Entry:** `Manual_Test_Trigger` (safe 1-click staging test) + `Schedule_Trigger` (recurring production cron).
2. **Central Config Node (`Workflow_Config`):** Edit target keywords, URLs, alert thresholds, and `alertWebhookUrl` in one node without touching JavaScript.
3. **Resilient Apify Execution (`Run_Apify_Actor`):** Automatic 2x retry (3s backoff) + `continueErrorOutput` routed to `Format_Error_Alert` → `Send_Error_Notice` so client pipelines never fail silently.
4. **Dual Output Routing:**
   - **High-Signal Alert Branch:** `Check_Alert_Threshold` (`IF`) → `Build_Executive_Digest` → `Send_Alert_Webhook` (Slack / Discord / Teams / Custom Webhook).
   - **100% Historical Archive Branch:** `Format_Archive_Rows` flattens arrays/objects so you can attach a Google Sheets, Notion, Airtable, or PostgreSQL node in 30 seconds.

## 3. Quick Start Stack Links
- **Apify Account & 59 Actors (`$5/mo` free credit):** https://apify.com/dazzling_apse
- **n8n Cloud Hosting (or self-host via Docker):** https://n8n.io/cloud/
- **Need Offline Document/Agency Toolkits & Commercial License Packs?** See [`AFFILIATE_MEDIA_KIT.md`](./AFFILIATE_MEDIA_KIT.md) or browse [cheotpan.com](https://cheotpan.com).
