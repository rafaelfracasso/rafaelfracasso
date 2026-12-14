# Rafael Fracasso

**Data Engineer · Lakehouse, pipelines and applied AI (LLM, RAG, MCP)**

🇧🇷 Engenheiro de dados em Cuiabá, MT

Nearly 20 years in software, the last 6 in data. Today I work full-time as a data engineer at the Court of Justice of Mato Grosso (TJMT), building data and AI solutions, and in parallel as an independent consultant for an agribusiness group (Grupo Locks), where I build its data platform. Across both: lakehouses, ingestion pipelines, governed access and LLM tools that run on top of them.

## Selected work

> Most of my work lives in private/institutional repositories. Each project below has a written [case study](https://github.com/rafaelfracasso/case-studies) with the problem, design decisions, results and what did not work.

- **[Grupo Locks data platform](https://github.com/rafaelfracasso/case-studies/tree/main/locks-data-platform)** · Data scattered across ERPs and field systems. Built a lakehouse with dlt, Airflow 3 and Apache Iceberg on Amazon S3 Tables (bronze, silver, gold), with DAG conventions checked in CI. **Hourly loads with 99.4% run success; the group's BI and Data Hub read from it.**
- **[Data Hub (MCP)](https://github.com/rafaelfracasso/case-studies/tree/main/data-hub-mcp)** · Business users depended on IT for every query. Built an MCP server that routes natural-language questions to human-validated queries, falling back to read-only SQL on Athena under the user's own permissions, with an audit trail. **Business users ask questions in plain language and get answers within their own permissions, without waiting for IT.**
- **[IArrecadação (TJMT)](https://github.com/rafaelfracasso/case-studies/tree/main/iarrecadacao)** · Court fees were reviewed case by case, with some at risk of expiring. Designed and built end to end a tool where LLMs (AWS Bedrock, Azure OpenAI) read case documents and separate fee waivers from fees due. **2026 pilot: 191,590 cases, status determined for ~88% (fee waiver or fees due), ~640 per business day, US$ 0.11 per case.**
- **[TJMT extrajudicial lakehouse](https://github.com/rafaelfracasso/case-studies/tree/main/tjmt-extrajudicial-lakehouse)** · Data volume made BI unworkable on SQL Server. Built incremental ingestion of 36 tables, medallion layers in Iceberg, PySpark on OpenShift, hourly Airflow runs, a star schema and reconciliation against the source. **BI moved off SQL Server onto the lakehouse, refreshed every hour.**
- **[LIA, support agent on Microsoft Teams](https://github.com/rafaelfracasso/case-studies/tree/main/lia-support-agent)** · Co-developed (I owned infrastructure and integrations); the orchestrator is the open-source Hermes Agent. Answers from the knowledge base (RAG), opens and tracks tickets and runs controlled actions via MCP. **935 conversations; 84% ended without an IT ticket.**
- **[Case-law search with AI (TJMT, POC)](https://github.com/rafaelfracasso/case-studies/tree/main/case-law-ai)** · Proof of concept in a test environment: natural-language search that cites rulings, a knowledge graph linking rulings by thesis, statute and precedent, and a radar of possible divergences between chambers for human review. **22 divergences between chambers confirmed by human review.**
- **[Data lake access governance](https://github.com/rafaelfracasso/case-studies/tree/main/data-access-governance)** · Access relied on IAM users created one by one. Designed SAML federation (AD + Keycloak) with per-area AWS roles, then AWS Lake Formation with sensitivity and domain tags, plus who-can-see-what audit reports. **No more IAM users created one by one: 83 of 100+ users sign in through AD SSO.**
- **[Data status panel](https://github.com/rafaelfracasso/case-studies/tree/main/data-status-panel)** · When a BI number looked stale, nobody knew where the data stopped. Built a panel showing, per source system, freshness and the bronze/silver/gold trail, with lineage generated from the DAGs themselves. **One place to see where data stopped; no wait above 2 h in the 2026-12-07 snapshot.**

## Public repos

- [cloudtrail-dashboard](https://github.com/rafaelfracasso/cloudtrail-dashboard) · Audit, security and FinOps dashboard over AWS CloudTrail, served from a local Parquet cache (Streamlit + DuckDB, incremental sync via Athena).
- [sql-performance-monitor](https://github.com/rafaelfracasso/sql-performance-monitor) · Performance monitor for SQL Server, PostgreSQL and SAP HANA, with LLM query analysis, alerts and a web dashboard (DuckDB history).

## Stack

- **Data engineering:** Apache Airflow, Apache Spark / PySpark, Apache Iceberg, dlt, Apache NiFi, Trino, Nessie, dimensional modeling
- **Cloud and platform:** AWS (S3 Tables, Athena, Glue, Lake Formation, Lambda, Step Functions, Bedrock), Kubernetes / OpenShift, Docker, Keycloak / SAML, Azure DevOps CI/CD
- **AI / LLM:** RAG, MCP, LightRAG, Neo4j, pgvector, Langfuse, Azure OpenAI
- **Languages and databases:** Python, SQL, C#, PostgreSQL, SQL Server, SAP HANA, DuckDB

## Career

- **TJMT, data engineer** (2025–present, full-time) · Data and AI solutions.
- **Grupo Locks, data engineer** (2025–present, independent consultant) · Through Nuvem Tecnologia in 2023–2024; direct contract since Aug 2025.
- **Nuvem Tecnologia** (2020–2024) · Data engineer: AWS data lakes built from scratch, Iceberg lakehouse, NiFi and Airflow pipelines, satellite imagery pipeline with ML models.
- **TJMT, Data Analytics lead** (2019–2020) · Led the analytics team delivering dashboards in Qlik Sense.
- **Totem TI, software engineer (consultant)** (2018) · Two-way database sync between an agribusiness group's operations in Brazil and the Netherlands.
- **Own business** (2017–2018) · Ran a small artisanal coffee roastery: production, sales and operations.
- **TJMT, .NET developer** (2010–2016) · Systems with dynamic connection routing across 94 databases in 79 judicial districts.
- **Sitevip Internet, web developer** (2007–2010) · Where it started.

## Contact

[LinkedIn](https://www.linkedin.com/in/rafaelfracasso) · [Portfolio](https://dataengineer.help/hub/rafaelfracasso)
