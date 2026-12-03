# Superstore Profit Analysis (Excel)

**Business question:** Where is Superstore losing money, and what should change?

**Audience:** A regional sales manager who needs to decide where to adjust discounts and pricing.

![Dashboard](Superstore_Dashboard.png)

## Dataset

- Superstore sample sales data: 9,994 order lines, January 2014 to December 2017.
- Key fields: Order Date, Region, Segment, Category, Sub-Category, Sales, Quantity, Discount, Profit.
- This is a sample dataset for learning. It is not data from a real company.

## What I did

1. **Prepared the data.** Converted the data to an Excel Table, checked that Sales, Profit and dates were stored as numbers and real dates, and added helper columns for Year and Discount Band (None, 1-20%, 21-40%, Over 40%).
2. **Built PivotTables** for profit by year, region, category, sub-category and discount band.
3. **Built the charts** from the PivotTables, with consistent colors, dollar labels and orange highlighting for negative values.
4. **Created KPIs:** total sales, total profit, profit margin and loss-making order lines (profit below $0).
5. **Added slicers** for Region and Year so the dashboard can be filtered.
6. **Wrote findings and recommendations** based on the numbers.

## Key numbers

| Metric | Value |
|---|---|
| Total sales | $2,297,201 |
| Total profit | $286,397 |
| Profit margin | 12.5% |
| Loss-making order lines | 1,871 |

## Findings

1. **Discounts above 20% lose money:** -$35,817 for 21-40% discounts and -$99,559 for discounts over 40%, while orders with no discount earned $320,988.
2. **Furniture is the weakest category,** earning only $18,451 in profit (about a 2.5% margin). Tables (-$17,725) and Bookcases (-$3,473) lose money.
3. **Profit grew every year,** from $49,544 in 2014 to $93,439 in 2017.

## Recommendations

1. Cap discounts at 20% unless a manager approves, starting with Furniture and Tables.
2. Review pricing and costs on Tables, Bookcases and Supplies, which lose money overall.

## Limitations

- Sample data, so the results illustrate the method and are not conclusions about a real business.
- The data does not include costs beyond what is in the Profit column, or the reasons customers received discounts.

## Files

- `Superstore_Project.xlsx`: the workbook with the data, PivotTables and Dashboard sheet
- `Superstore_Dash.pdf`: one-page PDF of the dashboard
- `Superstore_Dashboard.png`: dashboard screenshot

## Tools

Excel (Tables, PivotTables, PivotCharts, slicers, formulas such as SUMIFS, COUNTIF and IF)

## Next steps

- Rebuild the dashboard in Power BI.
- Reproduce the key numbers with SQL queries (GROUP BY) to confirm they match.
- Analyze the data in Python (pandas) as a third check.

## About me

Basit O Aroworowon | https://www.linkedin.com/in/basit-aroworowon-43555126b/ | baroworowon@gmail.com
