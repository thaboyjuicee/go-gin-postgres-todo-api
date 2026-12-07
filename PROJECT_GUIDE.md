# Todo REST API - Build and Code Guide

This guide explains the project as a learning journey: what was built, why the code is split into layers, how a request moves through the app, and how to run the current API. The current project status is tracked in [PROJECT_STATUS.md](PROJECT_STATUS.md), and the larger planned architecture is shown in [REST-API-Request-Response-Flow.md](REST-API-Request-Response-Flow.md).

For detailed beginner explanations of Go syntax and what each source file is doing, continue with [CODE_WALKTHROUGH.md](CODE_WALKTHROUGH.md).

## What the project does

This is a Go HTTP API built with Gin and PostgreSQL. Users can register, log in, receive a JSON Web Token (JWT), and use that token to manage their own Todo records. PostgreSQL stores users and Todos. The Todo routes are protected by authentication middleware, and database queries include the authenticated user's ID to keep each user's records separate.

## How the project was built

The implementation grew in stages. Each stage added one layer to the request path before the next feature depended on it.

### 1. Start the HTTP server and database connection

The project began with `cmd/api/main.go` as the application entry point. It loads configuration, connects to PostgreSQL, creates a Gin router, and starts the HTTP server. The root `GET /` route returns a basic status response.

`internal/config/config.go` reads settings from environment variables and `.env`. `internal/database/postgres.go` parses the database URL, opens a `pgx` connection pool, and pings PostgreSQL so the app fails at startup if it cannot connect.

### 2. Create the Todo table and add Todo operations

The first migration creates the `todos` table. A Go Todo model describes the data returned by the API. Repository functions use SQL to create, list, fetch, update, and delete Todo records. Gin handlers parse requests, call those repository functions, and turn their results into HTTP responses.

This separation gives each part one main job:

- **Model:** the Go data shape for a Todo or user.
- **Repository:** SQL queries and database row scanning.
- **Handler:** HTTP input, validation, status codes, and JSON responses.
- **Router:** maps an HTTP method and URL path to a handler.

### 3. Add users and registration

The second migration creates `users`, including a UUID ID, a unique email, a password column, and timestamps. During registration, the handler hashes the submitted password with bcrypt before calling the repository. The database stores the hash, not the submitted plain-text password. The `User.Password` JSON tag is `-`, so the hash is omitted from API responses.

### 4. Add login and issue a token

The login handler finds a user by email and uses bcrypt to compare the submitted password with the stored hash. If they match, it signs an HS256 JWT containing the user's ID and email, with an expiration 24 hours later. The client receives the token and sends it on later protected requests.

### 5. Protect Todo routes and assign each Todo to its owner

The third migration adds a required `user_id` column and a foreign key from `todos.user_id` to `users.id`. The foreign key uses `ON DELETE CASCADE`, so deleting a user also removes that user's Todos.

`AuthMiddleware` checks the request's bearer token and puts its `user_id` claim into Gin's request context. The `/todos` route group uses this middleware. The Todo handlers get the ID from the context, and repository queries filter by both Todo ID (where needed) and user ID. This means a client cannot choose another owner by putting a different user ID in the request body.

## Request flow

```mermaid
flowchart TD
    Client[HTTP client] --> Router[Gin router]
    Router --> Register[POST /auth/register]
    Register --> Hash[Validate password and hash with bcrypt]
    Hash --> UserRepo[Create user in PostgreSQL]
    Router --> Login[POST /auth/login]
    Login --> Check[Find user and compare bcrypt hash]
    Check --> JWT[Sign HS256 JWT]
    JWT --> Client
    Client --> TodoGroup[Request with Authorization: Bearer token]
    TodoGroup --> Auth[JWT middleware validates token]
    Auth --> Handler[Todo handler reads user_id from context]
    Handler --> Repo[Todo repository filters by user_id]
    Repo --> DB[(PostgreSQL todos table)]
    DB --> Repo
    Repo --> Handler
    Handler --> Client
```

Registration and login are public because a user needs to create an account and obtain a token first. Todo routes require a valid token. The `/protected-test` route also uses the middleware to demonstrate that the authenticated user ID reaches a handler.

## Project layout

| Path | Purpose |
| --- | --- |
| `cmd/api/main.go` | Loads configuration, opens the database pool, registers routes, starts Gin. |
| `internal/config/config.go` | Loads `DATABASE_URL`, `PORT`, and `JWT_SECRET`. |
| `internal/database/postgres.go` | Creates and pings the PostgreSQL connection pool. |
| `internal/models/todo.go` | Todo fields and JSON/database tags. |
| `internal/models/user.go` | User fields; omits the stored password hash from JSON. |
| `internal/repository/todo_repository.go` | User-scoped SQL operations for Todo records. |
| `internal/repository/user_repository.go` | Inserts users and looks up users by email. |
| `internal/handlers/todo_handler.go` | Todo request parsing, user-context lookup, and responses. |
| `internal/handlers/user_handler.go` | Registration, password hashing, login, and JWT creation. |
| `internal/middleware/auth_middleware.go` | Reads and validates bearer JWTs and sets `user_id` in context. |
| `migrations/` | Sequential SQL migration pairs (`.up.sql` and `.down.sql`). |
| `scripts/migrate.ps1` | PowerShell wrapper for the `migrate` command line tool. |
| `.air.toml` | Air live-reload build and run configuration. |
| `.gitignore` | Excludes `.env` and generated files from Git. |

