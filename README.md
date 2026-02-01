# Income Prediction using Census Data

## Project Overview
This project develops a machine learning model to predict whether an individual's annual income exceeds $50,000 based on demographic and employment-related features from census data. The model uses the Adult dataset from the UCI Machine Learning Repository, which contains information about adults such as age, education, occupation, and more.

The project demonstrates a complete machine learning pipeline from data acquisition to model evaluation, focusing on data preprocessing, feature engineering, and classification using support vector machines.

## Features
- Automated data fetching from UCI repository
- Exploratory data analysis with statistical summaries and visualizations
- Comprehensive data preprocessing including missing value imputation and feature scaling
- Categorical feature encoding using one-hot encoding
- Support vector machine classification with hyperparameter tuning
- Model performance evaluation with detailed metrics

## Tech Stack
- **Language**: Python
- **Libraries**:
  - pandas: Data manipulation and analysis
  - numpy: Numerical computing
  - matplotlib: Data visualization
  - scikit-learn: Machine learning algorithms and preprocessing
  - ucimlrepo: UCI dataset fetching

## Project Architecture / Workflow
The project follows a structured machine learning workflow:

1. **Data Acquisition**: Fetch the Adult dataset from UCI repository using the ucimlrepo library
2. **Data Exploration**: Examine dataset structure, feature distributions, and summary statistics
3. **Data Visualization**: Generate histograms for all features to understand data distributions
4. **Preprocessing Pipeline**:
   - Identify and handle missing values (represented as '?' in the dataset)
   - Create separate pipelines for numerical and categorical features
   - Numerical: Mean imputation and standard scaling
   - Categorical: Most frequent imputation and one-hot encoding
5. **Data Splitting**: Split preprocessed data into training (80%) and testing (20%) sets
6. **Label Preparation**: Clean and prepare binary target labels
7. **Model Training**: Train SVM classifier with polynomial kernel
8. **Hyperparameter Tuning**: Use grid search cross-validation to optimize SVM parameters
9. **Model Evaluation**: Generate classification report and confusion matrix

## Setup & Installation
### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook or JupyterLab for running the notebook

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Income-Prediction-using-Census-Data.git
   cd Income-Prediction-using-Census-Data
   ```

2. Install required packages:
   ```bash
   pip install pandas numpy matplotlib scikit-learn ucimlrepo
   ```

## Usage
1. Open the Jupyter notebook `A2-Harsh-Parmar.ipynb`
2. Run the cells in sequential order
3. The notebook will automatically fetch the dataset and execute the complete analysis pipeline
4. View the results including model performance metrics and visualizations

## Key Learnings / Concepts Demonstrated
- End-to-end machine learning pipeline implementation
- Handling real-world datasets with missing values and mixed data types
- Feature preprocessing techniques for numerical and categorical variables
- Support vector machine classification and hyperparameter optimization
- Model evaluation and interpretation of classification metrics
- Data visualization for exploratory data analysis

## Future Improvements
- Experiment with other classification algorithms (Random Forest, Gradient Boosting)
- Implement feature selection techniques to identify most important predictors
- Address class imbalance using techniques like SMOTE or weighted loss functions
- Deploy the model as a web service using Flask or FastAPI
- Add cross-validation for more robust performance estimation