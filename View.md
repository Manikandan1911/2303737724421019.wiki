CREATE TABLE homes ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO homes (id, column1, column2, status) VALUES (1, 'manikandan', 'hosur', 'active'), (2, 'David', 'harur', 'inactive'), (3, 'hari', 'dharmapuri', 'active');

SELECT * FROM homes;
![20](https://github.com/user-attachments/assets/7d4aa865-4d1d-4822-b17c-190c37dbeda2)

VIEW
CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;
![21](https://github.com/user-attachments/assets/d1f0822c-6352-4142-af1c-1ba5eb303e2a)
EXPLANATION
A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.