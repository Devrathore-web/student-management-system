# student-management-system

      ## Create database##
	  
CREATE DATABASE student_management_system;


      ## Students table## 
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    gender VARCHAR(10),
    city VARCHAR(50)
);


  ## Courses Table ## 
Create table courses (
	course_id SERIAL PRIMARY KEY,
	course_name VARCHAR(100),
	duration INT
);



    ## Enrollments table## 
# Relation b/w students and courses


CREATE TABLE enrollments (
    enrollment_id SERIAL PRIMARY KEY,
    student_id INT,
    course_id INT,
    enrollment_date DATE,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);


     ## Marks table##
CREATE TABLE marks (
    mark_id SERIAL PRIMARY KEY,
    student_id INT,
    course_id INT,
    marks INT,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);


    ##Insert data##
INSERT INTO students (name, age, gender, city) VALUES
('Aman Singh', 20, 'Male', 'Delhi'),
('Rohit Sharma', 21, 'Male', 'Mumbai'),
('Vikas Kumar', 22, 'Male', 'Patna'),
('Ankit Verma', 23, 'Male', 'Lucknow'),
('Sandeep Yadav', 24, 'Male', 'Kanpur'),
('Manoj Gupta', 25, 'Male', 'Delhi'),
('Deepak Mishra', 21, 'Male', 'Varanasi'),
('Ajay Singh', 22, 'Male', 'Jaipur'),
('Nikhil Patel', 23, 'Male', 'Ahmedabad'),
('Rahul Das', 20, 'Male', 'Kolkata'),

('Neha Sharma', 21, 'Female', 'Delhi'),
('Pooja Verma', 22, 'Female', 'Mumbai'),
('Riya Singh', 23, 'Female', 'Lucknow'),
('Sneha Gupta', 24, 'Female', 'Kanpur'),
('Kavita Yadav', 25, 'Female', 'Patna'),
('Anjali Mishra', 21, 'Female', 'Varanasi'),
('Priya Patel', 22, 'Female', 'Ahmedabad'),
('Swati Das', 23, 'Female', 'Kolkata'),
('Komal Sharma', 24, 'Female', 'Jaipur'),
('Tanya Singh', 20, 'Female', 'Delhi'),

('Raj Kumar', 26, 'Male', 'Patna'),
('Sunil Yadav', 27, 'Male', 'Lucknow'),
('Pankaj Gupta', 28, 'Male', 'Kanpur'),
('Mukesh Sharma', 29, 'Male', 'Delhi'),
('Rakesh Verma', 30, 'Male', 'Jaipur'),
('Amit Patel', 24, 'Male', 'Ahmedabad'),
('Suresh Das', 25, 'Male', 'Kolkata'),
('Gaurav Singh', 23, 'Male', 'Delhi'),
('Tarun Kumar', 22, 'Male', 'Noida'),
('Nitin Mishra', 21, 'Male', 'Varanasi'),

('Meena Sharma', 22, 'Female', 'Delhi'),
('Rekha Yadav', 23, 'Female', 'Lucknow'),
('Sunita Gupta', 24, 'Female', 'Kanpur'),
('Poonam Verma', 25, 'Female', 'Jaipur'),
('Geeta Patel', 21, 'Female', 'Ahmedabad'),
('Seema Das', 22, 'Female', 'Kolkata'),
('Anu Singh', 23, 'Female', 'Delhi'),
('Preeti Sharma', 24, 'Female', 'Mumbai'),
('Rashmi Gupta', 25, 'Female', 'Patna'),
('Jyoti Verma', 26, 'Female', 'Lucknow'),

('Arun Kumar', 27, 'Male', 'Delhi'),
('Vinod Singh', 28, 'Male', 'Jaipur'),
('Dilip Yadav', 29, 'Male', 'Patna'),
('Kishan Patel', 30, 'Male', 'Ahmedabad'),
('Hari Sharma', 26, 'Male', 'Delhi'),
('Lokesh Verma', 25, 'Male', 'Kanpur'),
('Ravi Gupta', 24, 'Male', 'Lucknow'),
('Sanjay Mishra', 23, 'Male', 'Varanasi'),
('Mahesh Das', 22, 'Male', 'Kolkata'),
('Karan Singh', 21, 'Male', 'Delhi');


