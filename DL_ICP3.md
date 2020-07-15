# Welcome to the Python_and_Deep_Learning DL ICP3 wiki by:

#### _Mounika Rachamadugu_

#### _Student ID: 16297401_

#### _Class ID: 37_

## Software Requirements:
  _**IDE**: Google Colab Python Data Science Handbook_

 _**Version Control**: Github_

## Overview of Lesson:  
Neural Networks

### Task1:
In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run


### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/1.PNG]]

### Observation:

#### Corrections in the given source code :

* input_dim is not defined in the given source code which is same as number of columns of the X_train after performing train test split, i.e 2000.
* As there are three classes (pos, neg, unsup) in the target column(label) of dataset, the neurons in the output layer should be 3.
* Since the number of classes is three, the activation function in the output layer should be softmax as this works best for the multi class 
  classification.

### Task2:

Add embedding layer to the model, did you experience any improvement?

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/2.PNG]]

### Observation:
Add embedding layer to the model, found decrease in the accuracy.

### Task3:

Apply the codeon 20_newsgroup data set we worked in the previous classesfromsklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)


### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/3.PNG]]

### Bonus Task1:

Plot the loss and accuracy using history object

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/bonus1.PNG]]

### Bonus Task2:

Predict over one sample of data and check what will be the prediction for that

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/bonus2.PNG]]

### [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP3/SourceCode)

### [Click here for ICP Video ](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP3/Documentation/Video)