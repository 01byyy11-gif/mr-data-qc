---
name: mr-data-qc-v2
description: Market research survey cross-tabulation data quality control (数据把控) and DP revision specification generator. Use when the user uploads a questionnaire, quota table, or DP cross-tabulation spreadsheet (Excel/CSV) and asks to perform data quality control (数据把控), verify quotas (验配额), audit cross-tab structure/filters/bases (审表/核查交叉表), clean open-ended responses (清理开放题), or generate DP modification instructions (整理DP修改清单).
---

# Market Research Data Quality Control (mr-data-qc-v2)

Perform systematic quality control on market research cross-tabulation outputs against survey questionnaires and quota specifications, and generate both structured Markdown audit tables and annotated Excel deliverables for Data Processing (DP).

## When to Use

  - User uploads a survey questionnaire, quota specification, or DP cross-tabulation file (`.xlsx`, `.xls`, `.csv`) for quality control (数据把控).
  - User asks to check sample sizes, demographic/cross quotas, background demographic logic, tracking wave stability, open-ended responses, or cross-tab headers/bases/filters.
  - User asks to generate a DP revision checklist or annotated cross-tabulation file with adjustment specs.

## Reference Principles

Before starting any audit, read the built-in quality control standard in `references/qc_principles.csv` (using Python `pandas.read_csv()` if needed, or applying its rules directly) to ensure complete coverage of quota logic, population bias, question-type bias, demographic implicit logic, market facts, indicator linkage, subjective trends, and tracking/phased project rules.

## Execution Workflow

### Step 1: Parse Inputs and Inspect Structure

Use `google:ds_python_interpreter` (`openpyxl` and `pandas`) to inspect all sheets of the uploaded questionnaire, quota definitions, and DP cross-tabulation:

1.  Extract questionnaire question IDs, types (single, multi, matrix, open-ended), option lists, routing/skip filters, and termination rules.
2.  Map the cross-tabulation banner columns (Total, regions, gender, age segments, nested cross-banners) and row structure (question headers, option rows, `Total` / `总计` rows, and any existing analyst comment/adjustment columns).

### Step 2: Execute the 4-Layer Quality Control Funnel

Run programmatic checks in Python and logical verification across four layers:

1.  **Layer 1 - Quotas, Bases, Filters, and Structure (P0 Blockers)**
    
      - **Sample & Quotas**: Verify total valid N, single-dimension quotas, and cross-quotas (e.g., `Region x Age`, `Region x Gender`). Always cross-check backend recoded variables (e.g., `Q2AGE`) against raw single-unit question sums (e.g., `Q2`) to catch backend mapping or panel-vs-survey mismatch bugs. Confirm terminated options have `0` count.
      - **Geographic Anomaly & Fraud Scan**: Even when province/city-tier quotas pass, inspect the Top 10 specific cities by sample count to detect abnormal concentration in small/non-core cities caused by regional panel fraud.
      - **Unquotaed Dimension Anchoring**: When demographic dimensions (e.g., gender, age) have no hard quotas, benchmark them against external target-IP/category audience profiles and add missing demographic banner columns (e.g., age brackets) to cross-check subgroup plausibility.
      - **Headers & Tables**: Identify redundant duplicate `Total` columns, `0`-count terminated banner columns, and missing cross-quota banner columns.
      - **Bases & Routing Filters**: Verify every routed question's `Total` base equals the exact sum of qualifying upstream responses (e.g., `Base(Q6) == Q5_opt2 + Q5_opt3`). Verify single-choice option counts sum strictly to the `Total` row.
      - **Label & Copy-Paste Integrity**: Check matrix and derived questions for copy-paste errors in option labels (e.g., main brand names accidentally left in competitor question options).

