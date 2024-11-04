CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'Manikandan', 1), (2, 'Mayur', 2), (3, 'Nithish', NULL), (4, 'Deva', 1);

SELECT * FROM Employees; SELECT * FROM Departments;



INNER JOIN
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;



LEFT JOIN
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;



RIGHT JOIN
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;



EXPLANATION
INNER JOIN: Returns rows with matching values in both tables.
LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.
RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.
FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.