# E-Commerce Sales Analysis 
## Business Problem
E-commerce teams often track top-line revenue and traffic separately, making it hard to see which markets, product categories, acquisition channels, and user segments actually drive profitable growth. Without auditing session-to-order data and validating differences statistically, decisions about marketing budgets, catalog focus, and retention (such as email verification or newsletter opt-outs) risk relying on noise or intuition.

## Objectives
- **Audit & Prepare Data:** Validate multi-table BigQuery joins, check uniqueness and missing values, and build an analysis-ready dataset across 349,545 sessions and 33,538 priced orders (2020-11-01 to 2021-01-31).
- **Map Revenue & Acquisition Drivers:** Break down revenue and order volume by country, continent, product category, device, and traffic channel.
- **Evaluate User Engagement:** Measure how account registration, email verification, and unsubscription rates relate to purchasing behavior.
- **Capture Seasonality:** Identify monthly trends and day-of-week peaks to inform campaign timing and inventory planning.
- **Test Hypotheses Rigorously:** Apply correlation analysis, non-parametric tests (Mann-Whitney U, Kruskal-Wallis), and two-proportion Z-tests to separate real effects from random variation.
- **Deliver Actionable Reporting:** Publish an interactive Tableau Public dashboard alongside reproducible SQL and Python notebooks.

## Dataset Audit & Overview
- **Orders & Pricing:** 33,538 non-null orders, with 316,007 missing values (~9.6% order coverage) and price ranging from 3.0 to 9,585.0.
- **Accounts & Engagement:** 27,945 non-null account_id, is_verified, and is_unsubscribed records (321,600 missing values; ~8.0% authenticated coverage).
- **Geography & Locale:** 6 continents, 108 countries, and 114,266 missing language values (sample locales include en-us, ko, zh, en-gb, es-es, en, en-ca, fr, de).
- **Traffic & Tech Dimensions:** Complete coverage across device, browser (Safari, Chrome, Android Webview, <Other>, Edge, Firefox), mobile_model_name, operating_system (Web, <Other>, Macintosh, iOS, Windows, Android), channel (Undefined, Paid Search, Direct, Organic Search, Social Search), medium, and name.

## Revenue & Traffic Breakdown
- **Geography (Orders & Revenue):** United States dominates both volume (~14.7K orders) and revenue (~14.0M), followed by India, Canada, United Kingdom, and France. At the continent level, Americas leads (~18.5K orders, ~17.7M), ahead of Asia (~8.0K orders, ~7.6M) and Europe (~6.2K orders, ~5.9M).
  - ![Top Countries and Continents by Total Orders](images/top_by_orders.png)
  - ![Top Countries and Continents by Total Price](images/top_by_total_price.png)
- **Product Categories:** Revenue is heavily concentrated in furniture staples, led by Sofas & armchairs (~8.4M), Chairs (~6.2M), and Beds (~4.9M), followed by Bookcases & shelving units (~3.7M) and Cabinets & cupboards (~2.4M).
  - ![Top Categories by Total Price](images/top_categories_by_total_price.png)
- **Devices, Acquisition Channels & Mobile Models:** desktop generates 59.0% of revenue, mobile accounts for 38.7%, and tablet contributes 2.3%. Organic Search (35.8%), Paid Search (26.6%), and Direct (23.4%) drive the majority of revenue, with smaller shares from Social Search (7.9%) and Undefined (6.3%). Within mobile_model_name (caveat: browser/OS labels are mixed into the source field), the top shares are Chrome (29.5%), <Other> (21.7%), Safari (21.5%), iPhone (21.3%), and ChromeBook (6.1%).
<p align="center">
  <img src="images/devices_channel_profit.png" width="660" alt="Devices and Channels Profit Share">
</p>

<p align="center">
  <img src="images/mobile_model_profit.png" width="260" alt="Mobile Model Profit Share">
</p>

## User Engagement & Registration Impact
- **Email Verification:** 71.7% of accounts have confirmed emails (Not Confirmed: 28.3%).
- **Newsletter Retention:** 83.1% remain subscribed (Unsubscribed: 16.9%).
- **Revenue by Registration Status:** Unregistered/guest sessions generate 91.9% of revenue, while registered accounts contribute 8.1% (consistent with the small share of authenticated account_id records in the dataset).

