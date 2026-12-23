# Documentation Index

**Project:** Fintech Credit Risk Analysis  
**Author:** Taofeek Salami  
**Purpose:** This directory contains the technical documentation supporting the end-to-end credit risk analysis workflow, from project setup and data preparation to borrower segmentation, financial exposure analysis, operational risk assessment, and interactive dashboard design.

---

# Documentation Overview

The documentation is organized to mirror the project's analytical workflow. Each phase builds on the previous one, providing transparency into the decisions, assumptions, methodologies, and findings that shaped the final solution.

---

# Phase Documentation

| Document | Purpose |
|----------|---------|
| `phase_00_project_setup.md` | Documents the project environment setup, database creation, data ingestion process, ETL workflow, and issues encountered during initial implementation. |
| `phase_01_data_cleaning_eda.md` | Covers data quality assessment, exploratory data analysis (EDA), cleaning decisions, feature preparation, and key observations before modeling. |
| `phase_02_borrower_default_risk.md` | Documents borrower segmentation, behavioral risk scoring methodology, default risk analysis, and identification of early warning signals. |
| `phase_03_financial_exposure_risk.md` | Explains the Exposure Index methodology, financial exposure analysis, revenue leakage assessment, and validation of exposure-based borrower segmentation. |
| `phase_04_operational_inefficiency.md` | Evaluates operational lending inefficiencies, approval quality, portfolio characteristics, and opportunities to improve lending decisions. |
| `phase_05_dashboard_design_documentation.md` | Documents the dashboard design process, including KPI selection, chart selection, layout decisions, interactivity, visual hierarchy, and how analytical findings were translated into decision-ready dashboards. |
| `phase_06_business_insights_recommendations.md` | Consolidates the project's key business insights, evidence-backed recommendations, limitations, and potential actions for improving lending decisions, managing borrower risk, and reducing financial exposure. |
| `phase_07_inference_prediction.md` | Chi-square and two-proportion z-tests on the risk tiers, and a logistic regression evaluated on a held-out test set, with the December 2026 correction checks. |

---

# Reference Documentation

| Document | Purpose |
|----------|---------|
| `data_dictionary.md` | Defines every original dataset field and engineered feature used throughout the project. |
| `project_glossary.md` | Provides definitions of lending, credit risk, fintech, and analytical terminology referenced throughout the project. |
| `security_notes.md` | Documents credential management, environment configuration, security improvements, and development best practices. |
| `published_surfaces.md` | Lists every place the findings appear outside the repository, with links and the date each was last checked. |
| `credit_review_slides.pdf` | Slides that present the findings to a credit team, exported from PowerPoint. |
| `tableau_blueprint.md` | Describes the Tableau dashboard architecture, worksheet mapping, data sources, filters, calculated fields, navigation, and dashboard design plan. |

---

# Project Workflow

```text
Phase 00
Project Setup & Data Ingestion
        │
        ▼
Phase 01
Data Cleaning & Exploratory Data Analysis
        │
        ▼
Phase 02
Borrower Default Risk Analysis
        │
        ▼
Phase 03
Financial Exposure Risk Analysis
        │
        ▼
Phase 04
Operational Inefficiency Analysis
        │
        ▼
Interactive Tableau Dashboard
        │
        ▼
Business Insights & Recommendations
```

---

# Project Assets

| Folder | Description |
|----------|-------------|
| `data/raw/` | Original Kaggle dataset used for the analysis. |
| `data/processed/` | Cleaned, feature-engineered, and analysis-ready datasets generated throughout the project. |
| `sql/` | SQL scripts used for database setup, exploratory analysis, segmentation, and business analysis. |
| `notebooks/` | Python notebooks covering ETL, data cleaning, feature engineering, risk scoring, exposure analysis, visualization, and model preparation. |
| `outputs/` | Exported SQL query results, figures, intermediate analysis outputs, and supporting files. |
| `tableau/` | Tableau workbook, dashboard assets, screenshots, and Tableau Public publication files. |

---

# Recommended Reading Order

For the best understanding of the project, review the documentation in the following order:

1. `README.md`
2. `phase_00_project_setup.md`
3. `phase_01_data_cleaning_eda.md`
4. `phase_02_borrower_default_risk.md`
5. `phase_03_financial_exposure_risk.md`
6. `phase_04_operational_inefficiency.md`
7. `phase_05_dashboard_design_documentation.md`
8. `phase_06_business_insights_recommendations.md`
9. `phase_07_inference_prediction.md`
10. `data_dictionary.md`
11. `project_glossary.md`
12. `security_notes.md`
13. `tableau_blueprint.md`

---

# Documentation Standards

Throughout the project, all documentation follows these principles:

- Clear separation between observed findings and analytical assumptions.
- Reproducible analytical workflow from raw data to final dashboard.
- Transparent documentation of data quality issues and mitigation strategies.
- Business-oriented interpretation of statistical findings.
- Consistent naming conventions across SQL, Python, Tableau, and documentation.
- Version-controlled project assets to support reproducibility.

---

# Related Resources

| Resource | Description |
|----------|-------------|
| `README.md` | Project overview, business problem, methodology, key findings, deliverables, and reproduction guide. |
| `PROJECT_INFO.md` | Project charter, written retrospectively in October 2026: question, scope, metric definitions and known risks. |
| `LICENSE` | Open-source license governing project usage and distribution. |

---

**Last Updated:** December 2026
