# Student Management System

A full stack web application to manage student records built with Java Spring Boot and Microsoft SQL Server.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java Spring Boot 3.5.12 |
| Database | Microsoft SQL Server (SQLEXPRESS) |
| ORM | Spring Data JPA (Hibernate) |
| Build Tool | Apache Maven 3.9.14 |
| IDE | VS Code |
| Version Control | Git + GitHub |

---

## Features

- Add new students with all details
- View all students in a table
- Edit existing student information
- Delete student records
- Data stored in SQL Server database
- RESTful API backend

---

## Student Fields

- Full Name
- Email Address
- Roll Number
- Phone Number
- Age
- Gender

---

## Project Structure

```
studentmanagement/
├── src/
│   ├── main/
│   │   ├── java/com/student/studentmanagement/
│   │   │   ├── StudentmanagementApplication.java
│   │   │   ├── model/
│   │   │   │   └── Student.java
│   │   │   ├── repository/
│   │   │   │   └── StudentRepository.java
│   │   │   ├── service/
│   │   │   │   └── StudentService.java
│   │   │   └── controller/
│   │   │       └── StudentController.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           └── index.html
├── pom.xml
└── README.md
```

---

## Prerequisites

Make sure you have the following installed:

- [JDK 21+](https://adoptium.net)
- [Apache Maven 3.9+](https://maven.apache.org/download.cgi)
- [Microsoft SQL Server (SQLEXPRESS)](https://www.microsoft.com/en-in/sql-server/sql-server-downloads)
- [SQL Server Management Studio (SSMS)](https://aka.ms/ssmsfullsetup)
- [VS Code](https://code.visualstudio.com)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/narnenagapavan/student-management.git
cd student-management
```

### 2. Set up the database

Open SSMS and run:

```sql
CREATE DATABASE studentdb;
```

Also make sure:
- SQL Server is set to **SQL Server and Windows Authentication mode**
- `sa` login is enabled with a password

```sql
ALTER LOGIN sa ENABLE;
ALTER LOGIN sa WITH PASSWORD = 'Admin@1234';
```

### 3. Configure application.properties

Open `src/main/resources/application.properties` and update with your SQL Server details:

```properties
spring.datasource.url=jdbc:sqlserver://NAGAPAVAN\\SQLEXPRESS;databaseName=studentdb;trustServerCertificate=true;encrypt=false;loginTimeout=30
spring.datasource.username=sa
spring.datasource.password=Admin@1234
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SQLServerDialect
spring.jpa.open-in-view=false

server.port=8080
```

> Note: Replace `NAGAPAVAN\\SQLEXPRESS` with your own server name and update the password accordingly.

### 4. Run the application

```bash
mvn spring-boot:run
```

### 5. Open in browser

```
http://localhost:8080
```

---

## REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students` | Get all students |
| POST | `/api/students` | Add a new student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

---

## Database

The `students` table is auto-created by Spring Boot JPA on first run.

To view data in SSMS:

```sql
USE studentdb;
SELECT * FROM students;
```

---

## Screenshots

> Add screenshots of your application here after running it locally.

---

## Author

**Narne Nagapavan**
- GitHub: [@narnenagapavan](https://github.com/narnenagapavan)

---

## License

This project is open source and available under the [MIT License](LICENSE).
