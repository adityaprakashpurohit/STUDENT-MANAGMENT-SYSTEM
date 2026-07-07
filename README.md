# 🎓 Student Management System using Python & MySQL

A simple Student Management System developed using **Python** and **MySQL**. This project allows users to store, manage, and search student records through a command-line interface.

## 📋 Features

### ➕ Add Student Records
- Student Roll Number
- Student Name
- Year of Birth
- Attendance Status (P/A)

### 🔍 Search Student Records
Search students by:
- Roll Number
- Name
- Birth Year
- Present Students
- Absent Students

### 💾 Database Management
- Automatically creates database if it does not exist.
- Automatically creates required table.
- Stores all student information in MySQL database.

---

## 🛠️ Technologies Used

- Python 3
- MySQL
- mysql-connector-python

---

## 📂 Project Structure

```
Student-Management-System/
│
├── mysql1.py
├── README.md
```

---

## ⚙️ Requirements

### Install Python

Download Python from:

https://www.python.org/downloads/

### Install MySQL

Download MySQL Server from:

https://dev.mysql.com/downloads/

### Install MySQL Connector

```bash
pip install mysql-connector-python
```

---

## 🗄️ Database Configuration

Update the MySQL credentials inside the Python file:

```python
mydb = mysql.connector.connect(
    host="localhost",
    user="root",
    passwd="your_password"
)
```

---

## 🚀 How to Run

Clone the repository:

```bash
git clone https://github.com/yourusername/student-management-system.git
```

Navigate to the project folder:

```bash
cd student-management-system
```

Run the application:

```bash
python mysql1.py
```

---

## 📸 Sample Menu

```text
====================================
 press [1] for entry of new student
 press [2] for searching student
====================================
```

### Search Menu

```text
[1] Search by Roll Number
[2] Search by Name
[3] Search by Birth Year
[4] Search Present Students
[5] Search Absent Students
[6] Main Menu
```

---

## 📊 Database Schema

### Database

```sql
student_db1
```

### Table

```sql
student_tb
```

| Column | Type |
|----------|----------|
| sroll | VARCHAR(30) |
| sname | VARCHAR(30) |
| sdob | VARCHAR(30) |
| satt | VARCHAR(30) |

---

## 🎯 Learning Objectives

This project demonstrates:

- Python Functions
- Loops and Conditional Statements
- MySQL Database Connectivity
- CRUD Operations
- Database Queries
- Menu-Driven Programming

---

## 🔮 Future Enhancements

- Update Student Records
- Delete Student Records
- Student Marks Management
- GUI using Tkinter
- Login Authentication
- Export Data to CSV/Excel
- Attendance Reports

---

## 👨‍💻 Author

**Aditya Prakash Purohit**

📧 Email: adityaprakashpurohit@gmail.com

🌐 GitHub: https://github.com/your-github-username

---

## ⭐ Support

If you found this project useful:

- Star ⭐ the repository
- Fork 🍴 the repository
- Share 🚀 with others

---

Made with ❤️ using Python and MySQL
