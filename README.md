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

DAX measures: Total Sales, Total Cost, Profit, Qty Sold and Total Orders, plus month-on-month and year-on-year change and colour measures for each. See [DAX_Measures.md](DAX_Measures.md).

## Report pages

Navigation buttons switch between three pages. The exported views below are filtered to May (and, on the product page, to 2017), as left in the slicers when the PDF was saved.

**Overview.** Cards for sales, profit, quantity and orders with change on last year and last month, sales and profit by year and by category, and a category table.

<div align="center">
<img src="assets/01_overview.png" alt="Overview page" width="860">
</div>

**Country.** The same cards with sales and profit by country and a top-five subcategory chart.

<div align="center">
<img src="assets/02_country.png" alt="Country page" width="860">
</div>

**Products.** A product table with sales, profit, quantity and orders, each with its change on last year, and a brand filter.

<div align="center">
<img src="assets/03_products.png" alt="Products page" width="860">
</div>

## What the data shows

Recalculated from the files in `data/`, taking sales as quantity times unit price in USD and profit as sales minus quantity times unit cost. This reproduces the report exactly: for May across all years the category table (for example Computers at $1,603,119 sales, $941,323 profit, 3,581 units and 895 orders) and, for May 2017, the cards ($616K sales, $366K profit, 256 orders, 1,959 units and +3.4% on May 2016) all match.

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

- **"Vs last month" is misleading for May.** The cards show gains of 680% to 1,100%, but April is almost empty in the data. April has 54 to 211 order lines a year against 600 to 2,900 in January, February and later months (April 2017 sales were $58,580, against $616,259 in May). March is also low. Either data is missing for these months or they were not recorded, so month-on-month growth around April should not be read as real.
- **2020 weakens from September.** Order lines fall from about 2,500 a month in early 2020 to a few hundred from September, which is why 2020 is 49% below 2019. The data does not say why.
- **2021 is a partial year** (to 20 February), so it should not be compared with full years.
- **"Vs last year" on the product page** compares one month with the same month a year earlier for each product. With 2 to 5 orders a product, changes of 350% to 1,400% mean a few more units.
- **Currency.** Orders carry a currency code (USD, EUR, GBP, CAD, AUD), but product prices are only in USD. Sales here are quantity times the USD price, so they do not reflect the currency the customer paid in.
- **Profit is price minus unit cost only.** A margin of 58.6% leaves out freight, discounts, returns and overheads.
- **No customer file.** Sales has a customer key but there is no customer table, so customer analysis is not possible.
- 79% of order lines have no delivery date, so delivery times cannot be analysed.
- The store list comes from a PDF that has encoding errors in some state names (for example "FranchÃ©-Comte").

## Files

| File | Purpose |
|---|---|
| `reports/Feezat_Electronics_Analysis_Presentation.pptx` | Presentation (PowerPoint) |
| `reports/Feezat_Electronics_Analysis_Report.docx` | Written report (Word) |
| `Feezat_Electronics_Report.pbix` | The Power BI Desktop report |
| `DAX_Measures.md` | All 21 DAX measures, with plain-English notes |
| `Feezat_Electronics_Report.pdf` | PDF export of the three report pages |
| `data/Sales.csv`, `data/Products.csv` | Source data |
| `data/Stores.pdf` | Store list, read with Power Query |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
