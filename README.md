# Hostel-Management-System
A Spring Boot web app to manage hostel rooms, student allocation, fee payments and complaints, with role-based login (Warden/Student), Spring Data JPA and MySQL.
# HostelHub – Hostel Management System

A web application built with **Spring Boot** that helps a hostel warden manage rooms,
student allocation, fee payments and maintenance complaints, while students can view
their room details, payment status and raise complaints online.

Developed as a project for **SWE4006 – Advanced Server Side Programming**.

## Features

**Warden / Admin**
- Add, edit and delete rooms (block, room number, capacity, type)
- Register students and allocate them to rooms
- Track fee payments and view pending dues
- View and resolve student complaints
- Dashboard with occupancy statistics

**Student**
- Register and log in securely
- View allocated room and roommates
- View payment history and dues
- Raise and track maintenance complaints

## Tech Stack

| Layer          | Technology                                  |
|----------------|---------------------------------------------|
| Backend        | Java, Spring Boot, Spring MVC               |
| Security       | Spring Security (form-based login, roles)   |
| Persistence    | Spring Data JPA, Hibernate (ORM)            |
| Database       | MySQL                                       |
| Frontend       | Thymeleaf, HTML5, CSS3, jQuery (Ajax)       |
| Build Tool     | Maven                                       |

## Server-Side Concepts Applied
- MVC architecture with a layered design (Controller → Service → Repository)
- Form-based authentication with role-based authorization
- Bean validation (Hibernate Validator) including a custom capacity check
- REST controllers for Ajax calls (e.g. live room availability)
- JPA entity mapping: one-to-many and many-to-one associations
- HQL / custom queries for occupancy and dues reports
- Transaction management for room allocation
- Global exception handling with `@ControllerAdvice`
- Pagination and sorting

