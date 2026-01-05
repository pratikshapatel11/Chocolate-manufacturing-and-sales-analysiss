# Chocolate Manufacturing & Sales Analysis

Comprehensive analysis of chocolate manufacturing and sales data across factories, products, and regions. This repository provides cleaned CSV data (for Power BI), guidance for data cleaning and validation, and an example Power BI report to visualize production, sales, costs and profitability.

## Table of Contents
- [Introduction](#introduction)
- [Key Features](#key-features)
- [Dataset & Inputs](#dataset--inputs)
- [Data Schema (common fields)](#data-schema-common-fields)
- [Data Cleaning Rules & Derived Columns](#data-cleaning-rules--derived-columns)
- [Scripts & Automation](#scripts--automation)
- [Power BI: Report & Refresh](#power-bi-report--refresh)
- [Validation & Testing](#validation--testing)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Introduction

This project supports data-driven decisions for a chocolate manufacturer by consolidating manufacturing and sales data, cleaning and normalizing it for a Power BI report, and providing guidance for contributors who add or update datasets and ETL scripts.

Primary intent:
- Keep original raw data immutable in `raw_data/`.
- Provide reproducible cleaned datasets in `cleaned_data/` consumed by `reports/coachlate.pbix`.
- Offer clear rules for data cleaning, calculated columns, and commit messages.

## Key Features

- Standardized CSV outputs ready for Power BI ingestion.
- Well-defined cleaning rules (dates, currency, naming normalization).
- Expected column/measure names that the PBIX uses (so visuals remain stable).
- Guidance for adding `scripts/` that perform reproducible ETL.

## Dataset & Inputs

- Raw data (do not edit): `raw_data/chocolate_manufacturer_powerbi_csvs/`
- Cleaned outputs (Power BI source): `cleaned_data/chocolate_manufacturer_powerbi_csvs/`
- Power BI report: `reports/coachlate.pbix` (binary)
- Example exported dashboard image: `results/Dashboard Png.png`

Notes:
- Maintain the folder name `chocolate_manufacturer_powerbi_csvs` — the PBIX expects that path.
- Keep filenames stable where possible; if renaming, update PBIX queries accordingly.

## Data Schema (common fields)

The report expects CSVs to include the following fields (use these exact or compatible names):

- `Factory ID`, `Factory Name`
- `Product ID`, `Product Name`
- `Chocolate Type` (e.g., Milk, Dark, White)
- `Manufacturing Date` (ISO: `YYYY-MM-DD`)
- `Sales Date` (ISO: `YYYY-MM-DD`)
- `Production Quantity`
- `Production Cost per Unit`
- `Raw Material Cost`
- `Manufacturing Cost`, `Transportation Cost`, `Marketing Cost`
- `Sales Quantity`, `Unit Selling Price`, `Total Sales Revenue`
- `Discount Applied`, `Profit`, `Profit Margin`

If a field is missing, add it in the cleaning step (see Derived Columns below).

## Data Cleaning Rules & Derived Columns

Follow these project-specific, discoverable rules when producing cleaned CSVs:

- Source files in `raw_data/` must never be overwritten by automation without explicit user approval.
- Convert all date fields to ISO `YYYY-MM-DD`.
- Remove currency symbols and thousands separators from numeric fields (e.g. `$1,234.56` → `1234.56`) and convert to numeric types.
- Normalize text fields: trim whitespace, unify casing (e.g., title-case `Product Name`), and deduplicate records.
- Keep the CSV column order readable but stable — avoid reordering columns that PBIX queries rely on.

Derived column formulas (use these exact column names):

- `TotalCost = Production Quantity * Production Cost per Unit`
- `TotalSalesRevenue = Sales Quantity * Unit Selling Price` (if missing)
- `Profit = TotalSalesRevenue - (Manufacturing Cost + Transportation Cost + Marketing Cost)`
- `Profit Margin = Profit / TotalSalesRevenue` (guard divide-by-zero)

When adding derived columns, append them to the cleaned CSVs with exact names above so the PBIX measures resolve correctly.

## Scripts & Automation

If you add ETL code, follow these conventions:

- Place scripts under `scripts/` at repository root. Use subfolders per dataset (e.g., `scripts/manufacturing/`).
- Scripts must read from `raw_data/chocolate_manufacturer_powerbi_csvs/` and write to `cleaned_data/chocolate_manufacturer_powerbi_csvs/` using the same filenames.
- Include an environment or dependency manifest and a short `scripts/README.md` describing usage (e.g., `requirements.txt`, `environment` file, or package manifest for your chosen language/tooling).
- Use idempotent operations: running the script multiple times should produce the same cleaned CSVs unless source data changed.

Notes on implementation choices:

- ETL scripts may be implemented with Power Query M (inside the PBIX), any scripting language, or a data pipeline tool. Prefer simple, idempotent scripts that read from `raw_data/...` and write to `cleaned_data/...`.
- Document how to run scripts in `scripts/README.md` and include any dependency manifests required by your chosen tooling.

## Power BI: Report & Refresh

- Open `reports/coachlate.pbix` using Power BI Desktop.
- The report queries CSV files from `cleaned_data/chocolate_manufacturer_powerbi_csvs/` — ensure file paths match.
- If you change column names or filenames, update the PBIX queries (Power Query Editor) or provide a migration note.
- Avoid editing the PBIX unless you have access to Power BI Desktop and the report owner agrees.

## Validation & Testing

Before committing cleaned CSVs:

1. Run simple validation script to assert:
	- Required columns exist.
	- Date columns parse to valid dates.
	- Numeric columns contain finite numbers (no NaN/Inf where not expected).
	- No duplicate primary keys when applicable.

2. Sanity checks (examples):
	- TotalSalesRevenue ≈ Sales Quantity * Unit Selling Price (within rounding tolerance).
	- Profit values are computed and Profit Margin between -1 and +5 (adjust thresholds by domain knowledge).

Example validation guidance (conceptual):

- Provide a small validation utility under `scripts/` that checks required columns, date formats, numeric conversion, and simple consistency rules. Document its usage in `scripts/README.md` (e.g., `scripts/validate <input-csv>`).

- If you prefer Power Query validations, document which PBIX queries perform the checks and how to refresh them.

## Project Structure

- `README.md` — this document
- `raw_data/chocolate_manufacturer_powerbi_csvs/` — original ingested CSVs (do not overwrite)
- `cleaned_data/chocolate_manufacturer_powerbi_csvs/` — cleaned CSVs used by Power BI
- `reports/coachlate.pbix` — Power BI Desktop report (binary)
- `results/` — exported dashboard snapshots
- `scripts/` — optional ETL and validation scripts (create if needed)
- `LICENSE` — license file

## Contributing

For human contributors and automated agents:

- Do not overwrite `raw_data/*` files without explicit permission from the project owner.
- When adding or modifying cleaned CSVs, include a short validation summary in the commit message.
- Commit message formats:
  - Data cleaning: `data: cleaned <filename> — <short reason>`
  - Script add/update: `scripts: add <purpose>` or `scripts: update <purpose>`
- If changes require altering `reports/coachlate.pbix` (queries, field names), add a note in the PR describing required manual steps for the report owner.

## License

See the `LICENSE` file at repository root for license details.

## Contact

For questions, dataset access, or permission to update the PBIX file, contact: patelpratiksha857@gmail.com

---