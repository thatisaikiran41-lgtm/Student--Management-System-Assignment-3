# Student Management System – Assignment 3

## Project Overview
The Student Management System is a web application designed to manage student information. It allows users to add, view, update, search, and delete student records.

## Technologies Used

### Frontend
- Angular
- TypeScript
- HTML
- CSS

### Backend
- Java
- Spring Boot
- Spring Data JPA
- REST API

### Database
- MySQL

### Tools
- Visual Studio Code
- Eclipse IDE
- Postman
- Git & GitHub

## Features
- Add new student details
- View all student records
- Search students by name, email, or course
- Update student information
- Delete student records
- Store student data in MySQL database
- Angular frontend integration with Spring Boot REST APIs

## Student Details
The application manages the following information:
- Student ID
- Full Name
- Email
- Course
- Age

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| POST | `/api/students` | Add a student |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

## How to Run the Project

### Backend
1. Open the Spring Boot project in Eclipse.
2. Configure MySQL database credentials in `application.properties`.
3. Run `StudentManagementApiApplication.java`.
4. Backend runs at `http://localhost:8080`.

### Frontend
1. Open the Angular project in VS Code.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Start Angular:

   ```bash
   ng serve -o
   ```

4. Open `http://localhost:4200`.

## Database Configuration

Create a MySQL database named:

```sql
CREATE DATABASE studentdb;
```

Configure your MySQL username and password in the backend `application.properties` file.

## Project Purpose
This project was developed as Assignment 3 to practice full-stack application development using Angular, Java Spring Boot, REST APIs, and MySQL.

## Author
**Mounika Boyapati**
