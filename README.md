
<div align="center">

# 🌾 Intelligent Crop Yield Prediction
### & Agricultural Risk Assessment

<p>
  <strong>Harnessing Artificial Neural Networks to Predict Crop Productivity and Identify Agricultural Risks</strong>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:064E3B,50:059669,100:34D399&height=180&section=header&text=AgriIntelligence%20AI&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Smart%20Agriculture%20%7C%20Deep%20Learning%20%7C%20Risk%20Prediction&descAlignY=60&descSize=15" width="100%" />

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/ANN-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Machine_Learning-0F9D58?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Project-AI%20%7C%20Agriculture-16A34A?style=flat-square" />
  <img src="https://img.shields.io/badge/Domain-Smart%20Agriculture-2563EB?style=flat-square" />
</p>

</div>

---

## 🌱 Project Overview

**Intelligent Crop Yield Prediction and Agricultural Risk Assessment** is a machine learning project that uses Artificial Neural Networks (ANN) to analyze agricultural data, predict crop yields, identify low-yield risks, and classify crop productivity.

The system considers different agricultural factors such as rainfall, temperature, soil conditions, humidity, irrigation, fertilizer usage, and pest severity.

It also evaluates different environmental conditions through scenario-based analysis to understand how agricultural changes influence model predictions.

### 🎯 Project Objectives

- Predict agricultural crop yield using ANN regression.
- Identify potential low-yield risks using binary classification.
- Classify crop productivity into Low, Moderate, and High categories.
- Analyze the impact of drought, heat stress, and pest outbreaks.
- Compare different neural network architectures and configurations.
- Support data-driven agricultural decision-making.

---

## 🧠 Project Highlights

<table>
<tr>
<td width="50%">

### 📊 Yield Prediction
Predicts expected crop yield using an Artificial Neural Network regression model.

</td>
<td width="50%">

### ⚠️ Risk Assessment
Identifies potential low-yield conditions using binary classification.

</td>
</tr>
<tr>
<td width="50%">

### 🌾 Productivity Classification
Classifies crop productivity into three categories: Low, Moderate, and High.

</td>
<td width="50%">

### 🌦️ Scenario Analysis
Evaluates predictions under different agricultural and environmental conditions.

</td>
</tr>
</table>

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Scikit-learn | Data preprocessing and evaluation |
| TensorFlow / Keras | Artificial Neural Network development |
| Google Colab | Notebook execution environment |
| Joblib | Saving preprocessing objects |

---

## ⚙️ System Architecture

```text
       🌾 Agricultural Dataset
                  |
                  ▼
        📥 Data Collection
                  |
                  ▼
       🧹 Data Preprocessing
                  |
          ┌───────┴────────┐
          ▼                ▼
    Numerical Data    Categorical Data
          |                |
     Imputation        Encoding
     Scaling
          |                |
          └───────┬────────┘
                  |
                  ▼
          🧠 ANN Models
                  |
       ┌──────────┼──────────┐
       ▼          ▼          ▼
    Yield       Risk      Productivity
  Regression  Classifier  Classifier
       |          |          |
       ▼          ▼          ▼
  Predicted   Risk Level  Productivity
    Yield                  Category
       |          |          |
       └──────────┼──────────┘
                  |
                  ▼
       📊 Scenario Analysis
                  |
                  ▼
       📈 Prediction Results
```

---

## 🔬 Machine Learning Models

This project implements three Artificial Neural Network models.

### 1. ANN Regression

**Purpose:** Predict continuous crop yield values.

- Hidden layers: 32 and 16 neurons.
- Hidden activation: ReLU.
- Output activation: Linear.
- Optimizer: Adam.
- Loss function: Mean Squared Error (MSE).

**Evaluation Metrics:**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### 2. ANN Binary Classification

**Purpose:** Identify whether a farm has a potential low-yield risk.

- Output: Two classes.
- Classification: Risk / No Risk.
- Probability-based classification threshold.

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1 Score
- Average Precision
- PR-AUC

### 3. ANN Multiclass Classification

**Purpose:** Categorize crop productivity.

| Class | Category |
|---|---|
| 0 | Low |
| 1 | Moderate |
| 2 | High |

**Evaluation Metrics:**
- Accuracy
- Macro F1 Score
- Classification Report
- Confusion Matrix

---

## 📅 Dataset & Data Processing

The project uses an agricultural dataset containing information about farming conditions and crop yield.

### Important Features

- Region
- Crop Type
- Season
- Soil Type
- Soil pH
- Rainfall
- Humidity
- Average Temperature
- Soil Moisture
- Irrigation Type
- Fertilizer Usage
- Pest Severity
- Farming Practice

### Data Preprocessing

