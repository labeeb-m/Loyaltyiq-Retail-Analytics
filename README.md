# LoyaltyIQ: Retail Customer & Loyalty Analytics

**An end-to-end retail analytics case study using Databricks SQL, Python, and AI-assisted business intelligence.**

> **Project status:** Core customer and campaign analysis completed. The executive dashboard has an initial draft in Databricks; dashboard QA, Genie evaluation, and final recommendations are still in progress.

## Overview

LoyaltyIQ investigates how a retailer can use transaction, product, household, campaign, and coupon data to decide where to focus its next customer loyalty initiative.

The project analyzes household purchasing behavior over time, identifies customers with declining engagement, compares product-category preferences across customer segments, and examines historical campaign participation and coupon redemption. The aim is to turn raw retail data into validated, decision-ready insights for customer success and retail stakeholders.

**Primary business question:**

> Where should the retailer focus its next loyalty initiative to protect valuable customer relationships and improve engagement?

The analysis is based on the public **dunnhumby The Complete Journey** dataset. It is an independent portfolio project and is not affiliated with dunnhumby or PAR Technology. No PAR customer data is used.

## Business objectives

- Measure household sales contribution, shopping frequency, basket value, and purchase recency.
- Compare customer activity across two equal 90-day periods.
- Identify potentially lapsed and declining-active households using observed purchase behavior.
- Compare product-category preferences across customer segments.
- Evaluate historical campaign participation and coupon redemption patterns.
- Prepare an executive reporting layer that supports customer-facing dashboards and recommendations.
- Explore AI-assisted analytics while independently validating generated queries and findings.

## Dataset

