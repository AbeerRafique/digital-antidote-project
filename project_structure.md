# Project Structure Plan

## Project Title
The Digital Antidote: A Predictive Machine Learning Framework for Forecasting App Overuse and Cognitive Fatigue

---

## 1. Overview of Project Pipeline

This project follows an end-to-end machine learning pipeline designed to analyse passive mobile sensing data and predict digital burnout risk levels (Low, Medium, High). The system also incorporates behavioral feature engineering, clustering, and explainable AI techniques to improve interpretability of predictions.

---

## 2. Datasets

The project will primarily use the following datasets:

### 1. Gen Z Social Media Usage Dataset (1M rows)
- Filename: `genz_social_media_usage_1M`
- Purpose: Primary dataset for behavioral analysis
- Contains: App usage patterns, screen time behaviour, interaction frequency, and digital engagement metrics

### 2. Sleep Disruption Dataset
- Filename: `sleep_disruption`
- Purpose: Supporting dataset for fatigue and behavioral correlation analysis
- Contains: Sleep duration, sleep quality, and disruption patterns linked to digital behaviour

### 3. Additional datasets (if required)
- May include supplementary behavioral or mental health datasets to improve model robustness and feature engineering quality

---

## 3. Project Objectives and Deliverables

### Core Objectives

**Objective 1: Literature Review**
- Conduct structured review of academic literature and digital wellbeing applications
- Identify current approaches and limitations in detecting digital burnout using passive sensing data

**Deliverable 1:**
- Literature review matrix with at least 10 peer-reviewed sources

---

**Objective 2: Data Baseline Setup**
- Import, clean, and structure large-scale dataset (1M rows) using Google Colab
- Apply memory optimization techniques for efficient processing

**Deliverable 2:**
- Notebook: `01_technical_baseline.ipynb`
- Demonstrates successful dataset loading and preprocessing

---

**Objective 3: Feature Engineering & Behavioural Profiling**
- Develop behavioral indicators such as:
  - Circadian Inversion Index (CII)
  - Usage pattern metrics
- Apply clustering (K-Means) to identify user behaviour profiles

**Deliverable 3:**
- Python scripts for feature extraction
- Clustered user behavior profiles

---

### Advanced Objectives

**Objective 4: Machine Learning Model Development**
- Train classification model to predict:
  - Low risk
  - Medium risk
  - High risk
- Evaluate performance using standard metrics

**Deliverable 4:**
- Trained ML model
- Evaluation metrics (Confusion Matrix, Precision, Recall, Macro F1-score)

---

**Objective 5: Explainability and Deployment**
- Apply SHAP (Explainable AI) for model interpretability
- Develop interactive dashboard using Streamlit

**Deliverable 5:**
- `app.py` Streamlit application
- SHAP-based visual explanations of predictions

---

## 4. Project Development Stages

### Stage 1: Research & Planning
- Literature review
- Problem definition
- Dataset selection

### Stage 2: Data Engineering
- Data loading in Google Colab
- Cleaning and preprocessing
- Handling large dataset (1M rows)

### Stage 3: Feature Engineering
- Behavioural feature extraction
- Circadian-based metrics
- Clustering analysis

### Stage 4: Model Development
- Classification model training
- Hyperparameter tuning
- Performance evaluation

### Stage 5: Explainability & Deployment
- SHAP analysis
- Streamlit dashboard development

---

## 5. Current Progress Status

### Completed
- Project topic selection
- Literature review (initial stage)
- Dataset identification
- Google Colab setup
- Initial dataset loading (`01_technical_baseline.ipynb`)
- Project planning using Notion

### In Progress
- Data preprocessing
- Feature engineering design

### Not Started
- ML model training
- SHAP explainability
- Dashboard development

---

## 6. Tools and Technologies

- Python
- Google Colab
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn
- SHAP (Explainable AI)
- Streamlit (Dashboard)
- GitHub (Version control)

---

## 7. Version Control Strategy

- GitHub repository used for all project files
- Progress tracked through structured commits
- Separate notebooks for each stage of development
- Regular updates recorded in `progress_log.md`
