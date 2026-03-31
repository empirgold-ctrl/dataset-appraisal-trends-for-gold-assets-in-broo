# Dataset Summary: King Gold & Pawn - Gold Asset Appraisal Trends (Brooklyn)

## Overview
This summary focuses on the "King Gold & Pawn Industry Dataset" available on data.world, specifically tailored for analyzing appraisal trends of gold assets within the Brooklyn borough. It provides data scientists with the necessary context and table/column information to formulate effective SQL queries for trend analysis, valuation insights, and performance monitoring related to gold appraisals.

## Focus Area: Gold Asset Appraisal Trends in Brooklyn
The primary objective is to investigate how gold asset appraisal values have trended over time in Brooklyn. This includes identifying patterns, shifts, and potential factors influencing these valuations, such as gold purity (karat), weight, and temporal dynamics.

## Key Tables & Columns for Analysis

### `appraisals` Table
*   `appraisal_id` (VARCHAR/INT): Unique identifier for each appraisal record.
*   `asset_id` (VARCHAR/INT): Foreign key linking to the `assets` table.
*   `store_id` (VARCHAR/INT): Foreign key linking to the `stores` table, crucial for location filtering.
*   `appraisal_date` (DATE/DATETIME): The date and time the appraisal was conducted. Essential for trend analysis.
*   `appraisal_value` (DECIMAL/FLOAT): The monetary value assigned during the appraisal.
*   `appraiser_id` (VARCHAR/INT): Identifier for the appraiser (optional for this specific analysis but useful).

### `assets` Table
*   `asset_id` (VARCHAR/INT): Unique identifier for each asset. Primary key.
*   `asset_type` (VARCHAR): General category of the asset (e.g., 'Jewelry', 'Coin', 'Bullion').
*   `material` (VARCHAR): Specific material composition (e.g., 'Gold', 'Silver', 'Platinum'). **Crucial for filtering gold assets.**
*   `karat` (INT): Purity of gold (e.g., 10, 14, 18, 24).
*   `weight_grams` (DECIMAL/FLOAT): Weight of the gold asset in grams.
*   `description` (TEXT): Detailed description of the asset.

### `stores` Table
*   `store_id` (VARCHAR/INT): Unique identifier for each store. Primary key.
*   `store_name` (VARCHAR): Name of the pawn shop location.
*   `address_street` (VARCHAR): Street address.
*   `address_city` (VARCHAR): City of the store.
*   `address_borough` (VARCHAR): **Crucial for filtering stores located in 'Brooklyn'.**
*   `address_state` (VARCHAR): State of the store.

## Potential Analyses & Questions

*   **Time-Series Analysis:** How have average gold appraisal values in Brooklyn changed month-over-month or year-over-year?
*   **Value Drivers:** What is the correlation between `karat`, `weight_grams`, and `appraisal_value` for gold assets?
*   **Seasonal Trends:** Are there specific periods (e.g., holidays, economic shifts) that show higher or lower gold appraisal activity/values?
*   **Geographic Variations:** Do appraisal values differ significantly between King Gold & Pawn stores within Brooklyn?
*   **Purity vs. Value:** How do appraisals for 10K gold compare to 14K, 18K, or 24K gold over time?

## Considerations & Limitations

*   **Market Price Integration:** This dataset does not inherently include external gold market prices. Joining with external market data would significantly enhance trend analysis.
*   **Appraiser Consistency:** While `appraiser_id` is present, assessing appraiser-specific biases or consistency requires deeper analysis not directly covered by appraisal trends alone.
*   **Data Granularity:** Confirm the frequency of `appraisal_date` (e.g., daily, hourly) for precise trend analysis.
*   **Missing Values:** Be prepared to handle potential NULLs in `karat`, `weight_grams`, or `appraisal_value`.

## Example SQL Snippets

### 1. Average Monthly Gold Appraisal Value in Brooklyn
```sql
SELECT
    DATE_TRUNC('month', a.appraisal_date) AS appraisal_month,
    AVG(a.appraisal_value) AS average_gold_appraisal_value
FROM
    appraisals AS a
JOIN
    assets AS ast ON a.asset_id = ast.asset_id
JOIN
    stores AS s ON a.store_id = s.store_id
WHERE
    ast.material = 'Gold' AND s.address_borough = 'Brooklyn'
GROUP BY
    appraisal_month
ORDER BY
    appraisal_month;
```

### 2. Gold Appraisal Value by Karat and Weight Quartile in Brooklyn
```sql
SELECT
    ast.karat,
    NTILE(4) OVER (ORDER BY ast.weight_grams) AS weight_quartile,
    AVG(a.appraisal_value) AS average_appraisal_value,
    COUNT(a.appraisal_id) AS number_of_appraisals
FROM
    appraisals AS a
JOIN
    assets AS ast ON a.asset_id = ast.asset_id
JOIN
    stores AS s ON a.store_id = s.store_id
WHERE
    ast.material = 'Gold' AND s.address_borough = 'Brooklyn' AND ast.karat IS NOT NULL AND ast.weight_grams IS NOT NULL
GROUP BY
    ast.karat, weight_quartile
ORDER BY
    ast.karat, weight_quartile;
```