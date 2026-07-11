🎓 Student Performance Predictor - Complete End to End ML Project

📖 Project Overview & Learning Journey
This project represents my complete transformation from beginner to production-ready ML engineer. What started as a simple regression problem became a comprehensive exploration of  cloud deployment, and production-ready machine learning systems.


🎯 What I Built
A student math score prediction system that:

- Analyzes 7 demographic and academic features
- Selected the best ML algorithm from 8 different models
- Provides real-time predictions through a web interface
- Deployed on AWS with full CI/CD pipelines

� My Learning Journey & Struggles

Phase 1: Understanding the Problem (Week 1)

What I Learned:

- Problem Type: Regression (predicting continuous math scores 0-100)
- Feature Analysis: Understanding categorical vs numerical features
- Data Distribution: Exploring score patterns across different demographics
  Struggles:

Initially confused between classification and regression
Spent hours understanding why we can't use accuracy for regression
Had to learn R² score, MAE, and RMSE from scratch


Phase 2: Data Pipeline Development (Week 2-3)

What I Learned:

Modular Programming: Creating separate components for ingestion, transformation, prediction and training
Exception Handling: Custom exception classes for better debugging
Logging: Structured logging for production systems
Data Preprocessing: One-hot encoding for categorical features, StandardScaler for numerical

Struggles:

Pickle Compatibility Issues: Models trained on one Python version failing on another
Feature Leakage: Initially included target-correlated features by mistake
Data Validation: Learning to validate data types and ranges before processing


Phase 3: Model Selection & Training (Week 4)
What I Learned:

Hyperparameter Tuning: GridSearchCV for optimal parameters
Cross-Validation: Understanding why we need it for model validation
Model Comparison: Systematic evaluation of 8 different algorithms
Model Selection: Building systems that have the best model choosen manually

Struggles:

- Overfitting: Random Forest initially performed well on training but   
  poorly on test
- Computational Time: GridSearchCV taking minutes to complete
  Model Interpretation: Understanding why ensemble methods outperform linear models

Phase 4: Web Application Development (Week 5)
What I Learned:

Flask Framework: Building REST APIs for ML models
Frontend Integration: HTML/CSS for user interfaces
Error Handling: Graceful handling of invalid inputs
Model Serving: Loading and using trained models in production

Struggles:

Port Configuration: Different requirements for local vs cloud deployment
Model Loading: Handling large pickle files efficiently
Input Validation: Ensuring user inputs match training data format

Phase 5: Cloud Deployment (Week 6-8)
What I Learned:

CI/CD Pipelines: Automated testing and deployment
Cloud Services: Azure App Service, AWS EC2, Container Registries

📊 Dataset Analysis & Feature Impact
🔍 Dataset Overview
Total Records: 1,000 student records
Features: 7 input features + 1 target variable
Target Variable: Math Score (0-100, continuous)
Missing Values: Clean dataset with no missing values
Data Quality: Well-balanced across demographic groups


<h2>🎯 Model Selection & Comparison</h2>

<img src="images/modelsr2score.png" alt="models r2score" width="400"/>

best model : Linear Regression

Dashboard(Frontend):

<img src="images/ui1.png" alt="Dashboard" width="400"/>
<img src="images/ui2.png" alt="Dashboard" width="400"/>
<img src="images/ui3.png" alt="Dashboard" width="400"/>