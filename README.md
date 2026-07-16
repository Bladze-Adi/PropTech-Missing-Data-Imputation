# PropTech Data Imputation: Automated Sensor Recovery Pipeline

A production-ready property technology (PropTech) data cleaning and feature engineering pipeline designed to audit structural missing data gaps inside commercial internet-of-things (IoT) sensor matrices, evaluate system packet loss profiles, and deploy K-Nearest Neighbors (KNN) Imputation arrays to seamlessly reconstruct missing metrics for building automation AI models.

---

## 🎯 The WWH Framework

* **WHY:** Advanced building automation and energy management systems rely on consistent, uninterrupted streams of time-series data. However, real-world climate sensor infrastructure experiences frequent packet loss due to connection drops, battery depletion, and system maintenance. Deleting missing entries strips out historical contexts, while filling voids with static values (like zero or the simple mean) severely skews machine learning predictions. This pipeline acts as a data imputation shield, mathematically recovering missing data gaps to keep down-stream AI models stable.
* **WHAT:** An automated engineering pipeline that scans continuous databases to isolate missing value weights, graphs structural anomalies via live null-space heatmaps, and triggers algorithmic neighborhood imputation arrays to replace data gaps cleanly without altering the overall probability distribution.
* **HOW:** Implemented via a professional Python data infrastructure:
    * **Pandas & NumPy:** For evaluating structural missing value weights and processing raw transactional logs.
    * **Scikit-Learn (`sklearn.impute`):** For executing the algorithmic `KNNImputer` to run multi-dimensional neighborhood estimations.
    * **Seaborn & Matplotlib:** For deploying live visual matrix null-maps and comparative distribution overlays.

---

## 🛠️ Core Pipeline Architecture

### 1. Stability & Completeness Audit
The engine scans incoming data frames and extracts explicit missing value counts and null percentages. Data fields exceeding structural tolerances are instantly flagged as computationally unstable for raw algorithm deployment.

### 2. Null-Space Visual Heatmapping
To visually analyze dropped data packets across industrial timelines, the system renders an interactive matrix map:
* **Binary Heatmap Profiling:** Visually tracks the exact location, thickness, and distribution pattern of data gaps, allowing engineering teams to isolate specific physical sensor failures vs. broad network blackouts.

### 3. Algorithmic KNN Reconstruction Shield
To repair structural gaps without distorting statistical variance, the pipeline passes the feature matrix through a `KNNImputer` system ($K=5$). The algorithm evaluates multi-dimensional characteristics across surrounding coordinates, maps the closest historical neighbors, and replaces missing variables with high statistical precision.

---

## 📊 Technical Results Summary

* **Raw Database Condition:** Ingested 1,200 unique logs containing a `~15.25%` data void *[High risk of algorithmic processing failure]*
* **Post-Imputation Status:** Discovered `0` remaining missing values in the working array *[100% data stream restoration]*
* **Pipeline Verification:** Confirmed via overlapping kernel density alignments, ensuring the reconstructed profile matches the natural data curve perfectly prior to predictive model training.
