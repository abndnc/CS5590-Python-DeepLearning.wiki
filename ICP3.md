1. Create a class Employee and then do the following

Create a data member to count the number of Employees

Create a constructor to initialize name, family, salary, departmentCreate a function to average salary

Create a Fulltime Employee class and it should inherit the properties of Employee class

Create the instances of Fulltime Employee class and Employee class and call their member functions.

Implementation: The Employee class is created with total number of Employee and list of the salary as class attributes so I can access them later. Employees' information is stored as data attribute, which can be created by using __init__ . When an employee info is stored, the total gets incremented and the list updates with new value. With the help of class attributes, getAverage function has access to total number of employees to loop and get the total salary. Next, a sub class fullTimeEmployee is created inheriting its parent class, Employee. When a full time Employee info is stored, the function calls the __init__ from the parent. 

<a href="https://ibb.co/k9mSsLG"><img src="https://i.ibb.co/mXNcVnR/Screenshot-310.png" alt="Screenshot-310" border="0"></a>

<a href="https://ibb.co/Vjsr33w"><img src="https://i.ibb.co/1vkhbbz/Screenshot-311.png" alt="Screenshot-311" border="0"></a>

2. Web scraping
Write a simple program that parse a Wiki page mentioned below and follow the instructions: https://en.wikipedia.org/wiki/Deep_learning

Print out the title of the page

Find all the links in the page (‘a’ tag)

Iterate over each tag(above) then return the link using attribute "href" using get

Save all the links in the file

Implementation: Firstly, BeautifulSoup and Request are imported so that requesting a page to parse it is available. A link list is created and all the links are stored into it with the help of for loop. Then, a text file is opened and another for loop is used to write all of the result to the file.

<a href="https://ibb.co/Dk1st3Q"><img src="https://i.ibb.co/TRwpkzt/Screenshot-313.png" alt="Screenshot-313" border="0"></a>

<a href="https://ibb.co/VmgjtW8"><img src="https://i.ibb.co/gVSj3MC/Screenshot-312.png" alt="Screenshot-312" border="0"></a>

3. Numpy

Using NumPy create random vector of size 20 having only floatin the range 1-20. 

Then reshape the array to 4 by 5

Then replace the max in each row by 0(axis=1)(you can NOT implement it via for loop)

Implementation: Firstly, numpy is imported so that all of its methods are available to use. A random vector of size 20 with only float in the range of 1-20 is created by using random.uniform(low, high, size) as low and high are the range of the value and size is for the size of the desired vector. Then, the vector is reshaped into a 4:5 matrix by using reshape(size). Lastly, the matrix is modified with the maximum value of each row becomes zero. By calling a column list of max value in each row, the method where() can identify which index is needed to replace the value.

<a href="https://ibb.co/VSmWn9p"><img src="https://i.ibb.co/PhQZXjz/Screenshot-314.png" alt="Screenshot-314" border="0"></a>

<a href="https://ibb.co/M9SpMxX"><img src="https://i.ibb.co/1bQK8tS/Screenshot-315.png" alt="Screenshot-315" border="0"></a><br />