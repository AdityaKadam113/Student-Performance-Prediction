# 🎓 Student Performance Prediction using Random Forest Classifier

## 📌 Project Overview

This project analyzes student academic performance using Exploratory Data Analysis (EDA) and Machine Learning techniques. A Random Forest Classifier model is used to predict student GradeClass based on study habits, attendance, parental support, tutoring, extracurricular activities, and GPA.

The project identifies important factors affecting academic performance and demonstrates a complete machine learning workflow including preprocessing, visualization, model training, evaluation, and model saving using Pickle (.pkl).

---

# 📂 Dataset Features

- StudentID
- Age
- Gender
- Ethnicity
- ParentalEducation
- StudyTimeWeekly
- Absences
- Tutoring
- ParentalSupport
- Extracurricular
- Sports
- Music
- Volunteering
- GPA
- GradeClass

---

# 🎯 Objectives

- Perform Exploratory Data Analysis (EDA)
- Identify factors affecting GPA and GradeClass
- Build a Random Forest Classifier model
- Predict student academic performance
- Save trained model using Pickle (.pkl)

---

# 📊 Exploratory Data Analysis

The following analyses and visualizations were performed:

✅ GPA Distribution  
✅ Study Time vs GPA  
✅ Absences vs GPA  
✅ Tutoring vs GPA  
✅ Gender Distribution  
✅ GradeClass Distribution  
✅ Sports vs GPA  
✅ Correlation Heatmap  
✅ Pairplot Analysis  
✅ Outlier Detection  

---

# 📈 Key Insights

- Higher absences strongly reduce GPA
- Study time positively affects GPA
- Tutoring improves academic performance
- Sports participation slightly improves GPA
- Gender has little impact on GPA
- GradeClass distribution is imbalanced

---

# 🤖 Machine Learning Model

## Model Used
- Random Forest Classifier

## Workflow
1. Data Loading
2. Data Cleaning
3. Feature Selection
4. Train-Test Split
5. Model Training
6. Prediction
7. Accuracy Evaluation
8. Model Saving using Pickle

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

---

# 📁 Project Structure

```text
Student-Performance-Prediction/
│
├── dataset/
│   └── student_data.csv
│
├── model/
│   └── student_model.pkl
│
├── notebooks/
│   └── EDA.ipynb
│
├── main.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🚀 Model Training

```python
model = RandomForestClassifier()

model.fit(X_train, y_train)
```

---

# 💾 Save Model as PKL

```python
import pickle

with open("student_model.pkl", "wb") as file:
    pickle.dump(model, file)
```

---

# 📌 Accuracy Evaluation

```python
accuracy = accuracy_score(y_test, y_pred)

print("Accuracy:", accuracy)
```

---

# 📷 Visualizations Included

- Histograms
- Scatter Plots
- Boxplots
- Countplots
- Heatmaps
- Pairplots

---

# 🚀 Conclusion

This project demonstrates how student academic performance can be analyzed and predicted using Machine Learning. The Random Forest Classifier successfully identifies important factors such as attendance, study time, tutoring, and parental support that influence student success.

---

# 📌 Future Improvements

- Hyperparameter Tuning
- Feature Engineering
- SMOTE for Imbalanced Classes
- Model Deployment using Flask/Streamlit
- Comparison with XGBoost and SVM

---

# 👨‍💻 Author

Aditya Kadam