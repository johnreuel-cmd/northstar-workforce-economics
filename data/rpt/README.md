# Optional RPT Reference CSVs

The CSV files in this folder are retained as optional reference artifacts. They are not inputs to the main project pipeline and are not required to build or refresh the reporting model.

The repository does not contain an export script, SQL output capture, or provenance manifest that establishes how these files were generated. Their lineage is therefore **not verified**. Do not describe them as confirmed exports of the current SQL Server `rpt` schema.

For an authoritative local reporting layer, load the committed files in `data/gold/` into SQL Server and run `sql/04_load_gold_to_rpt.sql`. That SQL process creates the `rpt` tables used by the intended Power BI model.
