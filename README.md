\# Salary Prediction using Simple Linear Regression



A beginner-friendly machine learning project that predicts an employee's salary based on their years of experience using Python, Scikit-Learn, and Jupyter Lab.



\## 📊 Dataset

The project uses the \*\*Salary Data\*\* dataset from Kaggle. It consists of two columns:

\* `YearsExperience`: Independent variable (X)

\* `Salary`: Dependent target variable (y)



\## 🧮 Model Summary \& Math

The model calculates a straight line of best fit using the linear regression formula:

$$\\text{Salary} = \\beta\_0 + (\\beta\_1 \\times \\text{Years of Experience})$$



\* \*\*Line Intercept ($\\beta\_0$):\*\* Starting salary for 0 years of experience.

\* \*\*Slope/Coefficient ($\\beta\_1$):\*\* Expected annual pay increase per year of experience.



\## 📈 Performance Results

\* \*\*Mean Squared Error (MSE):\*\* 49,830,096.86

\* \*\*Root Mean Squared Error (RMSE):\*\* \~$7,059.04 \*(On average, predictions are off by roughly $7,059)\*



\## 🚀 How to Run the Code



1\. Clone this repository:

&#x20;  ```bash

&#x20;  git clone https://github.com/harshjangir3010/Salary-Prediction.git
&#x20;  ```

2\. Install the required dependencies:

&#x20;  ```bash

&#x20;  pip install pandas matplotlib scikit-learn jupyterlab

&#x20;  ```

3\. Launch Jupyter Lab in your terminal:

&#x20;  ```bash

&#x20;  jupyter lab

&#x20;  ```

4\. Open `notebook.ipynb` and run the cells!



