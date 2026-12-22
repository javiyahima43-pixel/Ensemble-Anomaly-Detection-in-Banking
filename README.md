# Ensemble Anomaly Detection in Banking Transactions

## 📌 Project Overview

This project focuses on detecting unusual and potentially suspicious banking transactions using Machine Learning and Deep Learning techniques.

It uses two unsupervised anomaly detection approaches: Isolation Forest and Deep Autoencoder. These models identify unusual transaction patterns without requiring historical fraud labels.

## 📂 Dataset

- **Dataset Name:** Bank Transactions Data
- **CSV File Name:** `bank_transactions_data_2.csv`
- **Total Records:** 2,512
- **Total Columns:** 16
- **Dataset Type:** Unlabelled Transaction Data

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## 📊 Project Workflow

1. Importing Required Libraries
2. Loading the Banking Transaction Dataset
3. Data Exploration and Understanding
4. Checking Dataset Shape and Columns
5. Selecting Numerical Features
6. Data Standardization using StandardScaler
7. Train-Test Split (70% Training and 30% Testing)
8. Applying Isolation Forest
9. Building a Deep Autoencoder
10. Calculating Reconstruction Error (MSE)
11. Setting Anomaly Detection Threshold
12. Identifying Potentially Suspicious Transactions

## 🤖 Anomaly Detection Models

### 1. Isolation Forest

Isolation Forest is an unsupervised Machine Learning algorithm that identifies unusual data points by isolating observations using random decision trees.

- Contamination Rate: 0.4213%
- Random State: 42

### 2. Deep Autoencoder

An Autoencoder is a Neural Network that learns to reconstruct input data.

It identifies potential anomalies by measuring the difference between original and reconstructed transactions.

- Hidden Layers: 16 and 8 neurons
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Training Epochs: 20
- Anomaly Threshold: 99.5th Percentile

## 📈 Anomaly Detection Results

The notebook evaluates both models on 754 test transactions.

| Model | Normal Transactions | Anomalies |
|---|---:|---:|
| Isolation Forest | 749 | 5 |
| Deep Autoencoder | 750 | 4 |

### Autoencoder Reconstruction Error
- Threshold: 0.9049
- Minimum MSE: 0.0003
- Maximum MSE: 1.4655
- Mean MSE: 0.0340

## 🔍 Features Used for Anomaly Detection

The following five numerical features are selected:

1. TransactionAmount
2. CustomerAge
3. TransactionDuration
4. LoginAttempts
5. AccountBalance

## 📁 Project Structure

```text
Ensemble-Anomaly-Detection-in-Banking/
│
├── Lab_3_1_Ensemble_Anomaly_Detection.ipynb
├── bank_transactions_data_2.csv
└── README.md
```

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow jupyter
   ```

3. Keep the CSV dataset in the same project folder.

4. Update the dataset path:

   ```python
   df = pd.read_csv('bank_transactions_data_2.csv')
   ```

5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open the notebook and run all cells.

## 🎯 Project Objective

The main objective is to understand how Machine Learning and Deep Learning techniques can help financial institutions identify unusual transaction patterns and strengthen banking transaction monitoring systems.

**Note:** The dataset does not contain actual fraud labels. Therefore, detected anomalies represent potentially suspicious transactions, not confirmed fraud cases.

## 👩‍💻 Author

**Hima Javiya**
