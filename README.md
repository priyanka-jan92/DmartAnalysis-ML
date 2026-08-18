* D-Mart Sales Prediction Using Machine Learning
1. Project Overview

This project focuses on predicting product sales in retail stores using Machine Learning techniques.

The project uses historical product and outlet information to analyze sales patterns, perform data preprocessing and exploratory data analysis (EDA), and build machine learning models to predict product sales.

* Two regression algorithms were implemented:

Linear Regression
Random Forest Regressor

The models were evaluated using Root Mean Squared Error (RMSE), and the Random Forest model achieved better prediction performance.

 2.Objectives
Analyze retail sales data
Perform data preprocessing and cleaning
Handle missing and inconsistent values
Perform Exploratory Data Analysis (EDA)
Identify factors influencing product sales
Build machine learning models
Compare model performance
Generate sales predictions for unseen test data

3. Dataset

The dataset contains information about products and retail outlets.

Important Features
Item Identifier
Item Weight
Item Fat Content
Item Visibility
Item Type
Item MRP
Outlet Identifier
Outlet Size
Outlet Type
Outlet Location Type
Outlet Establishment Year

Target Variable
Item_Outlet_Sales

The target variable represents the sales of a particular product at a particular outlet.

3. Data Preprocessing

The following preprocessing steps were performed:

Checked for missing values
Filled missing Item_Weight values using the mean
Filled missing Outlet_Size values using the mode
Standardized inconsistent values in Item_Fat_Content
Created a new feature called Item_Type_Combined
Categorized products into:
Food
Non-Consumable
Drinks
Changed the fat-content category of non-consumable products to Non-Edible
Replaced zero values in Item_Visibility
Filled missing visibility values using the mean
Removed unnecessary identifier columns
Encoded categorical variables using Label Encoding

4. Exploratory Data Analysis

EDA was performed to understand the distribution and relationships between different variables.

Key Findings
The sales distribution is right-skewed, with most products having lower sales and a smaller number having very high sales.
Item MRP has a strong positive relationship with sales.
Supermarket-type outlets generally show higher sales compared to grocery stores.
Some features have weaker relationships with sales.
Outliers are present in some variables.
Important Relationships

Item MRP vs Sales

Higher-priced items tend to generate higher sales in the dataset.

Outlet Type vs Sales

Supermarket-type outlets show higher sales compared to grocery stores, indicating that outlet type has an important influence on sales.

5.Machine Learning Models

Two regression models were implemented.

1. Linear Regression

Linear Regression was used as the baseline model.

RMSE:

1136.53
2. Random Forest Regressor

Random Forest was used as the final model.

Model configuration:

n_estimators = 200
max_depth = 10
random_state = 42

RMSE:

1038.24

The Random Forest model achieved a lower RMSE than Linear Regression and therefore provided better prediction performance for this project.

6.Model Comparison
Model	RMSE
Linear Regression	1136.53
Random Forest Regressor	1038.24
🏆 Best Model

Random Forest Regressor

It achieved the lowest RMSE among the models tested.

7. Feature Importance

The Random Forest model was also used to identify the most influential features.

8. Feature	Importance
Item_MRP	0.514042
Outlet_Type	0.349468
Item_Visibility	0.052239
Outlet_Establishment_Year	0.028376
Item_Weight	0.022269
Item_Type	0.018923
Item_Fat_Content	0.005432
Item_Type_Combined	0.003884
Outlet_Location_Type	0.002781
Outlet_Size	0.002585

Item_MRP was the most influential feature, followed by Outlet_Type.

8.Testing and Prediction

After training the Random Forest model, it was applied to the unseen test dataset.

The prediction process included:

Loading the test dataset
Performing the same preprocessing steps
Encoding categorical variables
Generating predictions using the trained Random Forest model
Creating a submission DataFrame

The final output contains:

Item_Identifier
Outlet_Identifier
Item_Outlet_Sales

The predictions were saved in:

submission.csv




📂 Project Structure
D-Mart-Sales-Prediction/
│
├── D-Mart-Sales-Prediction.ipynb
│
├── dataset/
│   ├── train.csv
│   └── test.csv
│
├── submission.csv
│
├── README.md
│
└── .gitignore

Rename the notebook and dataset files in this structure to match the actual filenames you upload to GitHub.

9. Technologies Used
Programming Language
Python
Libraries
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Development Environment
Google Colab
Jupyter Notebook

10. How to Run
Using Google Colab
Download or clone this repository.
Open the .ipynb file using Google Colab.
Upload the required training and testing datasets.
Run the notebook cells sequentially.
The notebook performs preprocessing, EDA, model training, evaluation, and prediction.
The final predictions are saved as submission.csv.
Using Jupyter Notebook

Install the required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn

Then open the notebook and execute the cells sequentially.

11. Results

The project successfully demonstrates the use of machine learning for retail sales prediction.

The Random Forest Regressor achieved better performance than Linear Regression:

Linear Regression RMSE : 1136.53
Random Forest RMSE     : 1038.24

The feature importance analysis showed that Item_MRP and Outlet_Type were the two most influential features in predicting sales.

The final model successfully generated predictions for the unseen test data and stored them in submission.csv.

12. Future Scope

Possible improvements include:

Implementing advanced models such as XGBoost
Hyperparameter tuning
Improving model performance
Building a real-time sales prediction system
Integrating the model with a business dashboard




13 Project Purpose

This project demonstrates practical knowledge of:

Python Programming
Data Preprocessing
Exploratory Data Analysis
Data Visualization
Feature Engineering
Regression
Random Forest
Machine Learning
Model Evaluation
Sales Prediction
