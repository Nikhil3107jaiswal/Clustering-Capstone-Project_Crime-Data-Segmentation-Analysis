# 🚔 Crime Data Clustering & Risk Segmentation

## 📌 Project Overview

This project applies **Unsupervised Machine Learning techniques** to analyze crime patterns across different states in the United States. Using **K-Means and Hierarchical Clustering**, the states are segmented into meaningful crime-based clusters to support data-driven decision-making and policy planning.

---

## 🎯 Objective

* Analyze crime statistics across US states
* Identify natural groupings using clustering techniques
* Segment states into risk-based categories
* Provide actionable insights for law enforcement and policymakers

---

## 📊 Dataset Description

The dataset contains crime statistics for different US states with the following features:

* **Murder** – Murder rate per state
* **Assault** – Assault rate per state
* **UrbanPop** – Percentage of population living in urban areas
* **Rape** – Rape rate per state

---

## 🛠️ Tools & Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## 🔎 Methodology

### 1️⃣ Data Preprocessing

* Removed non-numeric columns
* Checked for null values
* Standardized features using `StandardScaler`

### 2️⃣ K-Means Clustering

* Used **Elbow Method** to determine optimal clusters
* Optimal clusters identified: **4**
* Evaluated using **Silhouette Score**

### 3️⃣ Hierarchical Clustering

* Used **Ward linkage method**
* Dendrogram analysis performed
* Formed **4 clusters**

### 4️⃣ Model Evaluation

* Compared clustering performance using **Silhouette Score**
* **K-Means performed slightly better**

---

## 📈 Final Results

### ✅ Optimal Number of Clusters: 4

### ✅ Best Performing Method: K-Means Clustering

---

## 📊 Cluster Segmentation Summary

| Cluster   | Crime Level           | Key Characteristics                           |
| --------- | --------------------- | --------------------------------------------- |
| Cluster 2 | Low Crime             | Lowest murder, assault & rape rates           |
| Cluster 0 | Moderate Urban Crime  | Moderate crime, high urban population         |
| Cluster 1 | High Crime            | High murder & assault rates                   |
| Cluster 3 | Very High Urban Crime | Highest assault & rape, high urban population |

---

## 🔍 Key Insights

* Assault and Murder show strong correlation
* Highly urbanized states tend to have higher rape and assault rates
* Clear segmentation exists between low-risk and high-risk states
* Clustering helps identify states requiring focused intervention

---

## 💼 Business Impact

* Enables targeted allocation of law enforcement resources
* Identifies high-risk states for immediate policy intervention
* Supports data-driven governance decisions
* Helps design cluster-based crime prevention strategies

---

## 🏗️ Solution Architecture

Data Source → Data Cleaning → Feature Scaling →
K-Means & Hierarchical Clustering →
Model Evaluation → Cluster Interpretation → Business Insights

---

## ⏳ Project Development Timeline

| Phase                         | Time Taken    |
| ----------------------------- | ------------- |
| Data Understanding & Cleaning | 2 Hours       |
| Model Development             | 3 Hours       |
| Evaluation & Interpretation   | 2 Hours       |
| Documentation & Reporting     | 1 Hour        |
| **Total Time**                | **6–8 Hours** |

---

## ⚠️ Challenges Faced

* Identifying optimal cluster count
* Interpreting unsupervised learning results
* Ensuring business-relevant insights
* Handling feature scaling correctly


