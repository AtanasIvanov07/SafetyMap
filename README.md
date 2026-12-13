# SafetyMap

A web app that maps crime statistics for Bulgarian cities. Visitors explore the data on an interactive map, registered users report incidents and follow neighborhoods, and admins manage the data and review reports.

> The statistics that ship with the project are generated sample data, not official police figures.

## Features

- **Interactive map** (Leaflet) with filters by crime type, a year slider, a population view and city comparison
- **Crime reports** from users, with up to 5 photos each (stored in Cloudinary); an admin approves or rejects each one, and the user is told by email
- **Neighborhood subscriptions** that send an email when the statistics change
- **Analytics dashboard** (Chart.js) with trends, category breakdowns and neighborhood rankings
- **Accounts** with email, Google or Facebook sign-in, password reset and two-factor authentication
- **Admin area** protected by roles

## Built with

ASP.NET Core 8 MVC, Entity Framework Core, SQL Server, ASP.NET Core Identity, Leaflet, Chart.js, Bootstrap, MailKit, Cloudinary, Docker

## Project structure

| Project | What it contains |
|---|---|
| `SafetyMapWeb` | Controllers, views and view models |
| `SafetyMap.Core` | Services, contracts and DTOs |
| `SafetyMapData` | Entities, EF Core configuration, migrations and seed data |
| `SafetyMap.Core.Tests`, `SafetyMapWeb.Tests` | NUnit tests for services and controllers |

## Run it with Docker

1. Copy `.env.example` to `.env` and fill in your own keys. The database password must match `MSSQL_SA_PASSWORD` in `docker-compose.yml`.
2. Start the app and the database:

   ```bash
   docker compose up --build
   ```

3. Open http://localhost:8080. The database is created and seeded on first start.

## Run the tests

```bash
dotnet test
```

## License

[MIT](LICENSE)
