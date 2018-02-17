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
