# Note 05: Practical Case Study — Scholarship & Grant Eligibility SQL Systems [Murad Sir & Sobuz Sir]

> **Course:** CCE 223 — Database Systems | **Level:** 4th Semester (2-II)  
> **Topic Profile:** The Signature PSTU 7-Mark Real-World DDL & Complex Query Problem  
> **Exam Coverage:** Final 2020 (Q6[B]), Final 2022 (Q4[A]), Final 2024 (Q6[A]) — **100% Guaranteed Recurrence**

---

## 1. Anatomy of the Problem & Exam Strategy [Murad Sir & Sobuz Sir]

Across every single final examination at PSTU, the course teachers include an open-ended practical scenario where students must:
1. **Design a clean relational schema** from written business requirements (`CREATE TABLE` with constraints).
2. **Populate realistic sample test data** (`INSERT INTO`), including both valid candidates and boundary-violating edge cases.
3. **Formulate a multi-conditional SQL filter query** (`SELECT ... WHERE ...`).
4. **Display the precise expected output** and explain why each condition filters specific rows.

To achieve full 7/7 marks, the answer must follow this complete four-step template.

---

## 2. Solved University Final Exam Problems

---

### [Final Exam 2024, Q6[A]] — BCSA Cybersecurity Training Grant [Murad Sir]
> **Question:**  
> The Bangladesh Cyber Security Agency (BCSA) plans to offer a Cybersecurity Training Grant to university students. Selection is based on the following criteria:  
> i. Student must be from the CSE or ICT department.  
> ii. Student must have completed the course "Cryptography & Network Security".  
> iii. Student's CGPA > 3.60.  
> iv. Student should not have any academic misconduct record.  
> 
> a) Create the necessary table `CyberStudents`.  
> b) Insert sample data.  
> c) Write the SQL query to find eligible students.  
> d) Show Expected Output with explanation of each part of the query. **[7 Marks]**

**Complete Solution:**

#### a) Relational Schema Definition (`CREATE TABLE`):
```sql
CREATE TABLE CyberStudents (
    student_id       VARCHAR2(10) PRIMARY KEY,
    name             VARCHAR2(50) NOT NULL,
    department       VARCHAR2(10) NOT NULL,
    course_completed VARCHAR2(50) NOT NULL,
    cgpa             NUMBER(3, 2) NOT NULL,
    misconduct_count NUMBER(2) DEFAULT 0,
    CONSTRAINT chk_cgpa CHECK (cgpa BETWEEN 0.00 AND 4.00),
    CONSTRAINT chk_misconduct CHECK (misconduct_count >= 0)
);
```

#### b) Sample Data Insertion (`INSERT INTO`):
```sql
-- Eligible Candidate 1: Meets all criteria
INSERT INTO CyberStudents VALUES ('2302001', 'Sumaiya Akter', 'CSE', 'Cryptography & Network Security', 3.85, 0);

-- Eligible Candidate 2: Meets all criteria (ICT dept)
INSERT INTO CyberStudents VALUES ('2304015', 'Tanvir Ahmed', 'ICT', 'Cryptography & Network Security', 3.72, 0);

-- Rejected Candidate 3: CGPA too low (3.50 <= 3.60)
INSERT INTO CyberStudents VALUES ('2302030', 'Rakib Hasan', 'CSE', 'Cryptography & Network Security', 3.50, 0);

-- Rejected Candidate 4: Has misconduct record (misconduct_count = 1)
INSERT INTO CyberStudents VALUES ('2302045', 'Sadia Islam', 'CSE', 'Cryptography & Network Security', 3.90, 1);

-- Rejected Candidate 5: Ineligible department (EEE)
INSERT INTO CyberStudents VALUES ('2306012', 'Fahim Morshed', 'EEE', 'Cryptography & Network Security', 3.80, 0);

-- Rejected Candidate 6: Required course not completed
INSERT INTO CyberStudents VALUES ('2302088', 'Nafis Iqbal', 'CSE', 'Database Systems', 3.78, 0);

COMMIT;
```

