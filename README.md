🏢 Company Employee Management System (SQL Project)

A beginner-friendly MySQL project designed to manage employees and departments efficiently.
This project covers database creation, relational table design, key constraints, CRUD operations, aggregate functions, and JOIN queries — simulating how real-world companies manage their workforce data. 💼

📌 Key Features

✅ Create and use a dedicated company database
✅ Build relational tables — Employee and Department
✅ Apply Primary & Foreign Key constraints for referential integrity
✅ Perform CRUD operations: Create, Read, Update, Delete
✅ Use Aggregate Functions — SUM(), AVG(), GROUP BY, HAVING
✅ Execute JOIN queries to combine employee & department data

🧱 Database Schema
📂 Department Table
Column	Type	Constraints
dept_id	INT	PRIMARY KEY
dept_name	VARCHAR(50)	NOT NULL, UNIQUE
👨‍💼 Employee Table
Column	Type	Constraints
emp_id	INT	PRIMARY KEY
name	VARCHAR(100)	NOT NULL
salary	DECIMAL(10,2)	CHECK (salary > 0)
doj	DATE	
dept_id	INT	FOREIGN KEY → Department(dept_id)



)
📊 Sample Queries
🔍 Basic SELECT
SELECT * FROM Department;

🔎 Filter & Sort
SELECT name, salary
FROM Employee
WHERE salary > 50000
ORDER BY salary DESC;

✏️ Update
UPDATE Employee
SET salary = 65000
WHERE emp_id = 104;

🗑️ Delete
DELETE FROM Employee
WHERE emp_id = 107;

📈 Aggregate
SELECT dept_id, SUM(salary) AS total_salary
FROM Employee
GROUP BY dept_id;

🤝 JOIN
SELECT e.emp_id, e.name AS employee_name, e.salary, d.dept_name AS department_name
FROM Employee e
JOIN Department d ON e.dept_id = d.dept_id;

⚙️ How to Run

Install MySQL on your system.

Open MySQL Workbench, CLI, or phpMyAdmin.

Run the provided SQL script step-by-step.

Test the tables using SELECT queries.

💡 Tip: You can modify the data or queries to practice more complex SQL operations.

📣 Contribution

Want to improve this project?
💬 Fork the repository, enhance it with new queries, or open an issue if you find any bugs!

Possible ideas for contributions:

Add new tables like Project or Manager

Create stored procedures or triggers

Include advanced queries for analytics

🌟 Don’t Forget To

⭐ Star the repository
🍴 Fork it
📢 Share it with friends & fellow developers
🔁 Practice daily to sharpen your SQL skills

📩 Connect With Me

🔗 LinkedIn: akal2005

💡 “Every great developer was once a beginner — keep coding, keep growing!” 🚀
