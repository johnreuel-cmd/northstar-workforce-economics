# Workforce Economics: Hiring & Retention Triage

**Northstar Digital Services | Power BI · SQL Server · Python · DAX**

*A workforce investment analysis comparing vacancy cash costs with modeled regrettable-exit replacement costs and ramp-up productivity loss.*

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20%2F%20TMDL-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Data%20Engineering-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Semantic%20Model-1F3864?style=flat-square)
![Python](https://img.shields.io/badge/Python-Archived%20Reference-3776AB?style=flat-square&logo=python&logoColor=white)
![Data Model](https://img.shields.io/badge/Dimensional%20Model-16%20Gold%20%E2%86%92%209%20RPT-1F4E8C?style=flat-square)

> **Synthetic data notice:** Northstar Digital Services is a modeled enterprise dataset. No real employee or client records are used.

![Executive Summary Dashboard](documentation/dashboard_preview/p1_summary.png)

---

## Executive Summary

Northstar needs to decide where limited workforce investment will have the greatest impact: hiring, retention, or both. Over the trailing 12 closed months (**October 2025–September 2026**), the model shows **₱42.7M in total workforce exposure, up 34% year over year**: ₱23.3M in vacancy cash cost and ₱19.45M in retention exposure.

Retention exposure combines approximately ₱9.6M in modeled replacement cash cost and ₱9.9M in estimated ramp-up productivity loss. The ramp-up component is an economic estimate, not necessarily a direct cash outlay.

**What stands out**

- **Engineering carries ₱24.3M (57%)** and is the only department where both the hiring and retention signals trigger.
- **35 of 58 seats short (60%) have no active requisition.** This is an observable intake gap; the available data does not establish why those requisitions have not been opened.
- **The company-wide regrettable-exit rate is within its ceiling (4.9% vs. 5.1%),** but Engineering and Operations & Delivery – Cebu exceed their respective ceilings.

**Recommended direction:** Combine hiring and retention actions in Engineering; investigate the 26 uncovered seats in Product & Design and Sales & Client Success; run a targeted retention review in Operations & Delivery – Cebu; and continue monitoring People & Finance. See [Recommendations](#recommendations).

> ₱42.7M is modeled exposure, not guaranteed savings, a causal ROI estimate, or recoverable cash. Notional opportunity risk is reported separately and excluded from the headline.

## Business Context

Northstar is a Philippines-based digital services company with four sites (Metro Manila, Cebu, Cavite, Remote) and five departments (Engineering, Product & Design, Sales & Client Success, Operations & Delivery, People & Finance).

**The problem.** Vacancy costs and regrettable exits are often reviewed separately, making it difficult for leaders to compare their modeled costs and prioritize workforce investment.

**The question.**

> **Where is workforce inaction creating the most modeled exposure, and should each department prioritize hiring, retention, both, or monitoring?**

**Three supporting questions,** each answered in a finding below:

1. **Exposure:** Which departments, roles, and sites carry the most modeled workforce exposure? *(Finding 1)*
2. **Hiring:** Where are seats short without an active requisition, and where are active requisitions past their role-specific SLA? *(Finding 2)*
3. **Retention:** Where do regrettable-exit rates exceed their ceilings, and which cohorts and mapped exit reasons contribute most to retention exposure? *(Finding 3)*

**Users:** Executive leadership and Finance (investment priorities), People Operations (retention), Talent Acquisition (requisition intake and workflow), and department heads (local action).

## Key Findings

Each department is assessed against hiring and retention signals and assigned one of five business verdicts (`Both`, `Hire`, `Retain`, `Targeted retention`, or `Hold`). `Insufficient data` is a separate fallback outcome. See the [verdict rules](documentation/requirements/kpi_definitions.md#5-verdict-rules).

| Department | Verdict | Seats short % | Past SLA % / count | Regrettable-exit rate vs. ceiling | Exposure |
| :--- | :---: | :---: | :---: | :---: | ---: |
| **Engineering** | `Both` | 3.8% | 37.0% | **8.3% vs. 5.0%** | **₱24.3M** |
| Sales & Client Success | `Hire` | 6.2% | 33.3% | 2.0% vs. 6.0% | ₱6.2M |
| Product & Design | `Hire` | 10.2% | 55.6% | 2.7% vs. 4.5% | ₱6.0M |
| Operations & Delivery | `Targeted retention` | 2.1% | `n<5` | 5.9% vs. 5.5% | ₱4.2M |
| People & Finance | `Hold` | 0.0% | `n<5` | 2.5% vs. 4.0% | ₱2.0M |

*`n<5` means fewer than five active requisitions. In that case, the requisition-count minimum for the SLA-based hiring signal is not met; it is not a privacy suppression. `Targeted retention` means the department-wide retention signal does not trigger, but a site meets the separate hotspot conditions: at least five flagged exits, an exit-rate gap of at least 2.0 percentage points, average headcount of at least five, and at least 50% of the department's flagged regrettable exits.*

### Finding 1. Exposure: Engineering carries 57% of total modeled exposure and triggers both signals

- Exposure is concentrated in a few roles: **5 of 32 roles generate 53% of the total.** *Senior Software Engineer* (₱8.3M) and *Cloud Infrastructure Engineer* (₱6.3M) together account for ₱14.6M (34%).
- Those two roles point to different levers by site: hiring in Metro Manila and Cebu, and retention in Remote and Cavite.
- The regrettable-exit rate is above the 5.0% ceiling at every Engineering site: Cavite 15.8%, Cebu 8.2%, Metro Manila 7.9%, and Remote 6.5%.

![Top 5 roles by total exposure and cumulative share](documentation/images/finding1.png)

*Figure 1: Top five roles by modeled exposure (₱M) and cumulative share across all 32 roles.*

*Drives recommendation P1.*

### Finding 2. Hiring: 60% of the seat shortage has no active requisition

- **35 of 58 seats short are uncovered.** The 35 seats include 14 in Product & Design (8 Remote, 6 Metro Manila) and 12 in Sales & Client Success (6 Cebu, 5 Metro Manila, 1 Remote). Together, these two departments account for 26 of the 35 uncovered seats.
- Of **48 active requisitions**, 17 (35.4%) are past their role-specific working-day SLA. **16 meet the escalation threshold of 60 or more calendar days**, including six at 90 or more days.
- Those **16 escalated requisitions** carry **₱219.8K per week in direct vacancy cash cost** and a separate **₱486.7K per week in notional opportunity risk**. These are two different measures; opportunity risk is not included in total modeled exposure.
- Of the 16 escalated requisitions, **6 are in `Offer Extended` status and 10 are `Open`** in the latest snapshot. The status is observable, but the data does not establish why a requisition remains at that stage.
- The longest-open seat is `REQ-2026-0161` (Senior Product Manager, Metro Manila): **129 calendar days** (92 working days) in the September 25, 2026 snapshot, with ₱14,053 per week in cash cover and ₱31,463 per week in opportunity risk.

![Uncovered seats by department and site](documentation/images/finding2.png)

*Figure 2: Uncovered seats by department and site. SLA aging and escalated requisitions appear on the Hiring page.*

*Drives recommendations P2 and P4.*

### Finding 3. Retention: the company-wide rate is within ceiling, but Engineering and Operations & Delivery – Cebu are not

- The company-wide regrettable-exit rate is **4.9% against a 5.1% weighted ceiling**. Engineering exceeds its ceiling (Finding 1), and **Operations & Delivery – Cebu is at 10.7% against 5.5%** (10 flagged exits).
- **17 of 56 flagged regrettable exits (30%) occurred within the first year**, with ₱5.3M in modeled retention exposure associated with those exits. This pattern warrants an onboarding and role-expectation review; it does not prove those factors caused the exits.
- Senior employees with 1–3 years of tenure are the costliest cohort (₱4.2M in modeled retention exposure), followed by Senior employees with 3 or more years (₱2.6M).
- *Career Growth* and *Compensation* are the two largest mapped addressable exit drivers by modeled retention exposure, ahead of *Manager/Leadership* and *Workload/Burnout*.

![Trailing 12-month regrettable-exit rate vs ceiling by department](documentation/images/finding3.png)

*Figure 3: Trailing 12-month regrettable-exit rate vs. department ceiling. Tenure and exit drivers appear on the Retention page.*

*Drives recommendations P1 and P3.*

## Recommendations

These are proposed management actions based on the observed patterns. They are not claims that the report has identified the root cause of a vacancy delay or an employee exit.

| Priority | Target | Proposed action | Basis | Track |
| :---: | :--- | :--- | :---: | :--- |
| **P1** | Engineering (Senior Software Engineer, Cloud Infrastructure Engineer) | Combine hiring and retention actions. Prioritize hiring in the role/site combinations where vacancy cash cost is the larger modeled lever; run stay interviews and compensation-equity / career-path reviews in the Remote and Cavite cohorts where retention exposure is larger. | Findings 1, 3 | Role × site exposure; seats short; regrettable-exit rate vs. ceiling |
| **P2** | Product & Design; Sales & Client Success | Reconcile the 26 uncovered seats against continuing workforce demand, confirm ownership of the intake decision, and open requisitions where the demand remains valid. Do not assume the data has identified an approval bottleneck. | Finding 2 | Uncovered seats; seats short; active requisitions by site |
| **P3** | Operations & Delivery – Cebu | Run a site-specific retention review, including stay interviews, manager conversations, and a first-year employee-experience review. Treat onboarding and management factors as hypotheses to test. | Finding 3 | Cebu regrettable-exit rate vs. 5.5%; first-year flagged exits |
| **P4** | Six escalated requisitions in `Offer Extended` status | Review status age and next-step ownership. Investigate candidate response, compensation alignment, counter-offer, and hiring-manager dependencies as possible explanations—not established causes. | Finding 2 | Escalation age; current requisition status; next-step owner and date |
| **P5** | People & Finance | Continue monthly monitoring while both staffing and regrettable-exit measures remain within their respective thresholds. Reassess when the signals change. | Triage table | Seats short; regrettable-exit rate vs. ceiling |

*The ₱14.6M attached to the top two Engineering roles is modeled exposure, not a forecast of savings. Actual impact would need to be measured against an agreed baseline.*

## Dashboard Walkthrough

| Page | Business purpose | Main elements |
|---|---|---|
| **Summary** | Executive triage and investment prioritization | Headline KPIs, department verdicts, exposure concentration, cost trend, priority roles and action table |
| **Hiring** | Diagnose the source and age of the recruiting backlog | Uncovered seats, requisition aging, past-SLA indicators, escalated requisition watchlist |
| **Retention** | Identify regrettable-exit hotspots and cost drivers | Regrettable-exit rate vs. department ceiling, tenure-by-grade exposure, exit reasons, site hotspots |
| **Definitions** | Make measures and decisions interpretable | KPI definitions, business terms, verdict thresholds, privacy-oriented suppression rules, limitations |

### Report previews

<details>
<summary><strong>View all report pages</strong></summary>

#### Summary — Executive workforce triage

![Summary page](documentation/dashboard_preview/p1_summary.png)

#### Hiring — Intake gaps and requisition escalation

![Hiring page](documentation/dashboard_preview/p2_hiring.png)

#### Retention — Regrettable-exit thresholds and cohort exposure

![Retention page](documentation/dashboard_preview/p3_retention.png)

#### Definitions — Metric governance and decision rules

![Definitions page](documentation/dashboard_preview/p4_definitions.png)

</details>

---

# Technical Documentation

The project combines business requirements, metric governance, SQL transformation and validation, a Power BI semantic model, and a four-page executive report.

## Architecture & Data Pipeline

```text
Committed synthetic Gold CSVs (data/gold/)
        │
        ▼
SQL Server [gold] (sql/01–03)     → 16 tables (5 facts, 10 dimensions, 1 assumptions)
        │
        ▼
SQL Server [rpt] (sql/04–05)      → 9 reporting tables + G1–G10 validation
        │
        ▼
Power BI PBIP/TMDL (powerbi/)     → 14 active M:1 relationships, 82 DAX measures
        │
        ▼
Four-page report                 → Summary, Hiring, Retention, Definitions
```

The Python files in `scripts/python/` are archived reference material. They are not an input step in this pipeline and are not guaranteed to reproduce the committed Gold CSV files exactly. See the [Python archive notes](scripts/python/README.md).

- **Gold → RPT:** SQL transforms 16 Gold tables into a nine-table reporting model. It flattens `dim_job_role` and `dim_department` into `dim_role`, renames `dim_location` to `dim_site`, folds requisition attributes into `fact_vacancy_weekly`, and removes employee-profile and salary-band detail not required by the triage report. Modeled replacement, ramp-up, vacancy cash-cost, and opportunity-risk fields remain because they support the analysis.
- **Semantic model:** The PBIP/TMDL model contains 14 active single-direction `M:1` relationships, `MeasuresTable` with 82 DAX measures across 12 display folders, three disconnected Definitions tables, and one helper table for the Retention bullet visual.

![RPT Star Schema](documentation/architecture/rpt_erd.jpeg)

**Deep dives:** [Data Flow & Pipeline](documentation/architecture/data_flow.md) · [Gold-to-RPT Mapping](documentation/architecture/gold_to_rpt_mapping.md) · [Gold ERD](documentation/architecture/gold_erd.jpeg) · [RPT ERD](documentation/architecture/rpt_erd.jpeg)

## Key Engineering & Modeling Decisions

| Decision | Why it matters | Where to inspect |
|---|---|---|
| **Separate `[gold]` (16) and `[rpt]` (9) layers** | Keeps source-level employee and salary-band detail out of the reporting model while retaining the modeled cost fields needed for workforce exposure analysis. | [`04_load_gold_to_rpt.sql`](sql/04_load_gold_to_rpt.sql) |
| **Cash and opportunity risk on separate ledgers** | Headline exposure counts direct vacancy cash cost and modeled retention exposure; notional opportunity risk is reported separately and is not added to the headline. | [`kpi_definitions.md`](documentation/requirements/kpi_definitions.md) |
| **Non-additive shortages at `role × site` grain** | `Seats Short` and `Uncovered Seats` evaluate `MAX(0, ...)` per `dim_role × dim_site` before summing, so a surplus in one location does not mask a shortage in another. | [`powerbi/`](powerbi/) |
| **14 single-direction `M:1` relationships** | Supports predictable filter propagation across the four fact tables. Vacancy and plan facts intentionally do not have tenure links. | [`rpt_erd.jpeg`](documentation/architecture/rpt_erd.jpeg) |
| **Two explicit time bases** | Financial exposure uses a locked trailing 12-month closed window (October 2025–September 2026); active vacancy metrics use the latest closed Friday snapshot (September 25, 2026). | [`data_flow.md`](documentation/architecture/data_flow.md) |
| **Mixed threshold governance** | Several thresholds are loaded from `rpt.cfg_threshold`, but some DAX decision triggers remain hard-coded. The 60-calendar-day escalation flag is calculated in SQL from the configuration value. | [`kpi_definitions.md`](documentation/requirements/kpi_definitions.md#6-thresholds) |
| **Privacy guards with explicit limitations** | Some small-group rates, costs, and exit counts are suppressed; unguarded financial totals still include suppressed groups. This reduces direct display of small cells but is not a formal privacy guarantee. | [`kpi_definitions.md`](documentation/requirements/kpi_definitions.md#7-privacy-guards) |

## Governance, Validation & Scope

- **Hiring signal:** Seats short are at least 5.0% of approved plan, OR at least five active requisitions exist and at least 33% are past their role-specific SLA.
- **Retention signal:** The regrettable-exit rate is at least 2.0 percentage points above its ceiling, with at least five flagged exits.
- **Targeted-retention tag:** The department-level retention signal is not triggered, but a site meets the minimum headcount and exit-count conditions, exceeds its ceiling by at least 2.0 percentage points, and accounts for at least 50% of the department's flagged regrettable exits.
- **Automated quality gates (`G1`–`G10`):** [`sql/05_validate_rpt.sql`](sql/05_validate_rpt.sql) checks keys, headcount flow, exit linkage, vacancy cost logic, cost reconciliation, regret/addressability flags, calendar structure, plan completeness, requisition status coherence, and direct personal-data/salary-detail column names.
- **Scope boundary:** The report is synthetic and descriptive. It compares modeled exposure; it does not prove that a proposed intervention will prevent an exit or create savings. Reporting stops at the `role × site` grain.

**Deep dives:** [Business Requirements](documentation/requirements/business_requirements.md) · [KPI Definitions & Known Configuration Gaps](documentation/requirements/kpi_definitions.md) · [Project Scope & Limitations](documentation/requirements/project_scope.md) · [SQL Validation Suite (`G1`–`G10`)](sql/05_validate_rpt.sql)

## Repository Structure

```text
northstar_workforce_economics/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── data/
│   ├── gold/                                      # 16 fixed synthetic Gold-layer CSVs
│   └── rpt/                                       # Optional reference CSVs; provenance not verified (see README.md)
├── documentation/
│   ├── architecture/                              # data_flow.md, gold_to_rpt_mapping.md, and Gold/RPT ERDs
│   ├── dashboard_preview/                         # Static PNG exports of all 4 report pages
│   ├── images/                                    # Finding charts embedded in README.md
│   └── requirements/                              # business_requirements.md, kpi_definitions.md, project_scope.md
├── powerbi/
│   ├── hiring_and_retention_triage.pbip           # Power BI project entry point
│   ├── hiring_and_retention_triage.Report/        # 4-page PBIR report definition
│   └── hiring_and_retention_triage.SemanticModel/ # TMDL tables, relationships & 82 DAX measures
├── scripts/
│   └── python/                                    # Archived data-generation and validation reference (see README.md)
└── sql/
    ├── 01_create_database.sql                     # Creates NorthstarWorkforce, [gold], and [rpt]
    ├── 02_create_gold_tables.sql                  # Creates 16 [gold] tables with PKs and FKs
    ├── 03_bulk_load_gold.sql                      # Bulk-loads Gold CSVs in FK dependency order
    ├── 04_load_gold_to_rpt.sql                    # Transforms [gold] into the 9-table [rpt] model
    └── 05_validate_rpt.sql                        # Runs G1–G10 post-load validation
```

## Reproducing Locally

**Prerequisites:** SQL Server 2017 or later (the validation script uses `STRING_AGG`), permissions to create the database and run `BULK INSERT`, SQL Server Management Studio or Azure Data Studio, and Power BI Desktop with PBIP/TMDL project support.

1. **Use the committed Gold CSVs.** The files in [`data/gold/`](data/gold/) are the fixed source snapshot for this published project. Do not run the archived Python generator as part of setup.
2. **Create the database and schemas.** Run [`sql/01_create_database.sql`](sql/01_create_database.sql).
3. **Create the Gold tables.** Run [`sql/02_create_gold_tables.sql`](sql/02_create_gold_tables.sql).
4. **Load Gold.** Set `@DataDir` in [`sql/03_bulk_load_gold.sql`](sql/03_bulk_load_gold.sql) to the folder containing your local `data/gold/` CSVs, then execute the script.
5. **Build and validate RPT.** Run [`sql/04_load_gold_to_rpt.sql`](sql/04_load_gold_to_rpt.sql), followed by [`sql/05_validate_rpt.sql`](sql/05_validate_rpt.sql). Review all ten gates and confirm that each returns `PASS`.
6. **Resolve the current Power BI source mismatch before refreshing.** The SQL scripts create reporting tables in the `rpt` schema, but the current nine TMDL Power Query partitions still refer to `Schema="dbo"`. Update those schema references to `rpt`. The server (`localhost\SQLEXPRESS`) and database (`NorthstarWorkforce`) are also hard-coded in the partitions; there are no centralized `ServerName` or `DatabaseName` parameters in the current model. Update the server/database values for your local environment, then open [`powerbi/hiring_and_retention_triage.pbip`](powerbi/hiring_and_retention_triage.pbip) and refresh.

After a successful refresh, compare the Summary page with the published snapshot checkpoints:

- **Total Exposure (T12M):** `₱42.7M` (`+34%` YoY)
- **Seats Short / Uncovered:** `58` total / `35` uncovered
- **Active Requisitions / Escalated:** `48` active / `16` escalated (`>=60` calendar days)
- **Regrettable-exit rate:** `4.9%` vs. `5.1%` weighted ceiling

> **No Power BI Desktop or SQL Server?** View the static exports in [`documentation/dashboard_preview/`](documentation/dashboard_preview/), or inspect the SQL and TMDL definitions directly on GitHub.

`data/rpt/` contains optional reference CSVs. Their generation lineage is not established by a documented export process in this repository; they are not an input to the setup workflow. See the [RPT reference-file note](data/rpt/README.md). Build the authoritative RPT tables from SQL using the committed Gold files.

## What Else You Can Build

The `[gold]` layer retains operational tables that are not carried into `[rpt]` (see [what `rpt` cannot answer](documentation/architecture/gold_to_rpt_mapping.md#6-what-rpt-cannot-answer)). Potential extensions include:

- **Recruiting Funnel Analytics:** Use `gold.fact_hiring` to analyze hiring volume, time-to-fill, hiring channel, and internal versus external fills. These fields are not exposed in the current RPT model.
- **Manager & Performance Diagnostics:** Develop a separate, appropriately guarded model using `dim_manager_team`, `dim_performance_rating`, and `dim_employment_type`; these dimensions are not available in the current report model.
- **Budget & Scenario Analysis:** Build a dedicated what-if page from `gold.dim_scenario_assumptions` and the reserved break-even parameters. The current report does not include a break-even visual, and its break-even parameters are not read by measures.

*Built as an end-to-end Business Intelligence portfolio case study—from executive framing and metric governance to SQL engineering, dimensional modeling, and DAX.*
