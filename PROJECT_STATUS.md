# Todo REST API - Project Status

## Purpose

This document describes what is implemented in the Go, Gin, and PostgreSQL Todo API, how the current code works, and what remains to be built. The project can create, list, and retrieve one Todo through HTTP, but update and delete operations are not implemented.

## Current status

- The API starts a Gin HTTP server after loading configuration and connecting to PostgreSQL.
- It has a `GET /` status route, a `POST /todos` create route, a `GET /todos` list route, and a `GET /todos/:id` detail route.
- The `todos` table migration is applied to the `todo_api` database. At the last status check, the database reported migration version `20261130122025` as clean, and the `todos` table existed.
- `POST /todos` accepts JSON, inserts a Todo row, and returns the inserted Todo.
- `GET /todos` reads all Todo rows from PostgreSQL, ordered newest first, and returns them as JSON.
- Updating and deleting Todos are not implemented.

## Implemented code

### `cmd/api/main.go`

This is the program entry point. It loads settings with `config.Load()`, connects to PostgreSQL using `database.Connect()`, and closes the connection pool when the program exits. It creates a Gin router, disables trusted proxy settings, registers `GET /`, `POST /todos`, `GET /todos`, and `GET /todos/:id`, and starts the HTTP server on the configured port.

The root handler returns JSON with a message, a success status, and `database: connected`. The database connection is checked during startup; the root handler does not query PostgreSQL for every request. The Todo handler receives the connection pool so it can access the database. `router.Run()` currently has its returned error ignored, so a server startup or runtime error is not handled by the application.

### `internal/config/config.go`

`Config` holds `DatabaseURL` and `Port`, read from the `DATABASE_URL` and `PORT` environment variables. `config.Load()` uses `godotenv.Load()` to load values from a local `.env` file. If loading `.env` fails, it logs a warning and continues with environment variables already set in the process.

The function currently returns a config without checking whether either setting is empty or valid. A missing or malformed database URL will fail later during connection setup. An empty or invalid port can prevent the server from starting correctly.

### `internal/database/postgres.go`

`database.Connect()` parses the PostgreSQL URL, creates a `pgxpool.Pool`, and pings PostgreSQL. If parsing, pool creation, or pinging fails, it returns an error; if pinging fails, it closes the pool before returning. On success, it returns the pool. The pool is used by the Todo repository to execute database queries.

### `internal/models/todo.go`

The `models.Todo` struct represents a row from the `todos` table. It has fields for the ID, title, completion state, and creation and update timestamps. The struct tags are currently malformed: the intended JSON and database tags are combined inside one `json` tag. JSON output may therefore use Go field names such as `ID` instead of intended names such as `id`. The repository scans query results into fields explicitly, so it does not currently rely on database tags.

### `internal/repository/todo_repository.go`

`repository.CreateTodo()` takes a PostgreSQL connection pool, a title, and a completion state. It creates a context with a five-second timeout, runs a parameterized `INSERT`, and uses `RETURNING` to receive the new row's ID and timestamps along with the submitted values. It scans those values into a `models.Todo` and returns the populated Todo or the database error. Parameter placeholders (`$1`, `$2`) keep input values separate from the SQL text.

`repository.GetAllTodos()` also uses a five-second context timeout. It selects the Todo columns, sorts by `created_at DESC` (newest first), scans each row into a `models.Todo`, and checks for errors while iterating through the result rows. It returns an empty slice when there are no records.

`repository.GetTodoByID()` uses a parameterized query to select one Todo by its ID. It scans the result into a `models.Todo`; if the ID does not exist, PostgreSQL's no-row result is returned to the handler for a 404 response.

### `internal/handlers/todo_handler.go`

`CreateTodoInput` defines the accepted JSON fields: a required title and an optional completion value. `CreateTodoHandler()` binds and validates the request body, calls the repository, returns HTTP 400 if binding or required-field validation fails, and returns HTTP 500 if the database insert fails. On success, it returns the Todo inside a `data` object with HTTP 200. HTTP 201 is the usual response for a successful resource creation and is a small improvement to make.

`GetAllTodosHandler()` calls `repository.GetAllTodos()`. It returns HTTP 500 if the query fails; otherwise, it returns the Todo slice inside a `data` object with HTTP 200.

