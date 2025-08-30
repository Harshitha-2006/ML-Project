📊Student Performance Prediction  
This project analyzes student performance data using Machine Learning (ML) techniques for both classification (pass/fail prediction) and regression (predicting math scores).  

📂Dataset  
- File used:StudentsPerformance.csv
- Dataset contains student demographics, parental background, and test scores.  
- Target Variables:  
  - Classification → Pass/Fail (based on math score ≥ 40)  
  - Regression → Predicting actual math score 

🛠️Features & Workflow  
1. Data Preprocessing  
   - Removed duplicates  
   - Handled missing values (mean for numeric, mode for categorical)  
   - Label encoded categorical columns  
   - Added a new column pass_fail (1 = Pass, 0 = Fail)  

2. Train/Test Split
   - Train: 80%  
   - Test: 20%  
   - StandardScaler applied for normalization  

3. Models Used  
   🔹Classification  
   - Logistic Regression  
   - Random Forest Classifier  
   - Support Vector Machine (SVM)  
   - K-Nearest Neighbors (KNN)  
   🔹Regression  
   - Linear Regression  
   - Random Forest Regressor  
   - Support Vector Regressor (SVR)  

4.K-Fold Cross Validation(To find the best model)

5. Hyperparameter Tuning(To find the best parameters for a particular model[Model selected by k-fold cross validation])
   - GridSearchCV for Logistic Regression and Ridge Regression  

6. Evaluation Metrics(To recheck the accuracies of selected model)
   - Classification → Accuracy, Confusion Matrix  
   - Regression → R² Score, Actual vs Predicted Plot  

7. Visualization 
   - Confusion Matrix (Heatmap)  
   - Regression: Actual vs Predicted plot  

📈Results  

🔹Classification (Cross-validation Accuracy)  
- Logistic Regression  
- Random Forest Classifier  
- SVM  
- KNN  
🔹Regression (Cross-validation R²)  
- Linear Regression  
- Random Forest Regressor  
- SVR  
Best Models:
- Classification → Logistic Regression (C=10, solver=liblinear)  
- Regression → Ridge Regression (alpha=1)  

📷Visualizations  
- Confusion Matrix (Classification)  
- Actual vs Predicted Math Score (Regression)  
   git clone https://github.com/your-username/student-performance-ml.git
   cd student-performance-ml
