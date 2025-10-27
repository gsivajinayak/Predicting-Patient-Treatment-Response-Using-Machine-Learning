## 🚀 **Project Summary — Diabetes Risk Prediction by Machine Learning**

In this project, we built a **machine learning pipeline** to predict whether a person has diabetes  or not based on their health and lifestyle indicators from the **CDC BRFSS 2015** dataset (~250K samples).  
It’s a **binary classification problem** where  
`0 → Non-Diabetic` and `1 → Diabetic`.

---

### 🧩 **Project Pipeline**
1. **Data Understanding & EDA** 📊  
   - Explored dataset shape, column types, and class imbalance.  
   - Found the data was **highly imbalanced** (majority class = 0).  

2. **Data Preprocessing** 🧼  
   - Dropped duplicate rows.  
   - Detected and capped outliers using the **IQR method (Winsorization)**.  
   - Applied **StandardScaler** since all features were numeric.  

3. **Feature Engineering** ⚙️  
   - Used **Variance Threshold** to remove low-importance features.  

4. **Handling Class Imbalance** ⚖️  
   - Initially used **SMOTE** (Synthetic Minority Oversampling) to balance classes.  
   - Later replaced it with a **Balanced Random Forest (BRF)** model,  
     which internally balances the classes during training — making it more robust.  

5. **Model Training & Evaluation** 🤖  
   - Trained multiple models: Logistic Regression, KNN, Decision Tree, Random Forest, and Balanced Random Forest.  
   - Compared results using **accuracy, recall, and AUC** metrics.  

6. **Threshold Optimization** 🎯  
   - Tuned probability threshold using **ROC curve and Youden’s J statistic**,  
     finding the optimal cutoff ≈ **0.42–0.47** for maximum recall.  

---

### 📈 **Results Summary**

| Model | Accuracy | Recall (Diabetic Class) | AUC |
|--------|-----------|-------------------------|------|
|  Random Forest + SMOTE | **0.81** | **0.51** | 0.806 |
| 🏆 Balanced Random Forest (Final) | **0.738** | **0.725** | **0.813** |

✅ The **Balanced Random Forest (BRF)** gave a **~21% boost in recall** compared to SMOTE-based Random Forest while maintaining a high AUC, making it ideal for healthcare use cases where identifying diabetic patients (recall) is critical.

---

### 💡 **Key Insights**
- Prioritized **recall over accuracy**, since missing a diabetic case (false negative) is riskier than a false alarm.  
- **Balanced Random Forest** effectively handled class imbalance without overfitting.  
- **ROC-based threshold tuning** improved sensitivity and overall model performance.  
- Final model achieved an **AUC of 0.813** and **Recall of 0.72+** — strong results for medical screening data.

---

### 🧠 **Tech Stack**
`Python`  | `Scikit-learn` | `Imbalanced-learn` | `Pandas` | `Matplotlib` | `Seaborn`

---

✨ **Final Takeaway:**  
This project demonstrates how proper **data preprocessing**, **class imbalance handling**, and **recall-focused evaluation** can turn a simple Random Forest into a highly effective **medical screening model** for early diabetes detection. 

