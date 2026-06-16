# Online Payment Fraud Detection

A machine learning project focused on identifying fraudulent financial transactions using historical data. 

## Project Overview
Online payment is the most popular transaction method in the world today. However, with an increase in online payments also comes a rise in payment fraud. The objective of this notebook is to train machine learning models for identifying fraudulent and non-fraudulent payments. 

The dataset is collected from Kaggle, which contains historical information about fraudulent transactions which can be used to detect fraud in online payments.

---

## Dataset Variables
The dataset consists of 10 core variables:

* **step**: Represents a unit of time where 1 step equals 1 hour.
* **type**: Type of online transaction.
* **amount**: The monetary amount of the transaction.
* **nameOrig**: Customer starting the transaction.
* **oldbalanceOrg**: Balance before the transaction.
* **newbalanceOrig**: Balance after the transaction.
* **nameDest**: Recipient of the transaction.
* **oldbalanceDest**: Initial balance of recipient before the transaction.
* **newbalanceDest**: The new balance of recipient after the transaction.
* **isFraud**: Target variable indicating a fraud transaction.

---

## Tech Stack & Models
* **Python Libraries:** pandas, numpy, seaborn, matplotlib, tabulate, sklearn
* **Algorithms Used:** Random Forest and Naive Bayes were selected to handle and process the large transaction dataset.

---

## Results & Conclusion

| Model Architecture | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| **Random Forest** | **0.999530** | 0.681524 | **0.937570** | **0.789301** |
| **Naive Bayes** | 0.567733 | **0.999190** | 0.002980 | 0.005942 |

**Conclusion:** The best performing model is **Random Forest** for identifying fraudulent and non-fraudulent payments due to its superior overall accuracy and high recall rate.
