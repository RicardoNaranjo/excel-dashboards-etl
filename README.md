# Excel Dashboards & ETL 📊

Welcome to my Excel Dashboards & ETL repository! This space documents the spreadsheets, Power Query pipelines, staging models, and visual summaries I build to complement my Excel, Tableau, and data portfolio.

## 🎯 Repository Goals
- Build reproducible Excel staging and reporting workflows without relying on manual copy-paste.
- Practice data cleaning, normalization, and GDPR-safe anonymization before publishing artifacts.
- Document design trade-offs, formulas, and PivotTable logic clearly.
- Pair static/staging workbooks with interactive visuals on Tableau Public and my portfolio site.

---

## 📊 Progress Overview

| Phase | What's Actually in Place / Focus | Status |
| :--- | :--- | :--- |
| **Phase 1: Data Prep & Privacy** | Raw tables, anonymization/sanitization checks, and workbook cleanup | ✅ Done (Demos) |
| **Phase 2: Formulas & PivotTables** | Accumulative % formulas, competency/skill/grade PivotTables, early KPI notes | ⏳ In Progress |
| **Phase 3: Draft Charts & Dashboards** | Initial charts on `DashBoard`/`Dashboards` sheets; layout and polish still rough | ⏳ In Progress |
| **Phase 4: Screenshots & Docs** | Exporting PNGs and documenting refresh steps | 🛑 Pending |

---

## 📓 Project Logbook

In this section, I record completed workbooks and ETL iterations. Click on each entry to expand the details!

### Featured Projects

<details>
<summary><b>Project 1: Spanish Exposure Staging & Dashboard</b></summary>

- **What I built:** Multi-tab staging workbook (`spanish-exposure-demo.xlsx`) organizing raw activity entries into competency, skill, grade, and date views.
- **Workbook / Artifacts:** [samples_workbooks/spanish-exposure-demo.xlsx](./samples_workbooks/spanish-exposure-demo.xlsx)
- **Personal Notes:**
  - Sheets include `Raw_Data`, `Overall_Competencies`, `Activities_Per_Grade`, `Overall_Skills`, `Date`, and `Dashboards`.
  - Published as a sanitized/anonymized showcase with no student identifiers or internal school notes.
  - Pair with exported screenshots in `./screenshots/` so reviewers can scan the layout without downloading raw files.
</details>

<details>
<summary><b>Project 2: Spanish Assessment Showcase</b></summary>

- **What I built:** Assessment tracking workbook (`spanish-assessment-demo.xlsx`) with evaluation guides, KPI benchmarks, PivotTables, and raw-to-dashboard views.
- **Workbook / Artifacts:** [samples_workbooks/spanish-assessment-demo.xlsx](./samples_workbooks/spanish-assessment-demo.xlsx)
- **Personal Notes:** With data security and privacy in mind, this workbook deliberately uses anonymized demo data rather than real records.
</details>

---

## 🛠️ Technologies & Tools
- **Spreadsheet & ETL:** Microsoft Excel (Power Query, PivotTables, formulas)
- **Visualization Companion:** Tableau Public
- **Editor & Workflow:** Visual Studio Code (VS Code)
- **Version Control:** Git & GitHub (with `~$*` ignored so temporary lock files stay out of commits)

---
💡 *This repository is updated periodically as new anonymized workbooks, screenshots, and ETL notes are ready for public review.*