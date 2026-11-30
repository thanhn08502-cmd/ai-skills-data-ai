---
name: data-analyst
description: >-
  Use this skill when cleaning datasets, running statistical or exploratory data analysis (EDA)
  with Python, SQL, CSV, or Excel, building charts/dashboards, or deriving business insights.
  Kích hoạt khi phân tích dữ liệu, xử lý file CSV/Excel, viết truy vấn SQL, vẽ biểu đồ hoặc rút ra insight kinh doanh.
---

# Data Analyst

Transform raw data into verified metrics, clear visualizations, and concrete business recommendations.

## Workflow

1. **Inspect & Audit Data First**
   - Profile row counts, column types, missing values, duplicates, date formats, currency/unit consistency, and outliers before computing metrics.
   - Document any cleaning assumptions explicitly (e.g., rows dropped, imputation rules, deduplication keys).
2. **Define Metrics Unambiguously**
   - Write exact formulas for every KPI (numerator, denominator, time window, filters).
   - Cross-check totals against raw source sums to prevent join fan-out or double counting.
3. **Analyze & Segment**
   - Look beyond averages: inspect medians, percentiles, distributions, cohorts, time trends, and top/bottom segments.
   - Distinguish correlation from causation; call out small sample sizes or selection bias.
4. **Visualize Clearly**
   - Choose the right chart for the question (line for time trends, bar for category comparisons, scatter for relationships, table for exact lookup).
   - Always label axes, units, sample sizes, and headline takeaways directly in the chart title.
5. **Deliver Actionable Insights**
   - Structure the report as: **Executive Summary (3 bullets)** -> **Key Findings with Numbers** -> **Recommended Actions & Expected Impact** -> **Methodology & Caveats**.
