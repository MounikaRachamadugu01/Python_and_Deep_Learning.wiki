# Welcome to Python and Deep Learning Course ICP2 wiki!!!

## Below are the tasks done as part of ICP2:

### Conversion of Weights in lbs to Kilograms

Step1: Creating lbs_list[] to read and store the weights from the terminal input. The lbs_list size is equal to the number of students. This number of students are read from the terminal input.

Step2: Defining a function lbsToKgs(). Creating another list kgs_list[] to store the converted Kgs weight from lbs weight.

Step3: Using a for loop, every element in lbs_list[] is stored in a i variable and converted into kilograms using kgs variable. 
kgs = round(i*0.454, 2). This round function is used to round the float result.
Each kgs variable is added to the kgs_list and the loop iterates till the end of lbs_list weights.

Step 4: Converted Kilogram weights are printed
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Source/Question1_Code.PNG]]
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Output/Output1.PNG]]

Returning every other char of a given string starting with first using a function named “string_alternative”

Step1: Taking the input string the user through the terminal 

Step2: From the main method, string_alternative method is called and input string is passed as a parameter to the main method. Using slicing concept, in string_alternative method, input[::2] statement is used to get alternate characters staring from the first character.

Step3: string_alternative method returns a value. This value is displayed as output from the main method.

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Source/Question2_Code.PNG]]
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Output/Output2.PNG]]

Finding the word count in a file for each line and then displaying the output. Finally storing the output back to the file.

Step1: A Text file is created in the project folder and Some data is written to it.
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Source/WordCount.txt]]
 
Step2: Creating a dictionary to store the words in the text file. Using a for loop ,the words in the file are splited and stored in a variable word and every word stored in it is verified with the words in the dictionary. If the word is already present in the dictionary, then variable value will be incremented and if the Word is not written in the dictionary,variable is set to 1. 

Step-3:All the word count will be written to a new output file.
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Output/output.txt]]

[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Source/Question3_Code.PNG]]
[[https://github.com/MounikaRachamadugu01/Python_and_Deep_Learning/blob/master/Python_ICP2/Output/Output3.PNG]]





