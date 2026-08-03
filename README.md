# 🚀 Full-Stack HRMS (Human Resource Management System)

A modern **Full-Stack Human Resource Management System (HRMS)** built using **Spring Boot**, **React**, and **MySQL**. The application enables organizations to efficiently manage employee records through a clean, responsive user interface and a robust RESTful backend.

---

## 📌 Overview

This project is designed to simplify HR operations by providing an end-to-end employee management solution. It follows a client-server architecture where the React frontend communicates with a Spring Boot REST API for performing CRUD operations on employee data.

---

## ✨ Features

* 👨‍💼 Employee Management
* ➕ Add New Employee
* ✏️ Update Employee Details
* 🗑️ Delete Employee Records
* 🔍 View Employee Information
* 📋 Employee List Dashboard
* 📡 RESTful API Integration
* 💾 MySQL Database Connectivity
* ⚡ Responsive React Frontend
* 🐳 Dockerized Application Support

---

## 🛠️ Tech Stack

### Frontend

* React.js
* React Router
* JavaScript
* HTML5
* CSS3

### Backend

* Java
* Spring Boot
* Spring Data JPA
* Hibernate ORM
* REST APIs

### Database

* MySQL

### Tools & Technologies

* Docker
* Maven
* Git
* GitHub

---

## 🏗️ Architecture

```text
React Frontend
       │
       ▼
Spring Boot REST API
       │
       ▼
Spring Data JPA / Hibernate
       │
       ▼
MySQL Database
```

---

## 📂 Project Structure

```text
Full-Stack-HRMS
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/main/java
│   ├── src/main/resources
│   ├── pom.xml
│   └── Dockerfile
│
└── README.md
```

---

## ⚙️ Prerequisites

Make sure the following are installed:

* Java 21+
* Node.js & npm
* MySQL
* Maven
* Git
* Docker (Optional)

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/madhav0247/Full-Stack-HRMS.git
cd Full-Stack-HRMS
```

---

### 2. Backend Setup

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

---

### 3. Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

## 🗄️ Database Configuration

Update your MySQL credentials in the backend configuration file before running the application.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hrms
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

---

## 📡 REST API Overview

Typical endpoints include:

| Method | Endpoint        | Description        |
| ------ | --------------- | ------------------ |
| GET    | /employees      | Get all employees  |
| GET    | /employees/{id} | Get employee by ID |
| POST   | /employees      | Add employee       |
| PUT    | /employees/{id} | Update employee    |
| DELETE | /employees/{id} | Delete employee    |

---

## 🐳 Docker

Run the application using Docker:

```bash
docker-compose up --build
```

---

## 📸 Screenshots

Add screenshots here.

Example:

```text
screenshots/
│── dashboard.png
│── employee-list.png
│── add-employee.png
```

---

## 🚀 Future Enhancements

* User Authentication
* JWT Security
* Role-Based Access Control (Admin/HR)
* Attendance Management
* Leave Management
* Payroll Module
* Email Notifications
* Dashboard Analytics

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 👨‍💻 Author

**Madhav Pachakale**

* GitHub: https://github.com/madhav0247

---

## ⭐ Show Your Support

If you found this project helpful, consider giving it a ⭐ on GitHub!
