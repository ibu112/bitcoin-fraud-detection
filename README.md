# Bitcoin Money Laundering Detection System

## Executive Summary

This project presents a robust, machine-learning-based **Money Laundering Detection System** specifically built to analyze Bitcoin transactions and identify illicit activity. Leveraging the well-known [Elliptic Dataset](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set), the system employs an ensemble of advanced tree-based algorithms (XGBoost, LightGBM, Random Forest) coupled with graph-based features to effectively flag suspicious transactions while minimizing false positives.

### Key Achievements
- **High-precision alerting**: Only 28 false positives out of 8,433 licit transactions.
- **True positive detection**: Successfully caught 193 illicit transactions in the test set.
- **Tiered alerting system**: Transactions are categorized into CRITICAL, HIGH, MEDIUM, and LOW risk levels.
- **Production-ready**: The model pipeline is robust, using a temporal split for realistic evaluation, and is saved for immediate deployment (`money_laundering_detector.joblib`).

---

## The Dataset

The system is trained and evaluated on the **Elliptic Dataset**, which maps Bitcoin transactions as a graph.

* **Transactions**: 203,769 total nodes (transactions).
* **Network**: 234,355 edges (directed payment flows).
* **Classes**:
  * 4,545 illicit transactions (9.8% of labeled data)
  * 42,019 licit transactions (90.2% of labeled data)
  * Remaining transactions are unlabeled.

---

## Methodology

### Feature Engineering
In addition to the 166 local and aggregated features provided in the dataset, this project introduces **Graph-based features** to capture the network topology:
- PageRank centrality
- Degree centrality

### Modeling Approach
Given the highly imbalanced nature of the dataset (illicit vs. licit), standard models often struggle. To combat this, the project utilizes an **Ensemble Model**:
1. **XGBoost**
2. **LightGBM**
3. **Random Forest**

These models are combined to form a strong learner. The evaluation strategy uses a **temporal split** (simulating real-world sequential transaction flows) rather than a random train-test split, ensuring the model's performance is realistically assessed on future, unseen transactions.

### Threshold Optimization
To align the model with business requirements (e.g., minimizing investigation costs vs. maximizing caught criminals), the decision threshold was optimized.

---

## Model Performance

The ensemble model demonstrates excellent discrimination capabilities, particularly excelling in precision to ensure alerts are highly actionable.

| Metric | Score | Interpretation |
| :--- | :--- | :--- |
| **AUC-ROC** | 0.8480 | Excellent discrimination between licit and illicit. |
| **Precision** | 0.8733 | 87.3% of flagged alerts are true positives. |
| **Recall** | 0.4730 | Catches 47.3% of all illicit transactions. |
| **Specificity** | 0.9967 | 99.7% of licit transactions are correctly cleared. |
| **F1-Score** | 0.6137 | Strong balance for highly imbalanced data. |

*(Note: For scenarios requiring a higher catch rate, a **High-Recall Configuration** is available which catches 49.02% of illicit transactions at the cost of more false positives).*

---

## Visualizations & Dashboard

Below are key visualizations generated during the model development process, showcasing the analysis and performance of the detection system.

*(Note: The images below were automatically extracted from the analysis notebook.)*

### Model Comparison & Feature Importance
The ensemble approach outperformed individual models. Below, you can see how different models compare and which features drove the predictions.

![Model Comparison](images/output_image_1.png)

![Model Comparison](images/output_image_2.png)

### Threshold Analysis
Balancing precision (trust in alerts) and recall (catching criminals) is a crucial business decision. The following charts demonstrate how varying the threshold impacts these metrics.

![Threshold Analysis](images/output_image_3.png)

![Threshold Sensitivity](images/output_image_4.png)

### Confusion Matrix & Dashboard
A comprehensive view of the final model's predictions on the test set.

![Final Dashboard](images/output_image_12.png)

---

## Future Improvements

* **Graph Neural Networks (GNNs)**: Exploring native graph algorithms like GraphSAGE or GCNs to further exploit the topological structure of the Bitcoin network.
* **Real-time Pipeline**: Adapting the model for real-time streaming data using technologies like Kafka and Spark Streaming.

## Files
- `elliptic-dataset-money-laundering.ipynb`: The main notebook containing the data processing, modeling, and evaluation pipeline.
- `money_laundering_detector.joblib`: The trained, production-ready model.
