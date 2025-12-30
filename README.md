# 📊 Azure End-to-End Data Engineering Project – AP Morgan Architecture

## 📌 Project Overview
This project demonstrates an end-to-end **Azure Data Engineering architecture** inspired by a real-world enterprise use case (AP Morgan).  
The goal of this project is to design and implement a **scalable, secure, and production-ready data pipeline** using Azure native services.

This repository is intended to showcase **hands-on Azure Data Engineering skills** to interviewers, including data ingestion, orchestration, transformation, validation, error handling, and security best practices.

---

## 🏗️ Architecture Overview

### High-Level Data Flow

data_pipeline_flow:
  - step: 1
    name: Source Data
    description: Raw data from external or on-premise systems

  - step: 2
    name: Landing Zone
    service: Azure Data Lake Storage Gen2
    description: Stores raw ingested data in original format

  - step: 3
    name: Orchestration
    service: Azure Data Factory
    description: Triggers and manages data ingestion pipelines

  - step: 4
    name: Processing
    service: Azure Databricks
    description: Data cleansing, transformation, and validation
    outputs:
      - zone: Staging Zone
        type: Valid Records
        purpose: Data ready for downstream consumption
      - zone: Rejected Zone
        type: Invalid Records
        purpose: Data failing business or schema validation

  - step: 5
    name: Schema Validation
    service: SQL
    description: Validates transformed data against predefined schema

  - step: 6
    name: Security
    service: Azure Key Vault
    description: Manages secrets, keys, and credentials securely



### Architecture Diagram
📌 Refer to the architecture diagram below:

<img width="500" height="600" alt="ChatGPT Image Dec 31, 2025, 12_20_17 AM" src="https://github.com/user-attachments/assets/4861c756-25b5-4473-89ae-013ebe5a3745" />


📷 Architecture Diagram Screenshot  
`screenshots/architecture_diagram.png`

---

## ☁️ Azure Services Used

| Service | Purpose |
|------|--------|
| Azure Data Lake Storage Gen2 | Stores raw, staging, and rejected data |
| Azure Data Factory | Orchestrates data ingestion and pipeline execution |
| Azure Databricks | Data transformation, validation, and processing |
| Azure SQL Database | Stores reference schema for validation |
| Azure Key Vault | Secure storage of secrets and credentials |
| Azure Managed Identity | Secure authentication without hardcoded secrets |

---

## 📂 Project Folder Structure

azure-ap-morgan-project:
  notebooks:
    - data_validation.ipynb
    - transformation.ipynb

  adf:
    pipeline_json: {}

  sql:
    - schema.sql

  screenshots:
    - landing_zone.png
    - adf_pipeline.png
    - databricks_notebook.png
    - staging_container.png
    - rejected_container.png
    - key_vault.png
    - architecture_diagram.png

  README.md: null



---

## 🔄 Data Pipeline Explanation (Step-by-Step)

### 1️⃣ Landing Zone – ADLS Gen2
- Raw source data is ingested into the **Landing container**
- Data remains unchanged (raw format)
- Acts as the single source of truth

📷 Screenshot: `screenshots/landing_zone.png`

---

### 2️⃣ Azure Data Factory (ADF)
- ADF pipeline reads data from the Landing Zone
- Triggers Azure Databricks notebooks
- Manages scheduling and orchestration

📷 Screenshot: `screenshots/adf_pipeline.png`

---

### 3️⃣ Azure Databricks – Data Processing
Databricks performs:
- Data cleansing and transformation
- Schema validation against SQL reference
- Business rule validation

Processing logic:
- **Valid records → Staging container**
- **Invalid records → Rejected container**

📷 Screenshot: `screenshots/databricks_notebook.png`

---

### 4️⃣ Staging & Rejected Zones
- **Staging Zone**
  - Contains clean, validated, analytics-ready data
- **Rejected Zone**
  - Stores invalid or corrupted records for auditing and reprocessing

📷 Screenshots:
- `screenshots/staging_container.png`
- `screenshots/rejected_container.png`

---

### 5️⃣ SQL Schema Validation
- Azure SQL Database stores reference schema
- Databricks validates incoming data against the schema
- Ensures data quality and consistency

📷 Screenshot: `screenshots/sql_schema.png`

---

### 6️⃣ Azure Key Vault – Security
- Stores secrets such as:
  - SQL connection strings
  - Storage account keys
- Accessed securely using Managed Identity
- No secrets are hardcoded in code or notebooks

📷 Screenshot: `screenshots/key_vault.png`

---

## 🔐 Security Best Practices
- No hardcoded credentials
- Azure Managed Identity for authentication
- Secrets stored securely in Azure Key Vault
- Role-Based Access Control (RBAC) enabled

---

## 🚀 Key Features
✔ End-to-end Azure data pipeline  
✔ Enterprise-grade architecture design  
✔ Data validation and rejection handling  
✔ Secure secret management  
✔ Interview-ready real-world project  

---

## 🧠 What I Learned
- Designing enterprise-level Azure data architectures
- Building and orchestrating pipelines using ADF
- Data validation strategies using Databricks
- Secure secret management with Azure Key Vault
- Handling bad data using rejected zones

---

## 🎯 Use Cases
This architecture can be used for:
- Banking and finance data ingestion
- ETL / ELT pipelines
- Data quality enforcement systems
- Analytics and reporting platforms

---

## ▶️ How to Run This Project
1. Create required Azure resources
2. Upload source data to the Landing container
3. Trigger the Azure Data Factory pipeline
4. Monitor Databricks execution
5. Validate data in Staging and Rejected containers

---

## 📞 Contact
**Name:** Ranjit Kulkarni  
**Role:** Aspiring Data Engineer  
**Skills:** Azure, Databricks, ADF, SQL, Python, Spark  

---

⭐ If you find this project useful, feel free to give it a star on GitHub!




