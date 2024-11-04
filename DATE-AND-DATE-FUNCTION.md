CREATE TABLE Studentattendance ( student_id INT PRIMARY KEY, student_name VARCHAR(100), attendance_date DATE DEFAULT CURRENT_DATE, status VARCHAR(10) ); INSERT INTO Studentattendance (student_id, student_name, status) VALUES (1, 'Manikandan', 'Present'); select * from Studentattendance;



EXPLANATION
1.DATE is used for date values (year, month, day). 2.The function used is CURRENT_DATE.