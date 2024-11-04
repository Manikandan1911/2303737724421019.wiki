CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'Engineering'), (2, 'Marketing'), (3, 'HR'), (4, 'Finance'), (5, 'Marketing'), (6, 'Engineering'); select * from departments;

![4](https://github.com/user-attachments/assets/38c29161-0297-4af2-a007-c2f95768a22b)


DISTINCT
SELECT DISTINCT dept_name FROM department;

![5](https://github.com/user-attachments/assets/fa970f99-7f45-459f-b4b2-511d0e33d9fa)


ORDER BY
SELECT * FROM departments ORDER BY dept_name ASC;

![4](https://github.com/user-attachments/assets/8d71153a-8122-4bc5-8d87-00ab1ed085b3)


EXPLANATION
DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.