# 📊 Data Engineering YouTube Analysis Project  

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazon-aws&logoColor=white)  
![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)  
![ETL](https://img.shields.io/badge/ETL-Glue%20%7C%20Lambda-green)  
![Visualization](https://img.shields.io/badge/BI-QuickSight%20%7C%20Tableau-purple)  


An end-to-end **Data Engineering project** designed to manage, process, and analyze **structured & semi-structured YouTube video data** using **AWS services**. The project demonstrates cloud-based ETL pipelines, centralized data lake design, and BI reporting for actionable insights.  


## 🚀 Project Overview  

This project focuses on building a **scalable cloud-based data pipeline** to process **YouTube Trending Video Data** from Kaggle.  

1. **Data Ingestion** → Collects YouTube trending datasets from Kaggle.  
2. **Data Cleaning** → Performed using **AWS Lambda** functions.  
3. **ETL Processing** → Managed through **AWS Glue ETL jobs**.  
4. **Data Lake Storage** → Clean & transformed data stored in **Amazon S3**.  
5. **Schema Discovery** → Automated with **Glue Crawler**.  
6. **Query & Analysis** → Interactive querying with **AWS Athena**.  
7. **Visualization** → Dashboards built using **Amazon QuickSight** and **Tableau**.  


## 🎯 Project Goals  

- **Data Ingestion** → Build pipelines to ingest data from multiple sources.  
- **ETL System** → Transform raw CSV/JSON data into structured format.  
- **Centralized Data Lake** → Store multi-source data in Amazon S3.  
- **Scalability** → Ensure the system handles increasing data volume.  
- **Cloud-first Approach** → Utilize AWS for data engineering workloads.  
- **Reporting & Insights** → Generate interactive dashboards for trends analysis.  

## 🛠️ AWS Services Used  

| Service       | Purpose |
|---------------|---------|
| **Amazon S3** | Centralized object storage for raw and processed data. |
| **AWS IAM**   | Secure access management for AWS resources. |
| **AWS Lambda** | Serverless compute for lightweight data cleaning. |
| **AWS Glue**  | ETL jobs for transformation + Glue Crawler for schema discovery. |
| **AWS Athena** | Interactive SQL-based querying on S3 data. |
| **Amazon QuickSight** | Cloud-native BI dashboards & visualization. |


## 📂 Dataset  

Dataset: [YouTube Trending Video Dataset (Kaggle)](https://www.kaggle.com/datasets/datasnaek/youtube-new)  

- Contains daily statistics of trending YouTube videos (200 per day, per region).  
- Multiple **CSV files per region** (US, GB, DE, etc.).  
- Includes:  
  - Video title, channel, publication time  
  - Tags, views, likes, dislikes, comment count  
  - Category ID mapping via **JSON file**  



## 📈 Reporting & Insights  

Built dashboards to analyze:  
- 📌 Most popular categories by region  
- 📌 Engagement metrics (likes, dislikes, comments)  
- 📌 Trend patterns over time  

**Amazon QuickSight** → Cloud-native dashboards  
**Tableau** → Additional detailed reports  



## ⚡ Key Features  

✔️ Serverless ETL pipeline → Minimal infrastructure management  
✔️ Cloud scalability → Handles large datasets seamlessly  
✔️ Automated schema discovery → With Glue Crawlers  
✔️ Query on demand → Using Athena, no need for heavy DBs  
✔️ Business-ready dashboards → With QuickSight & Tableau  



## 📌 How to Run  

1. Download dataset from Kaggle.  
2. Upload raw CSV/JSON files to **Amazon S3**.  
3. Configure **IAM roles** for Lambda, Glue, and Athena.  
4. Deploy **AWS Lambda** for cleaning functions.  
5. Create & run **Glue ETL job** to process data.  
6. Use **Glue Crawler** to detect schema in processed data.  
7. Query transformed dataset using **Athena**.  
8. Build dashboards in **QuickSight/Tableau**.  

---

## 📝 Future Enhancements  

- Automate data ingestion with **AWS Data Pipeline**.  
- Enable **real-time streaming** using **Kinesis**.  
- Integrate **ML models** for trend prediction.  
