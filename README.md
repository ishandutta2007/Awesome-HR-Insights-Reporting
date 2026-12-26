# Awesome-HR-Insights-Reporting

# Top HR Insights & Reporting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on People Analytics, Headcount & Attrition Forecasting, Dynamic Org Charts, Compensation & DEIB Dashboards, Pulse/eNPS Surveys & Governed HR Data Warehouses*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **HR Insights & Reporting**. These systems unify HRIS, payroll, ATS recruiting, performance OKRs, and employee engagement surveys into actionable people intelligence—delivering executive headcount reports, turnover and flight-risk predictions, pay-equity audits, interactive org charts, and continuous employee sentiment analytics.

**Examples** include Gusto Insights and Reporting, Visier, ChartHop, Culture Amp, One Model, Lattice Analytics, BambooHR Reporting, Rippling Analytics, Crunchr, and Workday Peakon Employee Voice (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted people-analytics BI & semantic layers (`Apache Superset`, `Metabase`, `Lightdash`, `Cube`, `Evidence`, `Frappe Insights`), HRIS/HCM reporting & dynamic org-chart tools (`Frappe HR`, `Horilla HR`, `MintHCM`, `d3-org-chart`, `OrangeHRM`), employee pulse & engagement survey platforms (`Formbricks`, `LimeSurvey`), and people-science ML/survival & data pipelines (`lifelines`, `Fairlearn`, `SHAP`, `Airbyte`, `dlt`) — ideal for people-analytics leads, HRIS analysts, data scientists, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Gusto Insights and Reporting](https://gusto.com)**  
  Small-to-mid-market payroll and HR analytics suite providing automated turnover reports, anonymous employee satisfaction surveys, compensation benchmarks, and tax/labor cost summaries.

- **[Visier](https://visier.com)**  
  Enterprise people analytics platform delivering pre-built workforce data models, AI-driven attrition risk predictions, compensation equity insights, and headcount planning.

- **[ChartHop](https://charthop.com)**  
  Dynamic org-chart, headcount planning, and people analytics platform uniting live HRIS/ATS visualizations, compensation review cycles, and scenario modeling.

- **[Culture Amp](https://cultureamp.com)**  
  Employee experience and people analytics platform combining scientifically validated engagement surveys, 360-degree performance reviews, and benchmarked retention analytics.

- **[One Model](https://onemodel.co)**  
  Enterprise people data orchestration and analytics platform automating HRIS data ingestion, governed metric definitions, and explainable machine-learning workforce forecasts.

- **[Lattice Analytics](https://lattice.com)**  
  People strategy and performance analytics suite connecting OKRs, continuous feedback, compensation reviews, and engagement surveys into manager and executive insights.

- **[BambooHR Reporting](https://bamboohr.com)**  
  Built-in HRIS reporting and analytics module offering instant turnover, headcount, PTO usage, compensation, and EEO/compliance reports with automated scheduling.

- **[Rippling Analytics](https://rippling.com)**  
  Cross-module workforce analytics engine combining HRIS, payroll, time tracking, benefits, and IT app/device usage data into unified custom reports and headcount dashboards.

- **[Crunchr](https://crunchr.com)**  
  Self-service people analytics and strategic workforce planning solution offering intuitive dashboards for retention, diversity/DEIB, skills intelligence, and org design.

- **[Workday Peakon Employee Voice](https://workday.com)**  
  Continuous employee listening and sentiment analytics platform using natural-language processing and real-time benchmarks to measure engagement, burnout, and retention risk.

## Open-Source GitHub Projects

- **[Apache Superset (`apache/superset`)](https://github.com)**  
  Apache-2.0 enterprise data exploration and BI platform featuring 40+ interactive chart types, Row-Level Security (RLS) for department managers, SQL Lab, and executive HR dashboards.

- **[Metabase (`metabase/metabase`)](https://github.com)**  
  AGPL-3.0 self-service BI and reporting platform enabling HR business partners to build drill-through headcount, attrition, and recruiting funnel dashboards without writing SQL.

- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  
  MIT-licensed open-source Looker alternative built natively on dbt allowing people-analytics engineers to define governed HR metrics in YAML and expose self-service dashboards.

- **[Frappe HR (`frappe/hrms`) & Frappe Insights (`frappe/insights`)](https://github.com)**  
  GPL-3.0 / AGPL-3.0 100% open-source HR suite paired with Frappe Insights BI offering interactive org charts, recruitment funnel analytics, attendance heatmaps, and payroll reports.

- **[Horilla HR (`horilla/horilla-hr`)](https://github.com)**  
  LGPL-2.1 self-hosted Django HRMS featuring built-in HR analytics dashboards tracking recruitment pipelines, employee turnover, leave patterns, attendance, and performance OKRs.

- **[Formbricks (`formbricks/formbricks`)](https://github.com)**  
  AGPL-3.0 modern open-source experience and survey platform (Culture Amp / Peakon pulse alternative) supporting anonymous eNPS, onboarding, and exit surveys with automated analytics.

- **[LimeSurvey (`LimeSurvey/LimeSurvey`)](https://github.com)**  
  GPL-2.0 enterprise-proven open-source survey and statistical analysis suite used for large-scale 360-degree feedback, employee engagement, and organizational climate studies.

- **[d3-org-chart (`bumbeishvili/org-chart`)](https://github.com)**  
  MIT-licensed highly customizable D3.js organizational chart library powering interactive, zoomable, searchable hierarchy and span-of-control visualizations (ChartHop-style UIs).

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Apache-2.0 open-source semantic layer and headless BI API centralizing governed people-analytics metric definitions, role-based access rules, and pre-aggregation caching.

- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  
  MIT-licensed BI-as-code framework turning SQL queries and Markdown into reproducible monthly board-level People & Compensation reports powered by DuckDB WASM.

- **[lifelines (`CamDavidsonPilon/lifelines`)](https://github.com)**  
  MIT-licensed Python survival analysis library widely used by people-analytics data scientists to model employee tenure, Kaplan-Meier retention curves, and Cox proportional-hazards attrition risk.

- **[Fairlearn (`fairlearn/fairlearn`)](https://github.com)**  
  MIT-licensed Python toolkit created at Microsoft for assessing and mitigating demographic fairness and bias in compensation equity, promotion, and hiring models.

- **[SHAP (`shap/shap`)](https://github.com)**  
  MIT-licensed explainable AI library quantifying feature contributions (e.g., tenure, manager changes, compa-ratio) in employee attrition and performance models.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  
  ELv2 / MIT open-source ELT platform syncing incremental data from BambooHR, Workday, Greenhouse, Lever, Gusto, and ADP into PostgreSQL, Snowflake, or DuckDB for unified HR reporting.

- **[dlt - data load tool (`dlt-hub/dlt`)](https://github.com)**  
  Apache-2.0 lightweight Python ELT library enabling people-analytics teams to ingest HRIS, ATS, and survey APIs with automatic schema evolution and state tracking.

- **[MintHCM (`minthcm/minthcm`)](https://github.com)**  
  GPL-3.0 open-source Human Capital Management system featuring competency/skills gap reporting, recruitment velocity metrics, time utilization, and HR analytical reports.

- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  
  AGPL-3.0 open-source GenBI semantic Text-to-SQL engine enabling HR leaders to ask natural-language workforce questions safely over governed HR data warehouses.

### Additional Strong Open-Source Options

- **[dbt-core (`dbt-labs/dbt-core`)](https://github.com)** for transforming raw HRIS, ATS, and survey tables into clean, tested dimensional people-analytics data marts (`dim_employees`, `fact_attrition`).
- **[DuckDB (`duckdb/duckdb`)](https://github.com)** for running fast, local in-process SQL analytics over exported HRIS Parquet/CSV snapshots without heavy warehouse infrastructure.
- **[Presidio (`microsoft/presidio`)](https://github.com)** for automatically anonymizing and pseudonymizing employee PII (names, IDs, emails) before feeding HR datasets into BI tools or ML models.
- **[OrangeHRM Open Source (`orangehrm/orangehrm`)](https://github.com)** for customizable PIM employee demographic reports, leave balance summaries, attendance logs, and audit trails.
- **[Grafana (`grafana/grafana`)](https://github.com)** for real-time operational people-ops dashboards tracking helpdesk SLAs, recruiting velocity, and attendance trends.
