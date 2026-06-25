# Retail Executive Performance Dashboard

## Business Problem Summary

The retail leadership team requires an executive dashboard to monitor overall business performance and support data-driven decision-making. The objective is to analyze sales trends, profitability, regional performance, customer segments, shipping efficiency, discount impact, and return patterns. The dashboard is designed to help leadership identify growth opportunities, operational risks, and areas requiring strategic attention.

---

# Dataset Description

The analysis is based on the provided retail sales dataset:

**File Name:** `dashboard_sales_data.xlsx`

The dataset contains transactional retail sales information including:

- Order Date
- Sales
- Profit
- Discount
- Region
- State
- Customer Segment
- Category
- Sub-Category
- Ship Mode
- Delivery Days
- Return Flag
- Customer Rating
- Campaign Channel

The dataset contains approximately 4,200 records and is used to evaluate business performance across multiple dimensions.

---

# Tableau Workbook Description

**Workbook File:** `executive_dashboard.twbx`

The Tableau workbook contains:

- KPI Summary Cards
- Sales Trend Analysis
- Regional Performance Analysis
- Category Profitability Analysis
- Customer Segment Analysis
- Shipping Performance Analysis
- Discount Impact Analysis
- Return Risk Analysis

The dashboard is designed for executive-level users and supports interactive exploration through filters and dashboard actions.

---

# Calculated Fields Created

The following calculated fields were created in Tableau:

## 1. Profit Margin

```text
Profit / Sales
```

Purpose:
Measures profitability generated from each sales dollar.

---

## 2. Cost

```text
Sales - Profit
```

Purpose:
Estimates product and operational cost associated with sales.

---

## 3. Average Order Value

```text
Sales / COUNT([Order ID])
```

Purpose:
Measures average revenue generated per order.

---

## 4. Return Rate

```text
SUM([Return Flag]) / COUNT([Order ID])
```

Purpose:
Measures the percentage of orders that were returned.

---

## 5. Shipping Delay Bucket

```text
IF [Delivery Days] <= 1 THEN "Fast"
ELSEIF [Delivery Days] <= 3 THEN "Normal"
ELSE "Delayed"
END
```

Purpose:
Categorizes delivery performance into meaningful groups.

---

# Dashboard Components

The executive dashboard includes the following components:

## KPI Cards

- Total Sales
- Total Profit
- Profit Margin

## Visualizations

### Sales Trend View
Monthly sales performance over time.

### Regional Sales & Profit Performance
Comparison of regional business performance.

### Profit by Category
Analysis of profitable product categories and sub-categories.

### Customer Segment Analysis
Comparison of sales performance across customer segments.

### Ship Mode vs Average Delivery Days
Evaluation of shipping efficiency.

### Discount vs Profit Analysis
Relationship between discounting and profitability.

### Return Risk by Category
Identification of categories with high return rates.

---

# Filters and Interactions Used

The dashboard includes interactive filters that allow users to dynamically explore the data.

## Filters

- Region
- Category
- Customer Segment

## Dashboard Interaction

Filters are applied across all worksheets using the same data source.

Users can:

- Analyze individual regions
- Explore specific categories
- Compare customer segments
- Investigate performance drivers

This enables interactive business analysis without creating separate dashboards.

---

# Key Business Insights

## Insight 1
The business generated total sales of approximately **217M**, indicating strong overall market performance.

## Insight 2
Monthly sales remained relatively stable throughout the year with moderate fluctuations.

## Insight 3
The South region generated the highest sales contribution among all regions.

## Insight 4
Technology-related products generated the highest profits.

## Insight 5
The Home Office customer segment contributed the highest sales.

## Insight 6
Higher discount levels are associated with lower profitability.

## Insight 7
Standard Class shipping has the longest average delivery time.

## Insight 8
Furniture products have the highest return rate and represent the greatest return risk.

---

# Dashboard Story Summary

The dashboard reveals a business with strong sales performance and healthy profitability. Technology products, the South region, and the Home Office segment are key drivers of business success.

However, the analysis highlights several improvement opportunities:

- Optimize discount strategies to protect profit margins.
- Improve Standard Class shipping performance.
- Reduce Furniture return rates.
- Expand successful regional strategies into lower-performing regions.

By addressing these areas, leadership can improve profitability while maintaining revenue growth.

---

# Assumptions and Limitations

## Assumptions

- Return Flag values are correctly recorded.
- Delivery Days accurately represent shipping performance.
- Profit values reflect actual business profitability.
- All records are complete and reliable.

## Limitations

- Dashboard focuses on historical performance only.
- No predictive forecasting is included.
- Customer-level behavior analysis is outside the scope of this dashboard.
- External factors such as economic conditions and competitor actions are not considered.

---

# Screenshots Included

The repository contains the following screenshots:

## 1. Full Dashboard

```text
screenshots/full_dashboard.png
```

Displays the complete executive dashboard.

---

## 2. Sales Trend View

```text
screenshots/sales_trend_view.png
```

Shows monthly sales performance.

---

## 3. Regional Performance View

```text
screenshots/regional_performance_view.png
```

Shows sales and profit comparison across regions.

---

## 4. Category Profitability View

```text
screenshots/category_profitability_view.png
```
Shows profitability by category and sub-category.

---

## 5. Filter Interaction View

```text
screenshots/filter_interaction_view.png
```
Demonstrates dashboard interactivity using filters.

---

# Conclusion

The Retail Executive Performance Dashboard provides leadership with a comprehensive view of sales, profitability, customer behavior, operational efficiency, and return risk. The dashboard supports strategic decision-making by transforming transactional data into actionable business insights through interactive visual analytics.