# AWS Data Pipeline for Sales Analytics (End-to-End ETL)

This project demonstrates a **production-style data engineering pipeline** built on **AWS**, covering the complete **data lifecycle**—from ingestion and transformation to analytics and reporting.

The pipeline extracts transactional sales data from a **MySQL database hosted on Amazon RDS**, transforms it into an **analytics-optimized star schema**, and stores it in **Amazon S3 using Parquet format**. The transformed data is queried using **Amazon Athena** and analyzed interactively through **Jupyter Notebooks**. All infrastructure is provisioned using **Terraform (IaC)**.

---


### Solution

Design and implement a **cloud-native ETL pipeline** that decouples analytics from production systems while ensuring scalability, performance, and repeatability.

---

## 🏗 High-Level Architecture

### Data Flow Overview

1. **Source Layer**

   * MySQL database on **Amazon RDS**
   * Operational tables: customers, orders, payments, products, employees, etc.

2. **Processing Layer**

   * **AWS Glue ETL jobs** extract and transform relational data
   * Data modeled into a **star schema** (facts & dimensions)

3. **Storage Layer**

   * Transformed datasets stored in **Amazon S3**
   * Columnar **Parquet format** for optimized analytics

4. **Analytics Layer**

   * **Amazon Athena** enables serverless SQL querying
   * **Jupyter Lab** used for exploration, reporting, and visualization

---

---

## 🔁 ETL Workflow

### 1️⃣ Source Exploration

* Retrieve RDS endpoint using AWS CLI
* Connect using MySQL client
* Validate schema and data integrity

### 2️⃣ Infrastructure Provisioning (Terraform)

```bash
terraform init
terraform plan
terraform apply
```

Provisioned resources include:

* Amazon RDS (MySQL)
* Amazon S3 buckets
* AWS Glue jobs and IAM roles

---

### 3️⃣ Data Transformation with AWS Glue


Transformation highlights:

* Joins normalized relational tables
* Builds **fact_sales** and multiple **dimension tables**
* Writes analytics-ready Parquet files to S3

---

### 4️⃣ Analytics & Reporting

* Athena queries executed directly on S3 data
* Jupyter Notebook connects to Athena
* Enables ad-hoc analysis and visual reporting
* No load on transactional database

---

## 📐 Data Modeling

* **Fact Table:** Sales transactions
* **Dimension Tables:** Customers, Products, Time, Employees, Offices
* Optimized for:

  * Aggregations
  * Time-based analysis
  * BI and reporting use cases

## 🛠 Technology Stack

| Layer        | Technology          |
| ------------ | ------------------- |
| Database     | Amazon RDS (MySQL)  |
| ETL          | AWS Glue (PySpark)  |
| Storage      | Amazon S3 (Parquet) |
| Query Engine | Amazon Athena       |
| IaC          | Terraform           |
| Analytics    | Jupyter Notebook    |
| Cloud        | AWS                 |

---

## 🔐 Key Engineering Considerations

* ✅ Serverless analytics (Athena)
* ✅ Columnar storage for cost and performance efficiency
* ✅ Infrastructure reproducibility using Terraform
* ✅ Separation of OLTP and OLAP workloads
* ✅ Scalable and cloud-native design

---

## 🎯 Outcome & Impact

✔ Enabled fast analytical querying without impacting production
✔ Reduced infrastructure overhead using serverless services
✔ Delivered a reusable, automated ETL pipeline
✔ Improved reporting efficiency for marketing and sales teams

---

## 🚀 Skills Demonstrated (Data Engineer Focus)

* Data Modeling (Star Schema)
* Cloud ETL Design
* AWS Glue & Athena
* Infrastructure as Code (Terraform)
* SQL & Analytics
* Production-grade pipeline design

