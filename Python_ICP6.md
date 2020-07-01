# Welcome to the Python_and_Deep_Learning ICP6 wiki by:

#### _Mounika Rachamadugu_

#### _Student ID: 16297401_

#### _Class ID: 37_

## Software Requirements:
  _**IDE**: PyCharm_

 _**Version Control**: Github_

## Overview of Python Lesson 6:  
   #### Clustering using K-Means and Dimension Reduction using PCA.

## Task Implementation:

### 1. Loading the data set using pandas library. Remove null values for each data set and replace with the mean value. 

#### Code: 
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/2.PNG]]

#### Output:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/1.PNG]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/2.PNG]]

### 2. Using elbow method, find the number of clusters in k-means algorithm and find Silhoutte score

#### Code: 

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/3.PNG]]

#### Output:

##### Find the Actual score for silhoutte score in the below image:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/3.PNG]]

##### Plot: Here we find the optimum value for number of clusters is 3. So k in k-means is determined as 3.
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/elbow_plot.PNG]]

### 3. Apply Scaling for the data and Calculate the Silhoutte Score

#### Code:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/4.PNG]]

#### Output:

##### Find the Score after scaling for silhoutte score in the below image:

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/3.PNG]]

### 4. Apply PCA on the actual data set and scaled data 

#### Code:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/5.PNG]]

## Bonus Task:

### 5. Apply K-Means algorithm on PCA and K-Means, Apply K-Means algorithm using Scaling, PCA and K-Means.

#### Code: 
 
##### Find Code for PCA and K-Means in the below image:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/5.PNG]]

##### Find Code for Scaling, PCA and K-Means in the below image:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/InputCode_Images/6.PNG]]

#### Output: 
##### Find the Score after PCA and K-Means, Score after Scaling, PCA and K-Means for silhoutte score in the below image:
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/3.PNG]]

### Visualizations for the bonus questions:

#### Plot for PCA and K-Means

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/pcakmeans_plot.PNG]]

#### Plot for Scaling, PCA and K-Means

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Documentation/Output_Images/scalingpcakmeans_plot.PNG]]

### Conclusion:

#### For the given dataset, Silhoutte score with PCA and K-Means is higher than the Silhoutte score after scaling and Silhoutte score with Scaling, PCA and K-Means.


## [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP6/Source/KMeans.py)

## [Click here for ICP Video ](https://www.loom.com/share/5c887f7ca74f42cbbbfcdfc365173e97)