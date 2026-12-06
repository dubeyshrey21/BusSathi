# 🚌 BusSathi – Bus Booking & Reservation System

BusSathi is a bus booking and travel management platform designed to simplify bus reservations and improve the passenger travel experience. The project brings together multiple travel services and provides features for searching buses, managing bookings, and handling passenger information.

## 🚀 Features

- Bus Search and Reservation
- Passenger Registration and Login
- Booking Management
- Multiple Bus Service Integrations
- REST API-based Backend
- Database Connectivity
- Organized Backend Services

## 🛠️ Tech Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- REST APIs
- Maven

### Database
- MySQL

### Frontend
- Web-based frontend
- HTML, CSS, JavaScript

## 📂 Project Structure

```text
BusSathi/
├── bus-saathi-backend/
│   ├── NeetaTravels/
│   ├── PurpleTravels/
│   └── RedBus/
├── bus-saathi-frontend/
└── screenshots/
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/dubeyshrey21/BusSathi.git
cd BusSathi
```

### 2. Backend Setup

Navigate to the required backend service directory:

```bash
cd bus-saathi-backend/RedBus
```

Configure your MySQL database and environment variables in `application.properties`.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Set the environment variables before running the application.

### 3. Run the Application

```bash
mvn spring-boot:run
```

Repeat the setup for other backend services as required.

## 🔐 Environment Configuration

Do not store database credentials, API keys, or other sensitive information directly in source code.

Configure the following environment variables:

- `DB_USERNAME`
- `DB_PASSWORD`

## 🎯 Project Objective

The objective of BusSathi is to develop a centralized bus booking and travel management platform that makes bus discovery and reservation more convenient while providing structured backend services for different travel providers.

## 👨‍💻 Developer

**Shrey Dubey**

GitHub: [@dubeyshrey21](https://github.com/dubeyshrey21)

## 📌 Future Enhancements

- Centralized bus search across providers
- Online payment integration
- Booking confirmation and cancellation
- Live bus tracking
- Improved responsive user interface
- Deployment and cloud hosting

---

⭐ If you find this project interesting, feel free to explore the repository.
