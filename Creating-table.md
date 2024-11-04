
CREATE TABLE students ( id INT PRIMARY KEY, name VARCHAR(50), gpa DECIMAL(3, 2) );

INSERT INTO students (id, name, gpa) VALUES (1, 'Manikandan', 3.75), (2, 'hari', 3.60), (3, 'ezhil', 3.90), (4, 'Jana', 3.45), (5, 'guru', 3.80), (6, 'Deva', 3.50), (7, 'Gowtham, 3.95), (8, 'prasath', 3.70);

OUTPUT:
![2](https://github.com/user-attachments/assets/f8704afc-ab05-4f94-8a49-6c194fb43d5d)

EXPLANATION
CREATE TABLE: Creates a table named students with columns id, name, and gpa.
INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.
SELECT * FROM students: Retrieves and displays all records from the students table.