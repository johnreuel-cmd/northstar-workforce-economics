# Business requirements

These requirements describe what the Hiring and Retention Triage report must do. Each one is traced to a report page and the measures that deliver it. Scope is in [`project_scope.md`](project_scope.md); measure definitions are in [`kpi_definitions.md`](kpi_definitions.md).

## 1. Business questions

| ID | Question | Answered on |
|---|---|---|
| BQ-01 | For each department, is the larger workforce exposure associated with unfilled positions, regrettable exits, or both? | Summary |
| BQ-02 | How much cost is at stake in total, and how does it compare with the prior 12 months? | Summary |
| BQ-03 | Which few roles carry most of the cost? | Summary |
| BQ-04 | Where is the plan not staffed, and which gaps need a new requisition rather than faster hiring? | Hiring |
| BQ-05 | Which open requisitions are too slow, or old enough to escalate? | Hiring |
| BQ-06 | Are regrettable exits above the department ceiling, and who is leaving (tenure, grade)? | Retention |
| BQ-07 | Which recorded exit reasons are associated with the greatest replacement costs among regrettable exits? | Retention |
| BQ-08 | Is a retention problem concentrated in one site? | Retention |
| BQ-09 | What does each number mean and how is it calculated? | Definitions |

## 2. Functional requirements

### 2.1 Navigation and filters (all pages)

| ID | Requirement |
|---|---|
| FR-01 | The report has four pages in this order: Summary, Hiring, Retention, Definitions, with a page navigator on each. |
| FR-02 | Every analysis page has slicers for department, grade (job level) and site. |
| FR-03 | Every page shows a header strip with the report window and last-updated date. |
| FR-04 | The window is the rolling 12 closed months, locked. Open months are never included. |
| FR-05 | Visuals that should not respond to other visuals have interactions switched off, so headline figures stay fixed. |

### 2.2 Summary page

| ID | Requirement | Measures |
|---|---|---|
| FR-10 | Show five headline cards: total exposure, seats short, escalated seats, regrettable rate, replacement cost per exit. | `Total Exposure`, `Seats Short`, `Watchlist Escalated Flag`, `Regrettable Rate`, `Replacement Cost per Exit` |
| FR-11 | Show total exposure with its change against the prior 12 months. | `Total Exposure YoY %` |
| FR-12 | Show a verdict by department table with the verdict as a colour pill, past-SLA share, regrettable rate against target, seats short, uncovered seats, total exposure and a priority action. | `Verdict`, `Department Priority Action` |
| FR-13 | Show a Pareto of roles by exposure, with retention exposure and vacancy cost as columns and a running share line. | `Role Cumulative Exposure %`, `Roles to 50% Exposure` |
| FR-14 | Show a "where to act first" table at role by site level with the lead lever (Hire or Retain), both cost lines, total impact and a recommended action. | `Cohort Lead Lever`, `Role Recommended Action`, `Total Exposure Impact` |

### 2.3 Hiring page

| ID | Requirement | Measures |
|---|---|---|
| FR-20 | Show five cards: vacancy cash cost, seats short, uncovered seats, open requisitions past SLA, escalated seats. | `Vacancy Cash Cost`, `Seats Short`, `Uncovered Seats`, `Open Reqs Past SLA %`, `Watchlist Escalated Flag` |
| FR-21 | Show where to open requisitions: uncovered seats by department, role and site. | `Uncovered Seats` |
| FR-22 | Show active requisitions by age bucket and requisition type (Growth or Backfill), with past-SLA share and vacancy cost. | `Active Requisitions`, `Open Reqs Past SLA % (Display)` |
| FR-23 | Show an escalated seat watchlist listing requisition code, role, department, site, type, status and days open. | `requisition_code`, `cumulative_calendar_days_open` |
| FR-24 | Small denominators stay visible: past-SLA share is shown as "X of Y" so a percentage on fewer than 5 requisitions is not misread. | `Past SLA (Display)` |

### 2.4 Retention page

