📊 Loan Approval Prediction using Machine Learning
📌 Project Overview

This project is an End-to-End AIML (Artificial Intelligence & Machine Learning) application that predicts whether a loan application will be approved or rejected based on applicant details.

It uses multiple machine learning algorithms and compares their performance to find the best model.

🎯 Objective
Predict loan approval status (Approved / Rejected)
Apply and compare different ML algorithms
Perform data preprocessing and feature engineering
Evaluate model performance using standard metrics
📁 Dataset

Dataset used: Loan Approval Dataset (Kaggle)

It contains:

Applicant income
Loan amount
Credit score (CIBIL)
Asset values
Employment details
⚙️ Technologies Used
Python 🐍
Pandas
NumPy
Scikit-learn
🔍 Machine Learning Models Used
Decision Tree
Random Forest 🌲
Logistic Regression
K-Nearest Neighbors (KNN)
🔧 Project Workflow
1. Data Preprocessing
Removed extra spaces from column names
Cleaned categorical values
Handled missing values
2. Feature Engineering
Selected important financial and demographic features
Converted categorical data into numerical format
3. Model Training
Split data into training and testing sets
Applied multiple ML models
4. Model Evaluation

Used:

Accuracy
Precision
Recall
F1-score
Confusion Matrix
📊 Results
Model	Accuracy
Decision Tree	~75-85%
Random Forest	~90%+ ✅
Logistic Regression	~80%
KNN	~70-80%

👉 Random Forest performed best due to ensemble learning and reduced overfitting.

📌 Key Insights
Credit score is the most important factor in loan approval
Higher income increases approval chances
Asset values contribute to better predictions


##@@ Run the script
python main.py
📷 Output
Accuracy comparison of models
Classification report
Confusion matrix
🧠 Conclusion

This project demonstrates how machine learning models can be used to automate loan approval decisions. Among all models, Random Forest achieved the highest accuracy and robustness.

🔥 Future Improvements
Hyperparameter tuning
Add visualization (EDA graphs)
Deploy as a web app using Flask/Streamlit

👨‍💻 Author
Nikhil Ranjan

