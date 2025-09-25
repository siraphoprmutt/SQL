# SQL Playground (MySQL 8) — README

ชุดข้อมูล + โจทย์ SQL สำหรับฝึกทักษะตั้งแต่พื้นฐานจนถึงระดับกลาง/ขั้นสูง (JOIN, Subquery, CTE, Window Functions) ใช้กับ Docker + MySQL 8

## 🚀 Quick Start

1. รันฐานข้อมูล (จากตัวอย่างก่อนหน้า)

```bash
docker compose up -d
```

2. เข้า MySQL ด้วยผู้ใช้ทดสอบ

```bash
docker exec -it test-sql-db mysql -u testuser -p testdb
# ใส่รหัส: testpass
```

3. สร้างสคีมาพร้อมข้อมูลเริ่มต้น (คัดลอกบล็อก SQL ด้านล่างทั้งก้อนไปรันทีเดียว)

<details>
<summary><b>📦 สร้างตาราง & ใส่ข้อมูลตั้งต้น (คลิกเพื่อขยาย)</b></summary>

```sql
-- รีเซ็ต (รันเมื่ออยากเริ่มใหม่)
DROP TABLE IF EXISTS enrollments;
DROP TABLE IF EXISTS courses;
DROP TABLE IF EXISTS instructors;
DROP TABLE IF EXISTS departments;
DROP TABLE IF EXISTS students;

-- ตารางนักศึกษา
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  major VARCHAR(100),
  gpa DECIMAL(3,2),
  enrolled_at DATE DEFAULT (CURRENT_DATE)
);

-- ข้อมูลนักศึกษาเบื้องต้น (จากตัวอย่างเดิม)
INSERT INTO students (name, major, gpa) VALUES
('Somchai', 'Computer Science', 3.25),
('Suda', 'Information Technology', 3.50),
('Anan', 'Mathematics', 2.80),
('Nicha', 'Computer Science', 3.90);

-- ตารางภาควิชา
CREATE TABLE departments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  dept_name VARCHAR(100) UNIQUE NOT NULL,
  office VARCHAR(50)
);

INSERT INTO departments (dept_name, office) VALUES
('Computer Science', 'B-201'),
('Information Technology', 'C-105'),
('Mathematics', 'A-310'),
('Business Administration', 'D-120');

-- ตารางอาจารย์
CREATE TABLE instructors (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  dept_id INT,
  hire_date DATE,
  salary DECIMAL(10,2),
  FOREIGN KEY (dept_id) REFERENCES departments(id)
);

INSERT INTO instructors (name, dept_id, hire_date, salary) VALUES
('Dr. Kitti', 1, '2018-06-15', 85000),
('Dr. Mali', 2, '2020-01-10', 78000),
('Dr. Arun', 3, '2017-09-01', 92000),
('Dr. Fern', 1, '2022-03-20', 70000);

-- ตารางรายวิชา
CREATE TABLE courses (
  id INT AUTO_INCREMENT PRIMARY KEY,
  code VARCHAR(20) UNIQUE NOT NULL,
  title VARCHAR(200) NOT NULL,
  dept_id INT,
  credit INT DEFAULT 3,
  instructor_id INT,
  semester ENUM('1','2','Summer') DEFAULT '1',
  year INT DEFAULT YEAR(CURDATE()),
  FOREIGN KEY (dept_id) REFERENCES departments(id),
  FOREIGN KEY (instructor_id) REFERENCES instructors(id)
);

INSERT INTO courses (code, title, dept_id, credit, instructor_id, semester, year) VALUES
('CS101', 'Intro to Computer Science', 1, 3, 1, '1', 2025),
('CS201', 'Data Structures', 1, 3, 1, '2', 2025),
('IT110', 'Networking Basics', 2, 3, 2, '1', 2025),
('MA120', 'Calculus I', 3, 4, 3, '1', 2025),
('BA100', 'Principles of Management', 4, 3, NULL, 'Summer', 2025);

-- ตารางลงทะเบียน
CREATE TABLE enrollments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  course_id INT NOT NULL,
  grade CHAR(2), -- ตัวอย่าง: 'A','B+','B','C+','C','D','F', หรือ NULL ถ้ายังไม่จบ
  enrolled_on DATE DEFAULT (CURRENT_DATE),
  UNIQUE KEY uk_student_course (student_id, course_id),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (course_id) REFERENCES courses(id)
);

-- ใส่ข้อมูลการลงทะเบียน (สมมุติ)
-- Mapping ชื่อนักศึกษา -> id อาจต่างกันในเครื่องคุณ แต่โดยทั่วไปจะเป็น 1..4 ตามลำดับ insert
-- คุณสามารถดู id ได้ด้วย: SELECT * FROM students;
INSERT INTO enrollments (student_id, course_id, grade, enrolled_on) VALUES
(1, 1, 'B+', '2025-06-10'),  -- Somchai -> CS101
(1, 2, NULL, '2025-08-15'),  -- Somchai -> CS201 (ยังไม่จบ)
(2, 3, 'A', '2025-06-11'),   -- Suda -> IT110
(3, 4, 'B', '2025-06-12'),   -- Anan -> MA120
(4, 1, 'A', '2025-06-10'),   -- Nicha -> CS101
(4, 2, 'A', '2025-08-15');   -- Nicha -> CS201

-- ดัชนีแนะนำ เพื่อความเร็ว
CREATE INDEX idx_students_major ON students(major);
CREATE INDEX idx_courses_dept ON courses(dept_id);
CREATE INDEX idx_enrollments_student ON enrollments(student_id);
CREATE INDEX idx_enrollments_course ON enrollments(course_id);
```

