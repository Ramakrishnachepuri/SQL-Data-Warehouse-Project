# SQL Data Warehouse Project (Medallion Architecture)

A data warehouse built in SQL Server that brings sales data from two source systems, an ERP and a CRM, into one clean star schema for reporting and analytics. The data moves through Bronze, Silver and Gold layers, with quality checks and a data catalog for the final model.

This is a portfolio project built on sample CSV extracts that are included in this repository.

## Business problem

Sales data was split across a CRM and an ERP, and both sources had quality issues such as duplicate customers, coded values, invalid dates and sales amounts that did not match quantity times price. Reports built directly on these files could not be trusted. The goal was one documented model that business users and analysts can query with confidence.

## Architecture

![Data architecture: Bronze, Silver and Gold layers](https://github.com/user-attachments/assets/beb35a40-549f-407e-9734-a49d7309f646)

```mermaid
flowchart LR
    subgraph Sources["Source CSV files (datasets/)"]
        CRM["CRM<br/>cust_info, prd_info, sales_details"]
        ERP["ERP<br/>CUST_AZ12, LOC_A101, PX_CAT_G1V2"]
    end
    subgraph Bronze["Bronze layer"]
        B["Raw tables<br/>bronze.load_bronze (BULK INSERT)"]
    end
    subgraph Silver["Silver layer"]
        S["Cleaned and standardised tables<br/>silver.load_silver"]
    end
    subgraph Gold["Gold layer"]
        G["Star schema views<br/>dim_customers, dim_products, fact_sales"]
    end
    CRM --> B
    ERP --> B
    B --> S --> G --> R["SQL analytics and reporting"]
```

| Layer | What it holds | How it is loaded |
|---|---|---|
| Bronze | Raw data from the six CSV files, as is | Stored procedure `bronze.load_bronze` truncates each table and loads it with `BULK INSERT` |
| Silver | Cleaned, standardised and de-duplicated data | Stored procedure `silver.load_silver` truncates each table and inserts the transformed rows |
| Gold | Business-ready star schema for reporting | Views built on the Silver tables |

## What the Silver layer fixes

These rules come from `scripts/Silver/proc_load_silver.sql`:

- Customers: trims names, keeps only the latest record per customer ID, and turns codes into readable values (`S`/`M` to Single/Married, `F`/`M` to Female/Male).
- Products: maps product line codes to names (Mountain, Road, Touring, Other Sales) and derives each product's end date from the next start date.
- Sales: sets invalid order, ship and due dates to NULL, and recalculates sales and price when they are missing, negative or inconsistent with quantity.
- ERP customers: removes the `NAS` prefix from customer IDs so they join to CRM customers, sets future birthdates to NULL and standardises gender values.
- ERP locations: standardises country codes (for example `DE` to Germany, `US`/`USA` to United States) and marks blanks as `n/a`.

## Gold data model

| Object | Type | Description |
|---|---|---|
| `gold.dim_customers` | Dimension | Customer details with demographics and country, combined from CRM and ERP |
| `gold.dim_products` | Dimension | Products with category, subcategory, cost and product line |
| `gold.fact_sales` | Fact | Sales transactions with order, ship and due dates, quantity, price and sales amount |

Column-level descriptions are in the [data catalog](docs/data_catalog.md).

## Tech stack

- SQL Server and T-SQL
- Stored procedures for the Bronze and Silver loads
- Views for the Gold star schema
- Medallion architecture and dimensional modelling

## Repository structure

```
datasets/
  Source_Crm/        cust_info.csv, prd_info.csv, sales_details.csv
  Source_erp/        CUST_AZ12.csv, LOC_A101.csv, PX_CAT_G1V2.csv
docs/
  data_catalog.md    Gold layer data catalog
scripts/
  Bronze/            ddl_bronze.sql, proc_load_bronze.sql
  Silver/            ddl_silver.sql, proc_load_silver.sql
  Gold/              Create ddl_gold.sql
test/
  quality_checks_silver.sql
  quality_checks_gold.sql
```

## How to run

You need SQL Server (Express or Developer edition is fine) and SQL Server Management Studio or Azure Data Studio.

1. Clone this repository.
2. Create a database and the three schemas. The repository does not include a script for this step, so run something like:

   ```sql
   CREATE DATABASE DataWarehouse;
   GO
   USE DataWarehouse;
   GO
   CREATE SCHEMA bronze;
   GO
   CREATE SCHEMA silver;
   GO
   CREATE SCHEMA gold;
   GO
   ```

3. Run `scripts/Bronze/ddl_bronze.sql` to create the Bronze tables.
4. Open `scripts/Bronze/proc_load_bronze.sql` and change the file paths in the `BULK INSERT` statements (they point to `C:\sql\dwh_project\datasets\...`) to where you cloned the `datasets` folder. Run the script, then load the data:

   ```sql
   EXEC bronze.load_bronze;
   ```

5. Run `scripts/Silver/ddl_silver.sql` and `scripts/Silver/proc_load_silver.sql`, then:

   ```sql
   EXEC silver.load_silver;
   ```

6. Run `scripts/Gold/Create ddl_gold.sql` to create the Gold views.
7. Run `test/quality_checks_silver.sql` and `test/quality_checks_gold.sql`. Each check says what to expect; most should return no rows.

## Related project

The [sql-data-analytics-project](https://github.com/Ramakrishnachepuri/sql-data-analytics-project) repository runs exploration and reporting queries on a Gold layer with the same tables and columns (`dim_customers`, `dim_products`, `fact_sales`).

## Author

Ramakrishna Chepuri. Portfolio: [ramakrishnachepuri.github.io](https://ramakrishnachepuri.github.io/) · LinkedIn: [ramakrishna-chepuri](https://www.linkedin.com/in/ramakrishna-chepuri/)

## License

[MIT](LICENSE)
