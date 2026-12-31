# Project Scope

## 1. Summary

**Project:** Northstar Workforce Economics: Hiring and Retention Triage

**Purpose:** Put vacancy cash burn and workforce replacement costs on one peso ledger, so leaders can decide where workforce investment should go first: hiring, retention, or both.

**Output:** A four-page Power BI report (Summary, Hiring, Retention, Definitions) built on a nine-table RPT reporting model.

## 2. Problem Statement

Hiring and retention are often managed separately. Vacancies are tracked by recruiting, while employee exits are tracked by HR, making it difficult to compare their financial implications on the same scale.

A department can experience workforce pressure because approved positions remain unfilled, employees leave, or both. The appropriate response depends on the underlying source of exposure.

This project answers one question for each department, role and site:

**Is the larger workforce exposure associated with unfilled positions (hire), regrettable exits (retain), or both?**

The analysis compares vacancy-related costs with estimated workforce replacement and ramp-up costs to support investment prioritization.

## 3. Objectives

1. Express hiring-related and retention-related exposure in PHP over the same reporting period.
2. Give each department one verdict: **Both**, **Hire**, **Retain**, **Targeted retention**, or **Hold**.
3. Show where to act first, ranked by financial exposure, down to role and site.
4. Recommend a next step for each cohort based on the dominant signal: an intake gap, delayed requisitions, or the leading recorded exit reason.
5. Keep every reported figure traceable to a written business definition and a validated calculation.

## 4. Decisions the Report Supports

| Decision | Where It Is Answered |
|---|---|
| Which departments need hiring, retention, both, or neither | Verdict by department (Summary) |
| Which roles and sites carry the most exposure | Where to act first and the role cumulative exposure chart (Summary) |
| Where additional requisitions may be needed | Uncovered seats by department, role and site (Hiring) |
| Which open requisitions need escalation | Escalated seat watchlist (Hiring) |
| Which departments are above their regrettable-exit rate ceiling | Regrettable-exit rate bullet table (Retention) |
| Which recorded exit reasons are associated with the greatest costs | Why people leave, ranked by cost (Retention) |
| Which sites show retention pressure | Site hotspots (Retention) |

## 5. In Scope

| Area | Included |
|---|---|
| Workforce | 5 departments, 32 roles, 4 sites |
| Period | Rolling 12 closed months, locked to October 2025 to September 2026, with the prior 12 months for comparison |
| Hiring measures | Seats short, uncovered seats, active requisitions, past-SLA share, escalated seats, vacancy cash cost |
| Retention measures | Regrettable exits and rate, addressable regrettable exits, retention exposure, replacement cost per exit, early-tenure share |
| Combined measure | Total modeled exposure (retention exposure plus vacancy cash cost) |
| Triage logic | Hiring signal, retention signal, site tag, verdict, recommended actions |
| Report pages | Summary, Hiring, Retention, Definitions |
| Filters | Department, grade (job level) and site on every analysis page |
| Data workflow | Committed synthetic Gold CSVs, SQL Server Gold and RPT layers, Power BI semantic model |
| Documentation | Architecture, business requirements, KPI definitions, data mapping and validation documentation |

## 6. Out of Scope

| Area | Reason |
|---|---|
| Proof that retention spending reduces attrition | The report does not establish causation; thresholds are analytical assumptions |
| Opportunity risk in total exposure | Reported separately as notional margin risk and never added to total modeled exposure |
| Detailed hiring cost and source analysis | `fact_hiring` is not carried into the RPT model, although it supports SQL cost reconciliation |
| Payroll, employee-level salary and budget analysis | Employee-level compensation fields are excluded from the reporting model |
| Performance rating, manager team and employment type views | These attributes are not exposed as reporting dimensions in the RPT model |
| Forecasting and scenarios | Not part of the report; the scenario table is not carried into RPT |
| Individual-level views | The lowest reporting grain is role by site; personal data is not included in the reporting model |
| Real company data | All workforce data is synthetic |

## 7. Intended Users

Leaders who decide where workforce investment should go: HR, finance and department heads.

The report is designed for department-level decisions first, with role and site detail available for follow-up analysis.

## 8. Deliverables

