## Repo overview

This repository contains dataset folders and Power BI artifacts for a Chocolate Manufacturing & Sales analysis project. There is no application code; the primary assets are:

- `cleaned_data/chocolate_manufacturer_powerbi_csvs` — cleaned CSVs used by Power BI
- `raw_data/chocolate_manufacturer_powerbi_csvs` — original/ingested CSVs (do not overwrite)
- `reports/coachlate.pbix` — Power BI Desktop report (binary)
- `results/Dashboard Png.png` — exported dashboard image

Use these instructions to guide code and data changes made by AI coding agents.

## Big picture & where work happens

- Data flow: `raw_data/` -> cleaning/transformation (scripts or Power Query) -> `cleaned_data/` -> opened by `reports/*.pbix` for visualization.
- The `.pbix` file reads CSVs from `cleaned_data/chocolate_manufacturer_powerbi_csvs`. Modify CSVs (or Power Query inside the PBIX) to change visuals.
- Avoid touching `reports/*.pbix` binary unless explicitly asked to update the report; prefer changing source CSVs or adding scripts.

## Patterns & conventions specific to this repo

- CSV folder name is important: `chocolate_manufacturer_powerbi_csvs` (exists under both `raw_data` and `cleaned_data`). Keep that folder name and schema stable.
- Column names expected by the report (discoverable in `README.md`):
  - Factory ID / Factory Name
  - Chocolate Type
  - Raw Material Cost
  - Production Quantity
  - Manufacturing Date
  - Production Cost per Unit
  - Product ID / Product Name
  - Sales Date
  - Region / City / Country
  - Sales Quantity
  - Unit Selling Price
  - Total Sales Revenue
  - Discount Applied
  - Manufacturing Cost, Transportation Cost, Marketing Cost
  - Profit / Loss

- Calculated columns commonly used by the report: `Total Cost`, `Profit`, `Profit Margin`. If adding computed columns in code, use those exact names.

## Data cleaning rules (actionable, repo-specific)

- Do not modify files in `raw_data/`; create cleaned outputs in `cleaned_data/` following the same CSV filenames.
- Date formats: convert all date fields to ISO (`YYYY-MM-DD`) before saving cleaned CSVs.
- Currency and numeric columns: strip currency symbols and thousands separators, convert to numeric types.
- Normalize product/category names (lowercase + title-casing consistent) and remove duplicates.
- Example derived computations the report expects (use these exact column names):
  - `TotalCost = Production Quantity * Production Cost per Unit`
  - `TotalSalesRevenue` may be present; if not compute `TotalSalesRevenue = Sales Quantity * Unit Selling Price`
  - `Profit = TotalSalesRevenue - (Manufacturing Cost + Transportation Cost + Marketing Cost)`
  - `Profit Margin = Profit / TotalSalesRevenue`

## When adding code or scripts

- Create a `scripts/` folder at repo root for new ETL or validation scripts.
- Use clear input/output: read from `raw_data/...` and write to `cleaned_data/...` with identical filenames.
- Include a `requirements.txt` (Python) or `environment` file when adding runnable code.
- Add a short README under `scripts/` describing how to run the scripts and sample commands.

## Testing & validation (how to verify changes)

- Validate CSV schema and sample rows in Excel or a quick Python sanity script (e.g., check for nulls, types, date parseable).
- Open `reports/coachlate.pbix` in Power BI Desktop after updating CSVs to ensure visuals refresh correctly.
- If producing images for `results/`, match the existing naming style and keep images under `results/`.

## Safety & repository hygiene

- Never overwrite `raw_data/` files without an explicit user instruction.
- Commit messages for data/script changes should state: `data: cleaned <filename> — <short reason>` or `scripts: add <purpose>`.

## Quick examples (copyable)

- Normalize dates and write cleaned CSV (Python, conceptual):

  ```py
  import pandas as pd
  df = pd.read_csv('raw_data/chocolate_manufacturer_powerbi_csvs/manufacturing.csv')
  df['Manufacturing Date'] = pd.to_datetime(df['Manufacturing Date']).dt.strftime('%Y-%m-%d')
  df.to_csv('cleaned_data/chocolate_manufacturer_powerbi_csvs/manufacturing.csv', index=False)
  ```

## If you need more context

- Inspect the root `README.md` for dataset fields and project goals.
- Ask the repository owner before changing `reports/*.pbix` or deleting any historical data.

---

If anything here is unclear or you want the file tailored (e.g., add CI steps or preferred Python version), tell me what to include and I'll iterate.
