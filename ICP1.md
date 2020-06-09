ICP1:

Question 1: State differences between Python 2 and Python 3 version

Answer: In Python 2, many older libraries are not compatible while many of today's developers are creating libraries strictly for use with Python 3. In Python 2, strings are stored as ASCII by default while text strings are Unicode in Python 3. In Python 2, calculation such as 5/2 will result to the nearest whole number while we expect an exact result in Python 3. In Python 2, we use a statement for printing but in Python 3, we use a function for printing.

Question 2:  Write a python program for the following:

–Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant          string and print it.

–Take two numbers from user and perform arithmetic operations on them.

Implementation: 

-I choose slicing method to do the task. After getting the input from user, there will be a counter to ensure that the removal happens twice. Then, the modified word is printed reversely with the help of index ::-1.

-After getting the numbers from the user, the two variables will be converted into integer since they are string in default. Then, I can perform arithmetic operation in print function.

Screenshot:

<a href="https://ibb.co/F8PjM6D"><img src="https://i.ibb.co/QY51R9K/Screenshot-276.png" alt="Screenshot-276" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>image uploader</a><br />

Question 3:  Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex

Implementation:

-After getting a sentence from user, I check if the string includes any words "python". Then, I use if-else statement to separate two different condition, either the sentence needs to be modified or not. If yes, the sentence is modified by using simple replace method.

Screenshot: 

<a href="https://ibb.co/ykwhLqw"><img src="https://i.ibb.co/vd7s2k7/Screenshot-275.png" alt="Screenshot-275" border="0"></a>