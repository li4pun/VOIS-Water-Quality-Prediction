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
- Boxplots comparing potable and non-potable samples

These visualizations helped me understand the dataset and identify patterns in the measurements.

### 3. Data Preparation

The dataset was divided into training and testing sets using an 80:20 ratio.

I used preprocessing pipelines to handle missing values. Standard scaling was applied to Logistic Regression, while the tree-based models used median imputation without scaling.

This approach also helped prevent data leakage by fitting preprocessing steps only on the training data.

### 4. Model Training

I trained three machine learning models:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### 5. Model Evaluation

I compared the models using accuracy, precision, recall, F1-score, and confusion matrices.

## Model Performance

The following results were obtained on the test dataset:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 60.98% | 0.00% | 0.00% | 0.00% |
| Decision Tree | 59.60% | 48.13% | 45.31% | 46.68% |
| Random Forest | 66.31% | 64.46% | 30.47% | 41.38% |

### Key Findings

- Random Forest achieved the highest accuracy of **66.31%**.
- Decision Tree achieved the highest F1-score of **46.68%**.
- Logistic Regression failed to identify any potable samples in the test set.
- Decision Tree showed a better balance between precision and recall compared with the other models.

Although Random Forest achieved the highest accuracy, accuracy alone does not tell the complete story. The other evaluation metrics are also important, particularly because the dataset contains more non-potable samples than potable samples.

## Feature Importance

Feature importance was examined using the Decision Tree and Random Forest models.

Some of the important features identified were:

- pH
- Sulfate
- Solids
- Hardness

The importance values indicate how the trained tree-based models used these features for prediction. They do not establish a cause-and-effect relationship.

## Sample Prediction

A sample from the test dataset was used to check the prediction functionality of the trained models.

The actual class was **Potable (1)**.

| Model | Prediction |
|---|---|
| Logistic Regression | Non-Potable (0) |
| Decision Tree | Potable (1) |
| Random Forest | Non-Potable (0) |

The Decision Tree correctly predicted this particular sample. However, one sample is not enough to judge the overall performance of a model.

## Saved Model Files

The three trained machine learning pipelines were saved using Joblib.

```text
models/
├── logistic_regression.pkl
├── decision_tree.pkl
└── random_forest.pkl
```

These files can be loaded again and used for future predictions without training the models from the beginning.

## Project Structure

```text
Water-Quality-Prediction/
│
├── Water_Quality_Prediction.ipynb
├── README.md
├── requirements.txt
│
├── models/
│   ├── logistic_regression.pkl
│   ├── decision_tree.pkl
│   └── random_forest.pkl
│
├── PPT_Screenshots/
│
└── presentation/
    └── Final_Project_Presentation.pptx
```

## How to Run the Project

Follow these steps to run the project on your own system.

### Step 1: Get the Project

Clone or download this GitHub repository to your computer.

### Step 2: Open the Notebook

Open `Water_Quality_Prediction.ipynb` using Google Colab or Jupyter Notebook.

If you are using Google Colab, you can open the notebook through Colab's **File → Open notebook → GitHub** option.

### Step 3: Install Required Libraries

Install the required Python libraries listed in `requirements.txt`.

If you are using Google Colab, run:

```python
!pip install -r requirements.txt
```

### Step 4: Upload the Dataset

Upload the water quality dataset (`water_potability.csv`) to your notebook environment.

Make sure the dataset file path matches the path used in the notebook. For Google Colab, the path used in this project is:

```python
'/content/water_potability.csv'
```

### Step 5: Run the Notebook

Run all notebook cells in order.

The notebook will guide you through data inspection, cleaning, exploratory data analysis, preprocessing, model training, evaluation, and sample prediction.

The trained machine learning models are also available in the `models` folder.


## Limitations and Disclaimer

- The dataset contains missing values and an uneven distribution of target classes.
- Model performance depends on the available dataset and the patterns it contains.
- Predictions may not generalize to every real-world water source.
- Feature importance does not prove that a particular measurement causes water to be potable or non-potable.

**Important:** This project is an educational machine learning exercise. Its predictions must not be used as proof that water is safe or unsafe to drink. Actual drinking water safety must be determined through appropriate laboratory testing against established water quality standards.

## Conclusion

Through this project, I gained practical experience in data analysis, data visualization, preprocessing, machine learning model training, and model evaluation.

Working with three different algorithms also helped me understand why comparing multiple evaluation metrics is important when selecting a machine learning model.

---

**Project:** Water Quality Prediction and Analysis  
**Domain:** Machine Learning  
**Notebook:** `Water_Quality_Prediction.ipynb`
