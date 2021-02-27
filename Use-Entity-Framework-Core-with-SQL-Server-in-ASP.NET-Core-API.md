This article explains how to set up an ASP.NET Core API to use Entity Framework (EF) Core with SQL Server database.
<br>
<br>

## **Install Entity Framework Core SQL Server provider**

Use NuGet Package Manager to install **Microsoft.EntityFrameworkCore.SqlServer** in the project.
<br>
<br>

## **Add connection string**

In the **appsettings.json** file, add the connection string for the SQL database. 

In the example below, CompanyDb is the name of the connection string. The connection is for the Company database.

**Json**
```json
"ConnectionStrings": {
    "CompanyDb": "Data Source=AddServerNameHere;Initial Catalog=AddDatabaseNameHere;Integrated Security=False;User Id=AddUserIdHere;Password=AddPasswordHere;MultipleActiveResultSets=True;Application Name=AddApplicationNameHere"
  }
```
<br>

## **Create data model and context class files**

1. Create a "/Model/Data" directory in the project.

2. In the directory that was created in the previous step, create a data model class file based on a table in SQL database.

In the example below, the DbEmployee class file is based on an Employee table from the Company database.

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

3. Create the context class file using the name of the database. Include the data model class and the table name it is based on.

In the example below, the CompanyDbContext is based on the Company database. The data model class DbEmployee and the Employee table name are used for model building. 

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

## **Configure SQL Server provider**
In the **Startup.cs** file, configure the SQL Server provider with the context class and connection string.

In the example below, the CompanyDbContext and CompanyDb connection string are used in the configuration. 

**C#**
```c#
using Microsoft.EntityFrameworkCore;

public IServiceProvider ConfigureServices(IServiceCollection services)        
{
    services.AddDbContext<CompanyDbContext>(options => options.UseSqlServer(Configuration.GetConnectionString("CompanyDb")));
}
```
<br>

## **Query database**
The context class can be used in the data access layer of the project to query the SQL database.

In the example below, the context class is used to query for employees having a specific ID.

**C#**
```c#
CompanyDbContext _context;

var employees = _context.Employees.Where(x => x.ID == empId);
```