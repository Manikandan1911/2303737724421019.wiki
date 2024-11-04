CREATE TABLE college ( student_id INT PRIMARY KEY, student_name VARCHAR(50), department VARCHAR(50), age INT, marks INT ); INSERT INTO college (student_id, student_name, department, age, marks) VALUES (1, 'Sundar', 'CS', 20, 85), (2, 'Vishnu', 'CS', 21, 92), (3, 'Saithu', 'ECE', 19, 76), (4, 'Kannan', 'ME', 22, 89), (5, 'Jai', 'CS', 20, 95);

select * from college;

image

AGGREGATE FUNCTION
COUNT
SELECT COUNT(*) AS student_count FROM college;

image

SUM
SELECT SUM(marks) AS total_marks FROM college;

image

AVG
SELECT AVG(marks) AS average_marks FROM college;

image

MAX AND MIN
SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;



STRING FUNCTIONS
UPPER
SELECT UPPER(student_name) AS name_upper FROM college;



CONCAT
SELECT student_name || ' - ' || department AS name_department FROM college;



EXPLANATION
COUNT(): Returns the total number of rows that match a condition.
SUM(): Calculates the total sum of a numeric column.
AVG(): Computes the average value of a numeric column.
MAX(): Finds the highest value in a column.
MIN(): Finds the lowest value in a column.
UPPER(): Converts a string to uppercase.
CONCAT(): Joins two or more strings into a single string (use || for SQLite).