#### c) SQL Query to Retrieve Eligible Candidates:
```sql
SELECT 
    student_id,
    name,
    department,
    cgpa,
    course_completed
FROM CyberStudents
WHERE department IN ('CSE', 'ICT')
  AND course_completed = 'Cryptography & Network Security'
  AND cgpa > 3.60
  AND misconduct_count = 0
ORDER BY cgpa DESC;
```

#### d) Expected Output Table & Explanation:

```
┌────────────┬────────────────┬────────────┬──────┬─────────────────────────────────┐
│ STUDENT_ID │ NAME           │ DEPARTMENT │ CGPA │ COURSE_COMPLETED                │
├────────────┼────────────────┼────────────┼──────┼─────────────────────────────────┤
│ 2302001    │ Sumaiya Akter  │ CSE        │ 3.85 │ Cryptography & Network Security │
│ 2304015    │ Tanvir Ahmed   │ ICT        │ 3.72 │ Cryptography & Network Security │
└────────────┴────────────────┴────────────┴──────┴─────────────────────────────────┘
```

**Step-by-Step Logical Explanation of Query Predicates:**
1. `department IN ('CSE', 'ICT')`: Satisfies Criterion (i) by eliminating students from non-target departments like EEE (`Fahim Morshed`).
2. `course_completed = 'Cryptography & Network Security'`: Satisfies Criterion (ii) by rejecting students who have not completed the requisite course (`Nafis Iqbal`).
3. `cgpa > 3.60`: Satisfies Criterion (iii) by strictly rejecting students with CGPA $\le 3.60$ (`Rakib Hasan`).
4. `misconduct_count = 0`: Satisfies Criterion (iv) by filtering out any student possessing an academic disciplinary violation, even if they have a top CGPA (`Sadia Islam` with 3.90).

---

### [Final Exam 2022, Q4[A]] — UGC Scholarship for PSTU CSE Faculty [Murad Sir]
> **Question:**  
> UGC wants to give scholarships to students based on the following criteria:  
> a. Student must be of CSE Faculty of PSTU (02 in the student ID means CSE Students).  
> b. Students must be female.  
> c. Student does not receive any other private scholarship such as Ankur scholarship.  
> d. Grade must be at least 3.75.  
> e. Student should not be punished for any awful activity.  
> 
> Create the necessary table yourself and write the necessary query. **[7 Marks]**

**Complete Solution:**

#### a) Schema DDL (`CREATE TABLE`):
```sql
CREATE TABLE UGCScholarshipCandidates (
    student_id          VARCHAR2(10) PRIMARY KEY,
    name                VARCHAR2(50) NOT NULL,
    gender              CHAR(1) CHECK (gender IN ('F', 'M')),
    gpa                 NUMBER(3, 2) CHECK (gpa BETWEEN 0.00 AND 4.00),
    other_scholarships  VARCHAR2(50),
    disciplinary_action VARCHAR2(3) CHECK (disciplinary_action IN ('YES', 'NO'))
);
```

#### b) Sample Data:
```sql
-- Eligible: PSTU CSE (3rd/4th digit '02'), Female, No private scholarship, GPA >= 3.75, No punishment
INSERT INTO UGCScholarshipCandidates VALUES ('2102005', 'Mousumi Paul', 'F', 3.88, 'NONE', 'NO');
INSERT INTO UGCScholarshipCandidates VALUES ('2102019', 'Nusrat Jahan', 'F', 3.75, 'NONE', 'NO');

-- Disqualified: Male student
INSERT INTO UGCScholarshipCandidates VALUES ('2102001', 'Arif Hossain', 'M', 3.95, 'NONE', 'NO');

-- Disqualified: Not CSE faculty (04 = ICT, not 02)
INSERT INTO UGCScholarshipCandidates VALUES ('2104010', 'Sabrina Yeasmin', 'F', 3.85, 'NONE', 'NO');

-- Disqualified: Receives Ankur scholarship
INSERT INTO UGCScholarshipCandidates VALUES ('2102033', 'Rina Parvin', 'F', 3.90, 'Ankur scholarship', 'NO');

-- Disqualified: Punished for awful activity
INSERT INTO UGCScholarshipCandidates VALUES ('2102040', 'Fatema Tuz Zohra', 'F', 3.80, 'NONE', 'YES');

COMMIT;
```

