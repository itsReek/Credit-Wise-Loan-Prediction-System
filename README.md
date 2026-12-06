# 🏦 Credit Wise – Loan Approval Prediction System

## 📌 Project Overview

**Credit Wise – Loan Approval Prediction System** is a Machine Learning project that predicts whether a loan application is likely to be approved or rejected based on applicant information and financial details.

The project uses classification algorithms to analyze historical loan application data and identify patterns that influence loan approval decisions.

The main objective is to demonstrate how Machine Learning techniques can be applied to automate loan approval predictions and support data-driven decision-making in the banking and financial sector.

## 🎯 Project Objectives

- Build a Machine Learning model to predict loan approval status.
- Analyze applicant details and financial information.
- Perform data preprocessing and exploratory data analysis.
- Apply different classification algorithms.
- Train and evaluate models using a training and testing dataset.
- Compare model performance using evaluation metrics.

## 🛠️ Technologies & Libraries Used

**Programming Language**
- Python

**Development Environment**
- Jupyter Notebook

**Python Libraries**
- Pandas – Data manipulation and analysis.
- NumPy – Numerical computations.
- Matplotlib – Data visualization.
- Seaborn – Statistical data visualization.
- Scikit-learn – Machine Learning model development and evaluation.

## 🤖 Machine Learning Algorithms

The project implements the following classification algorithms:

### 1. K-Nearest Neighbors (KNN)
KNN is a supervised Machine Learning algorithm that predicts the class of a new data point based on the nearest neighboring data points.

### 2. Naive Bayes
Naive Bayes is a probabilistic classification algorithm based on Bayes' Theorem. It predicts the class based on the probability of different input features.

## 📊 Project Workflow

1. **Dataset Loading:** Import the loan approval dataset using Pandas.
2. **Data Exploration:** Examine the dataset structure, columns, and statistical information.
3. **Data Preprocessing:** Handle missing values and prepare the data for model training.
4. **Feature Encoding:** Convert categorical variables into numerical representations.
5. **Feature Scaling:** Standardize numerical features wherever required.
6. **Train-Test Split:** Divide the dataset into training and testing sets.
7. **Model Training:** Train KNN and Naive Bayes classification models.
8. **Model Prediction:** Generate predictions using the trained models.
9. **Model Evaluation:** Evaluate and compare model performance using suitable metrics.

## 📁 Project Structure

```text
Credit-Wise-Loan-Prediction-System/
│
├── Credit_Wise_Project.pdf.pdf
│
├── README.md
│
├── credit_wise.ipynb.ipynb
│
└── loan approval data.csv
```

## ⚙️ Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/itsReek/Credit-Wise-Loan-Prediction-System.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Credit-Wise-Loan-Prediction-System
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open `credit_wise.ipynb.ipynb` in Jupyter Notebook and execute the cells sequentially.

Make sure the dataset `loan approval data.csv` is available in the same project directory.

## 📈 Model Evaluation

The classification models can be evaluated using the following performance metrics:

- **Accuracy Score:** Measures the percentage of correctly predicted observations.
- **Precision:** Measures the correctness of positive predictions.
- **Recall:** Measures how many actual positive cases are correctly identified.
- **F1-Score:** Provides a balance between precision and recall.
- **Confusion Matrix:** Shows the correct and incorrect classification results.

## 🚀 Future Enhancements

- Implement additional algorithms such as Logistic Regression, Decision Tree, and Random Forest.
- Perform hyperparameter tuning to improve model performance.
- Develop an interactive web application using Streamlit or Flask.
- Allow users to enter applicant details and receive loan approval predictions.
- Improve model interpretability and evaluate potential prediction bias.

## 📄 Project Documentation

Detailed project documentation is available in:

`Credit_Wise_Project.pdf.pdf`

## 👨‍💻 Author

**Gaurav Ghosh**

- GitHub: [itsReek](https://github.com/itsReek)
- LinkedIn: [Gaurav Ghosh](https://www.linkedin.com/in/gaurav-ghosh-616b31296/)

## ⚠️ Disclaimer

This project is developed for educational and learning purposes. Its predictions are not actual financial or loan approval decisions.
