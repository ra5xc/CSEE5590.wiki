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

 The code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/Problem%201.py)
 
The simulation result of the code is shown below
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%201/problem1.png)

***


