# QuizSphere

QuizSphere is a quiz management application built with React and Spring Boot. It provides the foundation for managing classrooms, creating quizzes, and organizing student participation.

## Tech Stack

### Web Application
- Frontend: React 19, Vite, JavaScript
- Backend: Java 17, Spring Boot, Spring Data JPA
- Database: PostgreSQL
- HTTP Client: Axios

### Legacy Desktop Module
- Java Swing
- JDBC and MySQL
- Java Socket Programming
- Maven

## Project Structure

```text
QuizSphere/
├── backend/     # Spring Boot REST API
├── frontend/    # React application
├── legacy/      # Legacy Java desktop application
├── Dockerfile
└── README.md
```

## Current Backend Capabilities

- User registration and login endpoints
- Classroom creation and listing
- Joining classrooms using class codes
- Quiz creation with questions
- Retrieving quizzes and quiz questions
- Submitting quiz results and answer details
- Retrieving student and quiz results

## Getting Started

### Prerequisites

- Java 17
- Node.js and npm
- PostgreSQL

### 1. Clone the repository

```powershell
git clone https://github.com/LavishDixit/QuizSphere.git
cd QuizSphere
```

### 2. Configure the database

Create a PostgreSQL database named `quizapp`.

Configure these environment variables before starting the backend:

```text
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/quizapp
SPRING_DATASOURCE_USERNAME=your_username
SPRING_DATASOURCE_PASSWORD=your_password
```

### 3. Start the backend

```powershell
cd backend
.\gradlew.bat bootRun
```

The backend runs on port `8080` by default.

### 4. Start the frontend

Open another PowerShell terminal:

```powershell
cd frontend
npm install
npm run dev
```

Vite starts the frontend development server. API requests under `/api` are proxied to the backend.

## Docker

A multi-stage Dockerfile is included to build the React frontend and Spring Boot backend into a single application image.

## Development Status

QuizSphere is an ongoing development project.

The backend includes authentication, classroom, quiz, and result APIs. Some frontend quiz-management and quiz-attempt interactions are not yet fully implemented.

The current implementation is not production-ready. Authentication security, authorization checks, and protection of correct quiz answers require further improvements before real-world deployment.

The legacy desktop module is retained separately from the current web application.

## Author

Lavish Dixit

GitHub: https://github.com/LavishDixit
