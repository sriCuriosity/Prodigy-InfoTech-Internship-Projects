# 🚀 Data Science & Analytics Portfolio

Welcome to the **Data Science & Analytics Portfolio**! This repository features a curated collection of Python-based projects demonstrating various data science techniques, from Exploratory Data Analysis (EDA) and visualization to Machine Learning and Sentiment Analysis.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 🌟 Features

*   **📊 Dynamic Visualizations:** Compelling histograms, heatmaps, and custom plots using Matplotlib and Seaborn to reveal hidden trends.
*   **🧹 robust Data Cleaning:** Implementation of techniques for handling missing values, imputation, and preprocessing to ensure data integrity.
*   **🤖 Machine Learning Models:** predictive modeling using Decision Tree Classifiers with Scikit-learn.
*   **📉 Deep-Dive EDA:** Comprehensive exploratory data analysis on real-world datasets like the Titanic and US Accidents.
*   **🗣️ Sentiment Analysis:** Natural Language Processing (NLP) techniques to gauge public sentiment from social media data.

---

## 📂 Project Modules

This repository is organized into distinct tasks, each focusing on a specific domain of data science:

### 1. 🌍 Task 1: Population Demographics Visualization
*   **Objective:** Visualize global population distribution trends.
*   **Dataset:** World Bank Population Data.
*   **Key Techniques:** Data filtering, Histogram generation.
*   **Libraries:** `pandas`, `matplotlib`

### 2. 🚢 Task 2: Titanic Survival Analysis (EDA)
*   **Objective:** Uncover factors influencing passenger survival rates on the Titanic.
*   **Dataset:** Titanic Dataset (Train/Test).
*   **Key Techniques:** Missing value imputation, Correlation heatmaps, Survival analysis by demographic (Age, Sex, Class).
*   **Libraries:** `pandas`, `seaborn`, `matplotlib`

### 3. 🏦 Task 3: Bank Marketing Prediction
*   **Objective:** Predict whether a customer will subscribe to a term deposit.
*   **Dataset:** Bank Marketing Dataset.
*   **Key Techniques:** One-hot encoding, Train-Test splitting, Decision Tree Classification, Model evaluation (Confusion Matrix, Accuracy).
*   **Libraries:** `pandas`, `scikit-learn`

### 4. 🐦 Task 4: Twitter Sentiment Analysis
*   **Objective:** Analyze and visualize sentiment patterns in Twitter data.
*   **Dataset:** Twitter Training Dataset.
*   **Key Techniques:** Text data processing, Sentiment distribution plotting.
*   **Libraries:** `pandas`, `seaborn`, `matplotlib`

### 5. 🚗 Task 5: US Accidents Analysis
*   **Objective:** Analyze traffic accident patterns, focusing on the state of California.
*   **Dataset:** US Accidents Dataset (Kaggle).
*   **Key Techniques:** Geospatial analysis, Temporal analysis (Time of day), Weather impact analysis.
*   **Libraries:** `pandas`, `numpy`, `seaborn`, `matplotlib`

---

## 🛠️ Workflow & Usage

Follow these steps to set up and run the projects locally:

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2.  **Install Dependencies**
    Ensure you have the required libraries installed. You can install them via pip:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
    ```

3.  **⚠️ Important: Update File Paths**
    The scripts currently contain hardcoded file paths (e.g., `D:\Sri Nithilan\...`). **Before running any script, you must update these paths to point to the location of the datasets on your local machine.**

    *Example:*
    Change:
    ```python
    pd.read_csv("D:\\Sri Nithilan\\Documents\\InfoProdigy\\titanic\\train.csv")
    ```
    To:
    ```python
    pd.read_csv("path/to/your/titanic/train.csv")
    ```

4.  **Run the Scripts**
    Execute any task using Python:
    ```bash
    python "Task 1.py"
    # or
    python "Task 2.py"
    ```

---

## 📦 Requirements

*   Python 3.x
*   Pandas
*   NumPy
*   Matplotlib
*   Seaborn
*   Scikit-learn

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions for improvements or new features, feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