- Missing value identification and handling.
- Duplicate record removal.
- Invalid agricultural value handling.
- Numerical feature scaling using StandardScaler.
- Categorical feature encoding using OneHotEncoder.
- Feature transformation using ColumnTransformer.

### Dataset Splitting

| Dataset | Year |
|---|---|
| Training | 2020–2023 |
| Validation | 2024 |
| Testing | 2025 |

The notebook uses a chronological split to evaluate the models on later-year data.

---

## 🌦️ Agricultural Scenario Analysis

The project evaluates how different agricultural conditions affect predictions.

| Scenario | Changes Evaluated |
|---|---|
| Normal | Original farm conditions |
| Drought | Reduced rainfall and irrigation water |
| Heat Stress | Increased temperature and heat-stress days |
| Pest Outbreak | Increased pest severity |
| Low Fertilizer | Lower fertilizer quantity |
| Medium Fertilizer | Medium fertilizer quantity |
| High Fertilizer | Higher fertilizer quantity |

The model generates predicted yield, risk probability, risk status, and productivity category for these scenarios.

---

## 📈 Model Experimentation

Different ANN configurations are explored to understand model performance.

Experiments include:

- Different hidden-layer architectures.
- Different activation functions.
- Weight initialization strategies.
- SGD and Adam optimizers.
- Learning-rate adjustments.
- Batch-size changes.
- L2 regularization.
- Feature scaling comparisons.

The experiments are compared using validation RMSE, and results are saved in `experiment_tracker.csv`.

---

## 💾 Model Saving & Reusability

The trained models and preprocessing components are saved for future use.

```text
models/
│
├── yield_regression.keras
├── risk_classifier.keras
├── productivity_classifier.keras
├── preprocessing.pkl
├── crop_thresholds.pkl
└── risk_threshold.pkl
```

This allows the trained models and preprocessing objects to be loaded again for predictions without rebuilding the entire training workflow.

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/ChetanKalagarla/Chetan-Kalagarla_04-12-2026_Intelligent-Crop-Yield-Prediction-and-Agricultural-Risk-Assessment.git
```

### Step 2: Open the Project

```bash
cd Chetan-Kalagarla_04-12-2026_Intelligent-Crop-Yield-Prediction-and-Agricultural-Risk-Assessment
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn tensorflow joblib
```

### Step 4: Open the Notebook

Open `Crop_Yield_ANN.ipynb` using Google Colab or Jupyter Notebook.

### Step 5: Upload the Dataset

Upload the required dataset file:

```text
Agricultural_Intelligence_ANN.csv
```

The notebook uses Google Colab's file upload functionality.

### Step 6: Execute the Notebook

Run all notebook cells sequentially to:

1. Load and explore the dataset.
2. Preprocess agricultural data.
3. Train ANN models.
4. Evaluate model performance.
5. Perform scenario analysis.
6. Save trained models and experiment results.

---

## 📂 Project Structure

```text
Intelligent-Crop-Yield-Prediction/
│
├── Crop_Yield_ANN.ipynb
│
├── README.md
│
├── Agricultural_Intelligence_ANN.csv
│
├── models/
│   ├── yield_regression.keras
│   ├── risk_classifier.keras
│   ├── productivity_classifier.keras
│   ├── preprocessing.pkl
│   ├── crop_thresholds.pkl
│   └── risk_threshold.pkl
│
├── experiment_tracker.csv
│
└── scenario_results.csv
```

*Note: The dataset and generated model/result files are created or supplied separately. The current repository contains the notebook.*

---

## ⚠️ Limitations

- The dataset used in this project is synthetic.
- Model predictions depend on the quality and characteristics of the dataset.
- Scenario analysis represents model-based predictions, not proven causal relationships.
- Real-world agricultural validation is required before practical deployment.
- Predictions should be treated as decision-support information rather than guaranteed agricultural outcomes.

---

## 🔮 Future Enhancements

- Integrate real-world agricultural datasets.
- Develop an interactive web-based prediction dashboard.
- Integrate live weather and environmental data.
- Explore advanced deep learning architectures.
- Add regional crop recommendations.
- Deploy the trained models through a cloud-based application.

---

## 👨‍💻 Author

<div align="center">

### Chetan Kalagarla

**Computer Science & Engineering | AI & Machine Learning | Cloud Computing**

<p>
  <a href="https://github.com/ChetanKalagarla">
    <img src="https://img.shields.io/badge/GitHub-ChetanKalagarla-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://linkedin.com/in/chetan-kalagarla-231122290/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
</p>

</div>

---

<div align="center">

### 🌍 Building Smarter Agriculture with Artificial Intelligence

**Turning Agricultural Data into Intelligent Predictions.**

⭐ If you find this project interesting, consider giving this repository a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:064E3B,50:059669,100:34D399&height=110&section=footer" width="100%" />

</div>
