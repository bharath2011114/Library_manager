# Library Management System

## Description

This project is a **Library Management System** developed using Java.
It provides a graphical user interface (GUI) to manage books, students, and borrowing activities.

The system allows both **admin and students** to perform operations such as adding books, borrowing books, returning books, and viewing records.

The project uses **CSV files** to store and manage data instead of a database.

---

## Objective

The main objectives of this project are:

* To develop a library system using Java
* To implement file handling using CSV files
* To design a GUI using Java Swing
* To manage books, students, and borrowing records

---

## Technologies Used

* Java
* Java Swing (GUI)
* File Handling (CSV files)

---

## Project Structure

### Java Classes

* `MainFrame.java`
  Main interface that provides options for student login, registration, and admin login 

* `AdminFrame.java`
  Allows admin to add/remove books, add students, view statistics, and view borrowing history 

* `StudentFrame.java`
  Allows students to view books, borrow books, return books, and view their borrowed books 

* `LibraryManager.java`
  Core logic of the system that manages books, students, and borrowing operations 

* `Book.java`
  Represents a book with ID, title, and availability 

* `Student.java`
  Represents a student with roll number and password 

* `Borrow.java`
  Stores borrowing details such as book ID, student, dates, and status 

* `Borrowable.java`
  Interface for borrow and return operations 

* `CSVHandler.java`
  Handles reading and writing data to CSV files 

* `LibraryItem.java`
  Abstract class for common properties like ID, title, and availability 

---

## Data Files

* `books.csv` → Stores book details
* `students.csv` → Stores student details
* `borrows.csv` → Stores borrowing records

---

## Features

### Admin Features

* Add new books
* Remove books
* Add students
* View library statistics
* View borrowing history

### Student Features

* Login and registration
* View available books
* Borrow books with due date
* Return books
* View borrowed books

---

## How the System Works

1. The system loads data from CSV files when the program starts.
2. Admin can manage books and students using the admin panel.
3. Students can log in and perform operations like borrowing and returning books.
4. All changes are saved back to CSV files automatically.
5. Borrowing records include:

   * Borrow date
   * Due date
   * Return status

---

## How to Run the Project

1. Make sure Java is installed on your system

2. Compile all Java files:

   ```bash
   javac *.java
   ```

3. Run the main file:

   ```bash
   java MainFrame
   ```

4. The GUI window will open

---

## Login Details

### Admin Login

* Username: admin
* Password: admin123

### Student Login

* Register first using roll number and password
* Then login using the same details

---

## Learning Outcomes

* Understanding of object-oriented programming in Java
* Implementation of GUI using Java Swing
* File handling using CSV files
* Designing a multi-user system (Admin and Student)
* Managing real-world operations like borrowing and returning books

---

## Conclusion

This project demonstrates the implementation of a complete Library Management System using Java.
It helped in understanding GUI design, file handling, and object-oriented concepts in a practical way.
