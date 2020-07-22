# Welcome to the Python_and_Deep_Learning DL ICP5 wiki by:

#### _Mounika Rachamadugu_

#### _Student ID: 16297401_

#### _Class ID: 37_

## Software Requirements:
  _**IDE**: Google Colab Python Data Science Handbook_

 _**Version Control**: Github_

## Overview of Lesson:  
Types in ANNs and Recurrent Neural Network.

## Task1:

Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

### Implementation:

* Reading the given file using pandas library. 
* Taking required columns from the data set. Convert the text data into lower case and replace the special characters in the text data.
* Applying tokenizer and also fit to text and text to sequence methods on the data. 
* Creating the sequential model. 
* Applying encoder and split it into test and train data. 
* Calling the model fit on the train data and calculating accuracy and loss.
* Also plotted accuracy and loss for the history object of this task as part of bonus task.

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/1.1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/1.2.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/1.3.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/1.4.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/1.5.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/1.6.PNG]]

## Task2:

Apply GridSearchCV on the source code provided in the class.

### Implementation: 

Applying the same steps as task 1 except the model used is KerasClassifier.
Using the grid search CV to find out the best hyper parameters to train the model. 
Creating the Grid Search Model and fitting the model on the train data. 
Finding the accuracy for the parameters.


### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/2.1.PNG]]

## Task3:

Apply the code on spamdata set availablein thesourcecode (text classification on the spam.csvdata set)

### Implementation: 

Applying the same procedure as in task1 except the data set used is spam data set to find the accuracy and loss.

#### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/3.1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/3.2.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/3.3.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/3.4.PNG]]


## Bonus Task:

Visualize Loss and Accuracy on the Tensorboard

### Implementation:

For the history object from task 3, Plotted graph for both loss and accuracy.

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP5/Screenshots/3.5.PNG]]

## [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP5/SourceCode)

## [Click here for ICP Video ](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP5/Video)


