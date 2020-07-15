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

### Implementation:

#### Corrections in the given source code :

* input_dim is not defined in the given source code which is same as number of columns of the X_train after performing train test split, i.e 2000.
* As there are three classes (pos, neg, unsup) in the target column(label) of dataset, the neurons in the output layer should be 3.
* Since the number of classes is three, the activation function in the output layer should be softmax as this works best for the multi class 
  classification.

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/1.PNG]]


### Task2:

Add embedding layer to the model, did you experience any improvement?

### Implementation:

Preparing the data for embedding layer, apply tokenization and calling the pads_sequence class.
Then, Applying Encoding to the target column using labelEncoder() and then split the data into train and test based on the data.
Then, adding embedded layer and apply flatten to get a compatible dense layer as the output of an embedding layer which is a two dimensional output.

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/2.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/bonus1.PNG]]


### Observation:

From the above graphs, it was observed that adding embedding layer to the model, there is a decrease in the performance (i.e increase in loss and decrease in accuracy).

### Task3:

Apply the codeon 20_newsgroup data set we worked in the previous classesfromsklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)

### Implementation:

Following the same procedure as done for the previous task, but here we are using 20newsgroup data and changing the output neurons to 20.

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/3.PNG]]

### Bonus Task1: 

Plot the loss and accuracy using history object 

### Implementation: 

Graphs been plotted in for the history objects in Task1 and Task2 itself.

### Bonus Task2:

Predict over one sample of data and check what will be the prediction for that.

### Code and Output:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/DL_ICP3/Documentation/Images/bonus2.PNG]]

### [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP3/SourceCode)

### [Click here for ICP Video ](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/tree/master/DL_ICP3/Documentation/Video)