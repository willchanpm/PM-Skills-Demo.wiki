# Supervised ML Implementation Example

## Introduction

This example demonstrates how to implement a supervised machine learning (ML) solution using Python. My role as a Product Manager across various companies highlighted the often limited infrastructure available for implementing and supporting ML solutions. This motivated me to create this example to showcase my comprehension and application of supervised ML concepts.

## Data

The dataset used is contained within the 'delaney-solubility-with-descriptors.csv' file, featuring 5 columns. While the specific details of the data are not crucial for this example, it's worth noting the dataset originates from [here](https://www.kaggle.com/datasets/prashanthbairu/delaney-solubility-with-descriptors/) and is discussed in detail in [this paper](https://www.moreisdifferent.com/assets/DIY_drug_discovery/Delaney_paper.pdf).

This paper outlines a straightforward method for estimating the aqueous solubility (ESOL - Estimated SOLubility) of compounds directly from their structure. The model is derived from a dataset of 2874 measured solubilities using linear regression against nine molecular properties.

### Import the Data

To import the dataset, we utilise pandas in Python. Ensure you have the CSV file or an equivalent data format ready.

```python
import pandas as pd

data = pd.read_csv('delaney-solubility-with-descriptors.csv')
```

### Clean the Data (Optional)

Considerations for data cleaning include spaces, special characters, empty rows, and missing fields. In this case, the data was already prepared, negating the need for cleaning.

### Split the Data Into Training/Test Sets

A common practice is to use 70-80% of the data for training and the remainder for testing. This is achieved using `train_test_split` from sklearn.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
```

### Select an Algorithm and Build Models

For this example, we utilised Linear Regression and Random Forests.

### Train the Model

Training the model involves feeding the training data into the model via `model.fit`. The model's accuracy will depend on the size of the testing set.

```python
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor

linear_model = LinearRegression()
random_forest_model = RandomForestRegressor()

linear_model.fit(X_train, y_train)
random_forest_model.fit(X_train, y_train)
```

### Evaluate Model Performance

Evaluation involves comparing the Mean Squared Error and R2 for the training and testing sets across both models. Additionally, a performance comparison between the two models is presented.

### Visualisations

Visualisations include a trendline for the Linear Regression model and a depiction of a single tree from the Random Forest model.

```python
# Add your Python code for visualisations here
# This might include matplotlib or seaborn commands for plotting
```

This example serves as a practical guide for those interested in implementing supervised ML models, demonstrating the application of linear regression and random forests to a real-world dataset.
