
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    registration_date DATE
);


CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(50),
    credits INT
);


CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);


INSERT INTO students (student_id, name, age, registration_date) VALUES
(1, 'Praveen', 20, '2023-01-15'),
(2, 'Anjali', 22, '2023-02-20'),
(3, 'Rahul', 21, '2023-03-25'),
(4, 'Meera', 23, '2023-04-12'),
(5, 'Suresh', 19, '2023-05-10');


INSERT INTO courses (course_id, course_name, credits) VALUES
(1, 'Mathematics', 3),
(2, 'Physics', 4),
(3, 'Chemistry', 3),
(4, 'Biology', 3),
(5, 'English Literature', 2);


INSERT INTO enrollments (enrollment_id, student_id, course_id) VALUES
(1, 1, 1), 
(2, 1, 2),  
(3, 2, 1), 
(4, 3, 3),  
(5, 4, 4),  
(6, 5, 5),  
(7, 2, 3);  

INNER JOIN
SELECT 
    s.name AS student_name, 
    c.course_name AS course_name 
FROM 
    students s
INNER JOIN 
    enrollments e ON s.student_id = e.student_id
INNER JOIN 
    courses c ON e.course_id = c.course_id;

![image](https://github.com/user-attachments/assets/40c51d33-d816-4f9c-949e-5c545f9e045e)


LEFT JOIN
SELECT 
    s.name AS student_name, 
    c.course_name AS course_name 
FROM 
    students s
LEFT JOIN 
    enrollments e ON s.student_id = e.student_id
LEFT JOIN 
    courses c ON e.course_id = c.course_id;
![image](https://github.com/user-attachments/assets/07b63b82-c27e-4a20-9dcb-2958d05e408c)

 RIGHT JOIN
SELECT 
    s.name AS student_name, 
    c.course_name AS course_name 
FROM 
    courses c
RIGHT JOIN 
    enrollments e ON c.course_id = e.course_id
RIGHT JOIN 
    students s ON e.student_id = s.student_id;

![image](https://github.com/user-attachments/assets/efc0bfa1-6933-496f-9a7a-66ad6a76abcf)


 FULL OUTER JOIN 
SELECT 
    s.name AS student_name, 
    c.course_name AS course_name 
FROM 
    students s
FULL OUTER JOIN 
    enrollments e ON s.student_id = e.student_id
FULL OUTER JOIN 
    courses c ON e.course_id = c.course_id;
![image](https://github.com/user-attachments/assets/a4c0e211-83c1-4886-8eab-b0f500e7dfc1)

SELECT name FROM Students
UNION
SELECT name FROM Employees;

SELECT name AS combined_name 
FROM students
UNION 
SELECT course_name AS combined_name 
FROM courses;
![image](https://github.com/user-attachments/assets/d3f65dc1-2821-4b2e-a418-5b6e8ba5da33)
