1)CREATE TABLE employees (id INT PRIMARY KEY ,first_name VARCHAR(50) NOT NULL,last_name VARCHAR(50) NOT NULL,email VARCHAR(100) UNIQUE NOT NULL);
![image](https://github.com/user-attachments/assets/e508a1bd-57fc-4c97-8073-06c6e524e98e)
2)ALTER TABLE employees ADD phone_number VARCHAR(15);
![image](https://github.com/user-attachments/assets/c1588543-748f-41c9-96a9-624f4319d434)
3)ALTER TABLE employees DROP COLUMN phone_number;
![image](https://github.com/user-attachments/assets/7a0923a3-7a88-4b25-aed7-46d10e1e84aa)
4)ALTER TABLE employees RENAME COLUMN last_name TO surname;
![image](https://github.com/user-attachments/assets/f84918c8-c16f-4094-a09d-dcf9dcd838ca)
5)