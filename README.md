# 🏭 Adventure Works Data Pipeline on Azure (ADF | Databricks | Synapse | Medallion Architecture)

## 📌 Overview

This project implements a **production-grade, end-to-end batch data engineering pipeline** on Azure using the **Adventure Works dataset**. The solution follows the **Medallion Architecture (Bronze → Silver → Gold)** to ensure scalability, data quality, and maintainability.

The pipeline ingests raw data from external sources, processes it using distributed computing (Databricks), and delivers **analytics-ready datasets** for reporting and business intelligence using Synapse and Power BI.

---

## ⚡ Key Highlights (Quick Summary)

- Built end-to-end Azure data pipeline using ADF, Databricks, ADLS, and Synapse  
- Implemented Medallion Architecture (Bronze → Silver → Gold)  
- Designed scalable ingestion using parameterized ADF pipelines  
- Performed distributed data processing using PySpark  
- Delivered curated datasets for analytics and business reporting  
- Integrated Synapse and Power BI for data consumption  

---

## 🏗️ Architecture

![Architecture Diagram](./docs/data_pipeline_architecture.png)

---

## 🔄 End-to-End Data Flow

**External Sources → ADF → Bronze (Raw) → Databricks → Silver (Cleaned) → Gold (Curated) → Synapse → Power BI**

---

## 📁 Repository Structure

- `docs/` → Architecture diagrams and documentation  
- `notebooks/` → Databricks notebooks (transformations)  
- `scripts/` → Supporting scripts and pipeline logic  
- `README.md` → Project documentation  

---

## 📂 Data Source

- Dataset: Adventure Works  
- Format: Parquet / Structured Data  
- Source Type: External data sources  
- Ingestion: Azure Data Factory pipelines  

---

## 🥉 Bronze Layer – Raw Data Ingestion

### 🔧 Tool: Azure Data Factory (ADF)

Responsible for ingesting raw data into the data lake with minimal transformation.

### Key Features:

- Parameterized pipelines for flexible ingestion  
- Support for multiple data sources  
- Automated orchestration using ADF pipelines  
- Integration using Self-Hosted Integration Runtime (SHIR)  

### Details:

- Load Type: Batch processing  
- Write Mode: Append  
- Transformations: None  
- Storage: Azure Data Lake Storage Gen2  

### Purpose:

- Preserve raw data in original format  
- Enable traceability and reprocessing  
- Act as a single source of truth  

---

## 🥈 Silver Layer – Data Transformation

### 🔧 Tool: Azure Databricks (PySpark)

Transforms raw Bronze data into clean, structured datasets.

### Transformations:

- Data cleansing and validation  
- Schema enforcement and standardization  
- Deduplication  
- Handling null/missing values  
- Derived columns and enrichment  
- Business rule implementation  

### Details:

- Load Type: Batch processing  
- Write Mode: Overwrite  
- Output: Cleaned and structured datasets  

### Purpose:

- Improve data quality  
- Standardize datasets for downstream use  
- Prepare data for analytics  

---

## 🥇 Gold Layer – Business & Analytics Layer

### 🔧 Tools: Databricks (SQL/PySpark) + Azure Synapse Analytics

Produces business-ready datasets optimized for analytics and reporting.

### Transformations:

- Aggregations (sales, revenue, KPIs)  
- Data integration across domains  
- Business logic implementation  
- Joins across fact and dimension datasets  

### Data Modeling:

- Star schema (Fact & Dimension tables)  
- Denormalized datasets for performance  
- External tables in Synapse for querying  

### Purpose:

- Enable fast analytical queries  
- Deliver curated datasets for reporting and decision-making  

---

## 📊 Data Consumption

### 🔧 Tools: Azure Synapse Analytics + Power BI

- Business intelligence dashboards  
- Ad-hoc SQL querying  
- KPI reporting and trend analysis  
- Data exploration  

---

## ⚙️ Technologies Used

- Azure Data Factory (ADF)  
- Azure Data Lake Storage Gen2  
- Azure Databricks  
- Azure Synapse Analytics  
- Power BI  
- PySpark  
- Parquet / Delta Lake  

---

## 🔐 Security & Governance

### Key Components:

- **Azure Key Vault**
  - Secure storage for secrets and credentials  

- **Managed Identity**
  - Eliminates hardcoded credentials  
  - Enables secure service-to-service communication  

- **Databricks Secret Scope**
  - Secure access to credentials within notebooks  

### Best Practices:

- No hardcoded credentials  
- Role-based access control (RBAC)  
- Secure data access using managed identities  
- Encryption at rest and in transit  

---

## 🔔 Monitoring & Orchestration

### Tools:

- Azure Data Factory Monitoring  
- Logic Apps (Email Notifications)  

### Features:

- Pipeline success/failure alerts  
- Centralized pipeline monitoring  
- Logging and observability  

---

## 🚀 Key Highlights (Technical)

- End-to-end Medallion Architecture implementation  
- Scalable and modular pipeline design  
- Secure integration using Managed Identity & Key Vault  
- Separation of concerns across data layers  
- Production-ready orchestration and monitoring  
- Integration with Synapse and Power BI  

---

## 📈 Future Enhancements

- Implement incremental (delta) loading  
- Extend Delta Lake usage across layers  
- Add CI/CD pipelines (Azure DevOps / GitHub Actions)  
- Enhance monitoring with Azure Monitor & Log Analytics  
- Optimize cost using auto-scaling clusters  
- Implement data quality checks (Great Expectations / Deequ)  

---

## 💬 Conclusion

This project demonstrates how to design and implement a **scalable, secure, and enterprise-grade data engineering pipeline** on Azure. It highlights best practices in data ingestion, transformation, modeling, security, and analytics integration.

---

## 👨‍💻 Author

**Shailesh Sakule**
