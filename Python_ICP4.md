# Welcome to the Python_and_Deep_Learning ICP4 wiki by:

### Mounika Rachamadugu

### Student ID: 16297401

### Class ID: 37

## Software Requirements:
  **IDE**: _PyCharm_

  **Version Control**: _Github_

## Overview of Python Lesson 4:

To implement Classification algorithms, Scikit learn and Advanced concept related to machine learning algorithm like overfitting, underfitting, cross validation, evaluation for clustering methods

## Below are the tasks done as part of ICP4:

### Task 1: Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?

### Implementation:

Importing Pandas Library and  creating dataset for train data.

Replace the Sex column value of female to 1 and male to 0.

Finding the correlation between Survived and Sex columns and displaying the score.

Observation: The correlation score between the columns is 0.54 which gives high accuracy score and the feature needs to be kept.

### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP4/Documentation/InputCode_Images/correlation.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP4/Documentation/Output_Images/correlation.PNG]]


### Task 2: Implementing Naive Bayes method using scikit-learn library for the given dataset and evaluate the model.

### Implementation:

In this task, importing scikit learn library and created dataset from the given csv data file.

Creating x and y frames for the model.

Spliting the data into training and testing data for the model and using GaussianNB() object model to implement Naive Bayes algorithm.

Finding predictions using the data and accuracy score from the test data and predicted data.

Displaying classification report for the test and predicated data.

### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP4/Documentation/InputCode_Images/naivebayes.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP4/Documentation/Output_Images/naivebayes.PNG]]

### Task 3: Implementing linear SVM method using scikit-learn library for the given dataset and evaluate the model. With which algorithm you got better accuracy and why?

### Implementation:

In this task, importing scikit learn library and created dataset from the given csv data file.

Creating x and y frames for the model.

Splitting the data into training and testing data for the model and using linear SVC() object model to implement support vector linear machine algorithm.

Finding predictions using the data and accuracy score from the test data and predicted data.

Displaying classification report for the test and predicated data.

Observations: From task2 and task3 data, SVM linear method has a high accuracy score than Gaussian Naive Bayes method. So svm linear method has high accuracy and preferred for this data.

### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP4/Documentation/InputCode_Images/svm_linear.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP4/Documentation/Output_Images/svm_linear.PNG]]

## Below is the Source Code:

 [ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/Python_ICP4/Source)

## Below is the Video:
[Click here for the ICP Video](https://www.loom.com/share/17b152ff21f34c85933b2afeb87b3335)