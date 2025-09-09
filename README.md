# 🤖 Diabetes Prediction Model | نموذج التنبؤ بمرض السكري

A machine learning project that predicts whether a patient has diabetes based on the PIMA Indians Diabetes Dataset. This model uses a Random Forest Classifier and includes steps for data cleaning, preprocessing, and hyperparameter tuning to achieve better accuracy.

مشروع تعلم آلة يقوم بالتنبؤ بإصابة المريض بمرض السكري بناءً على مجموعة بيانات PIMA للسكري. يستخدم هذا النموذج خوارزمية الغابات العشوائية (Random Forest) ويتضمن خطوات لتنظيف البيانات، المعالجة المسبقة، وتحسين المعلمات للحصول على دقة أفضل.

---

## 📋 Project Workflow | خطوات عمل المشروع

The project follows a standard machine learning pipeline:
يتبع المشروع الخطوات القياسية في تعلم الآلة:

1.  **Exploratory Data Analysis (EDA):** Loading the data, checking its structure, and understanding the features.
2.  **Data Cleaning:** Handling missing values and identifying/removing outliers to ensure data quality.
3.  **Data Preprocessing:**
    *   Separating features (X) and the target variable (y).
    *   Scaling numerical features using `StandardScaler` to normalize the data distribution.
4.  **Model Training:** Splitting the data into training (80%) and testing (20%) sets and training a `RandomForestClassifier` model.
5.  **Model Evaluation:** Assessing the model's performance on the test set using metrics like Accuracy and a Classification Report.
6.  **Hyperparameter Tuning:** Using `RandomizedSearchCV` to find the best combination of parameters for the model to improve its performance.
7.  **Prediction on New Data:** A clear pipeline to predict the outcome for new, unseen patient data.

---

## 🛠️ Technologies & Libraries Used | التقنيات والمكتبات المستخدمة

*   **Python 3.x**
*   **Pandas:** For data manipulation and analysis.
*   **NumPy:** For numerical operations.
*   **Scikit-learn:** For building and evaluating the machine learning model.

---

## 🚀 How to Run the Project | كيفية تشغيل المشروع

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/Diabetes-Prediction-Model.git
    cd Diabetes-Prediction-Model
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Jupyter Notebook or Python script:**
    The main code is located in `model1.ipynb` (أو `model1.py`). You can run it to see the complete process from data loading to prediction.

---

## 🎯 Results | النتائج

The final model achieved an accuracy of approximately **XX.X%** on the test set after cleaning and hyperparameter tuning. The classification report provides a detailed view of precision, recall, and F1-score for each class.

*(ملاحظة: استبدل XX.X% بالدقة الفعلية التي حصلت عليها)*

---

## 🔮 How to Predict on New Data | كيفية التنبؤ على بيانات جديدة

To predict the outcome for a new patient, you can modify the `new_data` dictionary at the end of the script with the patient's information and run the prediction cell.

لتجربة النموذج على بيانات مريض جديد، يمكنك تعديل قاموس `new_data` في نهاية الكود ببيانات المريض ثم تشغيل خلية التنبؤ.

```python
import numpy as np

# Example: New patient data
new_values = [6, 148, 72, 35, 0, 33.6, 0.627, 50] # مصاب

# The script will preprocess this data and predict the outcome (0 = Non-diabetic, 1 = Diabetic)
prediction = model.predict(scaled_new_data)
print(f"Prediction: {prediction[0]}")
```