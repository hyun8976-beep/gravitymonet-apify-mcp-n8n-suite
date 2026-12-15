# GravityMonet Apify + MCP + n8n S+ Automation Suite (`v3.0.0`)

> **Production-grade 29-node n8n v1 workflows + Live Standby HTTP MCP Server + 55 Browser-Free Apify Actors (`512MB` lean runtime).**

## What Changed in `v3.0.0` (S+ Production Architecture Overhaul)
- **28–29 Nodes per Workflow (Zero Clone Topologies)**: Every blueprint now uses domain-specific official app nodes (Shopify/Slack/Linear/Notion/Telegram/Airtable/Discord/GitHub/HubSpot/Google Sheets) instead of generic webhooks.
- **Explicit Stateful Historical Diff (`Read_History_State` + Z-Score Engine)**: Non-overwriting prior-snapshot merge + deterministic anomaly scoring and severity routing (`P1` / `P2` / `P3`).
- **True LangChain AI Agent Pipeline**: `@n8n/n8n-nodes-langchain.agent` wired cleanly to `ai_languageModel` (`lmChatOpenAi`) + `ai_outputParser` (`outputParserStructured`) with deterministic fallback.
- **Safe `SplitInBatches` v3 Loopback + `MOCK_DEMO_MODE`**: Test every workflow end-to-end with `$0` API spend before connecting live keys.
- **Global Error Recovery**: Dedicated `errorTrigger` -> Slack Ops incident alert + structured run ledger.
- **Video Walkthrough**: [Watch the 80s S+ Architecture Walkthrough on YouTube](https://youtu.be/P4FO38qODZM)
- **Automated Quality CI**: `.github/workflows/splus-ci.yml` validates JSON syntax, >=24 nodes, non-empty connections, and zero credential leaks on every push/PR.

## Included 8 Flagship S+ Blueprints (`29 nodes` each)
| Workflow JSON | Domain | Native Integrations |
|---|---|---|
| `n8n_shopify_bestsellers_app_stack_radar.json` | E-Commerce / Shopify | Apify, Shopify, Slack, Google Sheets, LangChain Agent |
| `n8n_oliveyoung_kbeauty_price_drop_alert.json` | K-Beauty / Pricing | Apify, Telegram, Notion, Google Sheets, LangChain Agent |
| `n8n_google_play_1star_pain_digest.json` | Mobile ASO / Product | Apify, Linear, Slack, Google Sheets, LangChain Agent |
| `n8n_naver_blog_seo_sponsor_audit.json` | Korea SEO / Content | Apify, Notion, Slack, Google Sheets, LangChain Agent |
| `n8n_b2b_seo_geo_audit_pipeline.json` | AI Search / GEO | Apify, GitHub, Slack, Google Sheets, LangChain Agent |
| `n8n_ai_agency_lead_enricher_crm.json` | B2B Sales / CRM | Apify, HubSpot, Slack, Google Sheets, LangChain Agent |
| `n8n_polymarket_kalshi_odds_arbitrage_alert.json` | Prediction Markets | Apify, Discord, Telegram, Google Sheets, LangChain Agent |
| `n8n_us_stock_sec_insider_screener.json` | Equities / SEC Form 4 | Apify, Airtable, Slack, Google Sheets, LangChain Agent |

## Quick Start (Zero-Cost Dry Run)
1. Import any `n8n_*.json` file into self-hosted or cloud n8n (`v1.70+`).
2. Keep `MOCK_DEMO_MODE=true` to test the full 29-node stateful diff + AI agent + severity routing pipeline with zero API spend.
3. Add your `APIFY_API_TOKEN` and target app credentials, then flip `MOCK_DEMO_MODE=false`.

## Links
- **Apify Store (55 Browser-Free Actors)**: https://apify.com/dazzling_apse
- **Full Pro Suite (24 Workflows + 40p Engineering Bible)**: https://cheotpan.com/ai-automation-suite-en/
- **License**: MIT (`LICENSE`)
