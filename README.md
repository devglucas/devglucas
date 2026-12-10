<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Lucas%20Goncalves&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Data%20Engineer%20%E2%80%A2%20Software%20Engineering%20%40%20PUC%20Minas&descAlignY=60&descSize=16&animation=fadeIn" />

**Building reliable data pipelines: from raw sources to analytics-ready data.**

</div>

---

### 👨‍💻 About Me

I'm **Lucas Gonçalves dos Santos**, a **Data Engineer in training** and **Software Engineering** student at **PUC Minas**. I build data pipelines that move, clean, and model data so it can be trusted, and I bring software engineering practices (testing, CI, version control, clean code) to data work.

- 🔄 Building **batch ETL/ELT pipelines** with **Python**, **SQL**, **Spark**, and **dbt**
- 🧱 Modeling data with **medallion architecture** (bronze → silver → gold), **star schemas**, and **SCD Type 2**
- 🌬️ Orchestrating with **Apache Airflow**: sensors, retries, backfills, and data-aware scheduling
- ✅ Treating **data quality** as a feature: data contracts, quarantine tables, tests, and reconciliation against official sources
- 🎓 Software Engineering @ PUC Minas, with a solid back-end foundation

---

### 🛠️ Data Engineering Stack

#### 🐍 Languages & Processing
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=for-the-badge)

#### 🔄 Orchestration & Transformation
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge)
![Prefect](https://img.shields.io/badge/Prefect-070E10?style=for-the-badge&logo=prefect&logoColor=white)

#### ☁️ Data Platforms & Warehouses
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=for-the-badge&logo=apacheparquet&logoColor=white)

#### 🧰 DevOps, Testing & BI
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge)

<details>
<summary><b>💻 Software Engineering background</b></summary>
<br>

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)

</details>

---

### 🚀 Featured Projects

#### 🚕 [NYC Taxi Data Platform](https://github.com/devglucas/NYC-Taxi-Data-Platform)
End-to-end data platform on **real data**: 33 months of New York yellow-taxi trips (**123.5M rows**) joined with hourly weather. Ingestion → **Delta Lake with Spark** (bronze/silver + quarantine) → **dbt** warehouse on DuckDB reading Delta in place → orchestrated by **Airflow**, with **CI on GitHub Actions** and a public **[Tableau dashboard](https://public.tableau.com/app/profile/lucas.goncalves7373/viz/taxis_nyc_painel/Quandoeonde)**.

`Spark` `Delta Lake` `dbt` `DuckDB` `Airflow` `Docker` `GitHub Actions` `Tableau`

#### 🌬️ [NYC Taxi Airflow Pipeline](https://github.com/devglucas/NYC-Taxi-Airflow-Pipeline)
Monthly pipeline orchestrated with **Apache Airflow 3** over 2.1 GB of real TLC Parquet files. Sensors that wait for unscheduled publications, targeted retries, idempotent **backfills**, data-aware scheduling with **Assets**, schema contracts, and reconciliation against the TLC's official report. Includes a side-by-side **Prefect** version for comparison.

`Airflow 3` `Pandas` `DuckDB` `Parquet` `Docker` `Prefect`

#### ⚡ [Smart Meter Lakehouse](https://github.com/devglucas/Smart-Meter-Lakehouse)
**Medallion lakehouse** for smart-meter telemetry with **PySpark and Delta Lake**: incremental loads with **Structured Streaming** and `MERGE`, late and duplicated readings, meter rollovers, fraud and outage detection. Deployable as a **Databricks** job, and benchmarked against an equivalent Pandas pipeline at up to **86M rows**.

`PySpark` `Delta Lake` `Structured Streaming` `Databricks` `pytest`

#### 📦 [Inventory Data Warehouse](https://github.com/devglucas/Inventory-Data-Warehouse)
Inventory **data warehouse built with dbt**: raw → staging → intermediate → **star schema** → analytics marts. **SCD Type 2 snapshots**, incremental models, tests across every layer, and portable macros that run on **DuckDB** locally and on **BigQuery** in the cloud.

`dbt` `DuckDB` `BigQuery` `SQL` `Dimensional Modeling`

<details>
<summary><b>📂 More data projects</b></summary>
<br>

| Project | Description |
|---|---|
| [Marketing Multi-Source ETL](https://github.com/devglucas/Marketing-Multi-Source-ETL) | Multi-source ETL (API, Excel, CSV, JSON) with data contracts, a Parquet lake, attribution, CAC and LTV |
| [Logistics Data Pipeline](https://github.com/devglucas/Logistics-Data-Pipeline) | Parcel-tracking warehouse with incremental loads, dimensional modeling, SLA and bottleneck analysis |
| [HR Data Pipeline](https://github.com/devglucas/HR-Data-Pipeline) | PostgreSQL pipeline with constraints, upserts, SCD Type 2 job history, turnover and anonymization |
| [Financial Transactions](https://github.com/devglucas/Financial-Transactions) | Bank reconciliation, cash flow and payment anomaly detection with Pandas |
| [Sales Analytics](https://github.com/devglucas/Sales-Analytics) | Targets vs. actuals, commissions, price-volume-mix, RFM and retention cohorts |
| [Customer Data Cleaning](https://github.com/devglucas/Customer-Data-Cleaning) | Cleaning, standardization and deduplication of customer records from 3 sources |

</details>

---

### 🌱 Currently Learning

- ☁️ **AWS** data services (S3, Glue, Redshift)
- 📨 **Apache Kafka** and streaming pipelines
- 🏗️ Infrastructure as code for data platforms

---

### 📊 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=devglucas&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117"/>
<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=devglucas&layout=compact&langs_count=7&theme=tokyonight&hide_border=true&bg_color=0d1117"/>

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=devglucas&theme=tokyonight&hide_border=true&background=0d1117&locale=en)](https://git.io/streak-stats)

</div>

---

### 📬 Contact

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/lucasgggs)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:devglucas@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/devglucas)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" />

</div>
