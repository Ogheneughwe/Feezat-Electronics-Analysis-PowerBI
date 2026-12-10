<div align="center">

# Feezat Electronics Sales Report (Power BI)

### Sales, profit and product performance for a global electronics retailer, 2016 to early 2021

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-CSV%20and%20PDF%20sources-0E7490?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-63A537?style=for-the-badge)

[**Brief**](#the-brief) &nbsp;•&nbsp; [**Data model**](#data-model) &nbsp;•&nbsp; [**Report pages**](#report-pages) &nbsp;•&nbsp; [**What the data shows**](#what-the-data-shows) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The brief

Feezat Electronics is a global electronics retailer. Regional sales managers needed a report built from CSV files and a static PDF, ready by Monday morning. The capstone steps were to import and clean the data with Power Query, model it with relationships and DAX measures, then build an interactive report with slicers.

## Data model

Four tables, as shown in the report's model view:

| Table | Source | Contents |
|---|---|---|
| Sales | `data/Sales.csv` | 62,884 order lines: order number, order and delivery date, customer, store, product, quantity, currency |
| Products | `data/Products.csv` | 2,517 products with brand, category, subcategory, unit cost and unit price in USD |
| Country | `data/Stores.pdf` | 67 stores, each with a country and state (66 physical stores, plus store 0 for online). Read from the PDF with Power Query |
| Dates | Built in the model | Calendar table for the year and month slicers |

DAX measures in the report: Total Sales, Total Cost, Profit, Qty Sold, Total Orders and vs Last Year Order.

## Report pages

| Page | What it shows |
|---|---|
| Overview | Cards for sales, profit, quantity and orders, sales and profit by year and by category, a summary table, and year and month slicers |
| Country | The same cards with sales and profit by country and a top-five subcategory chart |
| Product Overview | A product table with sales, cost, profit, quantity, orders and the change on last year's orders, with brand, year and month slicers |

## What the data shows

Recalculated from the files in `data/`, taking sales as quantity times unit price in USD and profit as sales minus quantity times unit cost. I could not check these against the report's own cards, because the screenshots were not supplied.

| Measure | Value |
|---|---|
| Orders | 26,326 (62,884 order lines) |
| Units sold | 197,757 |
| Sales | **$55.76M** |
| Profit | **$32.66M** (a margin of 58.6%) |
| Period | 1 January 2016 to 20 February 2021 |

**By year**

| Year | Sales | Profit | Orders |
|---|---|---|---|
| 2016 | $6.95M | $4.11M | 2,865 |
| 2017 | $7.42M | $4.34M | 3,280 |
| 2018 | $12.79M | $7.46M | 5,965 |
| 2019 | $18.26M | $10.70M | 9,083 |
| 2020 | $9.29M | $5.45M | 4,635 |
| 2021 (to 20 Feb) | $1.04M | $0.61M | 498 |

- **Growth peaked in 2019.** Sales rose 72% in 2018 and 43% in 2019, then fell 49% in 2020.
- **Computers are the largest category:** $19.30M of sales (35%), ahead of Home Appliances ($10.80M) and Cameras and camcorders ($6.52M). Margins are similar across categories, from 54.7% (Games and Toys) to 61.0% (Music, Movies and Audio Books).
- **Desktops are the top subcategory** at $9.91M.
- **The United States brings in 43% of sales** ($23.76M), and the online store 20% ($11.40M). The United Kingdom is next at $5.75M.
- **Top brands:** Adventure Works ($11.85M), Contoso ($10.79M) and Wide World Importers ($9.17M).

## Limits

- **No dashboard screenshots are included yet,** and the figures above are my recalculation, not read from the report.
- **2021 is a partial year** (to 20 February), so it should not be compared with full years.
- **Currency.** Orders carry a currency code (USD, EUR, GBP, CAD, AUD), but product prices are only in USD. Sales here are quantity times the USD price, so they do not reflect the currency the customer paid in.
- **Profit is price minus unit cost only.** A margin of 58.6% leaves out freight, discounts, returns and overheads.
- **No customer file.** Sales has a customer key but there is no customer table, so customer analysis is not possible.
- 79% of order lines have no delivery date, so delivery times cannot be analysed.
- The store list comes from a PDF that has encoding errors in some state names (for example "FranchÃ©-Comte").

## Files

| File | Purpose |
|---|---|
| `Feezat_Electronics_Report.pbix` | The Power BI Desktop report |
| `data/Sales.csv`, `data/Products.csv` | Source data |
| `data/Stores.pdf` | Store list, read with Power Query |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
