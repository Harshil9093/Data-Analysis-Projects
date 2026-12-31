# 🎓 Student Performance Prediction (Machine Learning – Regression)

An end-to-end **Data Science & Machine Learning** project that predicts students' final exam grades (`G3`) based on demographic, academic, and lifestyle factors. The project covers **Exploratory Data Analysis (EDA)**, data preprocessing, model training using a **Random Forest Regressor**, evaluation, and feature importance analysis.

---

## 📌 Project Objective
To analyze how factors like previous grades, absences, study time, and family/school support affect student performance, and to build a regression model capable of accurately predicting final exam scores (`G3`).

---

## 📂 Repository Contents
- **`DATA_SCIENCE_PR.ipynb`** – Complete Google Colab / Jupyter Notebook containing EDA, preprocessing, model training, evaluation, and visualizations.
- **`student-mat.csv`** – UCI Student Performance dataset (395 rows, 33 columns) used for analysis and modeling.
- **`README.md`** – Project overview, methodology, and results.

---

## 🔄 Project Workflow
1. **Data Loading & Inspection**  
   Loaded the `student-mat.csv` dataset from the UCI Machine Learning Repository (`395` records, `33` features) and checked data types, summary statistics, and missing values.
2. **Exploratory Data Analysis (EDA)**  
   - Separated numerical (`age`, `absences`, `G1`, `G2`, `G3`) and categorical features.
   - Plotted **histograms** for numerical distributions and **count plots** for categorical features.
   - Built a **correlation heatmap** and **box plots** to examine how each feature relates to the final grade (`G3`).
3. **Data Preprocessing**  
   - Defined `G3` as the target variable (`y`) and the remaining columns as features (`X`).
   - Applied **One-Hot Encoding** (`pd.get_dummies`) to categorical variables.
   - Scaled numerical features using **`StandardScaler`**.
   - Split the dataset into **80% training (`316` rows)** and **20% testing (`79` rows)** sets.
4. **Model Training & Evaluation**  
   - Trained a **`RandomForestRegressor`** model (`scikit-learn`).
   - Evaluated predictions using **R-squared (R²)**, **Mean Absolute Error (MAE)**, and **Mean Squared Error (MSE)**.
5. **Feature Importance Analysis**  
   - Extracted and visualized the **Top 10 most influential features** driving the model's predictions.

---

## 📈 Model Performance
| Metric | Score |
| :--- | :---: |
| **R-squared (R²)** | `0.8158` |
| **Mean Absolute Error (MAE)** | `1.2054` |
| **Mean Squared Error (MSE)** | `3.7770` |

---

## 🔑 Key Insights
- **G2** (second period grade) is the strongest predictor of final performance with an importance of **`~0.793`**.
- **Absences** (`~0.109`), **`reason_home`**, **`age`**, and **`G1`** (first period grade) also contribute to the prediction.
- The model explains approximately **81.6%** of the variance in final exam grades (`G3`).

---

## 🛠️ Tech Stack
- **Language:** Python
- **Environment:** Google Colab / Jupyter Notebook
- **Libraries:** Pandas, Matplotlib, Seaborn, Scikit-learn

---

## 🚀 How to Run This Project
1. Clone or download this repository.
2. Open **`DATA_SCIENCE_PR.ipynb`** in Google Colab or Jupyter Notebook.
3. Run all cells sequentially—the notebook loads the dataset directly from the UCI repository (or you can use the included `student-mat.csv` file).