**Source:** [dunnhumby – The Complete Journey](https://www.dunnhumby.com/source-files/)

The working transaction dataset contains:

| Attribute | Observed value |
|---|---:|
| Transaction line records | 2,595,732 |
| Households | 2,500 |
| Distinct shopping baskets | 276,484 |
| Distinct products appearing in transactions | 92,339 |
| Observation window | Day 1–711 |
| Recorded sales value | $8,057,463.08 |
| Average sales value per basket | $29.14 |

The project uses transaction, product, household demographic, campaign description, campaign participation, coupon, and coupon redemption data.

The source files are not included in this repository. Obtain them from the official source and follow the dataset's applicable terms. Upload the files to a Databricks volume for analysis. **Do not open and re-save the large transaction CSV in Excel**, because worksheet row limits can truncate large files.

## Technology

- **Databricks** — cloud analytics workspace and SQL execution environment
- **SQL** — data validation, transformations, household-level analysis, segmentation, and reporting tables
- **Python / Pandas / PySpark** — data loading and preparation in Databricks
- **Delta tables** — persisted analytical tables in the Databricks environment
- **Databricks AI/BI** — initial executive dashboard authoring with Genie assistance
- **GitHub** — source control and project documentation

## Analytical approach

### 1. Data ingestion and validation

The source CSV files were uploaded to Databricks and made available as tables. Validation included row counts, date ranges, distinct household and product counts, duplicate product-key checks, and transaction-to-product matching.

Key validation results:

- The transaction table contains 2,595,732 rows and 2,500 households.
- The product dimension contains 92,353 rows with unique `PRODUCT_ID` values.
- All 92,339 distinct products found in transactions matched to a product record.
- No duplicate `PRODUCT_ID` values were found in the product table.
- The product dimension contains some missing department and commodity descriptions; these are treated as unclassified rather than dropping the associated transactions.

### 2. Household purchasing profile

Transaction line items were aggregated into shopping baskets using `household_key` and `BASKET_ID`, then into household-level metrics. The profile includes:

- Total recorded sales value
- Number of shopping trips (distinct baskets)
- Number of active shopping days
- Average basket value
- First and last observed purchase day
- Days since the last observed purchase
- Average and median gaps between distinct shopping days
- Normalized sales and shopping trips per 30 observed days

A **basket** represents one shopping occasion identified by `BASKET_ID`. A household can have multiple baskets on one calendar/observation day; therefore, basket count and active shopping-day count are treated as different measures.

### 3. Customer engagement and segmentation

Two equal-length windows were compared:

- **Previous period:** Days 532–621
- **Most recent period:** Days 622–711

Households with at least three active shopping days in the previous period were included in the primary segment analysis. This leaves 2,038 eligible households. The remaining 462 households are retained as **Insufficient baseline** rather than being forced into a behavioral segment.

The eligible households are classified as:

| Segment | Rule |
|---|---|
| **Lapsed** | At least three prior-period active days and zero active shopping days in the most recent period |
| **Declining - Active** | At least three prior-period active days; still active recently, but with fewer active days than in the previous period |
| **Stable / Growing** | At least three prior-period active days and no decrease in active shopping days |
| **Insufficient baseline** | Does not meet the minimum prior-period activity requirement |

These are descriptive labels based on observed transactions, not confirmed customer lifecycle statuses. A household with no recorded purchase in the latest period may have purchased elsewhere or outside the observation window; the data cannot establish true churn.

### 4. Product-category preferences

Transaction records were joined to the product dimension through `PRODUCT_ID`. Product preferences were compared across customer segments using:

- Household penetration: percentage of households in a segment that purchased a category during the previous period.
- Segment sales share: category sales as a percentage of the segment's sales during the previous period.

These measures answer different questions. Penetration measures how widely a category was purchased; sales share measures how much the category contributed to the segment's recorded sales.

### 5. Campaign and coupon analysis

Campaign descriptions, household campaign assignments, coupon-to-product mappings, and coupon redemptions were joined to examine historical campaign behavior.

Validation confirmed:

- 30 campaigns and 7,208 household-campaign assignments.
- 1,584 distinct households were reached by at least one campaign.
- 2,318 coupon redemption records across 434 distinct redeeming households.
- All recorded redemptions matched a household campaign assignment and a coupon-campaign mapping.
- All 2,318 redemptions occurred within the corresponding campaign's recorded active dates.

Campaign redemption rates are descriptive. Differences between campaign types or customer segments should not be interpreted as causal campaign impact because assignment, audience composition, campaign design, and customer behavior may differ.

## Selected findings

The current analysis produced the following results:

| Finding | Result |
|---|---:|
| Declining - Active households | 1,026 (50.34% of eligible households) |
| Stable / Growing households | 961 (47.15% of eligible households) |
| Lapsed households | 51 (2.50% of eligible households) |
| Declining - Active share of historical recorded sales | 50.45% ($4,064,627.96) |
| Stable / Growing share of historical recorded sales | 43.98% ($3,543,328.03) |
| Declining - Active aggregate sales change, recent vs. previous 90 days | -19.11% |
| Declining - Active aggregate active-day change | -28.56% |
| Stable / Growing aggregate sales change | +33.57% |
| Stable / Growing aggregate active-day change | +29.31% |
| Overall eligible-cohort aggregate sales change | +2.33% |
| Overall eligible-cohort aggregate active-day change | -5.03% |

**Preliminary business implication:** The Declining - Active segment merits attention because it represents a large share of historical recorded sales while showing lower aggregate sales and shopping activity in the most recent comparison period. A targeted retention test for higher-value households in this segment is a reasonable next hypothesis to investigate. A smaller win-back test could be considered for selected previously valuable lapsed households.

This is a prioritization hypothesis, not a claim that a particular campaign or offer will cause customers to return. Product preferences and historical coupon redemption can inform test design, but an appropriately designed experiment or comparison group would be needed to estimate incremental impact.

## Repository structure

```text
loyaltyiq-retail-analytics/
├── README.md
├── notebooks/
│   └── LoyaltyIQ Retail Analysis.ipynb
├── sql/
│   └── (reusable SQL scripts; being organized)
├── docs/
│   └── (metric definitions and methodology; in progress)
└── .gitignore
```

The Databricks notebook contains the working analysis. The `sql/` and `docs/` folders are being organized into reusable scripts and supporting documentation. The dashboard is currently maintained in the Databricks workspace and is not included in this repository yet.

## Reproducing the analysis

1. Obtain **The Complete Journey** files from the [official dunnhumby source page](https://www.dunnhumby.com/source-files/).
2. Upload the original CSV files to a Databricks Unity Catalog volume. Keep the original files intact; do not re-save large CSVs through Excel.
3. Load the source files into Databricks tables. The analysis notebook currently uses the `workspace.default` catalog/schema paths; update these references to match your workspace if necessary.
4. Run the notebook cells in order to inspect the source data, create household-level summaries, build customer segments, analyze product and campaign behavior, and create reporting tables.
5. Review the definitions and limitations below before using the findings in a business presentation.

The notebook and SQL rely on the source dataset's table and column names. Compute availability and Databricks Free Edition limits may affect execution in other workspaces.

## Important definitions and limitations

- **Recorded sales value is not profit.** The analysis does not calculate gross margin, campaign cost, or incremental profit.
- **Purchase inactivity is inferred.** The dataset does not provide a definitive active/churned customer flag or purchases made at competing retailers.
- **Observed tenure is not customer tenure.** The first recorded purchase in the dataset is not necessarily the household's true enrollment date.
- **The 90-day comparison is observational.** A decline between periods does not, by itself, establish why customer behavior changed.
- **The final trend bucket is partial.** The 30-day trend table's final period covers Days 691–711 (21 days), so its raw total should not be directly compared with full 30-day periods.
- **Campaign redemption is not causal lift.** Redemption indicates recorded coupon use, not incremental spending attributable to a campaign.
- **Campaign and segment sample sizes differ.** In particular, the lapsed segment is small; its campaign and category comparisons should be interpreted cautiously.
- **Quantity is highly skewed.** The transaction quantity field contains extreme values and was not used as a primary customer-segmentation measure.
- **The dataset is a grocery retail proxy.** It is useful for practicing retail customer and loyalty analytics, but it is not PAR customer data and does not represent every convenience-store or fuel-retail use case.

## Current status and next steps

- [x] Acquire and inspect the retail dataset
- [x] Validate transaction and product data
- [x] Build household purchasing and engagement profiles
- [x] Create descriptive customer segments
- [x] Analyze category preferences and campaign redemptions
- [x] Create executive and segment reporting tables
- [ ] Complete visual QA of the Databricks AI/BI executive dashboard
- [ ] Build and evaluate a Genie benchmark using independently verified SQL answers
- [ ] Complete customer-facing dashboard pages and an executive presentation
- [ ] Refine the final loyalty initiative recommendation

## Disclaimer

LoyaltyIQ is an independent educational and portfolio project built using publicly available learning data. It is not affiliated with, endorsed by, or based on confidential information from dunnhumby, PAR Technology, or any retailer. Findings are descriptive analyses of the dataset and should not be treated as operational recommendations without further validation.
