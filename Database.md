SELECT * FROM Employees WHERE Age > 30;

A JOIN clause is used to combine rows from two or more tables, based on a related column between them.

SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate FROM Orders INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;

(INNER) JOIN: Returns records that have matching values in both tables
LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table
RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table
FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table

Select all customers that starts with the letter "a":
 The percent sign % represents zero, one, or multiple characters
 The underscore sign _ represents one, single character
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';

SELECT COUNT(CustomerID), CountryFROM Customers GROUP BY Country ORDER BY COUNT(CustomerID) DESC;

SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;

The PRIMARY KEY constraint uniquely identifies each record in a table.

Primary keys must contain UNIQUE values, and cannot contain NULL values.

A FOREIGN KEY is a field (or collection of fields) in one table, that refers to the [PRIMARY KEY] in aanother table

3rd Highest salary
SELECT TOP 1 salary FROM (SELECT TOP 3 salary FROM Employee ORDER BY salary DESC) AS Comp ORDER BY salary ASC

2ndHighest
SELECT MAX(Salary) AS SecondHighestSalary FROM Employees WHERE Salary < (SELECT MAX(Salary) FROM Employees);
SELECT MAX(salary) FROM employee WHERE salary NOT IN (SELECT MAX(salary) FROM employee);

