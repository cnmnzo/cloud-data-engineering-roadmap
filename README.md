# cloud-data-engineering-roadmap
My study roadmap and hands-on portfolio targeting Microsoft Fabric, Dataverse, SQL, and PySpark

# 🚀 Cloud Data & BI Engineering Roadmap (Microsoft Stack)

This repository documents my structured hands-on journey transitioning from **BI Reporting & Data Analysis** into **Modern Cloud Data Engineering**.

The curriculum focuses on modern lakehouse architectures using **Microsoft Fabric, PySpark, SQL, Dataverse, and Delta Lake**.

---

## 🏗️ Architecture & Stack
* **Cloud Platform:** Microsoft Fabric / Azure Data Lake Storage (ADLS Gen2)
* **Data Ingestion & Integration:** Azure Data Factory, Synapse Link for Dataverse, Python REST APIs
* **Transformation & Processing:** PySpark (Apache Spark), Modern SQL
* **Modeling & Analytics:** Dimensional Modeling (Star Schema / Medallion), Power BI Direct Lake

---

## 📅 Monthly Progress & Deliverables

| Month | Focus Area | Core Artifact / Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **01** | [Modern SQL & Dimensional Modeling](./01-sql-data-modeling) | Star Schema, SCD Type 2 logic, and ERD system diagram | 🔄 In Progress |
| **02** | [Python Ingestion Pipelines](./02-python-pipelines) | API ETL script with schema validation and error logging | ⏳ Pending |
| **03** | [Microsoft Fabric & Medallion Architecture](./03-fabric-pyspark) | PySpark notebooks implementing Bronze ➔ Silver ➔ Gold lakehouse | ⏳ Pending |
| **04** | [Dataverse & CRM Integration](./04-dataverse-integration) | Synapse Link export pipeline handling soft deletes & CRM entities | ⏳ Pending |
| **05** | [Enterprise Semantic Modeling](./05-powerbi-fabric) | Direct Lake model with Tabular Editor & DAX optimization | ⏳ Pending |
| **06** | [End-to-End Capstone Project](./06-capstone-project) | Production-ready CRM Lakehouse pipeline feeding Power BI executive suite | ⏳ Pending |

---

## 🛠️ Project Highlights

### 📁 Month 1: Advanced SQL & Dimensional Modeling
* **Goal:** Design a production-grade dimensional data mart for business reporting.
* **Key Topics:** Window Functions, Common Table Expressions (CTEs), Star Schema, Fact/Dimension tables, SCD Types.
* **Artifacts:**
  * `schema.sql`: DDL scripts for dimensional modeling.
  * `erd_diagram.png`: Database relational schema.

*(Detailed documentation and execution scripts located in each respective directory).*

---

### 📁 Month 2: Python Ingestion Pipelines & API Extraction
* **Goal:** Build modular, production-ready Python extraction scripts that pull data from external APIs, handle rate limiting, clean payloads, and stage them for lake ingestion.
* **Key Topics:** `requests`, `pandas`/`polars`, JSON parsing, schema validation, error handling (`try/except`), and structured logging.
* **Artifacts:**
  * `ingest_api.py`: Python script extracting paginated records from a REST/OData endpoint.
  * `data_validator.py`: Script enforcing schema types, null checks, and formatting rules.
  * `pipeline_log.txt`: Sample output log verifying automated extraction and error tracking.

---

### 📁 Month 3: Microsoft Fabric & Medallion Architecture (PySpark)
* **Goal:** Construct a lakehouse in Microsoft Fabric utilizing Apache Spark to process large-scale data across Medallion layers.
* **Key Topics:** Microsoft Fabric OneLake, Lakehouse vs. Warehouse, PySpark DataFrame operations, Delta Lake formatting, and partition strategies.
* **Artifacts:**
  * `bronze_to_silver.ipynb`: PySpark notebook transforming raw bronze landing files into cleaned, deduplicated Delta tables.
  * `silver_to_gold.ipynb`: Aggregation notebook building business-level datamarts with optimized Delta write patterns.
  * `architecture_flow.png`: Visual diagram showing data progression through Bronze ➔ Silver ➔ Gold.

---

### 📁 Month 4: Dataverse & CRM Integration Architecture
* **Goal:** Architect a direct integration pipeline from Microsoft Dataverse / Dynamics 365 into cloud lake storage using Azure Synapse Link.
* **Key Topics:** CRM entity modeling (`Accounts`, `Contacts`, `Leads`, `Opportunities`), handling soft deletes (`statecode`/`statuscode`), polymorphic lookups, and Synapse Link continuous export.
* **Artifacts:**
  * `dataverse_schema_mapping.md`: Technical documentation mapping standard/custom CRM tables and relationship logic.
  * `delta_merge_logic.sql`: SQL/PySpark script handling upserts and soft-deleted CRM records.
  * `synapse_link_setup_guide.md`: Step-by-step configuration guide for streaming Dataverse tables to Delta format.

---

### 📁 Month 5: Enterprise Semantic Modeling & Direct Lake
* **Goal:** Connect Power BI directly to the Fabric Lakehouse using Direct Lake mode, optimizing DAX measures and model performance for enterprise-scale reporting.
* **Key Topics:** Direct Lake architecture, Composite Models, Tabular Editor best practices, DAX Studio query tuning, and incremental refresh rules.
* **Artifacts:**
  * `semantic_model_documentation.md`: Model layout, relationship types, and calculation groups.
  * `performance_benchmark.png`: DAX Studio trace metrics comparing Import mode vs. Direct Lake execution speed.
  * `sample_dashboard.pbip`: Power BI project file (or report screenshots) demonstrating real-time analytical reporting.

---

### 📁 Month 6: End-to-End Enterprise CRM Lakehouse Capstone
* **Goal:** Deliver a unified, production-grade cloud data platform integrating all previous components into an automated data pipeline.
* **Key Topics:** End-to-end pipeline orchestration (Fabric Data Factory), automated data quality alerting, end-to-end security/governance, and production documentation.
* **Artifacts:**
  * `system_architecture_diagram.png`: Comprehensive architectural blueprint from CRM source to executive dashboard.
  * `deployment_runbook.md`: Detailed setup instructions for provisioning resources, scheduling pipelines, and managing credentials.
  * `executive_dashboard_preview.png`: High-level business intelligence dashboard powered by the complete pipeline.

## 📬 Contact & Connect
* **LinkedIn:** [https://www.linkedin.com/in/christian-jay-nemenzo-1539a221b/]
* **Portfolio / Credentials:** [Link to your certifications or website]
