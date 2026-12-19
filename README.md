# E-Commerce Conversion Funnel & Device Performance (GA4 + BigQuery SQL + Power BI)

![E-Commerce Funnel Dashboard](dashboard-preview.png)

## Executive Summary
An end-to-end e-commerce funnel and device-friction analysis built on Google Analytics 4 (GA4) event data from the Google Merchandise Store (Nov 2020 – Jan 2021). Using **Google BigQuery** for nested schema flattening and materialized session modeling, paired with **Power BI Desktop (Import mode)** and **DAX** measures, the project tracks **77,020 product-view sessions** and **$195,715 in realized revenue** (**3.57%** overall conversion rate).

Contrary to common assumptions that mobile underperforms desktop, **mobile shoppers convert slightly better than desktop shoppers (3.74% vs. 3.46%)** and generate slightly higher **revenue per session ($2.58 vs. $2.53)**, while desktop leads total revenue (**$113,338** vs. **$78,691**) on higher volume and **Average Order Value ($73.12 vs. $69.03)**. The primary bottleneck is universal across devices: **65.05%** of sessions that add an item to cart never initiate checkout, and **48.03%** of checkout starters drop off before purchase.

## Architecture & Data Pipeline
1. **Source Data:** `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` (92 sharded daily tables in the `US` multi-region, filtered to `view_item`, `add_to_cart`, `begin_checkout`, and `purchase`).
2. **Materialized Session Table:** `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions` (created in the `US` multi-region to align with the public dataset and avoid repeated multi-table scans in BI).
3. **Sessionization & Sequential Logic:** Extracts `ga_session_id` via `UNNEST(event_params)`, builds a globally unique `session_key` (`CONCAT(user_pseudo_id, '-', ga_session_id)`), and enforces strict chronological progression (`view_ts <= cart_ts <= checkout_ts <= purchase_ts`) via binary flags (`step1_viewed`, `step2_carted`, `step3_checkout`, `step4_purchased`).
4. **BI Layer:** Loaded into Power BI Desktop in **Import** mode (`ecommerce_funnel_dashboard.pbix`) for instant filtering and zero recurring query cost.

## Key Results

### Funnel Stage Drop-Off
| Stage | Sessions | % of Top of Funnel | Step Conversion % | Step Drop-Off % |
| :--- | ---: | ---: | ---: | ---: |
| 1. View Product | 77,020 | 100.00% | — | — |
| 2. Add to Cart | 15,146 | 19.67% | 19.67% | 80.33% |
| 3. Begin Checkout | 5,293 | 6.87% | 34.95% | 65.05% |
| 4. Purchase | 2,751 | 3.57% | 51.97% | 48.03% |

### Device Performance
| Device | Views | View-to-Cart | Cart-to-Checkout | Checkout-to-Purchase | Overall CVR | Total Revenue | AOV | Revenue / Session |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Desktop | 44,819 | 19.6% | 34.6% | 51.1% | 3.46% | $113,338.00 | $73.12 | $2.53 |
| Mobile | 30,501 | 19.9% | 35.5% | 53.0% | 3.74% | $78,691.00 | $69.03 | $2.58 |
| Tablet | 1,700 | 18.9% | 35.2% | 54.0% | 3.59% | $3,686.00 | $60.43 | $2.17 |

## SQL Queries (BigQuery)

### 1. Materialize Session Funnel Table
```sql
CREATE OR REPLACE TABLE `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions` AS
WITH raw_events AS (
    SELECT
        PARSE_DATE('%Y%m%d', event_date) AS event_date,
        event_timestamp,
        event_name,
        CONCAT(
            user_pseudo_id, '-',
            CAST((SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id') AS STRING)
        ) AS session_key,
        device.category AS device_category,
        COALESCE(NULLIF(traffic_source.medium, '(none)'), 'direct') AS traffic_medium,
        COALESCE(ecommerce.purchase_revenue_in_usd, 0) AS purchase_revenue_usd
    FROM `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`
    WHERE event_name IN ('view_item', 'add_to_cart', 'begin_checkout', 'purchase')
),
session_timestamps AS (
    SELECT
        session_key,
        MIN(event_date) AS session_date,
        ANY_VALUE(device_category) AS device_category,
        ANY_VALUE(traffic_medium) AS traffic_medium,
        MIN(CASE WHEN event_name = 'view_item' THEN event_timestamp END) AS view_ts,
        MIN(CASE WHEN event_name = 'add_to_cart' THEN event_timestamp END) AS cart_ts,
        MIN(CASE WHEN event_name = 'begin_checkout' THEN event_timestamp END) AS checkout_ts,
        MIN(CASE WHEN event_name = 'purchase' THEN event_timestamp END) AS purchase_ts,
        SUM(purchase_revenue_usd) AS session_revenue_usd
    FROM raw_events
    WHERE session_key IS NOT NULL
    GROUP BY session_key
)
SELECT
    session_key,
    session_date,
    device_category,
    traffic_medium,
    session_revenue_usd,
    CASE WHEN view_ts IS NOT NULL THEN 1 ELSE 0 END AS step1_viewed,
    CASE WHEN view_ts IS NOT NULL AND cart_ts >= view_ts THEN 1 ELSE 0 END AS step2_carted,
    CASE WHEN view_ts IS NOT NULL AND cart_ts >= view_ts AND checkout_ts >= cart_ts THEN 1 ELSE 0 END AS step3_checkout,
    CASE WHEN view_ts IS NOT NULL AND cart_ts >= view_ts AND checkout_ts >= cart_ts AND purchase_ts >= checkout_ts THEN 1 ELSE 0 END AS step4_purchased
FROM session_timestamps
WHERE view_ts IS NOT NULL;
```