`GetTodoByIDHandler()` reads the `id` path parameter and converts it to an integer. A value that cannot be parsed returns HTTP 400. A missing row returns HTTP 404, while a successful lookup returns the Todo with HTTP 200. **Review note:** the unexpected database-error branch sends HTTP 500 but does not return afterward, so the handler may continue and attempt to send a second HTTP 200 response. Add a `return` after sending the 500 response.

### Database migrations

`migrations/20261130122025_create_todos_api_table.up.sql` creates the `todos` table with an ID, title, completion flag, and creation and update timestamps. The matching down migration contains `DROP TABLE IF EXISTS todos;`; rolling it back removes the table and its rows.

### `scripts/migrate.ps1`

This PowerShell helper loads settings from `.env` and runs the `migrate` CLI for `up`, `down`, `create`, and `force` commands. It currently reads `.env` and refers to `migrations` relative to the shell's current directory, so run it from the API project directory. It does not currently provide a `version` command or validate the migration CLI's exit status.

### `.air.toml`

Air is configured to watch Go source files and rebuild the API package at `./cmd/api`. Its Windows build command writes `tmp/main.exe`, and `stop_on_error = true` prevents Air from attempting to run after a failed build.

### `REST-API-Request-Response-Flow.md`

This is a planned architecture diagram. It includes future authentication routes, Todo routes, middleware, handlers, repositories, and database tables. These components should be treated as a design sketch unless they are also described as implemented in this document.

## Current request and startup flow

```mermaid
%% This diagram describes behavior implemented in the current source.
flowchart LR
    Start[Application starts] --> Config[Load DATABASE_URL and PORT]
    Config --> Connect[Create and ping PostgreSQL pool]
    Connect --> Router[Create Gin router]
    Client[HTTP client] --> Root[GET /]
    Router --> Root
    Root --> RootResponse[Return JSON status]
    Client --> Create[POST /todos with JSON]
    Router --> Create
    Create --> Handler[Bind and validate input]
    Handler --> Repository[Insert Todo]
    Repository --> Database[(PostgreSQL todos table)]
    Database --> Repository
    Repository --> Handler
    Handler --> Created[Return Todo JSON]
    Client --> List[GET /todos]
    Router --> List
    List --> ListHandler[Get all Todos]
    ListHandler --> ListRepository[Select Todo rows]
    ListRepository --> Database
    Database --> ListRepository
    ListRepository --> ListHandler
    ListHandler --> ListResponse[Return Todo list JSON]
    Client --> Detail[GET /todos/:id]
    Router --> Detail
    Detail --> DetailHandler[Parse ID and get Todo]
    DetailHandler --> DetailRepository[Select Todo by ID]
    DetailRepository --> Database
    Database --> DetailRepository
    DetailRepository --> DetailHandler
    DetailHandler --> DetailResponse[Return Todo or error]
```

The application connects to PostgreSQL before starting the HTTP server. `GET /` returns status without querying the database. `POST /todos` binds JSON input, inserts a row through the repository, and returns the inserted Todo. `GET /todos` selects all rows through the repository and returns them, sorted newest first. `GET /todos/:id` parses the path ID, selects one row, and returns it or an error response.

## Local configuration

The project expects these environment variables. Keep the real `.env` file private and out of Git.

```dotenv
# Replace placeholders locally. URL-encode reserved characters in the password.
DATABASE_URL=postgres://USER:URL_ENCODED_PASSWORD@localhost:5432/DB_NAME?sslmode=disable
PORT=3000
```

When a password is embedded in the URL, reserved URL characters must be percent-encoded. For example, encode `@` as `%40`. This applies because the password is part of a URL.

## Not implemented yet

- Correct, separate JSON and database tags on the Todo model.
- Todo routes and repository functions for updating and deleting records.
- Return immediately after sending an unexpected database error from `GetTodoByIDHandler()`.
- Validation for whitespace-only titles and consistent API error responses.
- HTTP 201 for successful Todo creation.
- Configuration validation and error handling for `router.Run()`.
- Graceful server shutdown, structured logging, and automated tests.
- User registration, login, password hashing, JWTs, and protected routes.

The `internal/middleware` directory currently has no source files. Authentication and protected routes remain planned.

## Suggested next steps

1. Add the missing `return` after the 500 response in `GetTodoByIDHandler()`.
2. Correct the Todo struct tags and inspect JSON returned by the Todo endpoints.
3. Return HTTP 201 for successful creation and decide how to validate whitespace-only titles.
4. Add update and delete repository operations and handlers.
5. Validate configuration, handle server errors, and add tests as each layer is introduced.
6. Add authentication after the Todo flow works end to end.
