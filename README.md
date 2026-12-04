# Capstone 2: Emporium Sales Territory Analysis

Sales Performance analysis project using Python, pandas, and Matplotlib in a Jupyter Notebook.

## Sales Territory

**State:** Florida & Texas

## Project Overview

The purpose of this project was to analyze sales for the Emporium stores in the Florida and Texas territory from January 2022 through December 2025. Using Python and pandas, I merged the sales, store, product, category, and rewards customer tables, then examined monthly revenue trends, ranked all 22 stores, found the top rewards customers in each state, and compared how each product category performed. I created Matplotlib charts to show the key trends and used my findings to write a budget recommendation for next quarter. The goal of this project is to give a clearer understanding of how the Florida and Texas stores are performing and where Emporium should invest next.

## Files

- `Ahmed_sales_analysis.ipynb`: the full analysis (Questions 1 to 6, 3 charts, key findings and conclusions)
- `Ahmed_Capstone2_Presentation.pptx`: the 5-minute presentation
- Emporium's Myspace Help: https://drive.google.com/file/d/14GttmDVvquAYzQYCT-L-VcfCuhrweYyH/view?usp=sharing
## Video Presentation

Watch the 10-minute video: https://drive.google.com/file/d/1IcO3kPtFpoKI_UVpXPZw91GWLMmljKay/view?usp=sharing

## Analysis Questions & Key Findings

**Question 1: Data Preparation**
I merged the sales and store data on Store ID and filtered to Florida and Texas. The territory has 22 stores, 11 in each state, and total revenue was 7,348,037.56 dollars from 2022 to 2025.

**Question 2: Monthly Revenue Analysis**
Revenue grew in both states over the four years. The highest month was Florida in October 2025 (188,215.96 dollars), and the lowest was Texas in January 2022 (40,857.20 dollars). October 2025 was also Texas's best month.

**Question 3: Store Performance**
Store 905 in Beaumont, Texas ranked first with 637,818.90 dollars in revenue, followed by Miami, Florida (Store 724) and Tallahassee, Florida (Store 728). Store 907 in Dallas, Texas ranked last with 54,444.05 dollars, because it has no sales after November 30, 2024.

**Question 4: Top Rewards Customers**
Texas had the highest-spending rewards customer, Nate Jacobs, at 5,240.86 dollars. Florida's top customer was Stanley H. at 4,954.99 dollars.

**Question 5: Category Performance**
Technology & Accessories brought in 70.9% of total revenue from only 21.1% of transactions. Stationery and Supplies had the most transactions but only 1.6% of revenue.

**Question 6: Budget Recommendation**
Put most of next quarter's budget into Technology & Accessories and test a bundle deal with Stationery and Supplies (see Recommendations below).

## Tools & Technologies

- Python and pandas: merging tables, grouping, sorting, and calculating revenue.
- Matplotlib: line and bar charts.
- Jupyter Notebook: running the analysis and writing up the findings.
- PowerPoint: the 5-minute presentation.
- GitHub: version control and project documentation.

## Recommendations

- Put most of next quarter's budget into Technology & Accessories, which is the biggest and fastest-growing category.
- Test a bundle deal: customers who buy a Technology & Accessories item get 40% off Stationery and Supplies items.
- Run the bundle as a one-quarter test and compare sales with earlier quarters before expanding it.