| Deliverable | Location |
|---|---|
| Fixed synthetic Gold source CSV files | `data/gold/` |
| Archived Python generator and data-validation reference scripts | `scripts/python/` |
| SQL Server Gold and RPT layers | `sql/` |
| Power BI report and semantic model | `powerbi/` |
| Architecture diagrams and mapping | `documentation/architecture/` |
| Business requirements, scope and KPI definitions | `documentation/requirements/` |
| Report previews and analytical charts | `documentation/images/`, `documentation/dashboard_preview/` |

The Python scripts are retained as historical reference material. They are not required for the documented data-loading, transformation, validation or Power BI refresh workflow.

## 9. Data

| Item | Detail |
|---|---|
| Gold | 16 committed synthetic source CSV files: 5 facts, 10 dimensions and 1 assumptions table |
| Gold provenance | Originally generated using Python scripts. The committed CSV files are the fixed source data for the published project; rerunning the archived generator is not guaranteed to reproduce them exactly |
| RPT | SQL-derived reporting model with 9 tables: 4 facts, 4 dimensions and 1 configuration table |
| Semantic model | 82 measures, plus three definition tables and one helper table for the Retention bullet table |
| Calendar | 1 January 2022 to 31 December 2026; the report window ends September 2026 |
| Working day | Monday to Friday, excluding Philippine holidays |
| Currency | PHP |

Table detail: [`../architecture/gold_to_rpt_mapping.md`](../architecture/gold_to_rpt_mapping.md).

## 10. Assumptions and Limitations

- All data is synthetic. Results illustrate the analytical approach and do not describe the actual performance of a real organization.
- The committed Gold CSV files are treated as fixed source data. The archived Python generator is not guaranteed to reproduce the published dataset exactly.
- Most report thresholds are stored in the `cfg_threshold` table. Some decision triggers remain hard-coded in DAX and are documented in the known implementation gaps in `kpi_definitions.md`.
- A regrettable exit is a voluntary separation marked with `is_regrettable_flag = 1` in the committed synthetic Gold data. This classification is not restricted to employees rated Exceeds Expectations.
- The full dataset contains 266 flagged regrettable exits out of 979 separations: 189 employees rated Exceeds Expectations and 77 rated Meets Expectations. These classifications reflect the seeded synthetic source data.
- An addressable regrettable exit is a flagged regrettable exit with a recorded reason of Compensation, Career Growth, Manager/Leadership, or Workload/Burnout. Relocation is excluded from this addressable subset.
- Addressable classification identifies exits associated with selected recorded reasons; it does not establish that those exits could have been prevented.
- Replacement cost excludes vacancy cost. Vacancy cash cost is added separately when calculating total modeled exposure.
- Ramp-up productivity loss is an estimated productivity impact, not necessarily a direct cash outlay.
- Opportunity risk is notional margin and is never included in total modeled exposure.
- Results for small groups are suppressed (see Section 11), so some role and site cells intentionally show no value.
- SQL validation constants are calibrated to the committed CSV dataset. Replacing the source data requires reviewing the expected values and rerunning validation.

## 11. Privacy

- The RPT model contains no direct personal-data columns. `employee_key` and `requisition_code` are identifiers only.
- Exit counts of 1 or 2 are suppressed in tables and matrices (shown as `*`; a `-` means zero).
- Groups with an average headcount below 5 are suppressed.
- Sites with fewer than 5 regrettable exits that breach the gap trigger are flagged as a watch item, with `(n<5)`.
- The lowest reporting grain is role by site.
- Suppression reduces the display of small-group results but is not a formal privacy guarantee. Unguarded aggregate totals may still allow suppressed values to be inferred through subtraction.

## 12. Success Criteria

The project is complete when:

1. All ten SQL data-quality gates (G1 to G10) pass on the reporting data loaded from the committed Gold CSV files.
2. The documented cross-page reconciliation checks are verified, including department-to-enterprise exposure reconciliation.
3. Every KPI shown in the report has a written definition on the Definitions page.
4. Each department shows exactly one verdict, and the verdict can be traced to its documented hiring and retention signals.
5. The documented setup can be completed from the committed Gold CSV files through SQL Server Gold, SQL Server RPT, validation and Power BI refresh without executing the archived Python scripts.
6. The README, business requirements, KPI definitions and architecture documentation consistently describe the implemented workflow and business rules.

Gate and reconciliation details: [`../architecture/data_flow.md`](../architecture/data_flow.md).

## 13. Related Documents

- Requirements: [`business_requirements.md`](business_requirements.md)
- KPI definitions: [`kpi_definitions.md`](kpi_definitions.md)
- Architecture: [`../architecture/`](../architecture/)