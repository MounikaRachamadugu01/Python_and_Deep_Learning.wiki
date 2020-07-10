# Welcome to the Python_and_Deep_Learning DL ICP2 wiki by:

#### _Mounika Rachamadugu_

#### _Student ID: 16297401_

#### _Class ID: 37_

## Software Requirements:
  _**IDE**: Google Colab Python Data Science Handbook_

 _**Version Control**: Github_

## Overview of Lesson:  
   #### Basics of Keras

## Task1&2:

1. Using the history object in the source code, plot the loss and accuracy for both training data and validation data.
2. Plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image in the test data

### Implementation:

1.
Take loss and loss values using the history object from the given code to plot object.
Take accuracy and value_accuracy and plotted the graph.
Plotted graph for both loss and accuracy

2.
Took 50th index value of the test data to find out the predictions and Applied predict_classes on the 50th index value of test data then plotted graph on that value which is 6th value in the class.


### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/InputCode_Images/1%262.PNG]]

### Output:

##### Task1:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/Output_Images/1.PNG]]

##### Task2:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/Output_Images/2.PNG]]


## Task3:

We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

### Implementation:

Added two hidden layers and sigmoid activation.

### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/InputCode_Images/3.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/Output_Images/3.PNG]]

### Observation:
 
It was observed that loss has been very slightly increased and accuracy has been very slightly decreased.

## Task4:

Run the same code without scaling the images, how the accuracy changes?

### Implementation:

Removed the scaling values from the given source code

### Code:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/InputCode_Images/4.PNG]]

### Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP2/Documentation/Output_Images/4.PNG]]

### Observation: 

Without Scaling it was observed that loss has been increased and accuracy has been decreased.


### [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP2/Source%20Code)

### [Click here for ICP Video ](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP2/Documentation/Video)