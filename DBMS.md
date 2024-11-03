
1.BASIC QUERIES
 Query 1: Retrieve all student names and their grades where the grade
SELECT student_id, name, grade 
FROM students 
WHERE grade IN ('A', 'B') 
ORDER BY name ASC;

 Query 2: Calculate the average salary of employees grouped by department
SELECT department, AVG(salary) AS avg_salary 
FROM employees 
GROUP BY department 
HAVING AVG(salary) > 50000;

2.Where Clause and Condiitions 

Example 1: Selecting employees with a salary greater than 60,000
SELECT emp_id, name, salary 
FROM employees 
WHERE salary > 60000;

Example 2: Retrieving students who are older than 20 and have a grade of
SELECT student_id, name, age, grade 
FROM students 
WHERE age > 20 AND grade = 'A';

3.Distinct, OrderBy 

Query 1: Using DISTINCT with a condition and ordering the results

SELECT DISTINCT department, location 
FROM employees 
WHERE salary > 50000 
ORDER BY department ASC, location DESC;

Query 2: Combining DISTINCT and ORDER BY with multiple columns

SELECT DISTINCT student_id, name, age 
FROM students 
WHERE grade IN ('A', 'B') 
ORDER BY age DESC, name ASC;

4.Date and Date Functions

Example 1: Formatting current date and extracting month. Query

SELECT CURRENT_DATE AS today, TO_CHAR(CURRENT_DATE, 'Month') AS month_name;

Example 2: Calculating the difference between two dates. Query:

SELECT DATEDIFF(CURRENT_DATE, '2024-01-01') AS days_since_new_year;

5. GROUP BY and HAVING

Example 1: Counting employees by department. Query:

SELECT department, COUNT(*) AS num_employees 
FROM employees 
GROUP BY department;

Example 2: Filtering departments with an average salary over 60,000. Query:

SELECT department, AVG(salary) AS avg_salary 
FROM employees 
GROUP BY department 
HAVING AVG(salary) > 60000;

6. Constraints - Foreign Key
Example 1: Creating a table with a FOREIGN KEY constraint. Query:
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

Example 2: Adding a foreign key constraint to an existing table.

ALTER TABLE payments 
ADD CONSTRAINT fk_customer_id 
FOREIGN KEY (customer_id) REFERENCES customers(customer_id);

7. Index

Example 1: Creating an index on the department column. 

CREATE INDEX idx_department ON employees(department);

Example 2: Creating a unique index on the email column.

CREATE UNIQUE INDEX idx_unique_email ON employees(email);
 
8. ON DELETE

Example 1: Creating a foreign key with ON DELETE CASCADE.

CREATE TABLE order_items (
    item_id INT PRIMARY KEY,
    order_id INT,
    product_name VARCHAR(100),
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
);

Example 2: Using ON DELETE SET NULL. Query:

CREATE TABLE order_details (
    detail_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE SET NULL
);

9. Joins

Example 1: Inner join between employees and departments

SELECT employees.name, departments.department_name 
FROM employees 
JOIN departments ON employees.department_id = departments.department_id;

Example 2: Left join to include all employees even if no department is assigned.

SELECT employees.name, departments.department_name 
FROM employees 
LEFT JOIN departments ON employees.department_id = departments.department_id;

10. Subqueries
Example 1: Employees with salary above the company average. Query:

SELECT name, salary 
FROM employees 
WHERE salary > (SELECT AVG(salary) FROM employees);

Example 2: Listing products not included in any orders. Query:

SELECT product_name 
FROM products 
WHERE product_id NOT IN (SELECT product_id FROM order_items);

11.EXISTS

Example 1: Checking for existing employees in a department. Query:

SELECT department_name 
FROM departments 
WHERE EXISTS (SELECT 1 FROM employees WHERE employees.department_id = departments.department_id);

Example 2: Displaying customers with active orders. 

SELECT customer_name 
FROM customers 
WHERE EXISTS (SELECT 1 FROM orders WHERE orders.customer_id = customers.customer_id);


12. ANY/ALL

Example 1: Employees with a salary greater than any in a salary list. 

SELECT name, salary 
FROM employees 
WHERE salary > ANY (SELECT salary FROM salaries);

Example 2: Finding employees with the highest salary in a department

SELECT name, salary 
FROM employees 
WHERE salary = ALL (SELECT MAX(salary) FROM employees GROUP BY department_id);

13. Views
Example 1: Creating a view for high-salary employees. 

CREATE VIEW high_salary_employees AS
SELECT name, department, salary 
FROM employees 
WHERE salary > 60000;

Example 2: View to show order details with customer info. 

CREATE VIEW order_summary AS
SELECT orders.order_id, customers.customer_name, orders.order_date 
FROM orders 
JOIN customers ON orders.customer_id = customers.customer_id;



