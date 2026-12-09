-- PostgreSQL Internship - Joins

-- 1. INNER JOIN
-- Displays only matching student and enrollment records.

SELECT
    s.student_id,
    s.student_name,
    c.course_name,
    e.enrollment_date
FROM college.students s
INNER JOIN college.enrollments e
    ON s.student_id = e.student_id
INNER JOIN college.courses c
    ON e.course_id = c.course_id;


-- 2. LEFT JOIN
-- Displays all students, even if they have no enrollment.

SELECT
    s.student_id,
    s.student_name,
    e.enrollment_id,
    c.course_name
FROM college.students s
LEFT JOIN college.enrollments e
    ON s.student_id = e.student_id
LEFT JOIN college.courses c
    ON e.course_id = c.course_id;


-- 3. RIGHT JOIN
-- Displays all courses, even if no students enrolled.

SELECT
    c.course_id,
    c.course_name,
    s.student_name
FROM college.enrollments e
RIGHT JOIN college.courses c
    ON e.course_id = c.course_id
LEFT JOIN college.students s
    ON e.student_id = s.student_id;


-- 4. FULL OUTER JOIN
-- Displays all students and all enrollment records.

SELECT
    s.student_id,
    s.student_name,
    e.enrollment_id,
    e.course_id,
    e.enrollment_date
FROM college.students s
FULL OUTER JOIN college.enrollments e
    ON s.student_id = e.student_id;



