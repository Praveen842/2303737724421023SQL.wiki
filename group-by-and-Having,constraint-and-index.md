SELECT 
    age, 
    COUNT(*) AS NumberOfStudents
FROM 
    students
GROUP BY 
    age
HAVING 
    COUNT(*) > 1;> 1;
![image](https://github.com/user-attachments/assets/e25a376b-7e29-4ff0-aa6f-1c565b69df49)

SELECT 
    total_marks, 
    COUNT(*) AS NumberOfStudents
FROM 
    students
GROUP BY 
    total_marks
HAVING 
    total_marks > 450;
![image](https://github.com/user-attachments/assets/55ce3515-ae0f-48a5-8049-9947f64ae1e8)

CREATE TABLE employee (
emp_id INT PRIMARY KEY AUTO_INCREMENT,
ename VARCHAR(30) NOT NULL,
job_desc VARCHAR(20) DEFAULT 'unassigned', 
salary INT,
pan VARCHAR(10) UNIQUE,
CHECK (salary>100000)); 

INSERT INTO employee(ename,salary) VALUES ('Ramya',1000000);
INSERT INTO employee(ename,salary) VALUES ('Riya',10000); 
SELECT * FROM employee;
![image](https://github.com/user-attachments/assets/eb980566-d8da-4c99-b337-5a9b265b8556)

CREATE TABLE branch (
branch_id INT PRIMARY KEY AUTO_INCREMENT,
br_name VARCHAR(30) NOT NULL,
addr VARCHAR(200) );

CREATE TABLE employee (
emp_id INT PRIMARY KEY,
ename VARCHAR(30),
job_desc VARCHAR(20),
salary INT,
branch_id INT,
CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));

CREATE INDEX idx_student_name ON students(name);
SELECT * FROM students WHERE name = 'Praveen';
![image](https://github.com/user-attachments/assets/1456de50-079f-4ce0-8831-5192c7ea7b67)

