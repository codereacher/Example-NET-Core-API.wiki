This article explains how to set up an ASP.NET Core web API to use Entity Framework (EF) Core with SQL Server database.
<br>
<br>

## **Install Entity Framework Core SQL Server provider**

Use NuGet Package Manager to install **Microsoft.EntityFrameworkCore.SqlServer** in your web API project.
<br>
<br>

## **Add connection string**

Go to the **appsettings.json** file and add the connection string for the SQL database. 

In the example below, "CompanyDb" is the name of the connection string.

**Json**
```json
"ConnectionStrings": {
    "CompanyDb": "Data Source=AddServerNameHere;Initial Catalog=AddDatabaseNameHere;Integrated Security=False;User Id=AddUserIdHere;Password=AddPasswordHere;MultipleActiveResultSets=True;Application Name=AddApplicationNameHere"
  }
```
<br>
<br>
More info to be added...