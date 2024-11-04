UPDATE student
SET total_marks = 500
WHERE name = 'Praveen';
select * from student;
![image](https://github.com/user-attachments/assets/1c8a9351-bc42-4fe0-ab93-23f4fed75b0a)

UPDATE student
SET total_marks = total_marks + 10;
select * from student;
![image](https://github.com/user-attachments/assets/16771f70-95fc-4fba-b7aa-706eb1c82218)

DELETE FROM student
WHERE total_marks < 450;
select * from student;
![image](https://github.com/user-attachments/assets/195cb6b2-cce3-4a66-8bcc-eb1c10a08114)

SELECT * FROM student
ORDER BY name ASC;
![image](https://github.com/user-attachments/assets/35d93c96-1861-4b62-9204-85ebf8c0f34b)

SELECT * FROM student
ORDER BY age ASC, total_marks DESC;
![image](https://github.com/user-attachments/assets/5baf455e-4aa8-489f-8ba1-20210df75116)

SELECT * FROM student
ORDER BY 
    CASE 
        WHEN total_marks > 450 THEN 1  
        WHEN total_marks BETWEEN 400 AND 450 THEN 2  
        ELSE 3  
    END,
    total_marks DESC; 

![image](https://github.com/user-attachments/assets/ec82fb2b-9861-4cfc-8ed4-e511eb834595)

