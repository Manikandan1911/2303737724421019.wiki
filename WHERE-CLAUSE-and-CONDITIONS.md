CREATE TABLE

CREATE TABLE employess ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );

INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'Devi', 'Software Engineer', 70000.00), (2, 'Mani', 'Data Analyst', 65000.00), (3, 'Kavi', 'HR Manager', 60000.00), (4, 'Deva', 'Marketing Specialist', 55000.00), (5, 'Jeeva', 'Product Manager', 80000.00); select * from employess;

![22](https://github.com/user-attachments/assets/14e6d861-dc50-4757-a9b1-1237358f7844)
 
WHERE
SELECT * FROM employes WHERE salary > 70000;
![23](https://github.com/user-attachments/assets/705446ba-893f-40b3-aed2-0e49ce1aebbe)

AND
SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 65000;
![23](https://github.com/user-attachments/assets/7f134dcf-e73d-4537-9b16-3c96c9c92e26)

OR
SELECT * FROM employees WHERE jobdesp = 'Software Engineer' OR jobdesp = 'HR Manager';
![24](https://github.com/user-attachments/assets/80429a67-29a3-489c-825a-40d2c6f2bb65)

IN
SELECT * FROM employees WHERE name IN ('Devi','Mani');
![24](https://github.com/user-attachments/assets/9118a2ce-56a2-436a-814a-3464c45f0251)

NOT IN
SELECT * FROM employees WHERE jobdesp NOT IN ('software engineer','Data AnaLYST');

![24](https://github.com/user-attachments/assets/207de4ea-8f8f-4acc-b80a-d96f7c7f9fdb)

LIKE
SELECT * FROM employees WHERE name LIKE 'D%'M%';
![24](https://github.com/user-attachments/assets/2488a460-7b8d-4726-96d1-c1635b85d132)

UPDATE
UPDATE employes SET salary = 75000.00 WHERE name = 'Devi';
![22](https://github.com/user-attachments/assets/ce94d265-d6e2-40cc-9c55-7710b51ea7b0)

EXPLANATION
WHERE Clause: Retrieves employees with a salary greater than 70,000.

AND Clause: Retrieves employees who are Software Engineers and earn more than 65,000.

OR Clause: Retrieves employees who are either Data Analysts or HR Managers.

IN Clause: Retrieves employees whose names are Devi, Mani, or Dharshan.

NOT IN Clause: Retrieves employees whose job description is not Product Manager or HR Manager.

LIKE Clause: Retrieves employees whose names start with the letter 'D''M'.

** UPDATE Clause:** Updates the salary of the employee 'Devi' to 75,000


