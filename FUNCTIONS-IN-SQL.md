CREATE TABLE college ( student_id INT PRIMARY KEY, student_name VARCHAR(50), department VARCHAR(50), age INT, marks INT ); INSERT INTO college (student_id, student_name, department, age, marks) VALUES (1, 'Manikandan', 'CS', 20, 85), (2, 'guru', 'CS', 21, 92), (3, 'ezhil', 'ECE', 19, 76), (4, 'hari', 'ME', 22, 89), (5, 'Jai', 'CS', 20, 95);

select * from college;
![7](https://github.com/user-attachments/assets/a5e02b9c-14ac-4e6a-9234-b14d7e8cf76d)



AGGREGATE FUNCTION
COUNT
SELECT COUNT(*) AS student_count FROM college;



SUM
SELECT SUM(marks) AS total_marks FROM college;



AVG
SELECT AVG(marks) AS average_marks FROM college;



MAX AND MIN
SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;



STRING FUNCTIONS
UPPER
SELECT UPPER(student_name) AS name_upper FROM college;

![11](https://github.com/user-attachments/assets/27f41a5f-0a2b-4957-9597-7979c94761c5)


CONCAT
SELECT student_name || ' - ' || department AS name_department FROM college;
![12](https://github.com/user-attachments/assets/153a4913-154a-4a11-969c-53dcb1002ecc)



EXPLANATION
COUNT(): Returns the total number of rows that match a condition.
SUM(): Calculates the total sum of a numeric column.
AVG(): Computes the average value of a numeric column.
MAX(): Finds the highest value in a column.
MIN(): Finds the lowest value in a column.
UPPER(): Converts a string to uppercase.
CONCAT(): Joins two or more strings into a single string (use || for SQLite).