# Microshop Database First API

This is a simple ASP.NET Core Web API exercise using the Database First approach with Entity Framework Core.

The project is based on an existing SQL Server database called `OrderDb`. Entity Framework Core is used to scaffold the database tables into C# model classes and a `DbContext`.

## Purpose

The purpose of this project is to practice:

* ASP.NET Core Web API
* Entity Framework Core
* Database First development
* SQL Server LocalDB
* Basic API endpoints with controllers

## Technologies

* .NET 10
* ASP.NET Core Web API
* Entity Framework Core
* SQL Server LocalDB
* Microsoft.EntityFrameworkCore.SqlServer

## Database

The project uses the following local database connection:

```text
Server=(localdb)\MSSQLLocalDB;Database=OrderDb;Trusted_Connection=True;TrustServerCertificate=True;
```

The database models were generated using Entity Framework Core scaffolding.

## Example API URLs

```text
GET https://localhost:7116/api/customers
GET https://localhost:7116/api/customers/2
```

## Notes

This project is only a learning exercise. It is not intended for production use.

For this exercise, JSON reference cycles are ignored in `Program.cs` to avoid serialization problems caused by navigation properties between related database entities.
