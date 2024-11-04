CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'Engineering'), (2, 'Marketing'), (3, 'HR'), (4, 'Finance'), (5, 'Marketing'), (6, 'Engineering'); select * from departments;



DISTINCT
SELECT DISTINCT dept_name FROM department;



ORDER BY
SELECT * FROM departments ORDER BY dept_name ASC;



EXPLANATION
DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.