| ID | Requirement | Measures |
|---|---|---|
| FR-30 | Show five cards: regrettable rate, retention exposure, regrettable exits, replacement cost per exit, early-tenure exit share. | `Regrettable Rate`, `Retention Exposure`, `Regrettable Exits`, `Replacement Cost per Exit`, `Early-Tenure Exit Share` |
| FR-31 | Show the regrettable-exit rate against its ceiling as a bullet table: one company-wide row and one row per department. Each row has a bar for the regrettable rate, a tick for the ceiling and the gap in percentage points. All rows share one scale so bar lengths can be compared. | `Retention Bullet SVG`, `Retention Bullet Gap`, `Retention Bullet Gap Color`, `Regrettable Rate`, `Weighted Target Rate` |
| FR-32 | Show a tenure by grade heatmap of retention exposure in PHP millions, with suppressed cells marked. | `Heatmap Matrix Cell (Display)`, `Heatmap Background Color` |
| FR-33 | Show exit reasons ranked by replacement cost for regrettable exits. | `Exit Reason Replacement Cost (12M Regrettable)` |
| FR-34 | Show a site hotspots table at department by site level with headcount, regrettable exits, rate against target, exposure and a recommended action. | `Site Hotspot Recommended Action`, `Cohort Dept x Site` |

### 2.5 Definitions page

| ID | Requirement |
|---|---|
| FR-40 | Show KPI definitions: name, domain, how it is defined, and the source and as-of basis. |
| FR-41 | Show business terms and their meanings. |
| FR-42 | Show verdict rules and privacy guards, with the threshold stated for each. |
| FR-43 | Definitions are held in model tables (`tbl_KPI_Definitions`, `tbl_Business_Terms`, `tbl_Verdict_Rules`) so they can be edited without changing visuals. |

## 3. Business rules

| ID | Rule |
|---|---|
| BR-01 | **Hiring signal** fires when seats short is at least 5.0% of approved plan, or when there are at least 5 active requisitions and at least 33% are past SLA. |
| BR-02 | **Retention signal** fires when the regrettable gap is at least +2.0 percentage points and there are at least 5 regrettable exits. |
| BR-03 | **Verdict:** both signals fire = Both; hiring only = Hire; retention only = Retain; neither, but one site breaches = Targeted retention; neither = Hold. A hiring signal with an insufficient retention signal gives Hire; otherwise insufficient data. |
| BR-04 | **Targeted retention:** the department gap is under +2.0pp, but a site has a gap of at least +2.0pp, at least 5 exits and at least 50% of the department's regrettable exits. |
| BR-05 | **Regrettable exit:** a voluntary separation marked with `is_regrettable_flag = 1` in the committed synthetic Gold data. This classification is not restricted to employees rated Exceeds Expectations. |
| BR-06 | **Addressable exit:** a flagged regrettable exit with a recorded reason of Compensation, Career Growth, Manager/Leadership, or Workload/Burnout. Relocation is excluded from this addressable subset. |
| BR-07 | **Retention exposure:** the modeled sum of replacement cash cost and estimated ramp-up productivity loss for exits that are both regrettable and addressable. |
| BR-08 | **Total modeled exposure:** retention exposure plus vacancy cash cost. Opportunity risk is reported separately as notional margin risk and is never included in total modeled exposure. |
| BR-09 | **Seats short** is calculated per role and site as the larger of zero and (approved plan minus active headcount). A surplus never offsets a shortage elsewhere. |
| BR-10 | **Uncovered seats** are seats short minus active requisitions, per role and site, never below zero. They need a new requisition, not faster hiring. |
| BR-11 | **Active requisition:** status Open or Offer Extended. On Hold is paused, costs zero and covers no seat. |
| BR-12 | **Escalated seat:** an active requisition open for 60 or more calendar days (`>= 60`), in non-Support roles. |
| BR-13 | **Lead lever** for a role by site is the larger cost line: Retain if retention exposure is higher, otherwise Hire. |
| BR-14 | **Recommended action:** Department hiring actions use the 50% uncovered-seat and 33% past-SLA thresholds. Retention actions use the four mapped exit reasons, individually or in defined pairs, when they account for at least 50% of all flagged regrettable exits. Department-specific driver recommendations require at least 5 exits; role/site recommendations use a generic stay plan below 3 exits and separate hiring triggers. |
| BR-15 | **Bullet gap and color:** gap = regrettable rate minus ceiling, each rounded to 0.1 percentage point first. The company-wide row is slate. A department is terracotta at +2.0pp or more, amber above the ceiling but under +2.0pp, and slate when within the ceiling. The row is blank when the rate is privacy-suppressed. |
| BR-16 | **Exit reason cost-to-exposure ratio:** For each mapped addressable reason, display replacement cash cost plus ramp-up productivity loss for flagged regrettable exits as a percentage of total retention exposure. Reasons outside the addressable mapping with a nonblank cost display "(non-addressable)"; the all-reason total may exceed retention exposure. |

