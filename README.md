# Economic Freedom Index Analysis
A machine learning analysis fo the 2019 Economic Freedom Index dataset, that explores what drives economic freedom across countries

## Abstract
This project analyzes the Economic Freedom Index 2019 dataset that has 172 countries and 29 variables. It uses three machine learning approaches on Google Cloud Platform such as penalized regression of LASSO, Ridge, and Elastic Net, classification using Decision Tree and SVM, and dimensionality reduction using PCA and K-means clustering. All of the penalized regression models achieved 99.99% $R^2$, with Ridge performing the best. It also revealed the best and insitutional variables that are the strongest predictors which were not GDP, size, or population. The Decision Tree classifier achievd 100% accuracy predicting country income group using only GDP per capita while SVM reached 80% accuracy. PCA reduced 29 features to 12 while retaining 90% of variance. K-means clustering revealed three natural country groupings of emerging, developing, anad advanced that mirror real-world development patterns. The overall findings were that economic freedom is driven by institutional quality such as rule of law, government integrity, and fiscal health rather than by a country's wealth of size.

## Files
- Economic_Freedom_Index_Analysis (1).pdf - full write-up including methodology, results, visualizations, and code appendix

## How to Run
The appendix contains the full Python code used for the analysis. The original workflow was run in Juptyer notebooks via Google Cloud Vertex AI Workbench, using  economic_freedom_index2019_data.csv dataset from Kaggle (Duncan, 2019).

## Methods
- Data cleaning: removed non-numeric identifiers, stripped currency formatting, dropped missing values (186 → 173 countries, 34 → 29 variables)
- Penalized regression: LASSO, Ridge, Elastic Net (5-fold cross-validation) to predict the 2019 Economic Freedom Score
- Classification: Decision Tree and SVM to predict income group (Low-Middle, Upper-Middle, High) from GDP per capita thresholds
- Dimensionality reduction: PCA for variance/feature reduction, K-Means clustering (elbow method + silhouette score) for natural groupings

## Results
- Ridge regression: R² = 0.999984, RMSE = 0.044 (best of the three regression models)
- Strongest predictors: Fiscal Health, Investment Freedom, Government Integrity, Property Rights
- Decision Tree: 100% classification accuracy (35 test countries); SVM: 80% accuracy
- PCA: 12 components retained 90% of variance; 16 components retained 95%
- K-Means: 3 clusters emerged matching emerging/developing/advanced economy groupings, with Government Integrity showing the largest gap between clusters

## Data Source
Duncan, L. (2019). The Economic Freedom Index [Dataset]. Kaggle. Compiled from The Heritage Foundation, World Bank, IMF, and Economist Intelligence Unit data.

## Author
Madison Schultz
