# Student Record Management System – Java

## 📌 Overview

This project is a **Student Record Management System** developed in Java using Object-Oriented Programming concepts. It allows users to:

* Add student details
* Display all student records
* Automatically calculate grades based on marks
* Run a simple text-based menu system

This program helps beginners understand constructors, methods, arrays, user input, and class structures in Java.

---

## 🧠 Concepts Used

* Classes and Objects
* Constructors (Default + Parameterized)
* Methods for input, display, and grade calculation
* Arrays to store multiple student records
* Scanner class for user input
* Conditional statements and loops

---

## 📂 Class Structure

### **Student Class**

| Field  | Type   | Description           |
| ------ | ------ | --------------------- |
| rollNo | int    | Student roll number   |
| name   | String | Student name          |
| course | String | Student course        |
| marks  | double | Marks obtained        |
| grade  | char   | Auto-calculated grade |

### Methods

* `inputDetails()`
* `displayDetails()`
* `calculateGrade()`

---

## 🖥️ Menu Options

```
===== Student Record Menu =====
1. Add Student
2. Display All Students
3. Exit
```

---

## 🏆 Grade Criteria

| Marks | Grade |
| ----- | ----- |
| 85+   | A     |
| 70+   | B     |
| 50+   | C     |
| <50   | D     |

---

## ▶️ How to Run

1. Install and set up Java JDK.
2. Save the two classes in `.java` files:

   * `Student.java`
   * `StudentRecordSystem.java`
3. Compile using:

   ```
   javac StudentRecordSystem.java
   ```
4. Run:

   ```
   java StudentRecordSystem
   ```

---

## 📸 Sample Output

```
===== Student Record Menu =====
1. Add Student
2. Display All Students
3. Exit
Enter your choice: 1
Enter Roll No: 101
Enter Name: Rahul
Enter Course: B.Tech
Enter Marks: 87.0
Student Added Successfully!
```

---

## ✔️ Learning Outcomes

By completing this program, you will:

* Understand OOP concepts in Java
* Use constructors and methods effectively
* Manage multiple objects with arrays
* Build simple CLI applications in Java

---

## 📜 License

This project is free for educational use.
