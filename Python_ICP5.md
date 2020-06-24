# Welcome to the Python_and_Deep_Learning ICP5 wiki by:

### Mounika Rachamadugu

### Student ID: 16297401

### Class ID: 37

## Software Requirements:
  **IDE**: _PyCharm_

  **Version Control**: _Github_

## Overview of Python Lesson 5:

Review Regression Techniques

### Task1: Delete all the outlierdata for the GarageArea field (for the given data set train.csv).

### Implementation:

Load the data and read the columns which are required for Garagearea and Saleprice fields.

Display the data size before outlining.

Using matplotlib library, implement the scatter plot for Garage Area and SalesPrice data before deleting the outliner data.

Using Z-score then modify the data by deleting outliners.

Display the data size before outlining.

Finally, plot the data for Garage Area and SalesPrice after deleting the outliners.


### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/InputCode_Images/plot_part1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/InputCode_Images/plot_part1.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/OutputImages/Plot_data.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/OutputImages/Plot_before.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/OutputImages/Plot_after.PNG]]


### Task2: Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.

### Implementation:

Load the data set given.

Then check the null value fields, find the null values and sum them.

Find the correlated features with the target class.

Drop the columns which are having less correlated with target class and store remaining data in new variable.

Split the data using train_test_split.

Create a classifier for linear model regression and train/fit the data to the classifier and predict the target value.

Using mean_squared_error property,find RMSE which is the measure of how close the data fits the regression line. 

Using r2_score method property, find the R2 Score which is the difference between the predicted values and actual values.


### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/InputCode_Images/mr_part1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/InputCode_Images/mr_part2.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/OutputImages/MR_1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP5/Documentation/OutputImages/MR_2.PNG]]

### [Click here for ICP5 Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/Python_ICP5/Source)

### [Click here for ICP5 Video ](https://www.loom.com/share/b865b3db5a874a18909d257c5cea58ae)
