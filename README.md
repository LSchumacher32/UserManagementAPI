# UserManagementAPI

An ASP.NET Core Web API for managing users.
The project was created as a practice exercise for the fictional company
TechHive Solutions.

The API uses controllers and provides CRUD endpoints.
The endpoints can be called and tested via Swagger UI.

## Features

- Retrieve all users
- Retrieve a single user by ID
- Create users
- Update user data
- Delete users
- Validate input using Data Annotations
- Handle unexpected exceptions centrally
- Return general error responses in ProblemDetails format

## Technologies Used

- C# and ASP.NET Core
- Controller-based Web API
- Swashbuckle.AspNetCore for Swagger UI
- Data Annotations for input validation
- Exception handler middleware and ProblemDetails

The target framework and package versions are defined in the project file
UserManagementAPI.csproj.

## Project Structure

Key files:

- Program.cs: Service registration and middleware configuration
- Controllers/UserController.cs: CRUD endpoints
- Models/User.cs: User model and validation rules
- docs/TESTS.md: Test cases and documented results

## Running Locally

1. Clone the repository.
2. Open the solution or UserManagementAPI.csproj in Visual Studio.
3. Make sure the .NET SDK matching the target framework is installed.
4. Restore the NuGet packages and build the project.
5. Start the project with the HTTPS launch profile in the development environment.
6. Open the Swagger interface:

   https://localhost:<port>/swagger

You can find the port in Properties/launchSettings.json
or in the startup output.

In the current setup, Swagger UI is enabled only in the Development environment.

## Data Model

| Property | Type | Description |
|---|---|---|
| Id | int | Identifier assigned by the API |
| FirstName | string | First name, required |
| LastName | string | Last name, required |
| Email | string | Required, with email format validation |

Example for POST and PUT:

```json
{
  "firstName": "Max",
  "lastName": "Mustermann",
  "email": "max@example.com"
}
```

An ID does not need to be provided in the request body.
POST assigns it automatically. PUT uses the ID from the URL.

## Endpoints

| Method | Route | Description | Intended Status Codes |
|---|---|---|---|
| GET | /api/users | Retrieve all users | 200 |
| GET | /api/users/{id} | Retrieve a user by ID | 200, 404 |
| POST | /api/users | Create a user | 201, 400 |
| PUT | /api/users/{id} | Update a user | 200, 400, 404 |
| DELETE | /api/users/{id} | Delete a user | 204, 404 |

Route parameters for individual users are restricted to integers.

## Validation

Validation is performed on the User model:

- Required for first name, last name, and email
- EmailAddress for the email address

The controller uses the ApiController attribute.
Invalid model data automatically results in a
400 Bad Request response with field-specific error messages.

The email format check does not confirm that an address actually exists.

## Central Error Handling

Unexpected exceptions are handled centrally via UseExceptionHandler.
AddProblemDetails provides structured error responses.

For status code 500, a generic title and a generic
error message are returned. Internal exception messages and stack traces
are not included in this response.

Expected cases such as non-existent users are still handled
directly in the controller.

## Testing

Manual tests are performed via Swagger UI.

Test cases, expectations, and results confirmed so far are documented in
[docs/TESTS.md](docs/TESTS.md).

## Current Limitations

- Users are stored exclusively in a static in-memory list.
- All user data is lost after a restart.
- The ID counter starts again at 1 after a restart.
- The list and ID counter are not protected against concurrent write access.
- There is no database.
- There is no authentication or authorization.
- Duplicate email addresses are not prevented.
- Automated tests do not exist yet.

This project is a learning application and is not intended for
production handling of personal data.
