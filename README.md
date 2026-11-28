# Heart-Stroke-Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning to predict the likelihood of heart disease based on user-provided health information.

A K-Nearest Neighbors (KNN) classification model is used to make predictions. The model is integrated into an interactive web application built with Streamlit, allowing users to enter their details and receive a prediction.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib

## Machine Learning Workflow

1. Data preprocessing and feature preparation
2. Splitting the dataset into training and testing sets
3. Feature scaling using StandardScaler
4. Training a K-Nearest Neighbors (KNN) classifier
5. Model evaluation using:
   - Accuracy Score
   - F1-Score
   - Classification Report
6. Saving the trained model using Joblib
7. Building an interactive application using Streamlit

## Model Performance and Comparison

Five classification algorithms were trained and evaluated to identify the best-performing model.

| Model | Accuracy | F1-Score |
|---|---:|---:|
| Logistic Regression | 87.50% | 88.78% |
| KNN | 88.59% | 89.86% |
| Naive Bayes | 86.96% | 87.88% |
| Decision Tree | 74.46% | 75.13% |
| SVM (RBF Kernel) | 86.41% | 88.04% |

### Best Performing Model

K-Nearest Neighbors (KNN) achieved the highest performance among the five tested models, with:

- **Accuracy:** 88.59%
- **F1-Score:** 89.86%

Based on these evaluation results, KNN was selected for the Streamlit application.

## Features

- Interactive user input form
- Age and gender selection
- Chest pain type selection
- Blood pressure and cholesterol input
- Heart rate and other health-related inputs
- Automatic input preprocessing
- Standard scaling of user input
- Machine Learning-based predictions

## Project Structure

```text
Heart-Disease-Prediction/
│
├── app.py
├── knn_heart_model.pkl
├── heart_scaler.pkl
├── heart_columns.pkl
├── requirements.txt
└── README.md
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Heart-Disease-Prediction
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
pip install streamlit pandas numpy scikit-learn joblib
```

**6. Run the Streamlit application**

```bash
streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## Model Prediction

The application takes user-provided health information, preprocesses the input, applies the saved StandardScaler, and passes the processed data to the trained KNN model.

The application displays one of two prediction outcomes:

- High Risk of Heart Disease
- Low Risk of Heart Disease

## Future Improvements

- Improve model performance through hyperparameter tuning.
- Compare multiple classification algorithms.
- Add visualizations for model evaluation.
- Improve the user interface.
- Deploy the application online.

## Disclaimer

This project is developed for educational purposes only. Its predictions are not medical diagnoses and should not be used as a substitute for professional medical advice.

## Author

**Iqra Hasnain**

GitHub: [IqraHasnain](https://github.com/IqraHasnain)
