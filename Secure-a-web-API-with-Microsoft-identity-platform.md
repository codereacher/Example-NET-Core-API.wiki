This article explains how to secure an ASP.NET Core web API with Microsoft identity platform.
<br>
<br>

## **Register an app in the Azure portal**

1. Navigate to [https://portal.azure.com](https://portal.azure.com) and sign in.

2. Go to **Azure Active Directory.**

3. Go to **App registrations** and then add a new registration for the web API. 

> If the web API will only be accessed by client apps on behalf of themselves and not on behalf of a signed-in user, then don't enter a redirect URI.
<br>

## **Define app roles**

1. Go to the **Manifest** of the app registration.

2. Add app roles targeted towards an **Application.** These app roles are treated as application permissions.

**Json**
```json
"appRoles": [
    {
      "allowedMemberTypes": [
        "Application"
      ],
      "description": "Allows the app to read book data without a signed-in user.",
      "id": "35td1280-462b-7240-39c1-8p4a2c50b7rn",
      "isEnabled": true,
      "displayName": "Read book data",
      "value": "Book.Read.All"
    },
    {
      "allowedMemberTypes": [
        "Application"
      ],
      "description": "Allows the app to read and write book data without a signed-in user.",
      "id": "47ea1575-859a-4941-89c9-0f7a6c30beac",
      "isEnabled": true,
      "displayName": "Read and write book data",
      "value": "Book.ReadWrite.All"
    }
  ],
```
<br>

## **Configure bearer token**

1. Go to the **App Settings** of the web API.

2. Add configuration code.

**Json**
```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "ClientId": "Add Client ID here",
    "TenantId": "Add Tenant ID here",
    "Issuer": "https://sts.windows.net/{Add Tenant ID here}/"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```
<br>

## **Add JwtBearer middleware and token validation code**

1. Go to the **Startup.cs** file of the web API.

2. Add code to use JwtBearer middleware and validate the token.

**C#**
```C#
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

IConfiguration _configuration;

public void ConfigureServices(IServiceCollection services)
{
  services.AddAuthentication(options =>
  {
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
  })
  .AddJwtBearer(o =>
  {
    o.Authority = _configuration["AzureAd:Issuer"];
    o.Audience = _configuration["AzureAd:ClientId"];
    o.RequireHttpsMetadata = false;
    o.TokenValidationParameters = new TokenValidationParameters
    {
      ValidateAudience = true,
      ValidateIssuer = true,
      ValidAudiences = new[] { o.Audience, "api://" + o.Audience },
      RoleClaimType = System.Security.Claims.ClaimTypes.Role
    };
  });
}
```

<br>

## **Add role checks**

1. Go to a **Controller** of the web API.

2. Add roles to the Authorize attribute at the controller and/or action level.

**C#**
```C#
[Authorize]
public class BooksController : Controller
{
    [Authorize(Roles = "Book.Read.All, Book.ReadWrite.All")]
    public ActionResult GetBooks()
    {
    }

    [Authorize(Roles = "Book.ReadWrite.All")]
    public ActionResult UpdateBook(string bookId)
    {
    }
}
```