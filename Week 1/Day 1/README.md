# Week 1 — Day 1

## 📌 Overview

Day 1 focused on building a strong foundation in SQL.

Started by learning SQL basics through **W3Schools**, followed by watching the first two videos from the YouTube playlist below to reinforce the concepts before moving on to hands-on query practice.

**YouTube Playlist:**  
[SQL Playlist](https://youtube.com/playlist?list=PLrZbzHGc7iABQ60q4X5IJOYaBM-ULmrVe&si=DbIRRCKzWUF6j_3F)

All hands-on queries were written and tested using [db-fiddle.com](https://www.db-fiddle.com/) with a custom **Employee–Department–Project** schema provided by the trainer.

---

# 🗂 Schema Used

Three tables were created for all practice queries throughout the training.

---

## Employee Table

| Column | Type | Description |
|--------|------|-------------|
| emp_id | INT (PK) | Unique employee ID |
| name | VARCHAR(100) | Employee full name |
| age | INT | Employee age |
| salary | DECIMAL(10,2) | Monthly salary |
| department_id | INT (FK) | References Department table |
| hire_date | DATE | Employee joining date |

---

## Department Table

| Column | Type | Description |
|--------|------|-------------|
| department_id | INT (PK) | Unique department ID |
| name | VARCHAR(50) | Department name |

Examples:
- IT
- HR
- Finance
- Marketing

---

## Project Table

| Column | Type | Description |
|--------|------|-------------|
| project_id | INT (PK) | Unique project ID |
| name | VARCHAR(100) | Project name |
| department_id | INT (FK) | References Department table |

---

# 📚 Topics Covered

## 1. Basic Queries

Learned how to:
- Select all columns or specific columns
- Retrieve data from tables
- Filter rows using conditions

### Key Clauses
- `SELECT`
- `FROM`
- `WHERE`

---

## 2. String Matching Queries

Used the `LIKE` operator with wildcard characters to filter and search text-based data.

### Key Concepts
- `%` → Matches zero or more characters
- `_` → Matches exactly one character
- `LENGTH()` → Returns the number of characters in a string

---

## 3. Date Queries

Learned how to work with date-based conditions and extract specific parts from date values.

### Key Functions
- `YEAR()`
- `MONTH()`
- `DATE_SUB()`
- `CURDATE()`

---

## 4. Aggregate Queries

Used aggregate functions to compute summarized statistics across rows.

### Key Functions
- `SUM()`
- `AVG()`
- `MIN()`
- `MAX()`
- `COUNT()`

---

## 5. GROUP BY Queries

Learned how to group rows and apply aggregate functions independently to each group.

### Important Concept
Every non-aggregated column inside `SELECT` must also appear in `GROUP BY`.

---

## 6. HAVING Queries

Learned how to filter grouped data after aggregation.

### Important Difference
- `WHERE` filters rows before grouping
- `HAVING` filters groups after aggregation

---

# 🎯 Key Learnings

- Understood the difference between `WHERE` and `HAVING`
- Practiced pattern matching using `LIKE`, `%`, and `_`
- Learned date filtering using MySQL date functions
- Used aggregate functions for summarized analysis
- Applied `GROUP BY` for grouped statistics
- Used `ORDER BY ... DESC LIMIT 1` to retrieve top results efficiently

---

# 📖 Resources Used

| Resource | Purpose |
|----------|---------|
| [W3Schools SQL](https://www.w3schools.com/sql/) | Learning SQL concepts and syntax |
| [YouTube SQL Playlist](https://youtube.com/playlist?list=PLrZbzHGc7iABQ60q4X5IJOYaBM-ULmrVe&si=DbIRRCKzWUF6j_3F) | Video walkthroughs (first 2 videos completed) |
| [db-fiddle.com](https://www.db-fiddle.com/) | Hands-on SQL query practice |

---

# 📂 Files in This Folder

| File | Description |
|------|-------------|
| `Question.txt` | Contains all 30 SQL practice questions |
| `Solutions.sql` | Contains solutions for all 30 SQL queries |
| `README.md` | Summary and documentation for Day 1 |

---

# 🚀 Outcome

Successfully built a foundational understanding of SQL basics, filtering, grouping, aggregation, pattern matching, and date-based querying through both theory and hands-on practice.
