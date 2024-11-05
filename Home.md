1)CREATE TABLE employees (id INT PRIMARY KEY ,first_name VARCHAR(50) NOT NULL,last_name VARCHAR(50) NOT NULL,email VARCHAR(100) UNIQUE NOT NULL);
![image](https://github.com/user-attachments/assets/e508a1bd-57fc-4c97-8073-06c6e524e98e)
2)ALTER TABLE employees ADD phone_number VARCHAR(15);
![image](https://github.com/user-attachments/assets/c1588543-748f-41c9-96a9-624f4319d434)
3)ALTER TABLE employees DROP COLUMN phone_number;
![image](https://github.com/user-attachments/assets/7a0923a3-7a88-4b25-aed7-46d10e1e84aa)
4)ALTER TABLE employees RENAME COLUMN last_name TO surname;
![image](https://github.com/user-attachments/assets/f84918c8-c16f-4094-a09d-dcf9dcd838ca)
5)INSERT INTO employees (id,first_name, surname, email) VALUES (110,'Mahi', 'Balu', 'Mahi.Balu005@gmail.com');
![image](https://github.com/user-attachments/assets/b80120fb-1aa4-43eb-b3c8-305b4cace0d9)
6)INSERT INTO employees (id,first_name, surname, email) VALUES 
    (111,'Hari', 'Balu', 'Hari.Balu002@gmail.com'),
    (112,'Dhanu', 'Balu', 'Dhanu.Balu003@gmail.com'),
    (113,'Rani', 'Balu', 'Rani.Balu83@gmail.com');
![image](https://github.com/user-attachments/assets/95cfc315-4380-4623-bbb2-824acce44852)
7)SELECT * FROM employees;
![image](https://github.com/user-attachments/assets/d8da1cc8-5088-48f4-b576-6c45488d3df8)
8)SELECT first_name, email FROM employees;
![image](https://github.com/user-attachments/assets/8634f917-eaf7-4cb4-b280-731b5fb03030)
9)SELECT * FROM employees WHERE first_name = 'Mahi';
![image](https://github.com/user-attachments/assets/1d9b2e1b-161f-4880-8758-51ee1edb51e6)
10)SELECT * FROM employees ORDER BY first_name ASC;
![image](https://github.com/user-attachments/assets/1d9b2e1b-161f-4880-8758-51ee1edb51e6)
11)SELECT COUNT(*) AS total_employees FROM employees;
![image](https://github.com/user-attachments/assets/bb34d9dc-e3ef-4976-a910-f939ffd27b4b)
12)ALTER TABLE employees ADD salary DECIMAL(10, 2);
![image](https://github.com/user-attachments/assets/89f68b56-fab0-41b0-bd18-83c63e8490c0)
13)UPDATE employees SET salary = 60000.00 WHERE email = 'Mahi.Balu005@gmail.com';
UPDATE employees SET salary = 70000.00 WHERE email = 'Rani.Balu83@gmail.com';
UPDATE employees SET salary = 65000.00 WHERE email = 'Hari.Balu002@gmail.com';
UPDATE employees SET salary = 60000.00 WHERE email = 'Dhanu.Balu003@gmail.com';
![image](https://github.com/user-attachments/assets/5c0795e9-c0b3-4246-aaf4-e3d5e2e8f98f)
14)SELECT SUM(salary) AS total_salary FROM employees;
![image](https://github.com/user-attachments/assets/5da93efd-6135-4ab1-a252-dc41fb891160)
15)SELECT AVG(salary) AS average_salary FROM employees;
![image](https://github.com/user-attachments/assets/22e40f52-d7cc-4dd3-884d-e0e6976d9f45)
16)SELECT MAX(salary) AS highest_salary FROM employees;
![image](https://github.com/user-attachments/assets/3c6f3cbc-560e-4332-a760-365f1d9eabbd)
17)SELECT MIN(salary) AS lowest_salary FROM employees;
![image](https://github.com/user-attachments/assets/a230a21c-ef8c-4660-b8cf-bee4291c4c5f)
18)SELECT id,
       COUNT(*) AS total_employees,
       SUM(salary) AS total_salary,
       AVG(salary) AS average_salary,
       MAX(salary) AS highest_salary,
       MIN(salary) AS lowest_salary