</details>

---

## 🧪 โจทย์แบบ Step-by-Step

> เคล็ดลับ: พยายามเขียนคำตอบด้วยตนเองก่อนค่อยดู “แนวคิดเฉลย” ด้านล่าง (มีเฉลยย่อ)

### A) พื้นฐาน SELECT / WHERE / ORDER BY / LIMIT

1. แสดงรายชื่อนักศึกษาที่มี GPA ≥ 3.00 พร้อมเรียงจากมากไปน้อย (แสดง `name, gpa`)
2. แสดงนักศึกษาที่สาขา `Computer Science` หรือ `Information Technology`
3. แสดงนักศึกษาที่เพิ่งลงทะเบียนเรียนปีนี้ (`enrolled_at` เป็นปีปัจจุบัน)
4. แสดง 2 คนแรกที่มี GPA สูงสุด (แสดง `id, name, gpa`)

### B) Aggregate & Grouping

5. หาค่าเฉลี่ย GPA แยกตาม `major` (แสดง `major, avg_gpa`)
6. นับจำนวนนักศึกษาต่อสาขา เรียงจากมากไปน้อย
7. หาค่าสูงสุด/ต่ำสุดของเงินเดือนอาจารย์ (`instructors.salary`) และแสดงชื่ออาจารย์ผู้ได้รับค่าสูงสุดนั้น

### C) JOIN (INNER/LEFT)

8. แสดงรายวิชาพร้อมชื่อภาควิชา (JOIN `courses` ↔ `departments`)
9. แสดงรายวิชาพร้อมชื่ออาจารย์ผู้สอน (ถ้าไม่มีผู้สอนให้แสดงเป็น `NULL`) — ใช้ LEFT JOIN
10. แสดง `student name, course code, course title, grade` ของทุกการลงทะเบียน (JOIN 3 ตาราง)
11. หา “นักศึกษาที่ลง CS101 แต่ยังไม่มีเกรด” (grade เป็น NULL)

### D) Subquery & EXISTS

12. แสดงชื่อนักศึกษาที่เคยได้เกรด `A` อย่างน้อย 1 รายวิชา
13. แสดงรายวิชาที่ไม่มีนักศึกษาลงทะเบียนเลย
14. แสดงนักศึกษาที่ลงทะเบียนทุกวิชาของภาควิชา `Computer Science` (แนวคิด: division / set comparison)

### E) CTE (WITH) & Window Functions

> หมายเหตุ: MySQL 8 รองรับทั้ง CTE และ Window Functions

15. ใช้ CTE หา “ยอดลงทะเบียนต่อรายวิชา” แล้วเรียงจากมากไปน้อย
16. ใช้ `ROW_NUMBER()` จัดอันดับนักศึกษาตาม GPA (มาก→น้อย)
17. ใช้ `DENSE_RANK()` จัดอันดับรายวิชาตามจำนวนนักศึกษาที่ลง (เท่ากับได้อันดับเท่ากัน)
18. ใช้ `AVG()` แบบ Window เพื่อหา “GPA เฉลี่ยรวม” เทียบกับ GPA ของแต่ละคน (แสดง `name, gpa, overall_avg`)

### F) Dates / Strings / CASE

19. แสดงอาจารย์ที่บรรจุงานก่อนปี 2020
20. แสดงชื่อคอร์ส + ปี/เทอม ในรูปแบบ `CS101 (2025/1)`
21. แปลงเกรดใน `enrollments.grade` เป็นคะแนน (เช่น A=4, B+=3.5, B=3, C+=2.5, C=2, D=1, F=0, NULL=ยังไม่จบ) แล้วหาคะแนนเฉลี่ยรายบุคคล

### G) Bonus (Challenge)

22. “เกรดยอดเยี่ยม” ของแต่ละภาคการศึกษา: หา Top 1 GPA ต่อสาขา (กรณีข้อมูลไม่พอ อาจใช้ Top GPA ต่อ `major` จากตาราง students)
23. “รายวิชาฮิต” ของปี 2025: หา 2 อันดับแรกของวิชาที่มีคนลงมากที่สุด พร้อมจำนวนผู้ลง
24. “ภาระงานผู้สอน”: สรุปจำนวนวิชาที่รับผิดชอบต่ออาจารย์ และ % สัดส่วนเทียบกับทั้งหมดของปี 2025

---

## 💡 แนวคิดเฉลอย่อ (Hints)

> เฉลยนี้ให้แนวทางคำสั่ง ไม่ได้ล็อกตายตัว คุณอาจมีวิธีเขียนที่ต่างแต่ถูกต้อง

**A)**

