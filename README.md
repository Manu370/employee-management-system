# Employee Management System

Full stack application to manage employee records, built with Java 17, Spring Boot, Spring Data JPA (Hibernate), Thymeleaf, HTML, CSS and MySQL.

- REST APIs to create, read, update and delete employees.
- Web pages to list, add, edit and delete employees at http://localhost:8080/
- Layered architecture: controller, service and repository.
- Stores each employee's name, email, department and salary.

## Run

1. Create the database: `CREATE DATABASE employee;`
2. Set the `DB_PASSWORD` environment variable to your MySQL password.
3. Run `EmployeeManagementSystemApplication` from your IDE.

## Endpoints

| Method | URL |
|---|---|
| GET, POST | `/api/employees` |
| GET, PUT, DELETE | `/api/employees/{id}` |
