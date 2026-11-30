# Site Audit Delta — 2026-11-30 (Day 175)

## Health Score Summary (project_id: 9621894)
| Metric | D174 | D175 | Delta |
|---|---|---|---|
| Health Score | 98 | **98** | 0 ✅ |
| URLs with Errors | ~85 | **85** | 0 ✅ |
| URLs with Warnings | ~1,321 | **1,321** | 0 ✅ |
| URLs with Notices | ~1,658 | **1,658** | 0 ✅ |
| Total crawled | 3,514 | **3,514** | 0 |

## Key Issue Changes (non-zero change values)
| Issue | D174 Count | D175 Count | Change | Flag |
|---|---|---|---|---|
| Organic traffic dropped | 3 | **4** | **+1** | ⚠️ WATCH |
| Pages dropped from Top 10 | 2 | **2** | 0 | ✅ Stable |
| No. of referring domains dropped | 0 | **0** | 0 | ✅ Resolved |
| Page & SERP titles do not match | 78 | **77** | **-1** | ✅ Improving |
| 404 page (crawled) | 21 | **21** | 0 | ✅ Stable |
| Image file size too large | 14 | **14** | 0 | ✅ Stable |
| Multiple H1 tags | 13 | **13** | 0 | ✅ Stable |
| Meta description too long (indexable) | 52 | **52** | 0 | ✅ Stable |
| Structured data schema.org validation error | 1,621 | **1,621** | 0 | ✅ Stable (known pre-existing) |

## URGENT Flag Assessment
- **No category grew > 10 issues** ❌ No URGENT flag
- "Organic traffic dropped" +1 (now 4 pages): WATCH — consistent with the SERP freshness flush noted in D171–D174. Monitoring.

## Top 5 Active Issues (by crawled count)
1. Structured data schema.org validation error: 1,621 (pre-existing, stable — Shopify theme limitation)
2. Noindex follow page: 1,065 (pre-existing — Shopify collection pagination, expected)
3. Noindex page: 1,100 (pre-existing — Shopify variants, drafts)
4. Meta description too long: 52 (pre-existing — buying guide titles longer than 160 chars)
5. Title too long (indexable): 84 (pre-existing — intentional long-form titles)

## Sprint-Attributable New Issues This Session
- None detected.

## Cross-Reference vs D174
- D174 recovery signals confirmed (RD drop resolved, traffic drop partially resolving, top-10 drop stable)
- D175 minor regression: "Organic traffic dropped" +1 page. Within normal weekly variation.
