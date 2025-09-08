📘 ADF-Assignment

This repository contains an Azure Data Factory (ADF) assignment showcasing an end-to-end data pipeline using the medallion architecture (Bronze → Silver → Gold).
It demonstrates best practices for data ingestion, transformation, and enrichment.

📂 Repository Structure
ADF-Assignment /
│
├── document /         # Project documentation, diagrams, and design notes.
├── src_to_bronze /    # Ingestion layer (raw data landing in Bronze).
├── silver_layer /     # Cleansed and transformed data (Silver).
├── gold_layer /       # Curated, aggregated data for analytics (Gold).
└── README.md         # Project overview.

🚀 Project Overview

Bronze Layer: Stores raw ingested data from source systems.

Silver Layer: Applies cleansing, standardization, and joins for business-ready data.

Gold Layer: Provides aggregated and enriched datasets for reporting/analytics.

This layered approach follows the Medallion Architecture, ensuring scalability, governance, and performance.

🚀 Project Overview

Bronze Layer: Stores raw ingested data from source systems.

Silver Layer: Applies cleansing, standardization, and joins for business-ready data.

Gold Layer: Provides aggregated and enriched datasets for reporting/analytics.

This layered approach follows the Medallion Architecture, ensuring scalability, governance, and performance.

⚙️ Setup Instructions

Clone the repository
git clone https://github.com/GowdhamanBJ-7/ADF-Assignment.git
cd ADF-Assignment

Configure Azure Services.
Create an Azure Data Factory instance.
Set up Linked Services (Blob/ADLS, Databricks, etc.).
Create Datasets pointing to src_to_bronze, silver_layer, and gold_layer.

Deploy Pipelines.
Import ADF pipeline JSONs (if provided in document/).
Validate connections and trigger the pipeline.

Run the Pipeline.
Monitor pipeline execution in ADF Monitor tab.
Verify data flow from src_to_bronze → silver_layer → gold_layer.

📊 Example Use Case.
Ingest CSV/JSON files into Bronze.
Standardize and clean records in Silver.
Generate aggregated reports (e.g., sales by region) in Gold.
