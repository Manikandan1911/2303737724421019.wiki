CREATE TABLE project ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMP ( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO project (project_id,project_name, start_date, end_date) VALUES (1,'Web devop', '2024-01-01', '2024-06-30'), (2,'Financial management', '2024-02-15', '2024-08-15');

INSERT INTO ab (emp_id,emp_name, job_title, project_id) VALUES (1,'Vishnu', 'Developer', 1), (2,'Thamem', 'Manager', 2);

SELECT * FROM project;

SELECT * FROM EMP;

OUTPUT:
![6](https://github.com/user-attachments/assets/51dfa8b0-9f84-401d-a041-e671ea282632)



EXPLANATION
A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.