Most configurable report thresholds are stored in the `cfg_threshold` table. Some decision triggers remain hard-coded in DAX and are documented in [`kpi_definitions.md`](kpi_definitions.md), which also provides the full KPI and threshold definitions.

## 4. Data requirements

| ID | Requirement |
|---|---|
| DR-01 | The report reads the 9-table rpt model: `dim_date`, `dim_role`, `dim_site`, `dim_tenure_band`, `fact_employee_monthly`, `fact_headcount_plan_monthly`, `fact_separation`, `fact_vacancy_weekly`, `cfg_threshold`. |
| DR-02 | The model has 14 many-to-one relationships, all single direction, from the four facts to the date, role, site and tenure-band dimensions (vacancy and plan facts have no tenure link). |
| DR-03 | Headcount is the count of employee rows at each closed month-end. Plan is read at the latest closed month-end. |
| DR-04 | Vacancy figures that describe the current state are read at the latest closed Friday. |
| DR-05 | Flow measures (exits, costs) cover the 12 closed months. |
| DR-06 | The model carries no personal data. |

## 5. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | **Privacy:** exit counts of 1 or 2 are suppressed, and groups under 5 average headcount are suppressed, in every measure that can be shown at small grain. |
| NFR-02 | **Consistency:** a figure shown on more than one page gives the same value (see tie tests below). |
| NFR-03 | **Configurability:** thresholds should be read from `cfg_threshold`, not typed into measures. Known gaps are listed in `kpi_definitions.md`, section 6. |
| NFR-04 | **Transparency:** the report states that the data is synthetic, thresholds are assumptions, and the report does not show that retention spend reduces attrition. |
| NFR-05 | **Page size:** pages are 1920 by 1080 and fit to page. |

## 6. Acceptance criteria

| Test | Pass condition |
|---|---|
| G1 Keys and reconciliation | Validate reporting relationships, foreign keys, primary-key uniqueness, NULLs, expected RPT inventory and row counts, and Gold-to-RPT reconciliation |
| G2 Headcount identity | Monthly headcount reconciles to prior-month headcount + joiners - exits; employee-month rows are unique and snapshots use closed month-ends |
| G3 Exit linkage | Intra-month exits are distinguished from snapshot-ending exits; each snapshot-ending exit's final employee snapshot is the month-end immediately before the exit month, with no snapshots in or after the exit month |
| G4 Cost integrity | On-hold and inactive vacancies have zero cost; weekly working days are valid for the calendar week; vacancy and separation costs are non-negative |
| G5 Cost reconciliation | Compare average modeled backfill cost per separation by role with average external hiring cost by role, excluding internal fills |
| G6 Flag integrity | Regrettable flags are voluntary and include both Exceeds- and Meets-rated exits; addressable flags follow the approved reason mapping |
| G7 Calendar integrity | Validate calendar continuity, Friday week-ends, month-end flags, working-day flags and reporting-period offsets |
| G8 Plan and targets | Validate plan coverage across 60 month-ends, 32 roles and 4 sites, along with department targets and required threshold configuration |
| G9 Status coherence | One row per requisition per week; role, site and type remain consistent; cumulative-day values and escalation flags are validated |
| G10 Privacy | No direct personal-data or money-detail columns are present in the RPT model |
| T1 | Seats short for the enterprise equals the sum of departments; uncovered seats do not exceed seats short |
| T2 | Total exposure equals retention exposure plus vacancy cost; department exposure sums to enterprise; Pareto, tenure by grade and aging totals tie to their headline figures |

## 7. Traceability

| Requirement area | Page | Source tables |
|---|---|---|
| Headline cards and verdicts | Summary | `fact_separation`, `fact_vacancy_weekly`, `fact_employee_monthly`, `fact_headcount_plan_monthly`, `dim_role`, `cfg_threshold` |
| Seats, requisitions, SLA | Hiring | `fact_headcount_plan_monthly`, `fact_employee_monthly`, `fact_vacancy_weekly`, `dim_role` |
| Exits, rates, cost | Retention | `fact_separation`, `fact_employee_monthly`, `dim_role`, `dim_tenure_band`, `dim_date` |
| Definitions | Definitions | `tbl_KPI_Definitions`, `tbl_Business_Terms`, `tbl_Verdict_Rules` |
