# .NET 5 API + Angular 12 CRUD

A full-stack CRUD app for Books and Authors: an ASP.NET Core (.NET 5) Web API with Entity Framework Core, and an Angular 12 front end.

## Projects
| Project | Purpose |
|---|---|
| `GoodLawSoftwareCrud.Core` | Entities and interfaces |
| `GoodLawSoftwareCrud.EF` | EF Core `DbContext` and data access (SQL Server) |
| `GoodLawSoftwareCrud` | Web API with `AuthorsController` and `BooksController` |
| `GoodLawSoftwareUICrud` | Angular 12 front end |

## Run it
### API
1. Set the connection string in `GoodLawSoftwareCrud/appsettings.json`.
2. Create the database and run:
   ```bash
   dotnet ef database update --project GoodLawSoftwareCrud.EF --startup-project GoodLawSoftwareCrud
   dotnet run --project GoodLawSoftwareCrud
   ```

### Front end
```bash
cd GoodLawSoftwareUICrud
npm install
npm start
```
Then open http://localhost:4200.
