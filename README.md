# Library Management System (Java Swing)

## About the Project

This project was developed during my college days as my **first Java application**, when I was initially learning Java programming. It was built while following online tutorials (primarily YouTube) and experimenting hands-on to understand how Java works in practice.

The goal of the project was **learning**, not production readiness. It helped me understand core concepts such as:

- Java syntax and object-oriented programming
- Swing-based desktop UI development
- JDBC for database connectivity
- Basic interaction between a Java application and a MySQL database

The codebase reflects my understanding at that stage and is intentionally preserved in a mostly original form, with only minimal changes made for repository hygiene and security.

> "Progress is built on imperfect beginnings."

## Screenshot

<img src="screenshots/home.png" alt="Home Screen" width="800">

---

## Project Structure

```text
libraryManagementSystem/
├── src/                # Java source code and Swing forms
├── nbproject/          # NetBeans project configuration
├── screenshots/         # Documentation screenshot
├── build.xml           # Ant build script
├── manifest.mf         # JAR manifest
└── README.md
```

---
## Features

- Admin login
- Manage library books: All CRUD operations
- Manage student records
- Issue and return books
- View issued book records
- Desktop-based UI using Java Swing
- MySQL database backend

---

## Technologies Used

- **Java** (Swing)
- **JDBC**
- **MySQL**
- **NetBeans IDE**
- **Ant** (NetBeans build system)

---

## Database Setup

This application uses a **local MySQL database**.

Example database setup:

```sql
CREATE DATABASE lms;
USE lms;

CREATE TABLE book (
  bookID INT PRIMARY KEY,
  bookName VARCHAR(30) NOT NULL,
  author VARCHAR(30),
  publisher VARCHAR(30),
  year INT,
  bookAvailability VARCHAR(5) DEFAULT 'YES'
);

CREATE TABLE student (
  studentID INT PRIMARY KEY,
  name VARCHAR(30),
  branchName VARCHAR(20),
  courseName VARCHAR(20)
);

CREATE TABLE issue (
  bookID INT,
  studentID INT,
  issueDate VARCHAR(10),
  dueDate VARCHAR(10),
  returnBook VARCHAR(5)
);
```

---

## Configuration Notes

- The project uses a local MySQL instance (localhost)
- Database credentials are intentionally not committed to the repository
- You will need to configure your own database username and password before running the project

---

## Running the Project

- If built as a JAR:
  - `java -jar libraryManagementSystem.jar`
- Alternatively, the project can be opened and run directly using NetBeans.

---

## Limitations

- UI is basic and built using NetBeans Swing Form Editor
- No separation between UI and data access layers
- No connection pooling or advanced error handling
- Designed purely as a learning exercise

## Disclaimer

- This project represents my starting point in Java development.
- It is kept here as a record of learning and growth rather than as a showcase of modern best practices.
