# Author
Name: Rohit Abhishek

# Objective
The objective is to get familiar with the concepts of dictionary, classes .etc basic python functionalities
by solving the lab assignment. For this assignment I have implemented dictionaries, lists, classes,
loops, numpy and other basic python function.

# Features
The features of the each problem is

 Problem 1: This program would display all the books based on the price range input by the user.
It would also check whether the input range is valid or not. I have added addition functionality
by giving user the option of either using an existing dictionary of prices and books or creating a
new one.

 Problem 2: This program would display the contact by name or number, edit contact by name
or exit. Additional functionality has been added to the program by giving user option of either
using an existing contact list or creating a new one. Also the program can check for duplicate
names and do a second level of authentication incase there are multiple contacts with the same
name.

 Problem 3: This program creates 7 classes for a conference management and has private data
member, shows class inheritance, multiple inheritance and class instance.

 Problem 4: This program randomly generates a vector of size 15. Then it returns the most
frequent item. Additional functionality has been added so that it returns multiple items.
In addition, flowcharts, algorithm, codes and output has been presented for a better understanding.

# Configuration
Each program was implement in PyCharm which was installed on MAC Os with 2.5 GHz Intel Core
i5 processor, 16 GB 1600 MHz DDR3 memory and storage of 500 GB.


# Input/Output and code implementation
This section presents the code implementation. Each block of the code has been explained and the
input/output has been shown.

## Problem 1
Consider a shop in UMKC with dictionary of all book items with their prices. Write a program
to find the books from the dictionary in the range given by user.

**Approach**

In this question, we need the user to enter the range of the price and display all the books whose prices
fall within the range. Since the question does not specify whether the books and the prices are already
stored or not, I am assuming both the scenarios. So, there will already be a stored dictionary. The
user would be given an option to either create a new dictionary or create a new one.

The full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/Question-1-rohit.py)


The function create_dictionary will be used to create new dictionary. It will ask how many
items the user wants in the dictionary and based on the values entered by the user, it would run a loop
to ask the user the item name and its price.

The function find_books will be used to find the books in the given range. It would ask the user
for a lower and higher price range. It would also verify that lower range is less than equal to the higher
range. In case, there is an error, it would as the user to enter the value again or exit. Once the range
has been given, it would check for the books in the price range by iterating the dictionary. The code
for the same is provided below.

Below is the Flowchart
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/q-1_flowchart.png)

Below is the output
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/output-q1.png)

## Problem 2
With any given number n, in any mobile , there is contact list. Create a list of contacts and then
prompt the user to do the following:

a)Display contact by name

b)Display contact by number

c)Edit contact by name

d)Exit

Based on the above scenario, write a single program to perform the above the operations.Each
time an operation is performed on the list, the contact list should be displayed

**Approach**

In this question we need to create a program which would a)display contact by name b) display contact
by number c)edit contact by name d)exit ; based on the option selected by the user. So for this we
need to create 9 functions. Fist the user would be asked if he wants to create a new contact list or use
an existing one. Then the user would be asked what does he want to do. Based on the option selected
by the user, the particular function would be simulated.

Full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/Question-2-rohit.py)

Function display_contact_name will be used to display the contact names.

Function display_contact_number would display the contact number along with the names.
This function would display contact numbers and names only for those contacts whose number exists.

Function edit_contact_by_name will edit the contact by name. First it would call the function
number_of_contacts_with_same_name to check how many contact are there with the same name. If
there are no contact with the name, it would output "Contact not found" and would ask if the user
wants to try again. Also if it sees there are more than one contact with the same name, it would ask
the user to enter either a mobile number or email address to go through second level of verification.
The it would call function edit_details_by_mobile_email to ask edit the contact using mobile number
or email. The code for the function is shown below

Function edit_details_by_mobile_email
This function will be called if there are more than one contact with the same name. The user would
be asked to enter either mobile number or email address. They do not need to specify whether it is
mobile or email. The function would automatically detect it. At the same time this function would
also check if the enter email is valid or not.

