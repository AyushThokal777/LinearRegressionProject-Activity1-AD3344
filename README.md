# 🏥 Healthcare Medical Expense Prediction (Basic Linear Regression)

## 📌 1. Project Overview & Problem Statement
In health insurance and clinical management, accurate estimation of annual medical expenses is critical. Insurance companies need to set fair premiums, while individuals and families need realistic healthcare budget estimates.

Using this real-world dataset from Kaggle, we train a **Basic Linear Regression** model ($y = mx + c$) to predict **annual medical charges ($)** based on an individual's **Body Mass Index (BMI)**.

---

## 📊 2. Dataset Information
- **Dataset Name:** Medical Cost Personal Datasets
- **Source:** Kaggle (`mirichoi0218/insurance`)
- **Number of Observations:** 1,338 records
- **Features Available:** `age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges`
- **Regression Modeling Variables:**
  - **Independent Variable ($X$):** `bmi` (Body Mass Index)
  - **Dependent Variable ($y$):** `charges` (Annual Medical Charges in USD)

---

## ⚙️ 3. Machine Learning Methodology (Basic Regression Only)
1. **Data Ingestion:** Load clean data (with zero missing values).
2. **Train-Test Split:** 80% training data (1,070 patients), 20% testing data (268 patients) with `random_state=42`.
3. **Model Training:** `LinearRegression()` from `sklearn.linear_model`.
4. **Equation Derived:**
   $$\text{Charges} = (392.44 \times \text{BMI}) + 1353.07$$
5. **Model Evaluation:**
   - **MAE (Mean Absolute Error):** \$9,784.65
   - **MSE (Mean Squared Error):** 149,085,057.04
   - **RMSE (Root Mean Squared Error):** \$12,210.04
   - **$R^2$ Score:** 0.0397
6. **Real-world Patient Predictions:**
   - **Patient with BMI 22.0 (Normal):** \$9,986.68
   - **Patient with BMI 28.5 (Overweight):** \$12,537.51
   - **Patient with BMI 35.0 (Obese):** \$15,088.35

---

## 📁 4. Files in this Folder
- [`Linear_Regression_Model.ipynb`](file:///f:/RCA/Linear%20regression/Linear_Regression_Model.ipynb): Full Colab-ready notebook with pre-executed cell outputs and graphs.
- [`insurance.csv`]
---

## 🚀 5. How to Run on Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Click **Upload** and choose [`Linear_Regression_Model.ipynb`](file:///f:/RCA/Linear%20regression/Linear_Regression_Model.ipynb).
3. Click **Runtime > Run all**. The notebook pulls the dataset seamlessly via web URL without requiring any manual file upload or Kaggle API keys.

## 👤 Author

Developed and authored by **[Ayush Thokal](https://github.com/AyushThokal777)**.
Guidance by **[Ravi Parkhe](https://github.com/RaviParkhe)**.

- **GitHub Profile**: [https://github.com/AyushThokal777](https://github.com/AyushThokal777)

---

## 🤝 Acknowledgments & Special Thanks

Special thanks to **[complexiota](https://github.com/complexiota)** ([https://github.com/complexiota](https://github.com/complexiota)) and **[Ravi Parkhe](https://github.com/RaviParkhe)** for the guidance, mentorship, and support that helped build this project!