2.  **Layer 2 - Cross-Question Logic and Demographic Implicit Logic**
    
      - **Classify Cross-Question Relationships Before Escalating**:
          - **Explicit Survey Rule (Hard Logic)**: Verify routing and exclusivity against the questionnaire and respondent-level records (e.g., device ownership vs. platform usage; favorite IP vs. extreme negative/unaware responses; extreme dissatisfaction vs. active recommendation). Matching aggregate totals alone does not verify that the right respondents were routed. Enforce one-way necessary conditions (`no A -> no B`, such as non-fans cannot learn via fan groups, without forcing `all A -> B`).
          - **Expected Association (Soft Logic)**: Request or inspect a cross-tab with counts, bases, and percentage direction. Review plausible exceptions before flagging records.
          - **Distinct Journey Measures**: Preserve natural differences across stages of a user journey (e.g., awareness channel vs. purchase instructions channel vs. actual checkout platform). An unselected option in one multi-select question does not establish the absence of the behavior in another question.
      - **Nuanced Preference vs. Behavior Logic (No False-Positive Traps)**: When an upstream question asks about actual behavior/purchase (e.g., `1=Heavy`, `2=Light`, `3=Not in past year`, `4=Never`) and a downstream mandatory single-choice question asks about **both** preference AND spending (e.g., `"Which do you enjoy or spend the most on?"`) without a `"None of the above"` option:
          - If the respondent has at least one `Code 1/2/3` upstream, restrict the downstream choice to those `Code 1/2/3` items (forbidding `Code 4` never-used items).
          - If the respondent selected `Code 4 (Never)` across ALL upstream items, verify their upstream screening status: if they entered via a behavioral screen-in (e.g., `"interacted with merchandise"`), flag as contradictory junk; if they entered via another valid path (e.g., `"played games only"`), allow the downstream preference choice as passive/aspirational enjoyment.
      - **Demographic Implicit Trends**: Check correlations between `Age / City Tier x Marital Status / Parental Status`, `Age / City Tier x Education`, `Occupation / City Tier / Age x Income`, `Personal vs. Household Income`, and `Parent Age vs. Child Age`.

3.  **Layer 3 - Market Facts, Objective Reality, and Question-Type Bias**
    
      - **Denominator-First Plausibility Check**: Before judging any rate as inflated, confirm the exact eligible base, screen-in path, and fieldwork timing. A high completion or engagement rate is plausible when a question is routed exclusively to self-identified core fans. Always evaluate counts alongside percentages for small subgroup bases.
      - **Commercial Scale & IP Affinity Calibration**: Benchmark product/content penetration against external commercial scale (e.g., box office, MAU, release status), while accounting for **genre/IP affinity spillover** (niche titles within the same IP ecosystem can exceed general market averages without overtaking blockbuster leaders). Flag implausible penetration for unreleased, closed-beta, or trap options.
      - **Business Model & Zero-Selection Blind Spots**: Reverse-check channel and motivation rates against actual product distribution and pricing mechanics (e.g., offline group-screening events vs. mass theatrical release; paid tickets for free-app users). When a routed option has `0` selections (e.g., `"price too expensive"`), verify display logic and raw data; if confirmed `0`, retain it and mark downstream questions as `Not triggered (Base = 0)` rather than fabricating responses.
      - **Online Panel Inflation & Question-Type Bias**: Watch for three classic online panel inflation patterns: inflated multi-select counts, inflated usage frequency, and inflated binary `Yes` rates. Compute **mean selections per respondent** on multi-select questions (flagging averages exceeding ~40%-50% of total options) and prioritize trimming noisy/long-tail options rather than inflating core options. Check NPS (promoters typically <= 50%, detractors >= 10%) and satisfaction Top2 (typically 60%-85%, rarely > 90%).
      - **Tracking & Phased Projects**: For tracking studies, verify multi-wave stability alongside market trends. For phased samples (random vs. boost, pre/post), flag fluctuations exceeding 20% under identical conditions.

