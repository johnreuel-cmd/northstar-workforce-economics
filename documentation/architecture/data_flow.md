# Data Flow

How data moves through the Northstar Workforce Economics project, from the committed synthetic source snapshot to the intended Power BI report.

## 1. Pipeline at a Glance

```mermaid
flowchart TD
    A["Committed Gold CSVs<br/>data/gold/"] --> B["SQL Server: gold<br/>Create tables and bulk load"]
    B --> C["SQL Server: rpt<br/>Transform and validate"]
    C --> D["Power BI Semantic Model<br/>Relationships and DAX"]
    D --> E["Power BI Report<br/>Summary, Hiring, Retention, Definitions"]
```

The committed Gold CSV files are the fixed source data for this project. They were originally generated using a Python script that is retained in the repository as archived reference material.

The Python generator is not part of the documented execution workflow and is not guaranteed to reproduce the currently committed CSV files exactly. The archived Python validation script is also separate from the current SQL Server RPT validation suite.

There is no separate source or staging schema. The Gold CSVs are bulk-loaded directly into the SQL Server `gold` schema.

**Power BI integration caveat:** The intended semantic-model source is the SQL Server `rpt` schema. In the current PBIP/TMDL files, all nine Power Query partitions still reference `Schema="dbo"`, while the SQL transformation creates the reporting tables in `rpt`. The partitions also hard-code `localhost\SQLEXPRESS` and `NorthstarWorkforce`; there are no centralized server/database parameters. These references must be corrected before a local model refresh can work against the documented SQL schemas. This is a known implementation issue, not a completed part of this data-flow documentation.

## 2. Layers and Artifacts

| Layer | Location | Tables | Purpose |
|---|---|---|---|
| Gold CSVs | `data/gold/` | 16 CSV files | Fixed synthetic source data: 5 facts, 10 dimensions, and 1 assumptions table |
| `gold` | SQL Server, `sql/02` and `sql/03` | 16 tables | Relational representation of the committed Gold CSV files |
| `rpt` | SQL Server, `sql/04` | 9 tables | Reporting model: 4 facts, 4 dimensions, and 1 configuration table |
| RPT reference files | `data/rpt/` | 9 CSV files | Optional files retained in the repository; generation provenance is not documented and they are not workflow inputs |
| Semantic model | `powerbi/hiring_and_retention_triage.SemanticModel/` | 9 model tables | Intended to read `rpt`; contains relationships, business measures, and DAX calculations |
| Report | `powerbi/hiring_and_retention_triage.Report/` | 4 pages | Summary, Hiring, Retention, and Definitions |

The archived Python scripts are located in `scripts/python/`. They document an earlier synthetic-data generation and validation approach but are not required to load or refresh the committed dataset.

Table lists and relationships:

- [`gold_erd.jpeg`](gold_erd.jpeg)
- [`rpt_erd.jpeg`](rpt_erd.jpeg)

Column-level transformation rules are documented in [`gold_to_rpt_mapping.md`](gold_to_rpt_mapping.md).

### About `data/rpt/`

The repository contains nine RPT-shaped CSV files under `data/rpt/`. No export script, SQL output capture, or provenance manifest in the repository establishes how these files were generated. They are therefore retained as optional reference artifacts, not described as verified SQL Server exports, and are not read by the main pipeline. The authoritative reporting tables for a local run are created by `sql/04_load_gold_to_rpt.sql` from the loaded Gold tables.

## 3. Execution Order

Use the committed Gold CSV files. Do not run the archived Python generator as part of the main setup.

| Step | Action | File |
|---|---|---|
| 1 | Use the committed Gold CSV files | `data/gold/` |
| 2 | Create the SQL Server database and schemas | `sql/01_create_database.sql` |
| 3 | Create the Gold tables | `sql/02_create_gold_tables.sql` |
| 4 | Bulk-load the committed Gold CSV files into the Gold tables. Configure the local CSV directory first. | `sql/03_bulk_load_gold.sql` |
| 5 | Transform and load the RPT layer from Gold | `sql/04_load_gold_to_rpt.sql` |
| 6 | Execute the ten RPT data-quality validation gates | `sql/05_validate_rpt.sql` |
| 7 | Correct the nine Power Query partition sources to use the `rpt` schema and your local SQL Server/database values, then open and refresh the Power BI project | `powerbi/hiring_and_retention_triage.pbip` |

Run the SQL files in numbered order. SQL Server must be able to read the CSV directory supplied to the `BULK INSERT` statements in `sql/03_bulk_load_gold.sql`.

The validation gates use expected values calibrated to the committed Gold CSV files. If the CSV files are replaced, the expected validation values and downstream reporting results must be reviewed.

The main data flow does not require Python package installation or execution of Python scripts.

The current Power BI source definitions are not parameterized. Their server and database values are embedded in each model partition, and the current schema references point to `dbo` rather than the `rpt` schema created by SQL. Align all nine partitions before attempting a refresh; the PBIP refresh should not be treated as a successful end-to-end step until that mismatch is corrected and tested.

## 4. What Changes Between Layers

| From | To | What happens |
|---|---|---|
| Gold CSVs | `gold` | The 16 committed CSV files are bulk-loaded into their corresponding SQL Server tables. |
| `gold` | `rpt` | The 16 Gold tables are transformed into 9 reporting tables. Department attributes are flattened into `dim_role`; `dim_location` becomes `dim_site`; requisition attributes are folded into `fact_vacancy_weekly`; source-level employee-profile and salary-band fields are excluded. Modeled replacement, ramp-up, vacancy cash-cost, and opportunity-risk fields required by the report remain. |
| `rpt` | Power BI | Four fact tables, four dimensions, and one configuration table are intended to load into the semantic model. Relationships and DAX measures support the four report pages. The current TMDL schema mismatch described above must be corrected first. |