### 2. Step-by-Step Drop-Off
```sql
WITH funnel_counts AS (
    SELECT '1. View Product' AS stage, 1 AS stage_order, SUM(step1_viewed) AS sessions FROM `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions`
    UNION ALL
    SELECT '2. Add to Cart', 2, SUM(step2_carted) FROM `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions`
    UNION ALL
    SELECT '3. Begin Checkout', 3, SUM(step3_checkout) FROM `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions`
    UNION ALL
    SELECT '4. Purchase', 4, SUM(step4_purchased) FROM `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions`
)
SELECT
    stage,
    sessions,
    ROUND(SAFE_DIVIDE(sessions, FIRST_VALUE(sessions) OVER(ORDER BY stage_order)) * 100, 2) AS pct_of_top_of_funnel,
    ROUND(SAFE_DIVIDE(sessions, LAG(sessions) OVER(ORDER BY stage_order)) * 100, 2) AS step_conversion_pct,
    ROUND((1 - SAFE_DIVIDE(sessions, LAG(sessions) OVER(ORDER BY stage_order))) * 100, 2) AS step_dropoff_pct
FROM funnel_counts
ORDER BY stage_order;
```

### 3. Device Friction & AOV
```sql
WITH device_funnel AS (
    SELECT
        device_category,
        SUM(step1_viewed) AS views,
        SUM(step2_carted) AS carts,
        SUM(step3_checkout) AS checkouts,
        SUM(step4_purchased) AS purchases,
        ROUND(SUM(CASE WHEN step4_purchased = 1 THEN session_revenue_usd ELSE 0 END), 2) AS total_revenue
    FROM `data-analytics-portfolio-lsmp.portfolio_ecommerce.clean_funnel_sessions`
    GROUP BY device_category
)
SELECT
    device_category,
    views,
    ROUND(SAFE_DIVIDE(carts, views) * 100, 1) AS view_to_cart_pct,
    ROUND(SAFE_DIVIDE(checkouts, carts) * 100, 1) AS cart_to_checkout_pct,
    ROUND(SAFE_DIVIDE(purchases, checkouts) * 100, 1) AS checkout_to_purchase_pct,
    ROUND(SAFE_DIVIDE(purchases, views) * 100, 2) AS overall_cvr_pct,
    total_revenue,
    ROUND(SAFE_DIVIDE(total_revenue, purchases), 2) AS avg_order_value,
    ROUND(SAFE_DIVIDE(total_revenue, views), 2) AS revenue_per_session
FROM device_funnel
ORDER BY views DESC;
```

## Power BI DAX Measures
| Measure | DAX Formula | Purpose |
| :--- | :--- | :--- |
| `Product View Sessions` | `SUM(clean_funnel_sessions[step1_viewed])` | Top-of-funnel session count |
| `Overall Conversion Rate` | `DIVIDE(SUM(clean_funnel_sessions[step4_purchased]), SUM(clean_funnel_sessions[step1_viewed]), 0)` | Purchase share of product-view sessions |
| `Cart-to-Checkout Rate` | `DIVIDE(SUM(clean_funnel_sessions[step3_checkout]), SUM(clean_funnel_sessions[step2_carted]), 0)` | Cart retention into checkout |
| `Checkout-to-Purchase Rate` | `DIVIDE(SUM(clean_funnel_sessions[step4_purchased]), SUM(clean_funnel_sessions[step3_checkout]), 0)` | Checkout completion efficiency |
| `Realized Revenue` | `CALCULATE(SUM(clean_funnel_sessions[session_revenue_usd]), clean_funnel_sessions[step4_purchased] = 1)` | Revenue restricted to completed orders |
| `Avg Order Value (AOV)` | `DIVIDE([Realized Revenue], SUM(clean_funnel_sessions[step4_purchased]), 0)` | Average revenue per order |

## Recommendations
- Prioritize **cart-to-checkout friction** across all devices (upfront shipping costs, guest checkout, fewer steps) before pursuing a mobile-only redesign.
- Use targeted **bundle/cross-sell prompts** on mobile and tablet to lift AOV closer to desktop's **$73.12** benchmark.

## Repository Contents
- `ecommerce_funnel_dashboard.pbix` — Power BI Desktop report (Import mode)
- `dashboard-preview.png` — Static preview of the 3-band dashboard
- `README.md` — Documentation, SQL logic, DAX definitions, and findings
