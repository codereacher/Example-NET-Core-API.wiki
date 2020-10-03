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

App roles are treated as application permissions.

1. Go to the **Manifest** of the app registration.

2. Add app roles targeted towards an **Application.**

**Json**
```json
"appRoles": [
    {
      "allowedMemberTypes": [
        "Application"
      ],
      "displayName": "Allows the app to read book data without a signed-in user.",
      "id": "35td1280-462b-7240-39c1-8p4a2c50b7rn",
      "isEnabled": true,
      "description": "Read book data without a signed-in user.",
      "value": "Book.Read.All"
    },
    {
      "allowedMemberTypes": [
        "Application"
      ],
      "displayName": "Allows the app to read and write book data without a signed-in user.",
      "id": "47ea1575-859a-4941-89c9-0f7a6c30beac",
      "isEnabled": true,
      "description": "Read and write book data without a signed-in user.",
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
    "TenantId": "Add Tenant ID here"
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

## **Add token validation code**

To be added...

<br>

## **Verify app roles**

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