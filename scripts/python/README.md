# Archived Python Reference Scripts

The Python scripts in this folder are retained as historical reference material for the original synthetic Gold-data generation approach.

They are **not part of the current project setup or reporting pipeline**. The committed files in `data/gold/` are the fixed source snapshot used by the published SQL Server workflow. Running the generator is not guaranteed to recreate those CSVs exactly, even when its seed is unchanged.

## Files

- `generate_northstar_gold.py` — original synthetic workforce data generator. Its output path and assumptions belong to the earlier generation workflow.
- `test_northstar_gold.py` — companion Python checks for the generator's output. This is not the current SQL Server RPT validation suite.

## Current workflow

Use the committed Gold CSV files, then run the numbered SQL scripts:

1. `sql/01_create_database.sql`
2. `sql/02_create_gold_tables.sql`
3. `sql/03_bulk_load_gold.sql`
4. `sql/04_load_gold_to_rpt.sql`
5. `sql/05_validate_rpt.sql`

Do not regenerate or replace the committed Gold CSVs as part of the normal setup. Review the data-flow documentation before changing the fixed source snapshot.
