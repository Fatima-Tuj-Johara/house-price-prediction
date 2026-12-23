# Project Proposal: House Price Prediction

## 1. Research Question
How accurately can numerical structural and property features (such as overall quality, living area, lot area, and year built) predict log-transformed residential house sale prices (LogOfPrice) using supervised Linear Regression?

## 2. Dataset Information
* **Dataset Name:** Ames Housing Dataset (houseprice.csv - 1,460 instances, 81 features)
* **Source:** Kaggle (House Prices - Advanced Regression Techniques)
* **Dataset Link:** https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data
* **Technique:** Supervised Regression (Linear Regression with log-transformation of target SalePrice and 5-fold Cross-Validation)

## 3. Two-Source Scan of Existing Work
1. **De Cock, D. (2011). "Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project."** *Journal of Statistics Education, 19(3).*
   * **Summary:** Introduces the Ames Housing dataset with 79 explanatory variables and demonstrates how handling missing values and outliers significantly improves linear regression modeling.
   * **Link:** https://jse.amstat.org/v19n3/decock.pdf

2. **Kaggle Learn — Housing Prices Competition Tutorial & Feature Engineering Guides**
   * **Summary:** Demonstrates that applying log-transformation to skewed SalePrice values and dropping sparse features with high missing percentages improves linear model accuracy (R2) and reduces prediction error.
   * **Link:** https://www.kaggle.com/code/alexisbcook/categorical-variables
