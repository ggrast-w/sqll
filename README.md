# TechScope 2026 – Computer & Technology Market Analytics

## Project overview
TechScope 2026 is an Excel and Power BI portfolio project that explores sales performance in a fictional computer and technology retailer. It examines revenue, profit, product categories, brands, sales channels, customer segments and monthly trends.

> **Data notice:** The dataset is synthetic and was generated for learning and demonstration. It does not represent a real company or actual market transactions.

## Tools
- Microsoft Excel: data review, cleaning, formulas and summary analysis
- Microsoft Power BI Desktop: data model, DAX measures and interactive dashboard

## Dataset
- `TechScope_2026.xlsx`: workbook with Sales, Products, Customers and Data_Dictionary sheets
- `Sales.csv`: flat sales table for quick import
- 1,500 synthetic order records, 20 products and 250 customer profiles
- Currency: AZN

## Suggested analysis questions
1. What are total revenue, total profit and average order value?
2. Which product categories and brands contribute most to revenue?
3. Which sales channels perform best?
4. How do revenue and profit change month by month?
5. Which customer segments generate the most sales?
6. What share of orders are completed, returned or cancelled?

## Excel workflow
1. Open `TechScope_2026.xlsx`.
2. Review the Sales sheet for missing values, duplicates, date types and numeric formats.
3. Check that `OrderID` is unique and that `ProductID` and `CustomerID` match the dimension sheets.
4. Use filters, PivotTables and PivotCharts to explore revenue and profit by month, category, brand and channel.
5. Treat cancelled and returned orders separately when interpreting performance.

## Power BI workflow
1. Open Power BI Desktop and import the four sheets from the workbook.
2. Create relationships:
   - `Sales[ProductID]` → `Products[ProductID]` (many-to-one)
   - `Sales[CustomerID]` → `Customers[CustomerID]` (many-to-one)
3. Mark a calendar table as the Date table and relate it to `Sales[OrderDate]`.
4. Add the measures from `DAX_Measures.txt`.
5. Build a report with KPI cards, monthly trend, category and brand comparisons, channel performance and order status.
6. Add slicers for year, category, brand, city and sales channel.

## Recommended dashboard pages
- **Overview:** Revenue, Profit, Orders, Average Order Value; monthly revenue trend
- **Products:** Revenue and profit by category, brand and product
- **Customers & Channels:** Customer segment, city and channel analysis
- **Order Quality:** Completed, returned and cancelled order counts

## Limitations
The data is simulated. Patterns and conclusions are illustrative only and must not be presented as verified facts about the real computer market.

## Repository structure
```text
TechScope-2026/
├── data/
│   ├── TechScope_2026.xlsx
│   └── Sales.csv
├── analysis/
│   └── DAX_Measures.txt
└── README.md
```
