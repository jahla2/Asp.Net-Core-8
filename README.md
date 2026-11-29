# ASP.NET Core MVC — Category Management

A learning project demonstrating server-rendered web development and relational database integration with ASP.NET Core.

## Features

- Category listing, creation, editing and deletion
- Server-side model validation
- Entity Framework Core persistence and database migrations
- MVC controllers, models and Razor views

## Technology stack

C#, .NET 8, ASP.NET Core MVC, Entity Framework Core and SQL Server.

## Getting started

Prerequisites: .NET 8 SDK, a local SQL Server instance and a compatible Entity Framework Core CLI tool.

```bash
git clone https://github.com/jahla2/Asp.Net-Core-8.git
cd Asp.Net-Core-8
dotnet restore
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-local-development-connection-string>"
dotnet ef database update
dotnet run
```

Run the database migration only against your own local development database. Open the address printed by ASP.NET Core and navigate to `/Category`. Never commit connection credentials.

## Project structure

- `Controllers/` — request handling
- `Models/` — application models
- `Data/` and `Migrations/` — persistence and schema changes
- `Views/` and `wwwroot/` — web interface

## Status

Earlier learning project. The existing dependencies include preview-era EF Core packages; upgrading to supported stable dependencies and adding automated tests are recommended before production use.
