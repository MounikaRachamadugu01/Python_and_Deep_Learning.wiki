# Welcome to the Python_and_Deep_Learning DL ICP6 wiki by:

#### _Mounika Rachamadugu_

#### _Student ID: 16297401_

#### _Class ID: 37_

## Software Requirements:
  _**IDE**: Google Colab Python Data Science Handbook_

 _**Version Control**: Github_

## Overview of Lesson:  
Types and Applications of Autoencoders

### Task 1&2:

1. Add one more hidden layer to autoencoder
2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

#### Implementation:

* Importing the required libraries. 
* Creating the encoding model. Adding one more hidden layer with relu activation.
* Creating the decoder model.
* Compiling the auto encoder model. 
* Creating train and test data and splitting it. 
* Fitting the autoencoder model and creating the history object with 5 epochs. Then using autoencoder to predict the data on test data.
* Plotting 10 images of original and reconstruction ones.


#### Code and Output:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/1.PNG]]
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/2.PNG]]

### Task 3:
Repeat the question 2 on the denoisening autoencoder

#### Implementation:

* Adding noise factor of 0.5 to the train and test data. 
* Creating the decoder model.
* Compiling the auto encoder model. 
* Creating train and test data and splitting it. 
* Fitting the autoencoder model and creating the history object with 5 epochs. Then using autoencoder to predict the data on test data.

#### Code and Output:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/5.PNG]]

### Task 4:
plot loss and accuracy using the history object

#### Implementation:

Plotting the loss and accuracy plots for both task 1 and 2 using the respective history object by passing the train and test object to model.fit(). 

* For plotting accuracy, taking accuracy and validation_accuracy values.. 
* For plotting loss, taking loss and validation_loss values.

#### Code and Output:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/3.PNG]]
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/7.PNG]]


### Bonus Task:
Visualize the compressed version of the input data in the middle layer

#### Implementation:
* Creating encoder images using test data with predict method. 
* Plotting the images for test data and encoded image data.

#### Code and Output:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/4.PNG]]
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP6/Documentation/Screenshots/6.PNG]]


### [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP6/SourceCode)
### [Click here for ICP Video ](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP6/Documentation/Video)