Function edit_details
This function would edit the details based on the name. So this function would be called only if unique
user is present. It would ask the user what details needs to be edited and base on the input it would
edit the details. This function would also check for the validity of the email address.

Function total_contacts_with_same_name
This function is used to see how many contacts are present with the same name.This function is used to check the validity of the input email address. It will make use of module validate_email to check the validity.

Function main
This is main function which would ask if the user wants to create a new contact list or use an existing
one. Then based on the user’s input, it would call different corresponding functions. This function
would also create a list of contact incase the user chooses to create one.


Function user_choice
This function would be used to ask the user their choice and then based on the choice, it would call
different corresponding functions.

The flowchart can be found below.
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/q-2_flowchart.png)

The output is shown below
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/output-q2.png)

## Problem 3
Write a python program to create any management system. The program should fulfill the following
requisite. Should have atleast five classes.

Should have _init_ constructor in all the classes

Should show inheritance atleast once

Should have one super call

Use of self is required

Use at least one private data member

Use multiple Inheritance atleast once

Create instances of all classes and show the relationship between them.

Your submission code should point out where all these things are present.

**Approach**
For this problem, I have created 7 classes:
 * Conference
*  Name
*  Authors
*  Registration
*  OrganizingCommittee
*  TechnicalProgrammeCommitte
*  Programme
All classes have _init_ constructors. Class Conference for the conference name.

The full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/Question-3-rohit.py)

Name Class for person’s first and last name.

Authors class will inherit from Name class and will be used for Author’s first name, last name and
track information.

Registration class will show multiple inheritance from Authors and Conference classes. It will also
have a data member to count the number of registrations. Here the registration number will be a
private data attribute.

OrganizingCommittee class will show multiple inheritance from Conference and Name classes. and
will be used organizing committee details and their role.

TechnicalProgrammeCommitte class will show multiple inheritance from Conference and Name
classes. and will be used tpc details and their tracks.

Programme class will show multiple inheritance from Conference and will be used for program
name and schedule.

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/class_inheritance.png)

Below is the output 
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/output-q3.png)

## Problem 4
Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a
program to find the most frequent item/value in the vector list.

**Approach**
In this program, we need to randomly generate random vector of size 15 and then print the value
whose frequency is the most. For this we need to create two functions. One function would generate
the random vector, and other would be use to find the frequency.

Full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/Question-4-rohit.py)

Function random_array will be used to generate random vector of size 15. The code is shown
below.

Function most_frequent_value will be used to find the most frequent value. The approach
would be to find the most frequent value by using the function np.bincount().argmax() . However this
won’t display if there are more than one most frequent items. So we need to create an array of unique
items and then check the frequency of each item in the vector list.

Below is the flowchart
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/q-4_flowchart.png)

Below is the output

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%202/output-q4.png)

# Deployment
For deployment of the code, the following process should be followed:
*  Install python on your system. It can be download from https://www.python.org/downloads/
*  Download the code from my git. (https://github.com/ra5xc/CSEE5590/tree/master/Assignment%202)
*  Import libraries validate_email, random, numpy, time
*  Execute the code using python
I would highly suggest to read the report before executing the code to better understand the
functionality of the codes. The report can be downloaded from my git as well.

# Limitation
* In problem 1 we are using dictionary, which uses hashing process, so it takes up lot of space if we
have lots of items. Using list of lists would have been better as we are iterating through items. Its
easier for a user to enter a bad hash function when the dictionary is large. The insert time is more.
The performance is limited when we have lot of items in the dictionary.

* In problem 2 we are using list of dictionaries, which again faces the issues as in problem 1. The
 performance, time complexity and memory would be limitation as the size increases.

* In problem 3 The use of Class completely depends on how many and what kind of scenarios/data
 needs to be processed. If we are processing highly related set of datas, then class maybe useful. If not,
 then it tends to make the program more complex and slower as compared to using functions. Classes
 are not recommended if they just have static method.

* In problem 4 Numpy has limitations over finding the most frequent items. If they are multiple
 items with same frequency, it would display only one. So we have to create multiple arrays to find
 multiple most frequent elements . For larger items, this poses a limitation. It would increase the
 complexity and as a result the processing time would be more.
