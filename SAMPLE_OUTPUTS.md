# Live Output Schema Samples (GravityMonet 512 MB Apify Actors)

Below are concrete JSON output shapes emitted by the underlying `dazzling_apse` Apify Actors and normalized by the 14-node n8n workflows in this repository (`Normalize_and_Score` + `Format_Archive_Rows`).

## 1. Oliveyoung Global Best Sellers (`n8n_oliveyoung_kbeauty_price_drop_alert.json`)
```json
{
  "rank": 1,
  "brand": "MEDIHEAL",
  "productName": "Madecassoside Blemish Pad 100+100 Double Set",
  "salePriceUsd": 24.9,
  "listPriceUsd": 36.0,
  "discountPct": 30.8,
  "avgRating": 4.9,
  "reviewCount": 4218,
  "stockQty": 12,
  "url": "https://global.oliveyoung.com/product/detail?prdtNo=GA230719572",
  "isAlert": true,
  "alertReason": "Discount 30.8% | Low stock (12)"
}
```

## 2. Naver Blog SEO & FTC Sponsor Detector (`n8n_naver_blog_seo_sponsor_audit.json`)
```json
{
  "keyword": "올리브영 선크림 추천",
  "searchRank": 2,
  "blogId": "example_reviewer",
  "title": "여름 지성 피부 올리브영 선크림 5종 실사용 비교",
  "adType": "SPONSORED_AD",
  "charCountNoSpace": 2140,
  "imageCount": 14,
  "hashtags": ["올리브영선크림", "무기자차", "선크림추천"],
  "url": "https://blog.naver.com/example_reviewer/223000000000",
  "isAlert": true,
  "alertReason": "Ad Mix: SPONSORED_AD | Long-form SEO (2140 chars)"
}
```

## 3. Shopify Best Sellers, Sold-Out & Installed Apps (`n8n_shopify_bestsellers_app_stack_radar.json`)
```json
{
  "rank": 3,
  "platform": "shopify",
  "title": "Men's Wool Runner Go",
  "vendor": "Allbirds",
  "priceMin": 110.0,
  "discountPct": 25.0,
  "soldOutRatePct": 37.5,
  "isNew30d": false,
  "installedApps": ["Klaviyo", "Yotpo", "Gorgias"],
  "url": "https://www.allbirds.com/products/mens-wool-runner-go",
  "isAlert": true,
  "alertReason": "Sold-out 37.5% | Discount 25%"
}
```

## 4. Google Play & App Store 1-Star Pain-Point Digest (`n8n_google_play_1star_pain_digest.json`)
```json
{
  "store": "google_play",
  "appId": "notion.id",
  "country": "us",
  "rating": 1,
  "version": "0.6.2501",
  "reviewedAt": "2026-12-14T11:20:00Z",
  "thumbsUp": 19,
  "painTags": ["sync_login", "crash_freeze"],
  "content": "App freezes on offline workspace sync after latest update.",
  "isAlert": true,
  "alertReason": "Pain tags: sync_login, crash_freeze"
}
```
