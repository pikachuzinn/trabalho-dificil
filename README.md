# Trabalho Basques - Fullstack Web Application

This project is a fullstack web application developed for an OOP exam, featuring a Vue.js frontend, a Spring Boot backend, and a PostgreSQL database.

## Project Structure

- `backend/`: Spring Boot application (Java)
- `frontend/`: Vue.js Single Page Application (SPA)
- `docker-compose.yml`: Defines the PostgreSQL database service.

## Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites

- Java 17 or higher
- Node.js (LTS version recommended)
- npm (comes with Node.js)
- Docker and Docker Compose

### 1. Database Setup (PostgreSQL with Docker)

Navigate to the project root directory and start the PostgreSQL database using Docker Compose:

```bash
docker-compose up -d
```

This will start a PostgreSQL container named `trabalho-basques-db-1` (or similar) and expose it on port `5432`.

### 2. Backend Setup (Spring Boot)

Navigate to the `backend` directory and build the Spring Boot application:

```bash
cd backend
./mvnw clean install
```

After building, you can run the backend application:

```bash
./mvnw spring-boot:run
```

The backend API will be available at `http://localhost:8080`.

### 3. Frontend Setup (Vue.js)

Navigate to the `frontend` directory and install the dependencies (if not already done):

```bash
cd frontend
npm install
```

Then, start the Vue.js development server:

```bash
npm run dev
```

The frontend application will be available at `http://localhost:5173` (or another port if 5173 is in use).

## Functional Requirements

- Two complete CRUDs
- Authentication and Authorization with secure login
- Role-based access control (admin, common user)
- Four navigable screens

## Technologies Used

- **Frontend:** Vue.js, Vue Router, Pinia, ESLint, Prettier
- **Backend:** Java 17, Spring Boot 3.5.0, Spring Web, Spring Data JPA, Spring Security, Lombok
- **Database:** PostgreSQL 13
- **API:** REST