INSERT INTO courses (course_name, duration) VALUES
('SQL Basics', 3),
('Advanced SQL', 4),
('Python Programming', 6),
('Data Science', 12),
('Machine Learning', 10),
('Web Development', 8),
('Java Programming', 6),
('C++ Programming', 5),
('Excel for Data Analysis', 2),
('Power BI', 3),
('Tableau', 3),
('Data Structures', 7),
('Algorithms', 8),
('Cloud Computing', 6),
('Cyber Security', 9),
('AI Fundamentals', 10),
('Deep Learning', 12),
('Statistics', 6),
('Big Data', 11),
('Software Engineering', 8);


INSERT INTO enrollments (student_id, course_id, enrollment_date) VALUES
(1,1,'2024-01-01'), (1,2,'2024-01-05'),
(2,1,'2024-01-02'), (2,3,'2024-01-06'),
(3,2,'2024-01-03'), (3,4,'2024-01-07'),
(4,3,'2024-01-04'), (4,5,'2024-01-08'),
(5,1,'2024-01-05'), (5,6,'2024-01-09'),
(6,2,'2024-01-06'), (6,7,'2024-01-10'),
(7,3,'2024-01-07'), (7,8,'2024-01-11'),
(8,4,'2024-01-08'), (8,9,'2024-01-12'),
(9,5,'2024-01-09'), (9,10,'2024-01-13'),
(10,6,'2024-01-10'), (10,11,'2024-01-14'),

(11,7,'2024-01-11'), (11,12,'2024-01-15'),
(12,8,'2024-01-12'), (12,13,'2024-01-16'),
(13,9,'2024-01-13'), (13,14,'2024-01-17'),
(14,10,'2024-01-14'), (14,15,'2024-01-18'),
(15,11,'2024-01-15'), (15,16,'2024-01-19'),
(16,12,'2024-01-16'), (16,17,'2024-01-20'),
(17,13,'2024-01-17'), (17,18,'2024-01-21'),
(18,14,'2024-01-18'), (18,19,'2024-01-22'),
(19,15,'2024-01-19'), (19,20,'2024-01-23'),
(20,16,'2024-01-20'), (20,1,'2024-01-24'),

(21,2,'2024-01-21'), (21,3,'2024-01-25'),
(22,4,'2024-01-22'), (22,5,'2024-01-26'),
(23,6,'2024-01-23'), (23,7,'2024-01-27'),
(24,8,'2024-01-24'), (24,9,'2024-01-28'),
(25,10,'2024-01-25'), (25,11,'2024-01-29'),
(26,12,'2024-01-26'), (26,13,'2024-01-30'),
(27,14,'2024-01-27'), (27,15,'2024-01-31'),
(28,16,'2024-01-28'), (28,17,'2024-02-01'),
(29,18,'2024-01-29'), (29,19,'2024-02-02'),
(30,20,'2024-01-30'), (30,1,'2024-02-03'),

(31,2,'2024-02-01'), (31,3,'2024-02-04'),
(32,4,'2024-02-02'), (32,5,'2024-02-05'),
(33,6,'2024-02-03'), (33,7,'2024-02-06'),
(34,8,'2024-02-04'), (34,9,'2024-02-07'),
(35,10,'2024-02-05'), (35,11,'2024-02-08'),
(36,12,'2024-02-06'), (36,13,'2024-02-09'),
(37,14,'2024-02-07'), (37,15,'2024-02-10'),
(38,16,'2024-02-08'), (38,17,'2024-02-11'),
(39,18,'2024-02-09'), (39,19,'2024-02-12'),
(40,20,'2024-02-10'), (40,1,'2024-02-13'),

(41,2,'2024-02-11'), (41,3,'2024-02-14'),
(42,4,'2024-02-12'), (42,5,'2024-02-15'),
(43,6,'2024-02-13'), (43,7,'2024-02-16'),
(44,8,'2024-02-14'), (44,9,'2024-02-17'),
(45,10,'2024-02-15'), (45,11,'2024-02-18'),
(46,12,'2024-02-16'), (46,13,'2024-02-19'),
(47,14,'2024-02-17'), (47,15,'2024-02-20'),
(48,16,'2024-02-18'), (48,17,'2024-02-21'),
(49,18,'2024-02-19'), (49,19,'2024-02-22'),
(50,20,'2024-02-20'), (50,1,'2024-02-23');


INSERT INTO marks (student_id, course_id, marks) VALUES
(1,1,78),(1,2,85),
(2,1,67),(2,3,72),
(3,2,80),(3,4,76),
(4,3,90),(4,5,88),
(5,1,55),(5,6,60),
(6,2,70),(6,7,75),
(7,3,82),(7,8,79),
(8,4,65),(8,9,68),
(9,5,91),(9,10,89),
(10,6,73),(10,11,77),

