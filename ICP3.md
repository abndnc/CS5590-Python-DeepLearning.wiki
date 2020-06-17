1. Create a class Employee and then do the following

Create a data member to count the number of Employees

Create a constructor to initialize name, family, salary, departmentCreate a function to average salary

Create a Fulltime Employee class and it should inherit the properties of Employee class

Create the instances of Fulltime Employee class and Employee class and call their member functions.

Implementation: The Employee class is created with total number of Employee and list of the salary as class attributes so I can access them later. Employees' information is stored as data attribute, which can be created by using __init__ . When an employee info is stored, the total gets incremented and the list updates with new value. With the help of class attributes, getAverage function has access to total number of employees to loop and get the total salary. Next, a sub class fullTimeEmployee is created inheriting its parent class, Employee. When a full time Employee info is stored, the function calls the __init__ from the parent. 

<a href="https://ibb.co/k9mSsLG"><img src="https://i.ibb.co/mXNcVnR/Screenshot-310.png" alt="Screenshot-310" border="0"></a>

<a href="https://ibb.co/Vjsr33w"><img src="https://i.ibb.co/1vkhbbz/Screenshot-311.png" alt="Screenshot-311" border="0"></a>