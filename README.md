# Distributed Cardiovascular Risk Analytics & Heart Attack Prediction (Apache Spark)

An end-to-end distributed data engineering and machine learning pipeline built using **Apache Spark** and **Scala** to analyze clinical biomarkers and predict cardiovascular disease risk across 1,025 patient records.

## Architecture & Tech Stack
- **Framework:** Apache Spark 3.x (Standalone Mode)
- **Language:** Scala
- **Modules Used:**
  - **Spark Core (RDD API):** In-memory filtering and aggregation of high-cholesterol cohorts (`> 240 mg/dl`).
  - **Spark SQL:** Declarative risk stratification across chest pain classifications (`cp`).
  - **Spark MLlib:** Feature vectorization (`VectorAssembler`) and distributed `LogisticRegression` classification evaluated via `BinaryClassificationEvaluator` (ROC-AUC).

## Key Results
- **Dataset Size:** 1,025 clinical records across 14 diagnostic attributes (UCI Heart Disease Dataset).
- **In-Memory RDD Filtering:** Identified **503 patients** (49.07%) with elevated serum cholesterol (`> 240 mg/dl`).
- **Clinical SQL Insights:** Non-anginal (`cp = 2`, 77.1% incidence) and atypical angina (`cp = 1`, 80.2% incidence) cohorts demonstrated the highest cardiovascular risk.
- **Model Performance:** Achieved **87.74% Area Under ROC (AUC)** on the unseen 20% test partition.

## How to Run
1. Launch `spark-shell` in your terminal:
   ```bash
   spark-shell