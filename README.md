# Task Manager REST API

## Tech Stack
- Java 17
- Spring Boot 3.5
- MySQL 8.0
- Spring Data JPA / Hibernate
- Lombok

## Features
- Create, Read, Update, Delete tasks
- RESTful API design
- MySQL database with auto table creation

## API Endpoints
| Method | Endpoint     | Description     |
|--------|-------------|-----------------|
| GET    | /tasks      | Get all tasks   |
| POST   | /tasks      | Create a task   |
| PUT    | /tasks/{id} | Update a task   |
| DELETE | /tasks/{id} | Delete a task   |

## How to Run
1. Clone this repo
2. Create MySQL database: CREATE DATABASE taskmanager;
3. Update application.properties with your MySQL password
4. Run TaskmanagerApplication.java