1. `SELECT name,gpa FROM students WHERE gpa>=3.00 ORDER BY gpa DESC;`
2. `WHERE major IN ('Computer Science','Information Technology')`
3. `WHERE YEAR(enrolled_at)=YEAR(CURDATE())`
4. `ORDER BY gpa DESC LIMIT 2`

**B)**
5\) `SELECT major, AVG(gpa) AS avg_gpa FROM students GROUP BY major;`
6\) `SELECT major, COUNT(*) cnt FROM students GROUP BY major ORDER BY cnt DESC;`
7\) ใช้ `JOIN` หรือ `ORDER BY salary DESC LIMIT 1`

**C)**
8\) `SELECT c.code, c.title, d.dept_name FROM courses c JOIN departments d ON c.dept_id=d.id;`
9\) `LEFT JOIN instructors` ตาม `instructor_id`
10\) JOIN `students s` ↔ `enrollments e` ↔ `courses c`
11\) `WHERE c.code='CS101' AND e.grade IS NULL`

**D)**
12\) `WHERE EXISTS (SELECT 1 FROM enrollments e JOIN courses c ON e.course_id=c.id WHERE e.student_id=s.id AND e.grade='A')`
13\) `WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id=c.id)`
14\) แนวคิด “ทุกวิชาใน CS”: นับจำนวนวิชาใน CS และนับจำนวนที่นักศึกษาคนนั้นลงใน CS เท่ากัน

```sql
WITH cs_courses AS (
  SELECT id FROM courses WHERE dept_id = (SELECT id FROM departments WHERE dept_name='Computer Science')
),
enroll_cs AS (
  SELECT student_id, COUNT(*) cnt
  FROM enrollments
  WHERE course_id IN (SELECT id FROM cs_courses)
  GROUP BY student_id
),
cs_total AS (
  SELECT COUNT(*) cnt FROM cs_courses
)
SELECT s.id, s.name
FROM enroll_cs ec
JOIN cs_total t ON 1=1
JOIN students s ON s.id = ec.student_id
WHERE ec.cnt = t.cnt;
```

**E)**
15\)

```sql
WITH counts AS (
  SELECT course_id, COUNT(*) AS num_enroll
  FROM enrollments
  GROUP BY course_id
)
SELECT c.code, c.title, counts.num_enroll
FROM courses c
LEFT JOIN counts ON c.id = counts.course_id
ORDER BY counts.num_enroll DESC;
```

16.

```sql
SELECT
  id, name, gpa,
  ROW_NUMBER() OVER (ORDER BY gpa DESC) AS rn
FROM students;
```

17.

```sql
WITH counts AS (
  SELECT course_id, COUNT(*) AS num_enroll
  FROM enrollments
  GROUP BY course_id
)
SELECT
  c.code, c.title, counts.num_enroll,
  DENSE_RANK() OVER (ORDER BY counts.num_enroll DESC) AS rnk
FROM courses c
LEFT JOIN counts ON c.id = counts.course_id;
```

18.

```sql
SELECT
  name, gpa,
  AVG(gpa) OVER () AS overall_avg
FROM students;
```

**F)**
19\) `WHERE hire_date < '2020-01-01'`
20\) `SELECT CONCAT(code, ' (', year, '/', semester, ')') AS label FROM courses;`
21\)

```sql
SELECT
  s.id, s.name,
  AVG(
    CASE grade
      WHEN 'A'  THEN 4.0
      WHEN 'B+' THEN 3.5
      WHEN 'B'  THEN 3.0
      WHEN 'C+' THEN 2.5
      WHEN 'C'  THEN 2.0
      WHEN 'D'  THEN 1.0
      WHEN 'F'  THEN 0.0
      ELSE NULL  -- ยังไม่จบ ไม่นับ
    END
  ) AS avg_points
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.id
GROUP BY s.id, s.name;
```

**G)**
22\) ใช้ `ROW_NUMBER()` PARTITION BY `major`
23\) ใช้ CTE นับ enrollments ของปี 2025 แล้ว `ORDER BY ... LIMIT 2`
24\) นับรายวิชาต่ออาจารย์ และใช้ Window SUM() เพื่อคำนวณสัดส่วน

---

## 🔁 รีเซ็ตข้อมูลเร็ว ๆ

ถ้าอยากล้างข้อมูลและใส่ใหม่:

```sql
TRUNCATE enrollments;
TRUNCATE courses;
TRUNCATE instructors;
TRUNCATE departments;
TRUNCATE students;
```

> หรือใช้สคริปต์ “รีเซ็ต” ในบล็อกสร้างสคีมาด้านบน (DROP แล้ว CREATE ใหม่ทั้งหมด)

---

## 🧰 Tips

- ใช้ `EXPLAIN` เช็คแผนการรันถ้าคิวรีเริ่มซับซ้อน
- สร้าง Index เพิ่มในคอลัมน์ที่ JOIN/WHERE บ่อย ๆ (เช่น `enrollments.student_id`, `courses.dept_id`)
- ลองปรับใช้ `WITH ...` (CTE) เพื่อทำให้คิวรีอ่านง่ายขึ้นเมื่อมีหลายขั้นตอน
