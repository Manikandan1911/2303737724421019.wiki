Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE employee ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO employee (emp_id,ename, job_desc, salary, pan) VALUES (1,'Anand', 'Manager', 120000, 'ABCDE1234F'), (2,'Akash', 'Developer', 150000, 'FGHIJ5678K'), (3,'manikandan', 'unassigned', 110000, 'KLMNO9876P');

SELECT * FROM employee;Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

Output:
![1](https://github.com/user-attachments/assets/287fc1e9-9e8a-4fd8-8f88-9abf3a12e993)

ERRORS:
CREATE TABLE employee ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO emp;oyee (emp_id,ename, job_desc, salary, pan) VALUES (1,'Anand', 'Manager', 120000, 'ABCDE1234F'), (2,'Akash', 'Developer', 150000, 'ABCDE1234F'), (3,'Manikandan', 'unassigned', 110000, 'KLMNO9876P');

SELECT * FROM em;
EXPLANATION
PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.
