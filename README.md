# GravityMonet Global MCP & n8n Automation Templates (59 Apify Actors)

Ready-to-import **Model Context Protocol (MCP)** configs (including our **Live Native Standby HTTP MCP Server**) and **8 credential-clean n8n v1 workflow JSON templates** powered by GravityMonet's browser-free, SSRF-hardened `512 MB` Python Apify Actors ([apify.com/dazzling_apse](https://apify.com/dazzling_apse)).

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

## 2. Flagship High-Demand Actors (Browser-Free 512MB, Up to 50% Volume Discounts)

| Actor | Price (Base → Diamond -50%) | Key Advantage | Apify Store URL |
| :--- | :---: | :--- | :--- |
| **Korea & Global Market Data Standby MCP Server** | `$0.015/call` → `$0.0075` | 6 live tools over native `/mcp` JSON-RPC 2.0 (Oliveyoung, Naver Blog SEO, KRX, Polymarket, Reviews, Quotes) | [View on Apify](https://apify.com/dazzling_apse/korea-global-market-intel-mcp-server) |
| **Naver Blog Full-Text, SEO & Sponsor Scraper (네이버)** | `$1.20/1K` → `$0.60` | SmartEditor ONE Markdown, char/image SEO metrics & automatic FTC `ORGANIC`/`SPONSORED_AD`/`AFFILIATE_COMMERCE` detection | [View on Apify](https://apify.com/dazzling_apse/korean-naver-blog-cafe-seo-scraper) |
| **Oliveyoung Global Best Sellers & K-Beauty Scraper (올리브영)** | `$2.00/1K` → `$1.00` | Live Top 100 Order-Best API: EN/KO names, USD list/sale price, discount %, review count, live stock qty | [View on Apify](https://apify.com/dazzling_apse/korean-kbeauty-oliveyoung-ranking-ingredient-intel) |
| **Google Play & Apple App Store Reviews + Pain Points** | `$0.15/1K` → `$0.075` | Dual-store paginated reviews + 7-category Pain-Point NLP & churn risk score | [View on Apify](https://apify.com/dazzling_apse/app-store-reviews-pain-points-aso-competitor-intel) |
| **Shopify Best Sellers, Stock & Price Monitor** | `$0.50/1K` → `$0.25` | True `best-selling` rank, variant `sold_out_rate_pct`, 30d new arrivals & 11 installed marketing/review apps | [View on Apify](https://apify.com/dazzling_apse/shopify-woocommerce-product-catalog-feed-extractor) |
| **KRX Korean Stock, ETF & Dividend Screener** | `$2.00/1K` → `$1.00` | Live KOSPI/KOSDAQ/ETF NAV gap & high-dividend screener without API keys | [View on Apify](https://apify.com/dazzling_apse/korean-krx-stock-etf-dividend-screener) |

## 3. Ready-to-Import n8n v1 Workflow Templates (8 Credential-Clean JSONs)

Import any JSON file below into self-hosted or cloud n8n and set `APIFY_TOKEN`:

1. [`n8n_oliveyoung_kbeauty_price_drop_alert.json`](./n8n_oliveyoung_kbeauty_price_drop_alert.json) — Twice-daily Oliveyoung Global Top 50 price drop & 20%+ discount radar
2. [`n8n_naver_blog_seo_sponsor_audit.json`](./n8n_naver_blog_seo_sponsor_audit.json) — Daily Naver Blog Top-N SEO & FTC sponsored/affiliate ad mix audit
3. [`n8n_google_play_1star_pain_digest.json`](./n8n_google_play_1star_pain_digest.json) — Daily competitor Google Play 1–2 star bug/billing pain-point digest
4. [`n8n_shopify_bestsellers_app_stack_radar.json`](./n8n_shopify_bestsellers_app_stack_radar.json) — Daily Shopify best-sellers rank, sold-out rate & installed app monitor
5. [`n8n_b2b_seo_geo_audit_pipeline.json`](./n8n_b2b_seo_geo_audit_pipeline.json) — Weekly B2B technical SEO & `/llms.txt` audit pipeline
6. [`n8n_ai_agency_lead_enricher_crm.json`](./n8n_ai_agency_lead_enricher_crm.json) — On-demand domain-to-CRM contact, booking link & tech-stack enricher
7. [`n8n_us_stock_sec_insider_screener.json`](./n8n_us_stock_sec_insider_screener.json) — Daily US stock SEC EDGAR XBRL + Form 4 insider + RSI-14 watchlist screener
8. [`n8n_polymarket_kalshi_odds_arbitrage_alert.json`](./n8n_polymarket_kalshi_odds_arbitrage_alert.json) — Bi-hourly Polymarket vs. Kalshi cross-venue odds spread monitor

## 4. Directory Manifests Included

- [`glama.json`](./glama.json) — Glama.ai MCP Server manifest
- [`smithery.yaml`](./smithery.yaml) — Smithery.ai MCP registry configuration
- [`awesome_mcp_pr_entry.md`](./awesome_mcp_pr_entry.md) — Submission copy for `awesome-mcp-servers`, PulseMCP, MCP.so & n8n Creator Hub

## Compliance & Privacy
All workflows use `{{$env.APIFY_TOKEN}}` placeholders with zero embedded credentials. Data extraction is provided for engineering, research, and operational workflows and does not constitute financial or legal advice.
