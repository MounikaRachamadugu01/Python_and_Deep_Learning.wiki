# Welcome to the Python_and_Deep_Learning DL ICP3 wiki by:

#### _Mounika Rachamadugu_

#### _Student ID: 16297401_

#### _Class ID: 37_

## Software Requirements:
  _**IDE**: Google Colab Python Data Science Handbook_

 _**Version Control**: Github_

## Overview of Lesson:  
Image Classification with CNN

## Task1:

Follow the instruction given in ICP doc and then report how the performance changed.(apply all at once)

## Implemenation:

* Importing required libraries keras, cifar10, numpy
* Read the cifar10 data
* Split the data into train and test
* Change into float type and dividing it by 255to normalize the data.
* Change the categorical data to numerical data.
* Initializing the deep learning sequential model.
* Adding below layers to the existing model
* Adding Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3
* Adding dropout layer 0.2
* Adding Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3
* Adding MaxPooling2D layer of pool size (2,2)
* Flatting the layer
* No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2
* No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2
* Adding a final layer of softmax to generate the predicted outputs.


## Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP4/Documentation/Images/i1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP4/Documentation/Images/i1save.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP4/Documentation/Images/o1.PNG]]

### Observation:

After adding the required layers given in the ICP, the accuracy have reduced to 48.34%. It is obvious that adding an extra layers with different feature maps, the complexity of the model increases reducing the accuracy.

## Task2:

Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

### Implemenation:

* Find predicated value using model.predict by passing the test image
* Find predict class using model,predict_classes to the same test image
* Loop through the above steps for the range of 4

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP4/Documentation/Images/io2.PNG]]

## Task3:

Visualize Loss and Accuracy using the history object

### Implemenation:

* Get the history object by passing the train and test object to model.fit()
* Take accuracy and value_accuracy and plotted the graph.
* For loss, take loss and loss values using the history object from given code to plot object.
* Plotted graph for both loss and accuracy

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP4/Documentation/Images/io3.PNG]]

## Bonus Task:

Program the question 2 using the saved model (.h5 model)

### Implemenation:

Save the model from the question 1
Get predicated value using model.predict by passing the test image
Get predict class using model,predict_classes to the same test image
Loop through the above steps for the range of 4


### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP4/Documentation/Images/iobonus.PNG]]

### [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP4/SourceCode)

### [Click here for ICP Video ](https://www.loom.com/share/4fbbe08f9c6a414584840beeae2ca5f1)