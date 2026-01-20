# Titanic Survival Prediction

This repository contains an end-to-end Machine Learning project that analyzes the famous Titanic dataset to predict passenger survival. The project includes Exploratory Data Analysis (EDA) to understand the data distributions and a classification model to predict survival outcomes.

## 📂 Dataset Used
The project uses the **Titanic Dataset** (`Titanic-Dataset.csv`), which contains data on 891 passengers, including details like age, sex, passenger class, and survival status.

* **Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/datasets/yasserh/titanic-dataset) or standard repository sources.
* **Target Variable:** `Survived` (0 = No, 1 = Yes)

## 🛠️ Tech Stack
* **Python**
* **Pandas & NumPy** (Data Manipulation)
* **Matplotlib & Seaborn** (Data Visualization)
* **Scikit-Learn** (Model Training & Evaluation)
* **Jupyter Notebook**

## 🚀 Steps to Run the Project

1.  **Clone the Repository**
    ```bash
    git clone <your-repository-link>
    ```

2.  **Install Dependencies**
    Ensure you have Python installed. You can install the required libraries using:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```

3.  **Run the Notebook**
    Open the Jupyter Notebook to view the analysis and run the cells:
    ```bash
    jupyter notebook testing.ipynb
    ```

## 📊 Approach & Methodology

### 1. Exploratory Data Analysis (EDA)
* Loaded the dataset using Pandas.
* Visualized data distributions using Matplotlib and Seaborn (e.g., survival rates by gender, class, and age).
* Checked for missing values and analyzed correlations between features.

### 2. Data Preprocessing
* Handled missing data (e.g., filling missing Age values).
* Encoded categorical variables (such as converting 'Sex' and 'Embarked' to numerical format).
* Split the data into training and testing sets.

### 3. Model Building & Evaluation
* Trained a Machine Learning Classification model on the processed data.
* **Results:** The model achieved an **Accuracy of 81%** on the test set.
* **Evaluation Metrics:**
    * **Precision (Class 0):** 0.80
    * **Recall (Class 0):** 0.92
    * **F1-Score (Weighted Avg):** 0.81

## 📸 Screenshots (Optional)
<img width="1013" height="631" alt="image" src="https://github.com/user-attachments/assets/e7f67272-859d-4c33-92ea-79230d8dd5d5" />
<img width="932" height="565" alt="image" src="https://github.com/user-attachments/assets/e9619fa7-6fa3-4d9c-a802-6ca95a35277a" />
<img width="1127" height="703" alt="image" src="https://github.com/user-attachments/assets/c6c32258-de95-4bb0-a23e-fdf0c9fc9252" />