#### c) SQL Query:
```sql
SELECT 
    student_id,
    name,
    gpa,
    gender
FROM UGCScholarshipCandidates
WHERE SUBSTR(student_id, 3, 2) = '02'                -- Criterion (a): 02 in Student ID = CSE
  AND gender = 'F'                                    -- Criterion (b): Female
  AND (other_scholarships IS NULL 
       OR other_scholarships NOT LIKE '%Ankur%')     -- Criterion (c): No Ankur scholarship
  AND gpa >= 3.75                                     -- Criterion (d): GPA >= 3.75
  AND disciplinary_action = 'NO'                     -- Criterion (e): No punishment
ORDER BY gpa DESC;
```

#### d) Expected Output:
```
┌────────────┬──────────────┬──────┬────────┐
│ STUDENT_ID │ NAME         │ GPA  │ GENDER │
├────────────┼──────────────┼──────┼────────┤
│ 2102005    │ Mousumi Paul │ 3.88 │ F      │
│ 2102019    │ Nusrat Jahan │ 3.75 │ F      │
└────────────┴──────────────┴──────┴────────┘
```

---

### [Final Exam 2020, Q6[B]] — University Female Scholarship [Murad Sir]
> **Question:**  
> University wants to give scholarship to some students on the following criteria:  
> i. Students must be female.  
> ii. Student does not receive any other private scholarship like DBBL (Dutch-Bangla Bank Ltd.) scholarship.  
> iii. Grade must be at least 3.50.  
> iv. Student should not be punished for any awful activity.  
> Create the necessary table yourself and write the necessary query. **[7 Marks]**

**Complete Solution:**

#### a) Schema DDL (`CREATE TABLE`):
```sql
CREATE TABLE UniversityScholarship (
    student_id          VARCHAR2(10) PRIMARY KEY,
    name                VARCHAR2(50) NOT NULL,
    gender              CHAR(1) CHECK (gender IN ('F', 'M')),
    cgpa                NUMBER(3, 2) CHECK (cgpa BETWEEN 0.00 AND 4.00),
    private_scholarship VARCHAR2(50),
    punished            CHAR(1) CHECK (punished IN ('Y', 'N'))
);
```

#### b) Sample Data:
```sql
INSERT INTO UniversityScholarship VALUES ('1902002', 'Farhana Yasmin', 'F', 3.65, NULL, 'N');
INSERT INTO UniversityScholarship VALUES ('1902014', 'Tasnim Jara', 'F', 3.92, 'None', 'N');
INSERT INTO UniversityScholarship VALUES ('1902022', 'Jannatul Ferdous', 'F', 3.80, 'DBBL scholarship', 'N'); -- Disqualified (DBBL)
INSERT INTO UniversityScholarship VALUES ('1902035', 'Afsana Mimi', 'F', 3.45, NULL, 'N');                    -- Disqualified (CGPA < 3.50)
INSERT INTO UniversityScholarship VALUES ('1902009', 'Kazi Shamim', 'M', 3.85, NULL, 'N');                   -- Disqualified (Male)
INSERT INTO UniversityScholarship VALUES ('1902050', 'Meherun Nesa', 'F', 3.70, NULL, 'Y');                  -- Disqualified (Punished)
COMMIT;
```

#### c) SQL Query:
```sql
SELECT 
    student_id,
    name,
    cgpa
FROM UniversityScholarship
WHERE gender = 'F'
  AND (private_scholarship IS NULL 
       OR UPPER(private_scholarship) NOT LIKE '%DBBL%')
  AND cgpa >= 3.50
  AND punished = 'N'
ORDER BY cgpa DESC;
```

#### d) Expected Output:
```
┌────────────┬────────────────┬──────┐
│ STUDENT_ID │ NAME           │ CGPA │
├────────────┼────────────────┼──────┤
│ 1902014    │ Tasnim Jara    │ 3.92 │
│ 1902002    │ Farhana Yasmin │ 3.65 │
└────────────┴────────────────┴──────┘
```
