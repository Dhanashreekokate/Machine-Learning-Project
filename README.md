# Resume Screening using Decision Tree Classifier

This project automatically screens resumes and predicts the most suitable **job category** using a **Decision Tree Classifier**.  
It processes textual resume data, extracts important features using **TF-IDF**, and visualizes model performance.

---

## 📂 Dataset

Dataset used: [Kaggle - Resume Dataset](https://www.kaggle.com/datasets/gauravduttakiit/resume-dataset)

- **File name:** `Resume.csv`  
- **Columns:**
  - `Category`: Job role (e.g., Data Science, HR, Java Developer, etc.)
  - `Resume`: Text of the candidate’s resume

You can also create your own dataset in the same format.

---

## 🧠 Objective

To build a simple **machine learning model** that automatically classifies resumes into relevant job categories using a **Decision Tree Classifier**.

---

## ⚙️ Technologies Used

- Python  
- Google Colab / Jupyter Notebook  
- Libraries:
  - `pandas`
  - `scikit-learn`
  - `matplotlib`
  - `seaborn`

---

## 🚀 Steps to Run the Project

### 1. Upload Dataset
- Open Google Colab.
- Run the cell with `files.upload()` and upload your `Resume.csv` file.

### 2. Preprocessing
- Text data is converted into numerical features using **TF-IDF** vectorization.
- Data is split into **training** and **testing** sets.

### 3. Model Training
- A **Decision Tree Classifier** is trained on the resume text data.
- Model parameters like `max_depth` can be tuned to improve performance.

### 4. Model Evaluation
- Accuracy and classification report are displayed.
- Visualizations include:
  - Confusion Matrix Heatmap
  - Resume Category Distribution
  - Top Important Words
  - Precision per Category

### 5. Prediction
- You can input a new resume (text) and get a predicted job category instantly.

---

## 📊 Output Example

```text
✅ Model Accuracy: 87.5%

📄 Predicted Job Category for sample resume: Data Science
```

### Example Graphs:
- Confusion Matrix  
- Category Distribution  
- Feature Importance (Top TF-IDF Words)

---

## 📈 Visualizations Included

1. **Confusion Matrix Heatmap**
2. **Category Distribution Bar Chart**
3. **Top Important Words by Feature Importance**
4. **Precision per Job Category**

---

## 💾 Optional: Save and Load Model

To save the trained model:
```python
import joblib
joblib.dump(model, 'resume_screening_model.pkl')
```

To load it again:
```python
model = joblib.load('resume_screening_model.pkl')
```

---

## 🧩 Future Enhancements

- Use advanced classifiers (Random Forest, SVM, or BERT).
- Add a web interface for recruiters to upload resumes.
- Integrate with a job portal database.

---

## 👩‍💻 Author

**Your Name**  
*Data Science / Machine Learning Project*  
📅 Year: 2025

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
