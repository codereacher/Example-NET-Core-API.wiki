This article explains how to set up an ASP.NET Core web API to use Entity Framework (EF) Core with SQL Server database.
<br>
<br>

## **Install Entity Framework Core SQL Server provider**

Use NuGet Package Manager to install **Microsoft.EntityFrameworkCore.SqlServer** in the web API project.
<br>
<br>

## **Add connection string**

Go to the **appsettings.json** file and add the connection string for the SQL database. 

In the example below, CompanyDb is the name of the connection string.

**Json**
```json
"ConnectionStrings": {
    "CompanyDb": "Data Source=AddServerNameHere;Initial Catalog=AddDatabaseNameHere;Integrated Security=False;User Id=AddUserIdHere;Password=AddPasswordHere;MultipleActiveResultSets=True;Application Name=AddApplicationNameHere"
  }
```
<br>

## **Create class files**

1. Create a "/Model/Data" directory in the web API project.

2. In the directory that was created in the previous step, create a data model class file based on a table in SQL database.

In the example below, the DbEmployee class file is based on an Employee table.

**C#**
```c#
using System.ComponentModel.DataAnnotations;

namespace Company.API.Models.Data
{
    public class DbEmployee
    {
        [Key]
        public int Id { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public string MiddleName { get; set; }
        public string JobTitle { get; set; }
        public string Email { get; set; }
        public string Phone { get; set; }
    }
}
```
<br>

3. Create the context class file. Include the data model class and the table name it is based on.

**C#**
```c#
using Microsoft.EntityFrameworkCore;

namespace Company.API.Models.Data
{
    public class CompanyDbContext : DbContext
    {
        public CompanyDbContext(DbContextOptions<CompanyDbContext> options) : base(options)
        {
        }

        public DbSet<DbEmployee> Employees { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<DbEmployee>().ToTable("Employee");
        }
    }
}
```
<br>
<br>

More info to be added...