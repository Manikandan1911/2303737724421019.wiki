CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 2) ); INSERT INTO home (id, name, city) VALUES (1, 'Manikandan', 'Chennai'), (2, 'Babu', 'porur'), (3, 'Nithish', 'harur');

INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 500), (2, 1, 1500), (3, 2, 200), (4, 3, 800);

ALL
SELECT name FROM home WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 100);
![18](https://github.com/user-attachments/assets/a1fbb608-b05b-4b0f-b196-3f0999e3c232)




ANY
SELECT name FROM home WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 1000);

![18](https://github.com/user-attachments/assets/896d7d68-babf-470c-917b-565ebfafc11c)


EXISTS
SELECT name FROM home WHERE EXISTS (SELECT 1 FROM orders WHERE home.id = orders.home_id);

![19](https://github.com/user-attachments/assets/ebcab478-3e3a-4e18-b552-70d1d03042c1)


EXPLANATION
ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.