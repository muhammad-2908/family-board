# FamilyBoard

A simple family task management solution built with **ASP.NET Core Web API + Blazor WebAssembly**.

This project is structured as a multi-layer .NET solution with:
- A backend API for managing family members
- A Blazor client UI for members/tasks pages
- SQL project scripts for database schema (`Member`, `Task`)
- Layered architecture (`Core`, `Domain`, `DataLayer`, `Services`, `WebApi`, `WebClient`)

---

## Solution Structure

- `WebApi` - ASP.NET Core API (controllers, validation, DI, Swagger)
- `WebClient` - Blazor WebAssembly frontend
- `Core` - abstractions/interfaces and shared core concerns
- `Domain` - commands, query results, view models, data models
- `DataLayer` - EF Core context + repositories
- `Services` - business/service layer
- `Sql` - SQL database project and table scripts
- `FamilyTask.sln` - solution file

---

## Tech Stack

- .NET Core 3.1
- ASP.NET Core Web API
- Blazor WebAssembly
- Entity Framework Core (SQL Server)
- AutoMapper
- FluentValidation
- Swagger / Swashbuckle
- Blazorise + Bootstrap + FontAwesome

---

## Current Features

### Member Management (API + UI integration)
- Create member
- Update member
- Get all members
- Validation for create/update commands
- Data persisted via EF Core (`Member` table)

### Task UI (frontend demo state)
- Task list and filtering UI exists in `WebClient`
- Uses local sample JSON files in `wwwroot/sample-data`
- `Task` SQL table exists, but full API/service integration for tasks is not completed yet

---

## API Endpoints

Base URL (dev): `https://localhost:5001/api`

### Members
- `POST /members` - create member
- `PUT /members/{id}` - update member
- `GET /members` - get all members

Swagger UI:
- `https://localhost:5001/swagger/index.html`

---

## Prerequisites

- .NET Core SDK 3.1
- SQL Server / LocalDB
- Visual Studio 2019+ (recommended for this solution layout)

---

## Configuration

### API connection string

`WebApi/appsettings.json`:

```json
"ConnectionStrings": {
  "SqlDb": "Data Source=(localdb)\\ProjectsV13;Initial Catalog=family-task-db;Integrated Security=True;"
}