# Smart Farming and Yield Forecasting 🌾

**Course:** CCS2313: Data Mining and Analytics 


<img width="814" height="850" alt="image" src="https://github.com/user-attachments/assets/a2ce4659-66bf-43d5-8efc-e962e9d3dda9" />



## 📄 Project Overview
This project addresses the lack of data-driven decision-making in modern agriculture. By integrating **IoT sensor data** with a unified data mining framework, we developed a system to optimize farming resources, detect environmental anomalies, and forecast crop yields.

The system moves beyond traditional manual farming by applying four distinct data mining techniques to a dataset of ~500 farm records.

## 📂 Project Resources
* **[📄 Read the Full Project Report]([docs/Project_Report_Final.pdf](https://github.com/faisal-khrisan/Smart-Farming-Yield-Forecasting-using-IoT-Sensor-Data/blob/main/Project%20Report%20Version%201.pdf))** – Contains the complete methodology, mathematical formulas, and detailed analysis.
* *Note: The source code is currently being archived and will be uploaded in a future update. This repository currently serves as a technical documentation and analysis archive.*

## 🛠️ Methodology & Algorithms
We designed a four-stage pipeline to process farm data (Soil pH, Rainfall, Temperature, etc.).

### 1. Market Basket Analysis (MBA)
* **Goal:** Identify hidden associations between weather conditions and yield outcomes.
* **Algorithm:** **FP-Growth** (Selected for efficiency over Apriori).
* **Key Insight:** Found 1,088 frequent itemsets. A strong rule discovered was `Rain=Low → Yield=High` (Lift: 1.159), suggesting that controlled irrigation can effectively mitigate rainfall deficits.

### 2. Recommender System (RS)
* **Goal:** Suggest optimal farming practices (Fertilizer type, Irrigation method) based on farm context.
* **Algorithm:** **K-Means Clustering** (K=11) + Context-Aware Filtering.
* **Performance:** Achieved an RMSE of ~1,211 kg/ha.
* **Example Output:** For a specific soil profile, the system recommended: *Soybean + Inorganic Fertilizer + Sprinkler Irrigation* to maximize yield.

### 3. Anomaly Detection (AD)
* **Goal:** Flag sensor errors or unusual environmental risks (e.g., disease outbreaks).
* **Algorithms:**
    * **Isolation Forest:** Detected 439 broad anomalies.
    * **One-Class SVM:** Detected 44 distinct, high-confidence anomalies.
* **Impact:** Identifies multivariate outliers, such as normal rainfall levels paired with abnormal soil moisture, which often indicate sensor drift or local disturbances.

### 4. Time Series Forecasting (TS)
* **Goal:** Predict future crop yields to aid in resource planning.
* **Models Tested:** SARIMA, Prophet, XGBoost, Naïve Baseline.
* **Best Model:** **SARIMA** outperformed machine learning models on this dataset with an **sMAPE of 81.77%**.
* **Finding:** While XGBoost is powerful, statistical models like SARIMA proved more robust for smaller, seasonal agricultural datasets.

## 📊 Key Results
| Component | Metric | Result |
| :--- | :--- | :--- |
| **Forecasting** | sMAPE (SARIMA) | **81.77%** |
| **Recommender** | RMSE | **~1,211** |
| **Association** | Best Lift (Rain vs Yield) | **1.159** |

## 👥 Team Members & Roles
This project was a collaborative effort by Group 8:

* **Abdulkareem Salem Ba Wazir** – Time Series Forecasting
* **Faisal Rafat Faisal Khrisan** – Recommender System
* **Amro Khalid Shiek Alsharfi** – Market Basket Analysis
* **Abdulrahman Omar Al Amodi** – Anomaly Detection

## 📜 Dataset
* **Source:** Kaggle (Smart Farming Sensor Data).
* **Features:** 22 attributes including Soil (pH, moisture), Weather (temperature, rainfall), and Management (irrigation, fertilizer).

---
*For more details, please refer to the PDF report included in the `docs` folder.*
