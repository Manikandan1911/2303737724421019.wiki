CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT * FROM SalesData; 
![13](https://github.com/user-attachments/assets/fd68a619-fe8c-4118-afed-68b02fdb9684)


GROUP BY
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name;
![14](https://github.com/user-attachments/assets/7fb258b1-5d2b-40d1-b1ca-6e8832d52003)




HAVING
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Laptop', 1500.00, '2024-10-10'), (2, 'Laptop', 1400.00, '2024-10-12'), (3, 'Phone', 800.00, '2024-10-13'), (4, 'Phone', 750.00, '2024-10-15'), (5, 'Tablet', 300.00, '2024-10-15'); SELECT product_name, SUM(sale_amount) AS total_amount FROM SalesData GROUP BY product_name HAVING SUM(sale_amount) > 1000;
![15](https://github.com/user-attachments/assets/f9c5d8d3-50c5-4aed-b51e-98d69d247c9d)

