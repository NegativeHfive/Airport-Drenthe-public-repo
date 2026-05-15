# Drenthe Airport Management System 

A full-stack **Spring Boot** web application for managing **Airport Drenthe** — including flights, airlines, bookings, clients, employees, and more.

## Project Overview

**Drenthe** is a comprehensive airport management system built with **Spring Boot**, **Thymeleaf**, **JPA**, and **PostgreSQL**. It supports multiple user roles (Admin, Employee, Client) and provides CRUD operations for all core airport entities.

### Key Features

- **Flight Management** – Add, view, and manage flights
- **Airline Management** – Register and maintain airlines
- **Client & Booking System** – User registration and flight bookings
- **Employee Management** – Staff records and operations
- **Seat Management** – Track available seats per flight
- **Responsive UI** – Modern, clean interface (matching Airport Drenthe branding)
- **Role-based Access** – Secured with Spring Security
- **Database Integration** – PostgreSQL with JPA/Hibernate

## Technologies Used

- **Backend**: Spring Boot 4.0, Spring MVC, Spring Data JPA, Spring Security
- **Frontend**: Thymeleaf, HTML5, CSS3
- **Database**: PostgreSQL
- **Build Tool**: Maven
- **Java Version**: 21 / 25
- **ORM**: Hibernate

##  Project Structure

```bash
src/main/java/com/drenthe/drenthe/
├── config/             # Security & application config
├── controller/         # REST + MVC Controllers
│   ├── AirlineController.java
│   ├── FlightController.java
│   ├── ClientController.java
│   ├── EmployeeController.java
│   └── ...
├── model/              # JPA Entities
├── repository/         # Spring Data JPA Repositories
├── service/            # Business Logic Layer
└── DrentheApplication.java

src/main/resources/
├── templates/          # Thymeleaf Views
│   ├── admin/, airline/, client/, employee/, flight/
│   ├── dashboard.html
│   └── index.html
├── static/             # CSS, JS, Images
└── application.properties
```
## How to Run
### Prerequisites

- Java 21+
- PostgreSQL (running on port 5432)
- Maven

#### Setup

- Make sure you have **Docker** and **Docker Compose** installed.
- Clone the repositoryBashgit clone https://github.com/NegativeHfive/drenthe.git
- cd drenthe
- run docker-compose up --build
- Open your browser: http://localhost:8080

  ## Screenshots

<img width="1235" height="740" alt="Screenshot 2026-05-13 223209" src="https://github.com/user-attachments/assets/e8c396ea-2d05-47ab-a2fe-f7d4e64d4515" />
<img width="2215" height="1397" alt="Screenshot 2026-05-04 084728" src="https://github.com/user-attachments/assets/ac8b8f52-f17d-4b5d-a678-9bb0a085e8a0" />
<img width="2456" height="720" alt="Screenshot 2026-05-04 091754" src="https://github.com/user-attachments/assets/66ef5638-9565-44a4-9bb4-d8499cc702e2" />
<img width="2024" height="716" alt="Screenshot 2026-05-04 101110" src="https://github.com/user-attachments/assets/b9be6ef2-c581-4760-8f06-12b0b71ef920" />
<img width="2231" height="641" alt="Screenshot 2026-05-04 101056" src="https://github.com/user-attachments/assets/4006620c-c1d4-4b21-8a9d-a76148070a66" />
<img width="1238" height="633" alt="Screenshot 2026-05-11 115843" src="https://github.com/user-attachments/assets/ba103fb7-697b-411c-81e3-5a7545d0d347" />




## Future Enhancements
- Flight search & filtering
- Booking confirmation emails
- Admin analytics dashboard
- REST API documentation (Swagger)

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## License

This project is for educational/portfolio purposes.
