# Logistic-regression-on-Pima-Indians-Diabetes-Database

## Project Summary

This minor project focuses on predicting whether a person has diabetes using the Pima Indians Diabetes Dataset. The objective is to classify patients into two categories: diabetic (1) and non-diabetic (0). Logistic Regression was used as the machine learning algorithm because it is suitable for binary classification problems.

The dataset contains health-related features such as Pregnancies, Glucose, Blood Pressure, Skin Thickness, Insulin, BMI, Diabetes Pedigree Function, and Age. These features are used to predict the Outcome variable.

The project started with loading and inspecting the dataset. Invalid zero values present in columns such as Glucose, Blood Pressure, Skin Thickness, Insulin, and BMI were replaced with missing values. Median imputation was then applied to fill missing values because the median is less affected by outliers than the mean.

After preprocessing, the dataset was divided into training and testing sets using an 80:20 ratio. Feature scaling was performed using StandardScaler to bring all features onto a similar scale. This step helps Logistic Regression perform more effectively.

The Logistic Regression model was trained using the prepared training data. Once trained, the model was used to predict diabetes outcomes on the testing data. Both class predictions and probability scores were generated.

To evaluate the model, several performance metrics were used. Accuracy measured the overall percentage of correct predictions, Precision measured the reliability of positive predictions, Recall measured the ability to identify actual diabetic cases, and F1-Score provided a balance between Precision and Recall. ROC-AUC was also calculated to measure the model's ability to distinguish between diabetic and non-diabetic patients.

A Confusion Matrix was generated to analyze the prediction results in detail. It showed the number of True Positives, True Negatives, False Positives, and False Negatives. Among these, False Negatives are particularly important because they represent diabetic patients who were incorrectly classified as healthy.

The project achieved good classification performance with a ROC-AUC score of approximately 0.813. The results indicated that Glucose and BMI were among the most influential features for diabetes prediction. The model was able to identify a significant proportion of diabetic cases while maintaining reasonable overall accuracy.

## Conclusion

Through this project, I gained practical knowledge of the complete machine learning workflow, including data preprocessing, handling missing values, train-test splitting, feature scaling, Logistic Regression, model evaluation, Confusion Matrix interpretation, and ROC Curve analysis. This project helped me understand how machine learning techniques can be applied to healthcare datasets for prediction tasks. Although the model demonstrates good performance, it is intended for learning purposes and should not be used as a substitute for professional medical diagnosis.
