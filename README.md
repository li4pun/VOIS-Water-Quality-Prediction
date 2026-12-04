# Water Quality Prediction and Analysis

## About the Project

Water quality is an important factor in determining whether water is suitable for drinking. In this project, I used machine learning to explore water quality data and predict whether a water sample is potable (suitable for drinking) or non-potable (not suitable for drinking).

The main aim of this project was to understand how machine learning can be applied to a real-world problem through data analysis, visualization, model training, and evaluation.

## Project Objectives

- Understand and explore the water quality dataset.
- Identify and handle missing values.
- Visualize water quality measurements and their relationships.
- Train different machine learning models.
- Compare model performance using evaluation metrics.
- Make predictions using sample water quality measurements.

## Dataset Information

The dataset contains **3,276 water samples** and **10 columns**, including nine input features and one target variable.

The input features are:

| Feature | Description |
|---|---|
| pH | Indicates how acidic or alkaline the water is |
| Hardness | Measures water hardness |
| Solids | Represents the total dissolved solids |
| Chloramines | Measures chloramine content |
| Sulfate | Represents sulfate concentration |
| Conductivity | Measures the ability of water to conduct electricity |
| Organic_carbon | Represents organic carbon content |
| Trihalomethanes | Measures trihalomethane concentration |
| Turbidity | Indicates the cloudiness of water |

**Target Variable – Potability**

- `0` – Non-Potable
- `1` – Potable

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Project Workflow

### 1. Data Inspection and Cleaning

I started by loading the dataset and checking its structure, data types, missing values, duplicate records, and target distribution.

Missing values were found in pH, Sulfate, and Trihalomethanes. Instead of removing these records, I used median imputation to preserve the available data.

### 2. Exploratory Data Analysis (EDA)

I explored the dataset using different visualizations, including:

- Potability distribution chart
- Feature distribution histograms
- Correlation heatmap
- Box
