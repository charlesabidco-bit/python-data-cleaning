# Python Data Cleaning: NYC Property Sales to a Power BI Star Schema

A Jupyter notebook that takes the NYC Department of Finance's raw 2023 property sales files (five Excel workbooks, 76,416 rows) and turns them into clean, validated tables ready to load into Power BI.

**Start here:** [`cleaning_nyc_property_sales.ipynb`](cleaning_nyc_property_sales.ipynb). GitHub shows it with every output, so you can read it without running anything.

![Median 2023 market sale price by borough and property type](images/median_price_by_borough.png)

## Why this data needed cleaning

The files look tidy, but using them as published would give wrong answers:

| Problem found | What I did | Rows affected |
|---|---|---|
| One in three "sales" is a $0 deed transfer, not a market sale | Flagged with a `sale_type` column instead of deleting | 25,352 |
| Token prices such as $1 or $10 | Flagged as "Token amount" (under $10,000) | 1,543 |
| Bulk deals repeat the full price on every unit (one $19.1M price on 93 condo rows) | Detected by borough, block, date and price, flagged as "Bulk sale" | 4,803 |
| Condo and co-op unit numbers stored inside the address | Split into `apartment_number` | 34,754 |
| The same street written two ways ("EAST 6 STREET" and "EAST 6TH STREET") | Standardized the ordinal suffix | 3,703 |
| Zeros used for unknown square footage and units | Converted to missing so they don't drag averages down | 3,837 |
| Title rows above the header, line breaks in column names, an empty column, blank rows | Skipped, renamed to `snake_case`, dropped | all files |
| Borough stored as a number, building class code and label in one field | Decoded into readable columns and grouped into property types | all rows |

**The impact:** the raw file puts the median 2023 sale at $486,600. Once non-market transfers are separated out, the median market sale is $787,000. A report built on the raw data would understate typical prices by almost 40%.

## What the notebook shows

- **Profiling first:** a before snapshot of types, nulls, zeros and distinct counts, so every change is measured
- **One problem per step,** each with the row count it affected printed
- **Flags instead of deletions,** so the report can show all transfers or market sales only, and nothing disappears silently
- **Automated validation:** 10 checks (no rows lost, unique keys, valid ZIP codes, plausible years, units adding up) that stop the notebook if anything breaks
- **Before and after comparison** of row counts and price statistics
- **Power BI ready output:** a star schema with surrogate keys and a date table

## Output: a star schema for Power BI

```mermaid
erDiagram
    DimNeighborhood ||--o{ FactPropertySales : neighborhood_key
    DimBuildingClass ||--o{ FactPropertySales : building_class_category_code
    DimDate ||--o{ FactPropertySales : "date = sale_date"

    FactPropertySales {
        int sale_id PK
        date sale_date FK
        int neighborhood_key FK
        string building_class_category_code FK
        string sale_type
        bool is_market_sale
        int sale_price
        float price_per_sqft
    }
    DimNeighborhood {
        int neighborhood_key PK
        string borough
        string neighborhood
    }
    DimBuildingClass {
        string building_class_category_code PK
        string building_class_category
        string property_type
    }
    DimDate {
        date date PK
        string quarter
        int month_number
        string month_name
    }
```

| File in `data/clean/` | Rows |
|---|---|
| `FactPropertySales.csv` | 76,411 |
| `DimNeighborhood.csv` | 255 |
| `DimBuildingClass.csv` | 44 |
| `DimDate.csv` | 365 |

To use it in Power BI: Get Data > Text/CSV for each file, then create the three one-to-many relationships shown above. A measure such as `Median Market Price = CALCULATE(MEDIAN(FactPropertySales[sale_price]), FactPropertySales[is_market_sale] = TRUE())` works straight away.

## How to run it

```bash
pip install -r requirements.txt
jupyter notebook cleaning_nyc_property_sales.ipynb
```

Run all cells. The clean tables are written to `data/clean/` and the chart to `images/`. To process another year, drop the new workbooks in `data/raw/` and change the file names in the first cell.

## Tools

Python, pandas (nullable types, regex string methods, groupby and transform), NumPy, Matplotlib, Jupyter.

## Source

NYC Department of Finance, Annualized Sales Update for calendar year 2023: one workbook per borough, as published. The note rows in each file say "All Sales From January 2023 - December 2023. Property Tax System (PTS) data as of 04/16/2024." The files in `data/raw/` are unchanged.

---

Part of my analytics portfolio. See also my [Power BI portfolio](https://charlesabidco-bit.github.io/Bi-portfolio/).
