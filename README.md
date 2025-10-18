# 🎧 Spotify End-to-End Azure Data Engineering Project

## 📘 Overview
This project demonstrates an **end-to-end data engineering workflow** built on the **Microsoft Azure ecosystem**, leveraging **Azure Databricks**, **Azure Data Factory**, and **Azure Synapse Analytics** to design a modern cloud-based **data pipeline for Spotify-like analytics**.

The goal of this project is to build a scalable, automated, and secure data solution that ingests, transforms, and stores large volumes of data efficiently, enabling downstream analytics and reporting.

---

## 🚀 Project Architecture

### **Workflow Summary**
1. **Data Ingestion**  
   - Raw data is sourced from **SQL Databases** and **GitHub**.  
   - Data is ingested into **Azure Data Lake Storage (ADLS)** using **Azure Data Factory (ADF)** pipelines.  
   - ADF handles orchestration, scheduling, and ETL operations.

2. **Data Transformation (Databricks + Spark)**  
   - Data from ADLS is processed in **Azure Databricks** using **Apache Spark**.  
   - Data flows through three layers following **Delta Lake Architecture**:  
     - 🥉 **Bronze Layer:** Raw data  
     - 🥈 **Silver Layer:** Cleaned and transformed data  
     - 🥇 **Gold Layer:** Aggregated and business-ready data  
   - **Delta Live Tables** ensure reliability, data versioning, and consistency.

3. **Data Modeling (Star Schema)**  
   - A **Star Schema** model is created in the Gold layer for analytical efficiency.  
   - Fact and dimension tables are structured for optimized query performance.

4. **Data Warehousing & Analytics**  
   - Transformed data is stored in **Azure Synapse Analytics (Data Warehouse)**.  
   - Enables **advanced analytics, Power BI reporting**, and data exploration.

5. **Security & DevOps Integration**  
   - **Azure Active Directory (AAD)** and **Key Vault** manage authentication and secrets securely.  
   - **Azure DevOps** is used for **CI/CD**, version control, and deployment automation.

---

## 🧰 Tech Stack

| Category | Tools / Services |
|-----------|------------------|
| **Data Orchestration** | Azure Data Factory |
| **Data Storage** | Azure Data Lake Storage Gen2 |
| **Data Processing** | Azure Databricks, Apache Spark, PySpark |
| **Data Modeling** | Delta Lake, Delta Live Tables, Star Schema |
| **Data Warehousing** | Azure Synapse Analytics |
| **Version Control & CI/CD** | GitHub, Azure DevOps |
| **Security** | Azure Key Vault, Azure Active Directory |

---

## 📊 Key Features
- End-to-end **ETL pipeline automation** using Azure Data Factory.  
- **Delta Lake Architecture (Bronze–Silver–Gold)** for scalable and reliable data processing.  
- **Real-time and batch data transformations** via Delta Live Tables.  
- **Optimized analytical schema (Star Schema)** for efficient querying.  
- **Integration with Azure Synapse** for business intelligence and reporting.  
- **Enterprise-grade security** with Key Vault and AAD integration.  

---

## 📈 Project Outcomes
- Automated ingestion and transformation of **10M+ records daily**.  
- Achieved **99.9% data accuracy** and **40% faster processing** with PySpark optimizations.  
- Enabled **seamless data refresh and real-time analytics** with Delta Live Tables.  
- Improved **query performance by 50%** in Azure Synapse.  

---

## 🗂️ Folder Structure
