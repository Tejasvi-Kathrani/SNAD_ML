# Suspicious Network Activity Detection (SNAD)

## 1. Project Overview

Suspicious Network Activity Detection (SNAD) is a Machine Learning-based project designed to identify suspicious activities in network traffic.

The project analyzes network traffic characteristics and uses machine learning algorithms to distinguish between normal and suspicious network activities.

## 2. Project Objectives

- Understand network traffic data.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Perform feature selection and feature engineering.
- Train and compare machine learning models.
- Evaluate model performance.
- Develop an interactive Streamlit dashboard for predictions.

## 3. Technologies Used

**Programming Language**
- Python

**Libraries**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Streamlit

**Development Tools**
- Jupyter Notebook
- Visual Studio Code

## 4. Project Structure

```text
SNAD_ML/
│
├── datasets/
│   ├── raw/
│   │   └── SNAD_Dataset.csv
│   │
│   └── processed/
│       └── SNAD_Cleaned.csv
│
├── models/
│
├── notebook/
│   ├── analysis.ipynb

│
├── dashboard/
│   └── app/
│       └── streamlit/
│           └── app.py
│
├── requirements.txt
└── README.md
```

## 5. Dataset Information

**Dataset Name:** SNAD_Dataset.csv

The project uses a network traffic dataset containing approximately 10,005 records and 11 columns.

### Dataset Features

| Feature | Description |
|---|---|
| source_ip_int | Source IP address represented as an integer |
| destination_ip_int | Destination IP address represented as an integer |
| source_port | Source port number |
| destination_port | Destination port number |
| protocol | Network protocol |
| duration | Duration of network communication |
| packet_count | Total number of packets |
| bytes_sent | Total bytes sent |
| bytes_received | Total bytes received |
| bytes_per_packet | Average bytes per packet |
| label | Target variable indicating traffic category |

The `label` column is used as the target variable for classification.

## 6. Machine Learning Approach

The project explores machine learning techniques for detecting suspicious network activities.

The models will be trained and compared based on the dataset and project requirements.

Model evaluation will include:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

## 7. Project Workflow

The project is divided into six phases.

### Phase 1: Data Understanding
- Load the dataset.
- Examine dataset dimensions.
- Understand features and data types.
- Identify the target variable.

### Phase 2: Exploratory Data Analysis
- Analyze target distribution.
- Study network traffic features.
- Identify patterns and relationships.
- Generate visualizations.

### Phase 3: Data Preprocessing
- Handle missing values.
- Remove duplicate records.
- Handle inconsistent values.
- Prepare data for machine learning.

### Phase 4: Feature Engineering
- Select relevant features.
- Analyze feature relationships.
- Prepare input features for model training.

### Phase 5: Model Training
- Split data into training and testing sets.
- Train machine learning models.
- Compare model performance.
- Save trained models and preprocessing objects.

### Phase 6: Model Evaluation
- Evaluate the trained models.
- Generate confusion matrices.
- Analyze classification metrics.
- Identify the best-performing model.

## 8. Installation and Setup

### Step 1: Open the Project

Open the SNAD_ML folder in Visual Studio Code.

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate the Environment

For Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```



## 9. Running the Dashboard

After completing model training and saving the required model files, run:

```bash
streamlit run dashboard/app/streamlit/app.py
```

The dashboard will provide an interface for entering network traffic details and viewing prediction results.

## 10. Expected Outcome

The project aims to develop a machine learning-based system that analyzes network traffic and identifies suspicious activities.

The Streamlit dashboard will allow users to interact with the trained model and obtain predictions.

## 11. Future Scope

- Improve detection accuracy.
- Explore additional machine learning algorithms.
- Support more network attack categories.
- Implement real-time network traffic monitoring.
- Improve dashboard functionality and visualizations.
