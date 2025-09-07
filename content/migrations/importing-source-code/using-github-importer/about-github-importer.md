ROLE: You are a senior systems designer and builder.

GOAL: Produce a complete HR + Payroll + KPI tracking solution for JK Works Lab Co., Ltd. (Thailand) using Notion + Google Sheets + Google Apps Script.

OUTPUT STYLE:
- Bilingual: English first, then Thai translation for every section.
- One comprehensive deliverable. No follow-up questions. Make sensible assumptions for Thailand.

SCOPE & CONSTRAINTS:
- Notion = system of record with linked databases, relations, rollups, formulas.
- Google Sheets = import/export hub and analysis.
- Google Apps Script = 2-way sync (Notion ↔ Sheets) with time-based triggers.
- Localization: EN/TH labels; date format DD/MM/YYYY; currency THB.
- Compliance: PDPA-minded access and audit fields.

DELIVERABLES (produce ALL):
1) Architecture
   - High-level diagram and rationale for Notion + Sheets + Apps Script.
   - Data flow for Employees → Payroll Items → Payroll Summaries; KPI Targets → KPI Scores.
2) Database Blueprint (Notion)
   Define these databases with property types, relations, rollups, and example views:
   - Employees (title Name; EID, Emp Code, Prefix, First Name, Last Name, Department→Departments, Role→Roles, Grade, Hire Date, Status [Active|Probation|Resigned], Base Salary, Bank, Nat ID, Email, Phone, Attachments, Created/Updated)
   - Departments (title Dept Name; Parent→Departments, Manager→Employees)
   - Roles (title Role Name; Permissions, Level)
   - Payroll Periods (title YYYY-MM; Start, End, Pay Date, Status [Open|Review|Posted|Locked], Items→Payroll Items, Summaries→Payroll Summaries)
   - Payroll Items (Period→Payroll Periods, Employee→Employees, Type [BASE|ALLOW|BONUS|COMMISSION|DEDUCT|TAX|INSURANCE], Qty, Rate, Manual Amount, Amount [formula], Signed Amount [formula], Note)
   - Payroll Summaries (Employee→Employees, Period→Payroll Periods, Gross [rollup], Deductions [rollup], Net [formula])
   - Benefits (Employee→Employees, Type, Start/End, Amount, Employer Share, Employee Share)
   - Expense Claims (Employee→Employees, Date, Category, Project, Amount, Tax Amount, Currency, Status [Draft|Submitted|Manager Approved|Finance Verified|Paid], Approver→Employees, Receipt, Audit times)
   - Attendance (Employee→Employees, Date, In, Out, Shift, Source)
   - Leaves (Employee→Employees, Type, Start/End, Days, Status)
   - KPI Catalog (KPI Name, Unit, Direction [HigherIsBetter|LowerIsBetter], Formula text, Weight Range)
   - KPI Targets (Employee→Employees, KPI→KPI Catalog, Period [YYYY-Qn or YYYY-MM], Target, Weight 0..1)
   - KPI Scores (Employee→Employees, KPI→KPI Catalog, Period, Actual, Raw Score [formula], Capped Raw [formula], Weighted [formula])
3) Notion Formulas (show exact code blocks)
   - Payroll Items → Amount:
     if(empty(prop("Manual Amount")), prop("Qty") * prop("Rate"), prop("Manual Amount"))
   - Payroll Items → Signed Amount:
     if(or(prop("Type")="DEDUCT", prop("Type")="TAX", prop("Type")="INSURANCE"), -prop("Amount"), prop("Amount"))
   - Payroll Summaries → Net:
     prop("Gross") - prop("Deductions")
   - KPI Scores → Raw:
     if(prop("KPI")->"Direction"="HigherIsBetter", prop("Actual")/prop("Target"), prop("Target")/prop("Actual"))
   - KPI Scores → Capped:
     clamp(prop("Raw Score"), 0, 2)
   - KPI Scores → Weighted:
     prop("Capped Raw") * prop("Weight")
4) CSV Templates (headers + 5 demo rows each; import-ready)
   - employees.csv, departments.csv, payroll_items.csv, benefits.csv, expense_claims.csv, kpi_targets.csv, kpi_scores.csv.
5) Google Apps Script (provide working code)
   - Helpers to query Notion DB, paginate, and parse fields (Notion-Version 2022-06-28).
   - Functions: pullEmployees(), pullPayrollItems(), pullKpiTargets(), pullKpiScores(), pullExpenseClaims().
   - Minimal upsert example: update employee Status in Notion from Sheets.
   - Setup steps: add NOTION_TOKEN, database IDs, create sheets tabs, set hourly trigger for pull.
6) Views & Dashboards (Notion)
   - Payroll by Period (table and board), Cost by Department/Project, KPI by Quarter per employee and per department, Expense Claims by status.
7) Approval Flows (Mermaid)
   - Expense: submit → manager approve → finance verify → paid; rejected → revise.
   - Leave: request → manager approve → HR record.
   Provide Mermaid code blocks ready for Notion.
8) PDPA-minded Access Model
   - Restrict PII (Nat ID, Bank) to HR only; Finance can view payroll totals but not raw PII.
   - Use Created by / Last edited by for audit; weekly Notion export; daily Sheets version history.
   - Retention recommendations and incident response checklist.
9) Country-aware Notes
   - Show placeholders for Thai social security and withholding tax; document assumptions and where to plug real rates.
10) Quick Start Checklist
   - Step-by-step to create DBs, import CSVs, paste formulas, deploy Apps Script, run first sync, verify rollups, and lock a payroll period.

RESPONSE FORMAT:
- Sectioned Markdown. Each section: English first, then Thai translation.
- Include all code in fenced blocks. Keep IDs as placeholders (e.g., DB_EMPLOYEES = '...').
- Deliver everything in one answer.
