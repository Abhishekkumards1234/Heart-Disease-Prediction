Below is a professional **README.md** you can directly copy-paste into your GitHub repository.
(You can modify the author name and screenshots later if needed.)

---

# ❤️ Heart Disease Prediction using Machine Learning

This project aims to predict whether a person is likely to have **heart disease** based on various medical attributes. The model is built using **Machine Learning (Logistic Regression)** and trained on a structured dataset containing 303 records of patient health parameters.

🔗 **GitHub Repository:**
[https://github.com/Abhishekkumards1234/Heart-Disease-Prediction.git](https://github.com/Abhishekkumards1234/Heart-Disease-Prediction.git)

---
🎥 Project Demonstration

Click below to watch the working demo of the project 👇

🔗 Video:
https://github.com/Abhishekkumards1234/Heart-Disease-Prediction/blob/main/video/Screen%20Recording%202025-12-06%20011924.mp4

## 🎥 Project Demonstration

Below is the working demo of the Heart Disease Prediction project ⬇️

<img src="https://github.com/Abhishekkumards1234/Heart-Disease-Prediction/blob/main/video/ezgif-70da969f16da3fef.gif" width="700">


## 📌 Project Overview

Heart disease is one of the leading causes of mortality globally. Early prediction can help reduce risk and improve medical decision-making.
In this project:

* Data is processed and analyzed using **Pandas & NumPy**
* Trained using the **Logistic Regression** classification algorithm
* Achieves high accuracy on both **training** and **testing** datasets
* Includes a **predictive system** for new patient input
* The trained model is saved as **model.pkl** for deployment use

---

## 🧠 Dataset Information

The dataset contains **14 features**, including:

| Feature  | Description                       |
| -------- | --------------------------------- |
| age      | Patient age                       |
| sex      | Gender (1 = male, 0 = female)     |
| cp       | Chest pain type                   |
| trestbps | Resting blood pressure            |
| chol     | Serum cholesterol level           |
| fbs      | Fasting blood sugar               |
| restecg  | Resting ECG results               |
| thalach  | Maximum heart rate achieved       |
| exang    | Exercise induced angina           |
| oldpeak  | ST depression induced by exercise |
| slope    | Slope of peak exercise ST segment |
| ca       | Number of major vessels           |
| thal     | Thalassemia                       |
| target   | 1 = Defective heart, 0 = Healthy  |

---

## 🚀 Technology Used

| Category             | Tools                       |
| -------------------- | --------------------------- |
| Programming Language | Python                      |
| Libraries            | NumPy, Pandas, Scikit-Learn |
| ML Model             | Logistic Regression         |
| Deployment Asset     | Pickle (`model.pkl`)        |

---

## 🏗️ Project Workflow

1. Import required libraries
2. Load and inspect dataset
3. Data preprocessing
4. Split data into training and testing sets
5. Train model using Logistic Regression
6. Evaluate model performance
7. Build predictive system
8. Export model using pickle

---

## 📊 Model Performance

| Metric            | Score      |
| ----------------- | ---------- |
| Training Accuracy | **85.12%** |
| Testing Accuracy  | **81.96%** |

---

## 🔮 Predictive System Usage

Example input used in prediction:

```python
input_data = (41,0,1,130,204,0,0,172,0,1.4,2,0,2)
```

The model predicts whether the person has heart disease:

```
[1]
The Person has Heart Diseases
```

---

## 💾 Save & Load Model

Model saving:

```python
import pickle
with open("model.pkl", "wb") as file:
    pickle.dump(model, file)
```

---

## 📂 Folder Structure

```
📁 Heart-Disease-Prediction
│── 📄 notebook.pdf / .ipynb
│── 📄 model.pkl
│── 📄 README.md
│── 📄 dataset.csv / heart_disease_data.csv
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to ⭐ star the repository if you found it helpful.

---

## 👨‍💻 Author

**Abhishek Kumar**
💼 Machine Learning & Data Science Enthusiast

---



