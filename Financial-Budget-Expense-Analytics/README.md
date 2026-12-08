# Financial Budget & Expense Analytics Dashboard (Power BI)

An interactive Power BI dashboard designed to track personal/business financial performance across multiple years (2028–2030), analyzing planned budgets, actual expenses, cash inflows, financial allocation, and goal progress.

![Dashboard Preview](dashboard.png)

## Project Overview
This project transforms raw financial data across six relational tables (`Annual_Summary`, `Budget`, `Costs`, `Goals`, `Monthly_Flow`, and `Structure`) into a unified executive dashboard. It enables dynamic filtering by year and month to monitor cash flow health, budget utilization, and expense breakdowns.

## Key Performance Indicators (KPIs)
* **Current Balance:** Tracks the net available balance dynamically for the selected year.
* **Total Inflow:** Displays total incoming funds for the active period.
* **Actual Change:** Measures net financial change year-over-year.
* **Overall Goal (%):** Monitors progress toward defined financial targets.
* **Budget Load (%):** Tracks overall budget utilization against planned limits.

## Dashboard Visuals & Insights
* **Budget Utilization & Overview:** Gauge and donut visuals highlighting total budget consumption (45% load) across Goals, Needs, Debts, and Savings.
* **Cost & Inflow Trends:** Monthly line and column charts comparing cost patterns and cash inflows throughout the year.
* **Annual Plans vs. Actuals:** Multi-year comparison (2028–2030) of planned budgets, actual costs, and inflows.
* **Costs Breakdown:** Treemap categorizing major expense areas (Housing, Food, Transport, Gym, Shopping, and Other).
* **Financial Allocation & Summary:** Structural breakdown of funds (Checking, Investments, Savings, Digital Cash, Rewards) alongside a detailed annual summary table.

## Tools & Techniques Used
* **Tool:** Microsoft Power BI Desktop
* **Data Modeling:** Star-schema relationships linking dimension and fact tables
* **DAX Measures:** Dynamic, filter-context-aware calculations (`CALCULATE`, `MAX`, `DIVIDE`, `VAR`) for KPIs and summary metrics
* **UI/UX Design:** Custom dark-blue theme with high-contrast typography and interactive slicers (`Month`, `Year`)

## How to Use
1. Download the `Financial_Budget_Expense_Analytics.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the **Select Year** and **Select Month** slicers on the left panel to filter all visuals dynamically.