(11,7,84),(11,12,81),
(12,8,66),(12,13,69),
(13,9,74),(13,14,78),
(14,10,88),(14,15,85),
(15,11,59),(15,16,62),
(16,12,71),(16,17,73),
(17,13,83),(17,18,80),
(18,14,64),(18,19,67),
(19,15,92),(19,20,90),
(20,16,76),(20,1,79),

(21,2,68),(21,3,72),
(22,4,85),(22,5,87),
(23,6,77),(23,7,75),
(24,8,69),(24,9,71),
(25,10,88),(25,11,86),
(26,12,73),(26,13,70),
(27,14,81),(27,15,83),
(28,16,66),(28,17,68),
(29,18,90),(29,19,92),
(30,20,78),(30,1,80),

(31,2,74),(31,3,76),
(32,4,89),(32,5,91),
(33,6,65),(33,7,67),
(34,8,72),(34,9,70),
(35,10,84),(35,11,82),
(36,12,68),(36,13,66),
(37,14,79),(37,15,77),
(38,16,60),(38,17,63),
(39,18,91),(39,19,93),
(40,20,75),(40,1,78),

(41,2,69),(41,3,71),
(42,4,86),(42,5,88),
(43,6,73),(43,7,74),
(44,8,62),(44,9,65),
(45,10,90),(45,11,89),
(46,12,67),(46,13,69),
(47,14,82),(47,15,84),
(48,16,58),(48,17,61),
(49,18,94),(49,19,95),
(50,20,76),(50,1,78);


      ##BASIC##
SELECT * FROM students;	  
SELECT * FROM courses;
SELECT * FROM enrollments;


        ##Filter##
SELECT * FROM students WHERE city = 'Kolkata';		

        ##JOIN##
SELECT s.name, c.course_name
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id;

        ##Aggregate##
SELECT student_id, AVG(marks) as avg_marks
FROM marks
GROUP BY student_id;

       ##Top students##
SELECT student_id, MAX(marks)
FROM marks
GROUP BY student_id;


------------ QUERY-----------------

--1. show all students name 
SELECT name FROM students;
--2. Data of Female students 
SELECT * FROM students WHERE gender = 'Female';
--3. Students whose age above 22 years 
SELECT * FROM students where age > 22;
--4. students belong to mumbai
SELECT * FROM students WHERE city = 'Mumbai';
--5. Courses duration above 6 
SELECT * FROM courses WHERE duration > 6;


-- 6. How many students are there in each city
SELECT city, COUNT(*) FROM students GROUP BY city;
--7. Average age of students 
SELECT AVG(age) FROM students;
--8. MAX aur MIN age
SELECT MAX(age), MIN(age) FROM students;
--9. Count of Female students
SELECT COUNT(*) FROM students WHERE gender = 'Female';
--10. Top 5 youngest students
SELECT * FROM students ORDER BY age ASC LIMIT 5;


  ------------- JOIN ----------------

  --11. Students + Course name
  SELECT s.name, c.course_name
  FROM students s
  JOIN enrollments e ON s.student_id = e.student_id
  JOIN courses c ON c.course_id = e.course_id;

  --12. How many courses each student is enrolled in
SELECT s.name, COUNT(e.course_id)
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
GROUP BY s.name;

--13.Students who are not enrolled in any course
SELECT name FROM students
WHERE student_id NOT IN (SELECT student_id FROM enrollments);

--13.students with average marks 
SELECT student_id, AVG(marks)
FROM marks
GROUP BY student_id;

--14.top scorer students
SELECT student_id, SUM(marks) as total
FROM marks
GROUP BY student_id
ORDER BY total DESC
LIMIT 1;

--15. students below 60 marks
SELECT * FROM marks WHERE marks < 60;

--16. Average marks of every course
SELECT c.course_id, c.course_name, AVG(m.marks) AS avg_marks
FROM marks m
JOIN courses c ON m.course_id = c.course_id
GROUP BY c.course_id, c.course_name
ORDER BY c.course_id ASC;

--17.Which course was taken by the most students?
SELECT c.course_name, COUNT(e.student_id) AS total_students
FROM courses c
JOIN enrollments e ON c.course_id = e.course_id
GROUP BY c.course_name
ORDER BY total_students DESC
LIMIT 1;

--18.Showing Student Name + Course Name + Marks Together
SELECT s.name, c.course_name, m.marks
FROM marks m
JOIN students s ON m.student_id = s.student_id
JOIN courses c ON m.course_id = c.course_id
ORDER BY m.marks DESC;
