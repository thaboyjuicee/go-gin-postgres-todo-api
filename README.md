# Go Gin PostgreSQL Todo API

A learning project: a REST API built with Go and Gin, PostgreSQL, bcrypt password hashing, and JWT authentication. Users can register, log in, and manage their own Todos through protected endpoints.

## Features

- User registration with bcrypt password hashing.
- Login that returns a 24-hour HS256 JWT.
- JWT-protected Todo routes with user-specific database queries.
- Todo create, list, retrieve, update, and delete operations.
- Sequential SQL migrations for the database schema.

## Requirements

- Go **1.27.3**, as declared in `go.mod`.
- PostgreSQL.
- The [`migrate` command-line tool](https://github.com/golang-migrate/migrate/blob/master/cmd/migrate/README.md).
- PowerShell for the included migration helper. Other shells can call `migrate` directly.
- [Air](https://github.com/air-verse/air) is optional and provides automatic rebuilds during development.

## Install Go modules and tools

From the repository directory, download the dependencies recorded in `go.mod` and `go.sum`:

```powershell
go mod download
```

The module file is the dependency manifest; Go reads it to install the pinned versions and their transitive dependencies. The main packages are Gin (`github.com/gin-gonic/gin`), pgx (`github.com/jackc/pgx/v5`), godotenv (`github.com/joho/godotenv`), bcrypt (`golang.org/x/crypto`), and JWT (`github.com/golang-jwt/jwt`).

Install the PostgreSQL migration CLI:

```powershell
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest
```

Air is optional. Install it only if you want live reload:

```powershell
go install github.com/air-verse/air@latest
```

Ensure Go's binary directory is in your `PATH`. Check its location with `go env GOPATH`; on Windows it is commonly `%USERPROFILE%\go\bin`.

## Configure PostgreSQL

Create a PostgreSQL database named `todo_api`, for example by running this in `psql`:

```sql
CREATE DATABASE todo_api;
```

Copy the safe template and edit the local file:

```powershell
Copy-Item .env.example .env
```

Example `.env` values:

```dotenv
DATABASE_URL=postgres://postgres:URL_ENCODED_PASSWORD@localhost:5432/todo_api?sslmode=disable
PORT=3000
JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
```

Replace all placeholders. URL-encode reserved characters in the password; for example, `@` becomes `%40`. Keep the real `.env` private and never commit it.

## Apply migrations and start the API

Run from the repository directory because the PowerShell helper uses relative paths and loads `.env` there:

```powershell
.\scripts\migrate.ps1 up
go run ./cmd/api
```

The API listens at `http://localhost:3000` when `PORT=3000`. With Air installed, run `air` from the project directory for live reload.

On macOS/Linux, export `DATABASE_URL` in your shell and apply migrations with `migrate -path migrations -database "$DATABASE_URL" up`.

## API routes

| Method | Path | Authentication | Purpose |
| --- | --- | --- | --- |
| `GET` | `/` | Public | Basic server status. |
| `POST` | `/auth/register` | Public | Register with email and password. |
| `POST` | `/auth/login` | Public | Verify credentials and receive a JWT. |
| `POST` | `/todos` | Bearer JWT | Create a Todo for the logged-in user. |
| `GET` | `/todos` | Bearer JWT | List the logged-in user's Todos. |
| `GET` | `/todos/:id` | Bearer JWT | Retrieve one of the user's Todos. |
| `PUT` | `/todos/:id` | Bearer JWT | Update the supplied `title` and/or `completed` field. |
| `DELETE` | `/todos/:id` | Bearer JWT | Delete one of the user's Todos. |
| `GET` | `/protected-test` | Bearer JWT | Demonstrate the authenticated user ID in handler context. |

The current registration handler requires a password of at least six characters. Todo creation requires `title`; `completed` defaults to `false`. An update must include at least one of `title` or `completed`.

## Example requests in PowerShell

Register an account and log in. The login response contains the token used for protected routes:

```powershell
$body = @{ email = 'learner@example.com'; password = 'replace-this-password' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'http://localhost:3000/auth/register' -ContentType 'application/json' -Body $body
$login = Invoke-RestMethod -Method Post -Uri 'http://localhost:3000/auth/login' -ContentType 'application/json' -Body $body
$token = $login.token
$headers = @{ Authorization = "Bearer $token" }
```

Create and list Todos:

```powershell
$todo = @{ title = 'Learn Go APIs'; completed = $false } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri 'http://localhost:3000/todos' -Headers $headers -ContentType 'application/json' -Body $todo
Invoke-RestMethod -Method Get -Uri 'http://localhost:3000/todos' -Headers $headers
```

For update and delete requests, replace `1` with an ID returned by the API:

```powershell
$update = @{ completed = $true } | ConvertTo-Json
Invoke-RestMethod -Method Put -Uri 'http://localhost:3000/todos/1' -Headers $headers -ContentType 'application/json' -Body $update
Invoke-RestMethod -Method Delete -Uri 'http://localhost:3000/todos/1' -Headers $headers
```

## Database migrations

Migrations apply in order:

1. `000001_create_todos_api_table` creates Todos.
2. `000002_create_users_api_table` creates users.
3. `000003_add_user_id_to_todos_table` links each Todo to its owner.

Each migration has an `.up.sql` file and a matching `.down.sql` file. Rolling back can remove tables, columns, or data; review the down SQL before running `down`. The helper also supports `create` and `force`. `force` changes the recorded migration version without running SQL, so use it only when you understand the actual schema and migration history.

## Project layout

```text
cmd/api/                 Application entry point and routes
internal/config/         Environment configuration
internal/database/       PostgreSQL connection pool
internal/handlers/       HTTP handlers
internal/middleware/     JWT authentication middleware
internal/models/         Todo and user structs
internal/repository/     PostgreSQL queries
migrations/              Sequential SQL migrations
scripts/                 PowerShell migration helper
PROJECT_GUIDE.md         Build stages and project explanation
CODE_WALKTHROUGH.md      Beginner-oriented source walkthrough
PROJECT_STATUS.md        Current implementation status
REST-API-Request-Response-Flow.md  Request flow diagram
```

## Current limitations

This is a learning project and has not been hardened for production use. Some Todo handler error paths need cleanup, configuration such as `JWT_SECRET` is not validated at startup, and the password policy is basic. See [PROJECT_STATUS.md](PROJECT_STATUS.md) for review notes and [CODE_WALKTHROUGH.md](CODE_WALKTHROUGH.md) for code explanations.

There is no license file yet. Choose and add a license before presenting this repository as licensed for reuse.