## Database schema and migrations

The project uses six-digit sequential migration names. The numeric prefix is the migration version recorded by `golang-migrate`.

1. `000001_create_todos_api_table` creates `todos` with an integer ID, title, completion flag, and timestamps.
2. `000002_create_users_api_table` creates `users` with a UUID ID, unique email, password hash column, and timestamps; it also creates an email index.
3. `000003_add_user_id_to_todos_table` adds the owner UUID and foreign key from Todos to users.

Each migration has an up file for applying the schema change and a down file for reversing it. Rolling back migration 3 removes the ownership column and relationship; rolling back migration 2 drops the users table; rolling back migration 1 drops the todos table. A down migration can remove data along with its table or column, so inspect its SQL before rolling back.

The last database check recorded migration version 3. Query the current version in your local database before relying on that snapshot.

## Configuration and setup

The project reads these environment variables. Create or update your local `.env` file in the API project directory. Keep real credentials and secrets out of Git.

```dotenv
DATABASE_URL=postgres://USER:URL_ENCODED_PASSWORD@localhost:5432/DB_NAME?sslmode=disable
PORT=3000
JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
```

When a password is embedded in a PostgreSQL URL, URL-encode reserved characters. For example, `@` becomes `%40`. `JWT_SECRET` is used to sign and validate tokens; choose a long, random value. The current config loader reads these settings but does not validate that they are present.

You need Go at the version required by `go.mod`, a running PostgreSQL server/database, and the `migrate` CLI. Air is optional and is only needed for automatic rebuilds while editing.

From the API project directory, apply migrations and start the app:

```powershell
# Apply any migrations not yet recorded in the database.
.\scripts\migrate.ps1 up

# Start the API.
go run ./cmd/api
```

The PowerShell migration script uses paths relative to the current working directory, so run it from the API project directory. To run with Air instead, use `air` from that directory if Air is installed.

## HTTP routes

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/` | Public | Returns a basic server/database status response. |
| `POST` | `/auth/register` | Public | Creates an account; password must be at least six characters in the current handler. |
| `POST` | `/auth/login` | Public | Verifies credentials and returns a JWT. |
| `POST` | `/todos` | Bearer token | Creates a Todo for the authenticated user. |
| `GET` | `/todos` | Bearer token | Lists the authenticated user's Todos, newest first. |
| `GET` | `/todos/:id` | Bearer token | Gets one of the authenticated user's Todos. |
| `PUT` | `/todos/:id` | Bearer token | Updates the provided `title` and/or `completed` value. |
| `DELETE` | `/todos/:id` | Bearer token | Deletes one of the authenticated user's Todos. |
| `GET` | `/protected-test` | Bearer token | Demonstrates middleware passing the authenticated user ID to a handler. |

Registration JSON uses `email` and `password`. Login uses the same fields. Todo creation requires `title`; `completed` is optional and defaults to false. Todo updates accept either or both fields, and pointers in the update input let the handler distinguish an omitted `completed` field from `"completed": false`.

## Calling the API from PowerShell

Register a user. Use your own email and a password with at least six characters:

```powershell
$registerBody = @{ email = 'learner@example.com'; password = 'change-this-password' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'http://localhost:3000/auth/register' -ContentType 'application/json' -Body $registerBody
```

Log in and keep the returned token in a variable for the current PowerShell session:

```powershell
$loginBody = @{ email = 'learner@example.com'; password = 'change-this-password' } | ConvertTo-Json
$loginResponse = Invoke-RestMethod -Method Post -Uri 'http://localhost:3000/auth/login' -ContentType 'application/json' -Body $loginBody
$token = $loginResponse.token
```

Use that token in the `Authorization` header for Todo requests. For example, create and then list a Todo:

```powershell
$headers = @{ Authorization = "Bearer $token" }
$todoBody = @{ title = 'Learn the repository layer'; completed = $false } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'http://localhost:3000/todos' -Headers $headers -ContentType 'application/json' -Body $todoBody
Invoke-RestMethod -Method Get -Uri 'http://localhost:3000/todos' -Headers $headers
```

For updates, send at least one of `title` or `completed` as JSON to `PUT /todos/{id}`. For deletion, send `DELETE /todos/{id}` with the same bearer header. The authenticated user can only address their own records; a Todo belonging to another user is treated as not found by the owner-scoped queries.

## Important behavior and current cleanup work

- The JWT lasts 24 hours. The configured secret is read by login and middleware, but config does not currently reject an empty secret.
- The current password minimum is six characters; this is basic validation, not a strong password policy.
- Several Todo handler error branches need `return` after writing an error response. In particular, create may continue after an insert error, get-by-ID may continue after a database error, and update/delete may continue after an invalid ID. Fix these before treating failure responses as reliable.
- Delete currently maps not-found by comparing error text. A typed error is a more robust way to tell the handler that no owned Todo was found.
- The server call `router.Run()` currently ignores its returned error. Config values are not validated at startup.
- Todo routes are now protected and use the token's owner ID, but the API has no automated test files yet.
- `GetUserByEmail()` returns the password hash internally for bcrypt verification. The User model's JSON tag prevents that hash from appearing in ordinary user JSON responses.

## Learning references within this repository

- [Current project status](PROJECT_STATUS.md) is a concise progress snapshot.
- [Request and response flow](REST-API-Request-Response-Flow.md) is the architecture diagram and planned route layout.
- This guide explains the implementation sequence and how the existing code works.