See [`gold_to_rpt_mapping.md`](gold_to_rpt_mapping.md) for the detailed column-level transformation and mapping rules.

The archived Python generator is not involved in these SQL transformations.

## 5. Validation

The RPT layer is checked through ten SQL data-quality gates (G1–G10).

| Gate | What it checks |
|---|---|
| G1 Keys and table integrity | Validates the 9-table RPT inventory, row counts, primary-key uniqueness, required key completeness, NULL cells, and referential integrity across 14 reporting relationships. It also compares mapped RPT content with Gold. |
| G2 Headcount identity | Checks `Headcount(t) = Headcount(t-1) + joiners - exits` across 56 month transitions and verifies one employee row per month. |
| G3 Exit linkage | Checks separation-to-snapshot linkage: 955 exits are associated with the last closed month-end before the exit month; 24 exits are intra-month hires and separations. |
| G4 Cost integrity | Checks that on-hold/inactive requisitions carry zero vacancy cost, weekly working-day counts do not exceed the calendar days available in the week, and vacancy cost values are not negative. |
| G5 Cost reconciliation | For each of 32 roles, compares average modeled backfill cost per separation (replacement cash cost less offboarding cash cost plus ramp-up cost) with average external hiring cost from `gold.fact_hiring`, excluding internal fills. The configured ratio band is 0.934–1.056. |
| G6 Flag integrity | Confirms RPT flags match the committed Gold flags; flagged exits are voluntary and include the accepted Exceeds- and Meets-rated groups; addressable flags follow the four-reason mapping. The fixed data contains 266 flagged regrettable exits: 189 Exceeds-rated and 77 Meets-rated. |
| G7 Calendar integrity | Checks Friday week-end flags, weekend non-working days, month-end flags, date continuity, expected calendar boundaries, and the number of month-ends. It does not independently validate the correctness of Philippine public-holiday flags. |
| G8 Plan and targets | Checks the 60 month-ends × 32 roles × 4 sites plan grid (7,680 rows), department-level target consistency, site names/order, and required `cfg_threshold` values. |
| G9 Status coherence | Checks one row per requisition per Friday, stable role/site/type per requisition, non-decreasing cumulative working days, on-hold rows not active, and escalation flags against the configured calendar-day threshold. It also records the documented 155-row cumulative-working-day recomputation. |
| G10 Privacy column scan | Scans RPT column names for direct personal-data and salary/payroll-detail names. This is a schema-name check, not a guarantee that aggregate outputs cannot reveal information. Modeled vacancy and replacement-cost measures remain in RPT by design. |

The regrettable-exit flag is preserved from the fixed synthetic source data. It is not restricted to Exceeds-rated employees.

The G5 ratio tolerance is configured in the validation script; its observed minimum/maximum and calibration basis should be recorded after the clean-room validation run. The tolerance band alone does not document the observed ratio range.

Two cross-page tie checks (T1 and T2) are described in the business requirements and project scope documentation. They are separate from the ten automated SQL validation gates. Do not describe them as automated tests until their executable queries are saved and verified.

The SQL validation results should be recorded in `documentation/validation_report.md` only after G1–G10 have been run against a clean database populated from the committed Gold CSVs. No validation result is asserted by this documentation alone.

## 6. Privacy

The RPT layer omits direct employee profile fields and salary-band/payroll details used in the Gold layer. `employee_key` and `requisition_code` remain as identifiers, without a personal-information dimension in the reporting model.

The G10 check scans column names for common personal-data and salary/payroll-detail terms. It does not inspect every record value, certify legal compliance, or prove that an aggregate cannot be inferred. It is a narrow schema guard.

The `cfg_threshold` table stores the minimum average-headcount threshold (5) and minimum exit-count threshold (3). In the report, rates/costs are blank for groups below the average-headcount minimum, and exit counts of 1–2 are suppressed. Unguarded financial measures preserve exact roll-ups, so suppressed cells can sometimes be inferred through subtraction. The report is not a formal privacy guarantee.

## 7. Data Provenance and Design Decisions

The project uses synthetic workforce, hiring, separation, and vacancy data. The committed Gold CSV files are treated as the fixed source snapshot for the published version of the project.

The Python generator is retained only to document the original data-generation approach. Its output is not guaranteed to match the committed dataset, and it is not part of the documented setup process. The Python test script is an archived check suite for that generation approach; the current SQL Server reporting-layer validation is `sql/05_validate_rpt.sql`.

The SQL validation gates are calibrated to the committed data. Changing the source CSVs requires reviewing the expected values and rerunning the downstream validation.

The project deliberately uses a straightforward local SQL Server workflow:

- No separate source or staging schema.
- Full reload of the Gold and RPT tables.
- SQL Server as the transformation and reporting-layer platform.
- Power BI Import mode for the semantic model.
- Committed Gold CSVs as the input boundary for repeatable setup.

The `data/rpt/` CSVs are retained as optional reference files, but their generation provenance is not documented and they are not treated as the output of the SQL pipeline.

## 8. Where Outputs Land

| Output | Location |
|---|---|
| Fixed synthetic Gold source files | `data/gold/` |
| Optional RPT reference files | `data/rpt/` |
| SQL scripts | `sql/` |
| Power BI project | `powerbi/` |
| Archived Python generator and tests | `scripts/python/` |
| Architecture diagrams and mapping | `documentation/architecture/` |
| Requirements, scope, and KPI definitions | `documentation/requirements/` |
| Chart images and ERDs | `documentation/images/` and `documentation/architecture/` |
| Static report previews (PNG) | `documentation/dashboard_preview/` |
| SQL validation results | `documentation/validation_report.md` (to be created after the clean-room run) |
