# GravityMonet Global MCP & Production n8n Automation Suite (59 Apify Actors)

Ready-to-import **Model Context Protocol (MCP)** configs (including our **Live Native Standby HTTP MCP Server**) and **8 production-grade 14-node n8n v1 workflow JSON templates** powered by GravityMonet's browser-free, SSRF-hardened `512 MB` Python Apify Actors ([apify.com/dazzling_apse](https://apify.com/dazzling_apse)).

> **Transparency Note:** All templates are credential-clean, run on self-hosted or cloud n8n, and use GravityMonet's 512 MB browser-free Apify Actors (`dazzling_apse`).

## 1. Connect Live Standby MCP in 10 Seconds (Claude Desktop, Cursor, Windsurf, Antigravity)

Paste into your MCP client config (6 live tools in 1 endpoint at `$0.015/call`, `$5/month` free Apify credit included):

```json
{
  "mcpServers": {
    "gravitymonet-korea-global-market-standby": {
      "url": "https://dazzling-apse--korea-global-market-intel-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

Or copy the full dual-config [`mcp_client_config.json`](./mcp_client_config.json) (Standby HTTP + `@apify/actors-mcp-server`).

## 2. Production-Grade n8n v1 Workflow Library (8 Templates · 14 Nodes Each)

Every JSON below includes **Manual + Schedule dual triggers**, a single **`Workflow_Config` Set node**, **2x HTTP retry + Fail-Closed error alerting**, **`IF` threshold filtering**, **Slack/Discord Markdown digest builder**, **Google Sheets/Notion-ready flat archive output**, and **3 color-coded Sticky Notes**:

| Production Workflow | Architecture | JSON Template | Live Apify Actor |
| :--- | :--- | :--- | :--- |
| **Oliveyoung Global K-Beauty Price & Stock Radar** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_oliveyoung_kbeauty_price_drop_alert.json`](./n8n_oliveyoung_kbeauty_price_drop_alert.json) | [Apify Actor](https://apify.com/dazzling_apse/korean-kbeauty-oliveyoung-ranking-ingredient-intel) |
| **Naver Blog SEO & FTC Sponsor Detector** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_naver_blog_seo_sponsor_audit.json`](./n8n_naver_blog_seo_sponsor_audit.json) | [Apify Actor](https://apify.com/dazzling_apse/korean-naver-blog-cafe-seo-scraper) |
| **App Store & Play 1-Star Bug/Churn Radar** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_google_play_1star_pain_digest.json`](./n8n_google_play_1star_pain_digest.json) | [Apify Actor](https://apify.com/dazzling_apse/app-store-reviews-pain-points-aso-competitor-intel) |
| **Shopify Best-Seller, Stockout & App Stack Monitor** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_shopify_bestsellers_app_stack_radar.json`](./n8n_shopify_bestsellers_app_stack_radar.json) | [Apify Actor](https://apify.com/dazzling_apse/shopify-woocommerce-product-catalog-feed-extractor) |
| **B2B SEO & AI-Search (/llms.txt) Readiness Auditor** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_b2b_seo_geo_audit_pipeline.json`](./n8n_b2b_seo_geo_audit_pipeline.json) | [Apify Actor](https://apify.com/dazzling_apse/b2b-seo-ai-readiness-auditor) |
| **B2B Prospect Contact, Booking & Ad-Pixel Enricher** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_ai_agency_lead_enricher_crm.json`](./n8n_ai_agency_lead_enricher_crm.json) | [Apify Actor](https://apify.com/dazzling_apse/ai-agency-prospect-profiler) |
| **US Stock SEC Form 4 & RSI-14 Research Digest** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_us_stock_sec_insider_screener.json`](./n8n_us_stock_sec_insider_screener.json) | [Apify Actor](https://apify.com/dazzling_apse/us-stock-sec-xbrl-insider-valuation-momentum-screener) |
| **Polymarket vs Kalshi Cross-Venue Spread Radar** | 14 nodes (Retry + IF + Error + Archive) | [`n8n_polymarket_kalshi_odds_arbitrage_alert.json`](./n8n_polymarket_kalshi_odds_arbitrage_alert.json) | [Apify Actor](https://apify.com/dazzling_apse/polymarket-kalshi-prediction-market-odds-arbitrage) |

### Quick Setup
1. Get a free Apify API token (`$5/month` free usage included): [https://apify.com/dazzling_apse](https://apify.com/dazzling_apse)
2. Run on self-hosted n8n or n8n Cloud: [https://n8n.io/cloud/](https://n8n.io/cloud/)
3. Import any JSON above into n8n, set `APIFY_TOKEN` (and optional `ALERT_WEBHOOK_URL`), click **Manual_Test_Trigger** once, and activate.

## 3. Agency Operations Playbook & 40% Partner Program

- **Packaging these workflows for agency retainers (cost breakdown & deployment checklist):** [`AGENCY_PLAYBOOK_PRICING_GUIDE.md`](./AGENCY_PLAYBOOK_PRICING_GUIDE.md)
- **Creators & Newsletters — Earn 40% Commission on GravityMonet Commercial Toolkits:** [`AFFILIATE_MEDIA_KIT.md`](./AFFILIATE_MEDIA_KIT.md)

## 4. Flagship High-Demand Apify Actors (512 MB Browser-Free · Up to -50% Volume Discounts)

| Actor | Price (Base → Diamond -50%) | Key Advantage | Apify Store URL |
| :--- | :---: | :--- | :--- |
| **Korea & Global Market Data Standby MCP Server** | `$0.015/call` → `$0.0075` | 6 live tools over native `/mcp` JSON-RPC 2.0 (Oliveyoung, Naver Blog SEO, KRX, Polymarket, Reviews, Quotes) | [View on Apify](https://apify.com/dazzling_apse/korea-global-market-intel-mcp-server) |
| **Naver Blog Full-Text, SEO & Sponsor Scraper (네이버)** | `$1.20/1K` → `$0.60` | SmartEditor ONE Markdown, char/image SEO metrics & automatic FTC `ORGANIC`/`SPONSORED_AD`/`AFFILIATE_COMMERCE` detection | [View on Apify](https://apify.com/dazzling_apse/korean-naver-blog-cafe-seo-scraper) |
| **Oliveyoung Global Best Sellers & K-Beauty Scraper (올리브영)** | `$2.00/1K` → `$1.00` | Live Top 100 Order-Best API: EN/KO names, USD list/sale price, discount %, review count, live stock qty | [View on Apify](https://apify.com/dazzling_apse/korean-kbeauty-oliveyoung-ranking-ingredient-intel) |
| **Google Play & Apple App Store Reviews + Pain Points** | `$0.15/1K` → `$0.075` | Dual-store paginated reviews + 7-category Pain-Point NLP & churn risk score | [View on Apify](https://apify.com/dazzling_apse/app-store-reviews-pain-points-aso-competitor-intel) |
| **Shopify Best Sellers, Stock & Price Monitor** | `$0.50/1K` → `$0.25` | True `best-selling` rank, variant `sold_out_rate_pct`, 30d new arrivals & 11 installed marketing/review apps | [View on Apify](https://apify.com/dazzling_apse/shopify-woocommerce-product-catalog-feed-extractor) |
| **KRX Korean Stock, ETF & Dividend Screener** | `$2.00/1K` → `$1.00` | Live KOSPI/KOSDAQ/ETF NAV gap & high-dividend screener without API keys | [View on Apify](https://apify.com/dazzling_apse/korean-krx-stock-etf-dividend-screener) |

## 5. Directory Manifests Included

- [`glama.json`](./glama.json) — Glama.ai MCP Server manifest
- [`smithery.yaml`](./smithery.yaml) — Smithery.ai MCP registry configuration
- [`awesome_mcp_pr_entry.md`](./awesome_mcp_pr_entry.md) — Submission copy for `awesome-mcp-servers`, PulseMCP, MCP.so & n8n Creator Hub

## Compliance & Privacy
All workflows use `{{$env.APIFY_TOKEN}}` placeholders with zero embedded credentials. Data extraction is provided for engineering, research, and operational workflows and does not constitute financial or legal advice.
