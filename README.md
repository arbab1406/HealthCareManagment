<div align="center">

# 🏥 Healthcare Management System

### A secure, multi-layered Healthcare Management REST API built with ASP.NET Core

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet\&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-512BD4?logo=dotnet\&logoColor=white)](https://learn.microsoft.com/en-us/aspnet/core/)
[![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4?logo=nuget\&logoColor=white)](https://learn.microsoft.com/en-us/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-8.0-CC2927?logo=microsoftsqlserver\&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![JWT](https://img.shields.io/badge/Auth-JWT%20Bearer-000000?logo=jsonwebtokens\&logoColor=white)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/API%20Docs-Swagger%2FOpenAPI-85EA2D?logo=swagger\&logoColor=black)](https://swagger.io/)

</div>

---

## 📖 Overview

**Healthcare Management System** is a secure and structured REST API built with **ASP.NET Core 8** for managing healthcare-related data and operations.

The backend uses **Entity Framework Core with SQL Server** for data persistence and follows a layered architecture that separates API endpoints, application services, domain entities, and infrastructure concerns.

The system includes **JWT-based authentication and role-based authorization**, with business logic handled through a dedicated application/service layer.

### Core areas

* 🔐 Authentication & Authorization
* 👤 User and Profile Management
* 🧑‍⚕️ Healthcare Data Management
* 📅 Appointment Management
* 💳 Billing-related Data Management
* 🗄️ SQL Server Database Persistence
* 🔄 Entity Framework Core Migrations
* 📘 Swagger / OpenAPI API Documentation

---

## 📸 Swagger UI Preview

<div align="center">

<img src="docs/screenshots/swagger-ui.png" alt="Healthcare Management System Swagger UI" width="850">

</div>

<p align="center">
<i>Interactive Swagger/OpenAPI documentation for testing and exploring the Healthcare Management REST API.</i>
</p>

> 📌 Replace `docs/screenshots/swagger-ui.png` with your actual Swagger screenshot.

---

## ✨ Features

* 🔐 **JWT Authentication** — Secure API authentication using JWT Bearer tokens
* 🛡️ **Role-Based Authorization** — Protect administrative operations using authorization roles
* 👤 **User Management** — Registration, login, profile management, password changes, and user administration
* 🧑‍⚕️ **Healthcare Management** — Structured management of healthcare-related entities
* 📅 **Appointment Management** — Backend support for appointment-related data and operations
* 💳 **Billing Management** — Backend support for healthcare billing data
* 🏗️ **Layered Architecture** — Separation of API, Application, Domain, and Infrastructure responsibilities
* 🗄️ **Entity Framework Core** — SQL Server database access using EF Core
* 🔄 **Code-First Migrations** — Database schema changes managed through EF Core migrations
* 📘 **Swagger / OpenAPI** — Interactive API documentation and endpoint testing
* 💉 **Dependency Injection** — Services and dependencies registered through ASP.NET Core's built-in DI container

---

## 🧱 Tech Stack

| Category             | Technology                         |
| -------------------- | ---------------------------------- |
| Framework            | ASP.NET Core 8 Web API             |
| Language             | C#                                 |
| ORM                  | Entity Framework Core 8            |
| Database             | Microsoft SQL Server               |
| Authentication       | JWT Bearer Authentication          |
| Identity             | ASP.NET Core Identity              |
| API Documentation    | Swagger / OpenAPI                  |
| Database Approach    | Code First                         |
| Database Versioning  | EF Core Migrations                 |
| Architecture         | Layered / Clean-style Architecture |
| Dependency Injection | ASP.NET Core Built-in DI           |

---

## 🏗️ Architecture

The project is organized into separate layers to keep API concerns, business logic, domain models, and database infrastructure separated.

```text
HealthCareManagment/
│
├── Healthcare.API/
│   ├── controller/
│   │   └── AuthController.cs
│   ├── Program.cs
│   └── appsetting.json
│
├── Healthcare.Application/
│   ├── DTOs/
│   ├── Interfaces/
│   └── Services/
│
├── Healthcare.Domain/
│   ├── Entities/
│   └── enumss/
│
├── Healthcare.Infrastructure/
│   └── Data/
│       ├── ApplicationDbContext.cs
│       └── ApplicationDbContextFactory.cs
│
├── Migrations/
│
├── HealthcareManagementSystem.csproj
├── HealthcareManagementSystem.sln
├── HealthcareManagementSystem.http
└── README.md
```

### Layer Responsibilities

| Layer                         | Responsibility                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------ |
| **Healthcare.API**            | HTTP endpoints, controllers, middleware, Swagger and application configuration |
| **Healthcare.Application**    | DTOs, interfaces and application/business services                             |
| **Healthcare.Domain**         | Core entities and domain-related definitions                                   |
| **Healthcare.Infrastructure** | EF Core DbContext and database infrastructure                                  |
| **Migrations**                | Entity Framework Core database schema migrations                               |

### Dependency Flow

```text
Healthcare.API
      │
      ▼
Healthcare.Application
      │
      ▼
Healthcare.Domain

Healthcare.Infrastructure
      │
      └── Database / EF Core
```

The API layer communicates with application services, while the infrastructure layer handles persistence through Entity Framework Core.

---

## 🔑 API Endpoints

### Authentication

| Method | Endpoint                    | Access        | Description                                           |
| ------ | --------------------------- | ------------- | ----------------------------------------------------- |
| POST   | `/api/Auth/register`        | Public        | Register a new user                                   |
| POST   | `/api/Auth/login`           | Public        | Authenticate user and receive authentication response |
| GET    | `/api/Auth/profile`         | Authenticated | Get current user's profile                            |
| PUT    | `/api/Auth/profile`         | Authenticated | Update current user's profile                         |
| PUT    | `/api/Auth/change-password` | Authenticated | Change current user's password                        |

### Administration

| Method | Endpoint                | Access | Description             |
| ------ | ----------------------- | ------ | ----------------------- |
| POST   | `/api/Auth/assign-role` | Admin  | Assign a role to a user |
| GET    | `/api/Auth/users`       | Admin  | Get all users           |
| GET    | `/api/Auth/users/{id}`  | Admin  | Get a user by ID        |
| PUT    | `/api/Auth/users/{id}`  | Admin  | Update a user           |
| DELETE | `/api/Auth/users/{id}`  | Admin  | Delete a user           |

> The authentication and authorization endpoints above are implemented in `AuthController`, with public, authenticated, and Admin-protected operations.

---

## 🔐 Authentication & Authorization

The API uses **JWT Bearer Authentication** to secure protected endpoints.

### Authentication Flow

```text
Register
   │
   ▼
Login
   │
   ▼
JWT Token
   │
   ▼
Authorize in Swagger
   │
   ▼
Access Protected Endpoints
```

### Authorization Levels

**Public**

* User registration
* User login

**Authenticated Users**

* View profile
* Update profile
* Change password

**Admin**

* Assign roles
* View users
* View individual users
* Update users
* Delete users

The repository's authentication controller explicitly uses `[Authorize]` and `[Authorize(Roles = "Admin")]` to enforce these access levels.

---

## 🗄️ Database & Entity Framework Core

The project uses **Entity Framework Core 8 with Microsoft SQL Server**.

Database responsibilities are isolated in the Infrastructure layer through:

```text
Healthcare.Infrastructure/
└── Data/
    ├── ApplicationDbContext.cs
    └── ApplicationDbContextFactory.cs
```

EF Core migrations are maintained separately in:

```text
Migrations/
```

This allows database schema changes to be version-controlled and applied consistently across development environments.

The project references EF Core SQL Server, EF Core Design, and EF Core Tools packages.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

* [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
* Microsoft SQL Server or SQL Server LocalDB
* Visual Studio 2022 / VS Code / JetBrains Rider
* Entity Framework Core CLI tools

---

### 1. Clone the Repository

```bash
git clone https://github.com/arbab1406/HealthCareManagment.git

cd HealthCareManagment
```

---

### 2. Configure the Database

Update your database connection string in:

```text
Healthcare.API/appsetting.json
```

Example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=HealthcareManagementDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

> Use your own SQL Server connection string according to your local environment.

---

### 3. Install EF Core CLI

If `dotnet ef` is not already installed:

```bash
dotnet tool install --global dotnet-ef
```

Verify:

```bash
dotnet ef --version
```

---

### 4. Apply Database Migrations

Run:

```bash
dotnet ef database update
```

If you need to create a new migration:

```bash
dotnet ef migrations add MigrationName
```

Then apply it:

```bash
dotnet ef database update
```

---

### 5. Build the Project

```bash
dotnet build
```

---

### 6. Run the API

```bash
dotnet run
```

The API will start using the configured HTTPS profile.

---

## 📘 Swagger / OpenAPI

After starting the application, open:

```text
https://localhost:<port>/swagger
```

Swagger provides an interactive interface for:

* Viewing available endpoints
* Inspecting request and response models
* Testing API operations
* Authenticating with JWT
* Testing protected endpoints

For protected endpoints:

```text
1. Register a user
2. Login
3. Copy the JWT token
4. Click "Authorize" in Swagger
5. Enter the Bearer token
6. Test protected endpoints
```

---

## 📂 Project Structure

```text
HealthCareManagment/
│
├── Healthcare.API/
│   ├── controller/
│   │   └── AuthController.cs
│   ├── Program.cs
│   └── appsetting.json
│
├── Healthcare.Application/
│   ├── DTOs/
│   ├── Interfaces/
│   └── Services/
│
├── Healthcare.Domain/
│   ├── Entities/
│   └── enumss/
│
├── Healthcare.Infrastructure/
│   └── Data/
│       ├── ApplicationDbContext.cs
│       └── ApplicationDbContextFactory.cs
│
├── Migrations/
│
├── Properties/
│
├── HealthcareManagementSystem.csproj
├── HealthcareManagementSystem.sln
├── HealthcareManagementSystem.http
└── README.md
```

---

## 🔒 Security

Security is an important part of the API architecture.

The project implements:

* JWT Bearer authentication
* `[Authorize]` protected endpoints
* Role-based authorization
* ASP.NET Core Identity
* Password management
* Protected administrative operations
* Separation of authentication logic into an application service

### Production Recommendation

For production deployment, avoid committing sensitive credentials or JWT secrets directly into configuration files.

Prefer:

* .NET User Secrets for local development
* Environment variables
* Azure Key Vault or another secrets manager for production
* Secure SQL Server credentials

---

## 🧪 API Testing

Swagger can be used as the primary interactive API testing tool.

Recommended testing flow:

```text
Register User
      ↓
Login
      ↓
Receive JWT
      ↓
Authorize Swagger
      ↓
Test Authenticated APIs
      ↓
Test Admin APIs
```

---

## 🛠️ Development Notes

The project follows a practical layered approach rather than putting database and business logic directly inside controllers.

For example:

```text
Controller
    ↓
Application Interface
    ↓
Application Service
    ↓
Infrastructure / DbContext
    ↓
SQL Server
```

This makes responsibilities easier to understand and helps keep controllers focused on HTTP/API concerns.

---

## 🗺️ Future Improvements

Potential improvements for future versions include:

* [ ] Global exception handling middleware
* [ ] FluentValidation / centralized request validation
* [ ] Automated unit tests
* [ ] Integration tests
* [ ] Docker support
* [ ] Centralized logging
* [ ] API versioning
* [ ] Health checks
* [ ] CI/CD pipeline
* [ ] Production secrets management

---

## 🤝 Contributing

Contributions, suggestions, issues, and feature requests are welcome.

If you would like to improve the project:

```text
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Commit your changes
5. Push the branch
6. Open a Pull Request
```

---

## 📄 License

This project is available under the **MIT License**.

---

<div align="center">

### Built with ASP.NET Core, Entity Framework Core & SQL Server

**Developed by [Arbab Arif](https://github.com/arbab1406)**

</div>