<p align="center">
  <img src="images/confirmed_unsubscribed_registered.png" width="760" alt="Confirmed Emails, Unsubscribed, and Registered vs Not Registered Profit">
</p>

## Seasonality & Day-of-Week Trends
- **By Category:** Average revenue stays strongest on weekdays and drops noticeably over the weekend. Sofas & armchairs leads every day (peaking near ~116K on Tuesday before easing to ~70K on weekends), followed by Chairs (~81K peak on Tuesday) and Beds (~67K peak on Wednesday), while Bookcases & shelving units and Cabinets & cupboards follow flatter, lower trajectories.
- **By Country:** United States dominates daily average revenue across the entire week (peaking near ~188K on Wednesday and declining to ~105K–110K on weekends), whereas India, Canada, United Kingdom, and France remain much lower and comparatively steady with mild weekend dips.

<p align="center">
  <img src="images/day_of_week_category.png" width="760" alt="Average Revenue by Day of Week across Top Categories">
</p>

<p align="center">
  <img src="images/day_of_week_country.png" width="760" alt="Average Revenue by Day of Week across Top Countries">
</p>

## Correlation & Statistical Validation
- **Session Volume vs. Revenue:** Daily total sales show a strong positive linear relationship with session count (Pearson r = 0.7911, p = 6.4835e-21, statistically significant at p < 0.05).
- **Scatter & Anomaly Note:** The regression trend climbs smoothly from ~200K at ~2,100 sessions to ~700K at ~7,200 sessions, with a few zero-revenue outlier days visible along the bottom axis that warrant a data-quality check.

<p align="center">
  <img src="images/relation_sales_sessions.png" width="760" alt="Total Sales vs Session Count Correlation">
</p>

## Statistical Analysis & Hypothesis Testing Results
- **Cross-Segment Daily Sales Correlations:** Correlation matrices and heatmaps were evaluated across top continents, traffic channels, top 5 product categories, and top mobile models to check co-movement in daily revenue.
- **Registered vs. Unregistered Daily Sales:** Distributions deviate from normality, and the Mann-Whitney U test confirms statistically significant differences in daily sales between registered and unregistered users (with marked differences in both scale and distribution shape).
- **Daily Session Counts by Channel:** The Kruskal-Wallis test confirms statistically significant differences in daily session volumes across the five traffic channels, with search and direct traffic operating at much higher levels than Social Search and Undefined.
- **Organic Traffic Share: Europe vs. Americas:** The two-proportion Z-test shows no statistically significant difference in the share of organic search sessions between Europe and the Americas, with both regions clustering in comparable ranges.

## Interactive Tableau Dashboard
An interactive executive dashboard consolidates the core KPIs, regional and category breakdowns, weekly seasonality, and traffic-to-revenue correlation in one view: [View Dashboard on Tableau Public](https://public.tableau.com/views/pr2_17946833225180/Dashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link).

<p align="center">
  <img src="images/tableu_dashboard.png" width="760" alt="Interactive Tableau E-Commerce Dashboard">
</p>

## Conclusion & Recommendations
- **Concentration Risk:** Revenue and order volume are heavily anchored in the Americas (especially the United States) and core furniture staples (Sofas & armchairs, Chairs, Beds). Expanding secondary markets and cross-selling lower-tier categories can reduce dependency on a single region and assortment.
- **Traffic Drives Revenue:** Daily session volume strongly correlates with total sales, making acquisition efficiency a primary lever for growth, especially across Organic Search, Paid Search, and Direct on desktop and mobile.
- **Timing & Promotions:** Demand peaks in December and mid-week (Tuesday-Wednesday) before dropping on weekends. Aligning campaigns, budget shifts, and merchandising pushes with mid-week peaks, while testing weekend retention offers, fits the observed seasonality.
- **Segmentation & Data Hygiene:** Differences in daily revenue by registration status and session counts by channel are statistically significant, whereas organic traffic share between Europe and the Americas is comparable (allowing shared SEO playbooks). Standardizing tracking fields and auditing zero-revenue outlier days will improve future reporting.
