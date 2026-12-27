# StudentManagementMVC

Beginner-friendly ASP.NET Core MVC student and country management project.

## Requirements
- .NET 10 SDK
- Visual Studio 2026 or Visual Studio Code
- SQL Server LocalDB (or change the connection string to your SQL Server instance)

## Run
1. Open `StudentManagementMVC.csproj` in Visual Studio.
2. Restore NuGet packages.
3. Check the connection string in `appsettings.json`.
4. Open Package Manager Console and run:

   Add-Migration InitialCreate
   Update-Database

   Alternatively, from the project folder run:
   dotnet tool install --global dotnet-ef
   dotnet ef migrations add InitialCreate
   dotnet ef database update

5. Run the application (F5 or `dotnet run`).

## Important
- Add countries first, then add students and select a country.
- A country cannot be deleted while students reference it.
- The dashboard's Active Students card currently counts all student records; add an enrollment status property if you need true active/inactive tracking.
- Bootstrap and unobtrusive validation scripts are loaded from CDNs, so internet access is needed for those assets.