4.  **Layer 4 - Open-Ended (OE) Response Cleaning**
    
      - Scan all standalone OE questions and multi-select "Other, please specify (`oe`)" rows for gibberish strings, pure numbers, single characters, off-topic entries (e.g., hardware names when asked for game titles), meaningless negatives (`None`, `Nichts`, `N/A`, `No reason`), and repeated AI-generated template sentences.
      - Flag uncoded "Other (`oe`)" blocks displayed against the full sample base instead of routed base or coded themes, and remind DP to export missing OE cells as true blanks (`Missing`) rather than `#N/A` strings that cause `#DIV/0!` errors.

### Step 3: Dual-Mode Deliverables (Mandatory Output)

Always deliver **both** Mode A and Mode B together in every QC run:

1.  **In-Chat Markdown Report (Mode A + Mode B Summary)**
    
      - **Section 1: DP Modification Checklist (Mode A)** — Present all findings in a 5-column Markdown table with exact headers: `| 题号 | 发现 | 证据 | 建议核查方向 | 处理结论 |` Tag each item with priority (`[P0 阻断性问题]` or `[P1 优化项]`) and record observed counts, percentages, bases, evidence, requested check/action, and acceptance criteria for the rerun.
      - **Section 2: Verified Adjustments & Logic Specs (Mode B)** — Document the evidence, authorized action, affected bases, demographic/regional priority rules, and rerun checks for each confirmed correction, approved weighting step, or benchmark calibration target. Use percentage-point (`pp`) changes to describe the impact of each adjustment (ensuring single-choice adjustments sum strictly to `0.00` on an unchanged base), record unresolved target values as review notes, apply cross-question If-Then constraints to explicit rules, and use cross-tabs to investigate expected associations.
      - **Section 3: DP Execution Cover Note** — Provide concise, ready-to-send instructions for the DP team, including rerun verification requirements (comparing before/after counts, percentages, subgroup bases, and downstream routing).

2.  **Annotated Excel Deliverable File (`.xlsx` via `google:ds_python_interpreter`)**
    
      - Generate a polished `.xlsx` workbook containing two tabs:
          - **Tab 1 (`DP修改清单`)**: Structured table of all Mode A issues (`题号 / 发现 / 证据 / 建议核查方向 / 处理结论` plus `优先级`), styled with dark header fill, wrapped text, auto-adjusted column widths/row heights, and color-coded priority highlights.
          - **Tab 2 (`交叉表标注版`)**: Copy of the DP cross-tabulation with two dedicated instruction columns inserted right after the Total percentage column (`G列: 调整比例/清理指令`, `H列: 跨题逻辑/区域优先级限制`). Highlight modified/flagged rows and cells in soft yellow (`#FFF2CC` or `#FFFF00`) and attach Excel cell comments (`openpyxl.comments.Comment`) explaining the exact DP action, mirroring senior analyst markup style.
      - Output the file tag `[file-tag: ...]` at the top of the response so the user can download it directly.

## Gotchas

  - **Denominator First, Judgement Second**: Never flag a high percentage as inflated before checking its `Base`—if the question is shown only to a screened-in fan subgroup, high engagement is often legitimate.
  - **One-Way Exclusion vs. Two-Way Lock**: Enforce `no A -> no B` on prerequisite behaviors, but never force `all A -> B` or penalize distinct journey stages (e.g., awareness source vs. checkout channel).
  - **Percentage Point vs. Relative Change**: In DP adjustment columns (like Column G), decimal values such as `-0.25` or `0.10` represent absolute percentage-point shifts (`-25 pp` or `+10 pp`), not relative multipliers. Always verify that single-choice question adjustments sum to `0.00` when the base is unchanged.
  - **Backend Recodes vs. Raw Variables**: Never trust backend quota summary rows (`Q2AGE`, `CITY_TIER`, etc.) at face value. Always sum the underlying raw question rows (`Q2`, `Q1_CITY`) in Python to verify they match.
  - **Formatting Discipline**: When writing the `.xlsx` file, explicitly set row heights and column widths for wrapped multi-line cells so no text is clipped in Excel.
