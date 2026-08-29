# User Profile Integration

A fully functional **Spring Boot** application that provides REST endpoints for user registration, image upload (via Imgur), and secure authentication. Built with a clean three-layer architecture (Controller, Service, Repository) and includes production-grade logging, unit tests, and exception handling.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Clone the Repository](#clone-the-repository)
  - [Install Dependencies](#install-dependencies)
  - [Configure Environment Variables](#configure-environment-variables)
  - [Run the Application](#run-the-application)
  - [Swagger UI](#swagger-ui)
- [Architecture](#architecture)
- [Key Features](#key-features)
- [Possible Improvements](#possible-improvements)
- [Screenshots](#screenshots)

## Overview

This project meets the provided requirements and follows industry best practices for a Spring Boot REST API, including secure authentication, DTO-based data exchange, structured logging, and automated testing.

## Tech Stack

| Category | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot |
| Build Tool | Maven |
| Persistence | Spring Data JPA + H2 (in-memory) |
| Security | Spring Security + BCrypt |
| Logging | Log4j2 |
| Image Hosting | Imgur API |
| API Docs | Swagger / OpenAPI |
| IDE | IntelliJ IDEA |

## Getting Started

### Prerequisites

- Java 17
- Maven

### Clone the Repository

```bash
git clone https://github.com/vskc23/user-profile-integration.git
cd user-profile-integration
```

### Install Dependencies

All required dependencies are defined in `pom.xml`. Download them and build the project with:

```bash
mvn clean install
```

### Configure Environment Variables

Create a `.env` file (excluded from version control via `.gitignore`) in the project root, next to `pom.xml`:

```ini
IMGUR_CLIENT_ID=your-imgur-client-id
IMGUR_CLIENT_SECRET=your-imgur-client-secret
IMGUR_UPLOAD_URL=https://api.imgur.com/3/upload
IMGUR_DELETE_URL=https://api.imgur.com/3/image/
```

Replace the placeholders with your actual Imgur credentials.

### Run the Application

```bash
mvn spring-boot:run
```

> Tip: Add `-X` to the Maven command for more detailed/debug output.

### Swagger UI

Once the application is running, access the interactive API docs at:

```
http://localhost:8080/swagger-ui/index.html
```

## Architecture

The project implements a three-layer architecture:

- **Controller** — Exposes REST endpoints.
- **Service** — Contains business logic, including secure authentication and external Imgur API integration.
- **Repository** — Manages data persistence using JPA with an in-memory H2 database.

## Key Features

- **DTOs** — Request/response DTOs ensure only relevant data is exchanged; sensitive fields (like passwords) are excluded from responses.
- **Logging** — Log4j2 provides production-grade logs for key operations (user registration, image upload, image deletion).
- **Security**
  - Passwords are securely encoded using BCrypt.
  - Authorization is enforced on protected endpoints.
  - Swagger UI itself requires authentication.
- **Environment Configuration** — Sensitive properties (e.g., Imgur credentials) are externalized via a `.env` file.
- **Testing & Exception Handling**
  - Unit tests cover core functionality and error scenarios.
  - Custom exception handling, e.g. `UserNotFoundException`.

## Possible Improvements

- Add a dedicated controller for image handling.
- Additional enhancements as needed.

## Screenshots

| Feature | Preview |
|---|---|
| User Creation | ![User Creation](Images/user_creation.png) |
| Swagger | ![Swagger](Images/swagger.png) |
| Authentication Prompt | ![Authentication Prompt](Images/authentication_prompt.png) |
| Added 2 Images | ![Image 1](Images/added2Images.png) |
| Get User | ![Get User](Images/getUser.png) |
| Logs | ![Logs](Images/logs.png) |
| Imgur Link Verification | ![Imgur Link Verification](Images/imgur_verification.png) |
| Deletion | ![Deletion](Images/png.png) |

---

_This README was updated with the help of an AI agent._
