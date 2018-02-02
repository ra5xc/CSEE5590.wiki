Full report on Assignment 1 can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/rohita_assignment1.pdf)

## Problem 1
For any web application login, the user password need to be validated against database rules.
For My UMKC web application following are the criteria for valid password:

a) The password length should be in range 6-16 characters

b) Should have atleast one number

c) Should have atleast one special character in [$@!*]

d) Should have atleast one lowercase and atleast one uppercase character

Use loops to write a python program for the above scenario

### Approach
Since we need to perform multiple operations to check the validity of the password, we can create
function for each of them. The following functions needs to be created.

* Function to check if the input string has any integer (num_in_string)
* Function to check if the input string has atleast on lower and uppercase characters( lower_case, upper_case)
* Function to ask the user to input the password(input_user)
* Function to ask the user if he wants to continue (ask_count)
* Main function (main())
  
The main function will responsible for asking the user for the input password. Once the user inputs
the password, the main function would call other function to check for each of the validity criteria for
the password. If the password does not satisfy any of the criteria, it would display which all criteria
has not been satisfied and would ask the user if he wants to continue. If the user wants to continue,
user would be asked to input the password again and repeat the process. While loop has been used in the code to check for validity for each of the functions.

 The code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/Problem_1.py)
 
The simulation result of the code is shown below
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/problem1.png)

***

## Problem 2

Write a Python function that accepts a sentence of words from user and display the following:

a) Middle word

b) Longest word in the sentence

c) Reverse all the words in sentence

### Approach
For this problem we need to create 4 different functions.
* Function to get the middle word (middle_word)
*  Function to get the longest word (longest_word)
*  Function to reverse the word (reverse_word)
*  Main function (main)


The function middle_word will print the middle word of the sentence. First it would check the
length of the string, if it is 1 or 2 then it would print all of the string else it would check if the len of
the string is odd or even. If the length is even there will be 2 middle words. whereas if the length is
odd there would be one middle word.

The function longest_word would print the check length of each of the sub-string and store the
length and the sub-string inside an array and then sort it. So the last item would give us the longest
sub-string. The second loop in the function would check if we have more than one sub-string. If so it
would print out all the them.

The code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/Problem_2.py)
The simulation result of the code is shown below![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/problem2.png)

***
## Problem 3

Given a list of n number, write a Python program to find triplets in the list which gives the
sum of zero.

### Approach

Since we need to find triplets, so we will need to use three loops to iterate through the list of the
numbers. At the same time we need to make sure that the combination is not repeated. For this
problem a function triplets has been defined which would run the loops to find the combination of
triplets. The range for each of the loops vary as we don’t want the combinations to be repeated

The code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/Problem_3.py)
The simulation result of the code is shown below![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/problem3.png)

***

## Problem 4

Consider the following scenario. You have a list of students who are attending class "Python"
and another list of students who are attending class "Web Application".
Find the list of students who are attending both the classes. Also find the list of students who
are not common in both the classes. Print it.

### Approach
For this problem we need to create 3 function:
*  To calculate the common students in both the classes (common_students)
*  To calculate the uncommon students in both the classes (not_common_students)
*  Main (main)
To calculate the common students, we create two loops, one to iterate through list of students in python class and other for web application class. We take each item from python class and check if it is present in web application class. If present we store it in an array.

To calculate the uncommon students we create two loops, one to iterate through list of students in python class and other for web application class. We take each item from python class and check if it is present in web application class. If not present we store it in an array. The same iteration is done for web application class to check if the item in web application class is present in python class. If not than store it the same array where the items from python class which were not present in web application class were stored.

The total students list attending both the classes is calculated by adding the common students and
uncommon students.

The code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/Problem_4.py)
The simulation result of the code is shown below![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/problem4.png)

***

Full report on Assignment 1 can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/rohita_assignment1.pdf)