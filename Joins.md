CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'Manikandan', 1), (2, 'Mayur', 2), (3, 'Nithish', NULL), (4, 'Deva', 1);

SELECT * FROM Employees; SELECT * FROM Departments;
![16](https://github.com/user-attachments/assets/6faa6a53-3585-4479-bd1e-e39da35959f0)
![17](https://github.com/user-attachments/assets/f31b6f04-730a-44b4-9410-49bd75599c72)



INNER JOIN
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;

![16](https://github.com/user-attachments/assets/17bb6e55-96df-4ed3-876a-0568f3d0ab76)


LEFT JOIN
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![17](https://github.com/user-attachments/assets/d156edbe-3927-4b30-b083-dda92a04dab6)


RIGHT JOIN
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![16](https://github.com/user-attachments/assets/ecbe3525-1306-4471-bee7-242ab00a6ef9)


EXPLANATION
INNER JOIN: Returns rows with matching values in both tables.
LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.
RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.
FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.