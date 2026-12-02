# Todo REST API - Project Status

## Purpose

This document describes what is implemented in the Go, Gin, and PostgreSQL Todo API, how the current code works, and what remains to be built. The project has a working server and database connection, but it is not yet a Todo CRUD API.

## Current status

- The API starts a Gin HTTP server after loading configuration and connecting to PostgreSQL.
- The only HTTP route currently implemented is `GET /`. It returns a JSON status response.
- The `todos` table migration has been applied to the `todo_api` database. At the last status check, the database reported migration version `20261130122025` as clean, and the table `todos` existed.
- There are no Todo model, repository, or handler implementations yet. The API does not read or write Todo rows.

## Implemented code

### `cmd/api/main.go`

This is the program entry point. It loads settings with `config.Load()`, connects to PostgreSQL using `database.Connect()`, and closes the connection pool when the program exits. It then creates a Gin router, disables trusted proxy settings, registers `GET /`, and starts the HTTP server on the configured port.

The root handler returns JSON containing a message, a success status, and `database: connected`. The database connection was checked during startup; the handler does not query PostgreSQL for each request. `router.Run()` currently has its returned error ignored, so a server startup or runtime error will not be reported through the application's error handling.

### `internal/config/config.go`

`Config` holds `DatabaseURL` and `Port`, read from the `DATABASE_URL` and `PORT` environment variables. `config.Load()` uses `godotenv.Load()` to load values from a local `.env` file. If loading `.env` fails, it logs a warning and continues with environment variables already set in the process.

The function currently returns a config without checking whether either setting is empty or valid. The database URL may fail later during connection setup, and an empty or invalid port can prevent the server from starting correctly.

### `internal/database/postgres.go`

`database.Connect()` parses the PostgreSQL URL, creates a `pgxpool.Pool`, and pings PostgreSQL. If parsing, pool creation, or pinging fails, it returns an error; if pinging fails, it closes the pool before returning. On success, it returns the pool. The application has not yet passed this pool into Todo query code because that code does not exist yet.

### `migrations/20261130122025_create_todos_api_table.up.sql`

The up migration creates a `todos` table with an integer ID, title, completion flag, and creation and update timestamps.

### `migrations/20261130122025_create_todos_api_table.down.sql`

The down migration removes the `todos` table with `DROP TABLE IF EXISTS todos;`. Rolling back this migration removes the table and any rows in it.

### `scripts/migrate.ps1`

This PowerShell helper loads settings from `.env` and runs the `migrate` CLI for `up`, `down`, `create`, and `force` commands. It currently reads `.env` and refers to `migrations` relative to the shell's current directory, so run it from the API project directory. It does not currently provide a `version` command or validate the migration CLI's exit status.

### `.air.toml`

Air is configured to watch Go source files and rebuild the API package at `./cmd/api`. Its Windows build command writes `tmp/main.exe`, and `stop_on_error = true` prevents Air from attempting to run after a failed build.

### `REST-API-Request-Response-Flow.md`

This is a planned architecture diagram. It shows future authentication routes, Todo routes, middleware, handlers, repositories, and database tables. These components should be treated as a design sketch, not as a description of working endpoints.

## Current request and startup flow

```mermaid
%% This diagram describes only behavior implemented in the current source.
flowchart LR
    Start[Application starts] --> Config[Load DATABASE_URL and PORT]
    Config --> Connect[Create and ping PostgreSQL pool]
    Connect --> Router[Create Gin router]
    Client[HTTP client] --> Root[GET /]
    Router --> Root
    Root --> Response[Return JSON status]
```

The application connects to PostgreSQL before starting the HTTP server. The `GET /` handler returns the status response without running a database query.

## Local configuration

The project expects these environment variables. Keep the real `.env` file private and out of Git.

```dotenv
# Replace placeholders locally. URL-encode reserved characters in the password.
DATABASE_URL=postgres://USER:URL_ENCODED_PASSWORD@localhost:5432/DB_NAME?sslmode=disable
PORT=3000
```

When a password is embedded in the URL, reserved URL characters must be percent-encoded. For example, encode `@` as `%40`. This applies because the password is part of a URL.

## Not implemented yet

- Todo model and Go types for request/response data.
- Repository functions that execute SQL for Todo records.
- Gin routes and handlers for creating, listing, getting, updating, and deleting Todos.
- Request validation and consistent HTTP error responses.
- Configuration validation and reporting errors from `router.Run()`.
- Graceful shutdown, structured logging, and automated tests.
- User registration, login, password hashing, JWTs, and protected routes.

The `internal/handlers`, `internal/middleware`, `internal/models`, and `internal/repository` directories currently have no source files.

## Suggested next steps

1. Define a Todo model in `internal/models` and understand how its fields relate to the SQL table.
2. Implement a repository function that inserts a Todo using the existing PostgreSQL pool.
3. Add a `POST /todos` handler that validates JSON, calls the repository, and returns the created Todo.
4. Add the remaining list, get, update, and delete operations.
5. Validate configuration, report server errors, and add tests as each layer is introduced.
6. Add authentication only after the Todo flow works end to end.