FROM employees
GROUP BY id;
![image](https://github.com/user-attachments/assets/b6f15781-431f-4d31-bfe4-cebbfbe30021)
19)SELECT DISTINCT first_name 
FROM employees;
![image](https://github.com/user-attachments/assets/93afebb2-fa43-4e90-9856-30f0783a6a30)
20)SELECT DISTINCT first_name, surname 
FROM employees;
![image](https://github.com/user-attachments/assets/a813bad5-fb9c-4362-b06f-13e509e185d9)
21)SELECT * 
FROM employees 
ORDER BY first_name;
![image](https://github.com/user-attachments/assets/501bcf55-4859-438b-8040-8abd19864f64)
22)CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50) NOT NULL
);
![image](https://github.com/user-attachments/assets/20d9782d-3b93-4cdd-ac53-235d7e05259b)
23)INSERT INTO departments (department_id, department_name) VALUES (110, 'HR');
INSERT INTO departments (department_id, department_name) VALUES (111, 'IT');
INSERT INTO departments (department_id, department_name) VALUES (112, 'Sales');
INSERT INTO departments (department_id, department_name) VALUES (113, 'HR');
![image](https://github.com/user-attachments/assets/045048a3-1332-473a-9b28-286ffd4b32f1)
24)SELECT e.first_name, e.surname, d.department_name
FROM employees e
INNER JOIN departments d ON e.id = d.department_id;
![image](https://github.com/user-attachments/assets/9996a279-11b5-4955-8395-58db1ab9cb1c)
25)SELECT e.first_name, e.surname, d.department_name
FROM employees e
LEFT JOIN departments d ON e.id = d.department_id;
![image](https://github.com/user-attachments/assets/8bbc6a62-5e62-420e-b3f3-850531be323d)
26)SELECT e.first_name, e.surname, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.id = d.department_id;
![image](https://github.com/user-attachments/assets/376befc9-865b-4b7b-8115-2b1e7a2c3995)
27)SELECT e.first_name, d.department_name
FROM employees e
CROSS JOIN departments d;
![image](https://github.com/user-attachments/assets/f74247fb-cff8-48ff-84db-bb5a2efed2a4)
28)SELECT e1.first_name AS Employee, e2.first_name AS Manager
FROM employees e1
LEFT JOIN employees e2 ON e1.id = e2.id;
![image](https://github.com/user-attachments/assets/918a1fbb-61bd-43ed-bb22-df0122a68b31)
29)SELECT LENGTH(first_name) AS name_length
FROM employees;
![image](https://github.com/user-attachments/assets/b2cbe20c-d8b3-46a3-99ed-2f2e1e90de7c)
30)SELECT UPPER(first_name) AS upper_name
FROM employees;
![image](https://github.com/user-attachments/assets/ed6124fb-d8ed-447d-91c6-9ea88986cc14)
31)SELECT LOWER(surname) AS lower_name
FROM employees;
![image](https://github.com/user-attachments/assets/969e5372-94e4-496a-ae40-1f890727bffb)
32)SELECT TRIM(email) AS trimmed_email
FROM employees;
![image](https://github.com/user-attachments/assets/a9e4d97e-59e4-4e37-a868-6249f9661d76)
33)SELECT SUBSTRING(first_name, 1, 3) AS short_name
FROM employees;
![image](https://github.com/user-attachments/assets/6d767680-dd6e-46e3-bfa8-d350cbfd54ac)
34)SELECT REPLACE(email, 'gmail.com', 'domain.com') AS updated_email
FROM employees;
![image](https://github.com/user-attachments/assets/880e20f7-5a87-40f5-9020-a2b6c5ccc37b)
35)SELECT id,
       first_name,
       (SELECT COUNT(*) FROM departments WHERE Employees.id = Employees.id) AS order_count
FROM employees;
![image](https://github.com/user-attachments/assets/7e6074df-c8b4-4120-8e5c-6a97bf4cb67e)
36)SELECT * FROM employees
WHERE salary > 60000;
![image](https://github.com/user-attachments/assets/51ee2faa-6f18-4de4-9e2f-d32fe43f9236)
37)SELECT * FROM employees
WHERE id = 113 AND salary > 50000;
![image](https://github.com/user-attachments/assets/2bfb3770-7fa4-476f-a927-4d56c96dde82)
38)SELECT * FROM employees
WHERE salary BETWEEN 60000 AND 65000;
![image](https://github.com/user-attachments/assets/aa642647-3ee0-4571-b6dd-39112d67e692)
39)SELECT * FROM employees
WHERE id IN (111, 112, 3);
![image](https://github.com/user-attachments/assets/d01105d0-e92f-4e4b-a6c8-0c5269377a71)
40)SELECT * FROM employees
WHERE first_name LIKE '%i';  
![image](https://github.com/user-attachments/assets/c4429b95-1e0b-4e05-90e6-b5188b8a3f26)
41)CREATE VIEW sales_employees AS
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE department_id = 1;
![image](https://github.com/user-attachments/assets/35383039-0b2a-442a-95d5-2d52c85f4103)
42)SELECT * FROM sales_employees;
![image](https://github.com/user-attachments/assets/296da759-5c5a-4a94-b3da-4692be5973ae)



















