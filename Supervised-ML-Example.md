# Implementation of a Simple Decision Tree ML Model

## Introduction

This documentation provides an example of implementing a supervised machine learning (ML) model using Python. My experience as a Product Manager in various companies has often highlighted a general lack of infrastructure to implement and support ML solutions. As a response, I've created this example to showcase my understanding and application of supervised ML concepts.

## Data

The dataset used in this example is contained within the 'music.csv' file. This dataset is a fabricated table that illustrates music preferences for men and women of different ages, consisting of 3 columns.

### Import the Data

To import the dataset, we use the pandas library in Python. Ensure you have the CSV file or an equivalent data format ready for use.

```python
import pandas as pd

data = pd.read_csv('music.csv')
```

### Clean the Data (Optional)

Data cleaning might be necessary to address issues like spaces, special characters, empty rows, or missing fields. In this example, the dataset was pre-prepared, eliminating the need for this step.

### Split the Data Into Training and Test Sets

It's a common practice to use 70-80% of the data for training and the remainder for testing. This can be achieved using the `train_test_split` function from the `sklearn.model_selection` module.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
```

### Select an Algorithm and Build Models

For this example, we chose the Decision Tree Classifier.

### Train the Model

The model is trained by feeding the training data into it through the `model.fit` method. The accuracy of the model will depend on the test size (20% in this case).

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier()
model.fit(X_train, y_train)
```

### Export the Model

To save the model for future use without the need to retrain, we use `joblib.dump`.

```python
from joblib import dump

dump(model, 'music_recommender.joblib')
```

### Import the Model

To use the saved model without retraining, we import it using `joblib.load`.

```python
from joblib import load

model = load('music_recommender.joblib')
```

## Visualisations

To better understand the decision process of the trained model, we generated a visualisation for the decision tree, exporting it as 'Music_Recommender.dot'.

```python
from sklearn.tree import export_graphviz

export_graphviz(model, out_file='Music_Recommender.dot', 
                feature_names=['age', 'gender'],
                class_names=sorted(y.unique()),
                label='all',
                rounded=True,
                filled=True)
```

This example is intended to serve as a foundational guide for those interested in supervised ML implementations. Through this project, I aim to demonstrate practical applications of machine learning theories and practices in a manner that's accessible to both technical and non-technical audiences.
