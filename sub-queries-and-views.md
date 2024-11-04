SELECT name 
FROM students 
WHERE registration_date > (SELECT AVG(registration_date) FROM students);

![image](https://github.com/user-attachments/assets/04fa153d-ae8f-46cd-8420-c45abe247b56)

SELECT name
FROM staff
WHERE salary > (SELECT AVG(salary) FROM staff);
![image](https://github.com/user-attachments/assets/92751ccd-c630-4e31-8483-3b959c44bf31)


CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    total_marks INT,
    registration_date DATE
);

INSERT INTO students (student_id, name, age, total_marks, registration_date) VALUES
(1, 'Praveen', 20, 510, '2023-01-15'),
(2, 'Anjali', 22, 490, '2023-02-20'),
(3, 'Rahul', 21, 400, '2023-03-25'),
(4, 'Meera', 23, 480, '2023-04-12'),
(5, 'Suresh', 19, 450, '2023-05-10');

CREATE VIEW HighScorers AS
SELECT student_id, name, total_marks
FROM students
WHERE total_marks >= 450;

SELECT * FROM HighScorers;

![image](https://github.com/user-attachments/assets/f27df9c4-79db-405b-9687-c3b69cdff48e)

CREATE VIEW RecentRegistrations AS
SELECT student_id, name, registration_date
FROM students
WHERE registration_date > '2023-01-01';
SELECT * FROM RecentRegistrations;

![image](https://github.com/user-attachments/assets/adc909b5-22d3-4a83-8c4f-f4e6dc223511)
