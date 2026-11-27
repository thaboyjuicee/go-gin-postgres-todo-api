# Todo REST API — Current Project Status

## Purpose

This document records what is implemented in the Go Gin Todo REST API project today, how the existing pieces work, and what is still planned. It is a progress snapshot, not a claim that the full Todo API is complete.

## Current summary

The project currently starts a Gin HTTP server after loading configuration and connecting to PostgreSQL. It has one endpoint, `GET /`, which returns a small JSON status response. The server does not yet provide Todo or authentication endpoints.

## Implemented files

### `cmd/api/main.go`

This is the application entry point. Its startup sequence is:

1. Call `config.Load()` to get the database URL and HTTP port.
2. Call `database.Connect()` to create a PostgreSQL connection pool and ping the database.
3. Defer closing the pool until the process exits.
4. Create a Gin router with `gin.Default()`.
5. Disable trusted proxies with `router.SetTrustedProxies(nil)`.
6. Register `GET /` and start the server on the configured port.

The root handler returns JSON with a message, a success status, and the text `database: connected`. That database value reflects the successful connection check during startup; the handler does not query PostgreSQL on each request.

### `internal/config/config.go`

`Config` currently contains two settings:

- `DatabaseURL`, read from the `DATABASE_URL` environment variable.
- `Port`, read from the `PORT` environment variable.

`config.Load()` calls `godotenv.Load()` so a local `.env` file can populate environment variables. If `.env` is missing, it logs a warning and continues using variables already present in the process environment.

At this point, `Load()` does not validate that either setting is non-empty. A missing or malformed `DATABASE_URL` will fail later when the database connection is created. A missing `PORT` can also cause the server address to be invalid or unexpected.

### `internal/database/postgres.go`

`database.Connect()`:

1. Parses the URL with `pgxpool.ParseConfig`.
2. Creates a `pgxpool.Pool` with `pgxpool.NewWithConfig`.
3. Pings PostgreSQL to confirm a connection can be made.
4. Closes the pool and returns an error if the ping fails.
5. Returns the live pool when the check succeeds.

This proves that the app can establish a database connection during startup. The API does not yet run SQL queries or use the pool in a repository.

### `.air.toml`

Air watches Go files and rebuilds the API during development. The Windows build override targets `./cmd/api`, where the `main` package lives. The general build command also targets that package. `stop_on_error = true` prevents Air from trying to run the executable after a failed build.

The build command was verified successfully with:

```powershell
# Run from the API project directory.
go build -o ./tmp/main.exe ./cmd/api
```

### `REST-API-Request-Response-Flow.md`

This file is an architecture sketch for the intended API. It shows future auth routes, Todo routes, middleware, handlers, repositories, and database tables. Those layers are not implemented in the current source yet.

## Current request flow

```mermaid
%% This diagram shows only the code that currently exists.
flowchart LR
    Client[HTTP client] --> Gin[Gin router]
    Gin --> Root[GET / handler]
    Root --> Response[JSON status response]
    Startup[Application startup] --> Config[Load DATABASE_URL and PORT]
    Config --> Pool[Create and ping pgx pool]
    Pool --> Gin
```

The startup database connection happens before the router starts. The current `GET /` request itself does not access the database.

## Configuration template

The app expects these variable names. Keep the real `.env` file private and do not paste its secret values into tickets, chat, or Git.

```dotenv
# Replace placeholders locally; URL-encode reserved characters in the password.
DATABASE_URL=postgres://USER:URL_ENCODED_PASSWORD@localhost:5432/DB_NAME?sslmode=disable
PORT=3000
```

When a password is embedded in a PostgreSQL URL, reserved URL characters such as `@` must be percent-encoded (`@` becomes `%40`). A plain password variable does not need URL encoding; this requirement comes from placing the password inside a URL.

## PostgreSQL status observed during setup

The command `psql -U postgres` failed with `connection refused` on both IPv6 and IPv4 localhost addresses at port `5432`. That means the client could not find a server listening there; the error occurs before PostgreSQL can check a username or password.

At the time of inspection, `psql.exe` and `postgres.exe` were present, but no PostgreSQL Windows service was found and no process was listening on port `5432`. Start or install/configure the PostgreSQL server before expecting the API startup connection to succeed. The `.env` password format cannot fix a stopped server.

## Not implemented yet

- Todo model and database schema/migration SQL.
- Repository functions for Todo queries.
- HTTP handlers for creating, listing, retrieving, updating, and deleting Todos.
- Request validation and consistent API error responses.
- User registration and login.
- Password hashing, JWT creation/validation, and protected-route middleware.
- Database-backed health checks and request-level database use.
- Configuration validation, graceful server shutdown, and structured logging.
- Automated tests.

The `internal/handlers`, `internal/middleware`, `internal/models`, and `internal/repository` directories currently have no source files. The `migrations` directory also has no migration file yet.

## Suggested next implementation steps

1. Start PostgreSQL and verify a connection to the database in `DATABASE_URL`.
2. Validate `DATABASE_URL` and `PORT` during configuration loading.
3. Add the first SQL migration for the Todo table.
4. Implement the Todo model and repository operations.
5. Add Gin handlers and routes, then connect them to the repository.
6. Add request validation, API error responses, and tests.
7. Build registration/login and protected routes after the Todo flow works.

