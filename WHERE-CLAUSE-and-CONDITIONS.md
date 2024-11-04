CREATE TABLE

CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );

INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'Dev', 'Software Engineer', 70000.00), (2, 'Mukesh', 'Data Analyst', 65000.00), (3, 'Kannan', 'HR Manager', 60000.00), (4, 'Dharshan', 'Marketing Specialist', 55000.00), (5, 'Jeeva', 'Product Manager', 80000.00); select * from employes;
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
