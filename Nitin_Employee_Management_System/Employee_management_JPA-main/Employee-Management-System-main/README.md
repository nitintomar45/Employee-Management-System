# Nitin Employee Management System

A Spring Boot + Spring Data JPA + Hibernate + MySQL employee management web application.

## Features
- Employee CRUD: create, read, update, delete
- Department CRUD
- Employee-to-department Many-to-One relationship
- Frontend using HTML, CSS, and JavaScript
- REST APIs

## Requirements
- Java 21
- Maven
- MySQL

## Database setup
Create the database:
```sql
CREATE DATABASE nitin_employee_db;
```

Edit `src/main/resources/application.properties` and set your local MySQL username and password:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/nitin_employee_db
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## Run
From the project directory:
```bash
./mvnw spring-boot:run
```
On Windows:
```bat
mvnw.cmd spring-boot:run
```

Open `http://localhost:8080` in your browser.
