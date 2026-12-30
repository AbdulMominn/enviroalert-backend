# EnviroAlert Backend

A Spring Boot application for receiving environmental sensor readings, managing devices and generating alerts.

## Overview

The backend provides HTTP endpoints for sensor data and alerts alongside a server-rendered interface for device and account management. It uses PostgreSQL for persistence and includes WebSocket and email support.

## Technology stack

- Java 21 and Spring Boot 3.3.4
- Spring Web, Spring Data JPA and Spring Security
- Thymeleaf and Bootstrap
- PostgreSQL
- Spring WebSocket and mail support
- Gradle with Kotlin build scripts

## Key features

- Receive individual and batched sensor readings
- View readings by device MAC address
- Generate and list alerts
- Add, edit and delete sensor devices
- Manage sign-in and registration
- Report gas leaks through the application interface

## Architecture

The Java source separates domain classes, repositories, services, presentation controllers and adapters. Application resources include database scripts, templates and static assets.

## Local setup

### Prerequisites

- JDK 21
- A PostgreSQL database
- An SMTP service if testing email delivery

Review `src/main/resources/application.properties` and configure the database connection for your local environment. The checked-in database host is environment-specific. Provide credentials through local configuration or environment variables and keep them out of version control.

## Run

From the repository root on macOS or Linux:

```bash
./gradlew bootRun
```

On Windows, use `gradlew.bat bootRun`. The application uses Spring Boot's default HTTP port unless overridden in your environment.

## Testing

```bash
./gradlew test
```

The `http/sensorData.http` file contains example sensor requests. Review the request settings and authentication requirements before sending them.

## API overview

| Endpoint | Purpose |
| --- | --- |
| `POST /api/sensor-data/data-single` | Submit a reading |
| `POST /api/sensor-data/data` | Submit sensor data |
| `GET /api/sensor-data/view/{macAddress}` | Retrieve readings for a device |
| `POST /api/alerts/generate` | Generate an alert |
| `GET /api/alerts` | List alerts |

## Project structure

```text
src/main/java/be/kdg/enviroalert/
  domain/         Domain classes
  repository/     Data access
  service/        Application services
  presentation/   Web controllers
  adapter/        Integration adapters
  config/         Application configuration
src/main/resources/  Templates, static assets and database scripts
http/                Example HTTP requests
docs/                Project notes
```
