# Todo REST API - Project Status

## Purpose

This document describes what is implemented in the Go, Gin, and PostgreSQL Todo API, how the current code works, and what remains to be built. The API supports Todo CRUD operations, user registration and login, and JWT-protected Todo routes scoped to the authenticated user.

For the step-by-step build process, code explanations, setup, and API examples, see [PROJECT_GUIDE.md](PROJECT_GUIDE.md).
For explanations of Go syntax and how each source file works, see [CODE_WALKTHROUGH.md](CODE_WALKTHROUGH.md).

## Current status

- The API starts a Gin HTTP server after loading configuration and connecting to PostgreSQL.
- It has a `GET /` status route, Todo create/list/detail/update/delete routes, and `POST /auth/register` and `POST /auth/login` authentication routes.
- Migrations use six-digit sequential versions: `000001` creates `todos`, `000002` creates `users`, and `000003` adds the Todo owner relationship.
- At the latest database check, the migration CLI reported version `3`; `todos.user_id` exists and the database contains two Todo rows.
- `POST /todos` accepts JSON, inserts a Todo row, and returns the inserted Todo.
- `GET /todos` reads all Todo rows from PostgreSQL, ordered newest first, and returns them as JSON.
- `GET /todos/:id` retrieves one Todo by ID; `PUT /todos/:id` updates its title and/or completion state.
- `DELETE /todos/:id` calls PostgreSQL to remove the matching Todo. Its current not-found error handling needs correction; see the review notes below.
- `POST /auth/register` validates a password, hashes it with bcrypt, inserts the new user, and returns the created user without its password hash.
- `POST /auth/login` looks up a user by email, verifies the submitted password with bcrypt, and returns a signed JWT on success.
- All `/todos` routes are grouped behind JWT middleware. Todo queries include the authenticated user's ID so users only access their own Todos.
- `GET /protected-test` remains as a demonstration of the middleware and request context.

## Implemented code

### `cmd/api/main.go`

This is the program entry point. It loads settings with `config.Load()`, connects to PostgreSQL using `database.Connect()`, and closes the connection pool when the program exits. It creates a Gin router, disables trusted proxy settings, registers the public root, registration, and login routes, then creates a `/todos` route group with `middleware.AuthMiddleware(cfg)`. The create, list, detail, update, and delete routes are registered in that protected group. `GET /protected-test` also uses the middleware. The server then starts on the configured port.

The root handler returns JSON with a message, a success status, and `database: connected`. The database connection is checked during startup; the root handler does not query PostgreSQL for every request. The Todo handler receives the connection pool so it can access the database. `router.Run()` currently has its returned error ignored, so a server startup or runtime error is not handled by the application.

### `internal/config/config.go`

`Config` holds `DatabaseURL`, `Port`, and `JWTSecret`, read from the `DATABASE_URL`, `PORT`, and `JWT_SECRET` environment variables. `config.Load()` uses `godotenv.Load()` to load values from a local `.env` file. If loading `.env` fails, it logs a warning and continues with environment variables already set in the process.

The function currently returns a config without checking whether settings are empty or valid. A missing or malformed database URL will fail later during connection setup. An empty or invalid port can prevent the server from starting correctly. A missing `JWT_SECRET` is not rejected, although login and middleware use it to sign and validate tokens.

### `internal/database/postgres.go`

`database.Connect()` parses the PostgreSQL URL, creates a `pgxpool.Pool`, and pings PostgreSQL. If parsing, pool creation, or pinging fails, it returns an error; if pinging fails, it closes the pool before returning. On success, it returns the pool. The pool is used by the Todo repository to execute database queries.

### `internal/models/todo.go`

The `models.Todo` struct represents a row from the `todos` table. It has fields for the ID, title, completion state, timestamps, and owning user's UUID. Its JSON tags control response field names, and its separate database tags label columns. The repository scans query results explicitly, so it does not currently rely on the database tags.

### `internal/models/user.go`

The `models.User` struct represents a user record with a string UUID, email, password hash, and timestamps. The timestamps use `time.Time`, matching PostgreSQL's timestamp columns. The password field has `json:"-"`, so it is omitted from JSON responses.

### `internal/repository/todo_repository.go`

`repository.CreateTodo()` takes a PostgreSQL connection pool, a title, a completion state, and the authenticated user's ID. It creates a context with a five-second timeout, runs a parameterized `INSERT`, and returns the created Todo including its owner ID. Parameter placeholders keep input values separate from the SQL text.

`repository.GetAllTodos()` also uses a five-second context timeout. It selects only rows whose `user_id` matches the authenticated user, sorts by `created_at DESC` (newest first), scans each row into a `models.Todo`, and checks for errors while iterating through the result rows. It returns an empty slice when that user has no records.

`repository.GetToDoByID()` selects a Todo by both its ID and owner ID, so one user cannot retrieve another user's Todo. If no matching row exists, PostgreSQL's no-row result is returned to the handler.

`repository.UpdateToDo()` uses a parameterized `UPDATE` query constrained by both Todo ID and owner ID. It replaces the title and completion value, updates `updated_at`, and returns the updated row.

`repository.DeleteToDo()` runs a parameterized `DELETE` constrained by Todo ID and owner ID. It checks `RowsAffected()` and returns an error if no Todo belonging to that user was deleted.

`repository.CreateUser()` inserts an email and password hash into the `users` table, then scans the generated user ID and timestamps into the user model. `repository.GetUserByEmail()` retrieves a user, including the password hash, by email; it provides groundwork for login but no login handler calls it yet.

### `internal/handlers/todo_handler.go`

`CreateTodoInput` defines the accepted JSON fields: a required title and an optional completion value. The Todo handlers read `user_id` from the Gin context set by JWT middleware and pass it to user-scoped repository functions. `CreateTodoHandler()` returns HTTP 400 for invalid JSON and HTTP 201 with the created Todo on success. **Review note:** after sending HTTP 500 for a database insert failure, it does not return, so it may continue and attempt a 201 response.

`GetAllTodosHandler()` calls `repository.GetAllTodos()` with the authenticated user's ID. It returns HTTP 500 if the query fails; otherwise, it returns that user's Todo slice directly as JSON with HTTP 200.

`GetToDoByIDHandler()` reads and parses the `id` path parameter, then retrieves a Todo only if it belongs to the authenticated user. It returns HTTP 400 for an unparsable ID, HTTP 404 when no owned Todo matches, and the Todo directly as JSON with HTTP 200. **Review note:** after sending HTTP 500 for an unexpected database error, it does not return before attempting an HTTP 200 response.

`UpdateTodoInput` uses pointers for `title` and `completed` so the handler can distinguish an omitted field from an explicit value such as `completed: false`. `UpdateToDoHandler()` parses the path ID, binds JSON, requires at least one editable field, loads the existing Todo owned by the authenticated user to preserve omitted fields, then calls the update repository function. It returns the updated Todo directly as JSON with HTTP 200. **Review note:** after sending HTTP 400 for an invalid ID, it needs a `return` so it does not continue processing the request.

`DeleteToDoHandler()` parses the path ID and deletes only a Todo owned by the authenticated user. It returns a success message after deletion. The not-found check now matches the repository's error text, but matching error strings is brittle. **Review note:** it needs returns after sending HTTP 400 or HTTP 500 to avoid continuing and attempting another response.

### `internal/handlers/user_handler.go`

`CreateUserHandler()` serves `POST /auth/register`. It binds a JSON email and password, rejects passwords shorter than six characters, hashes accepted passwords with bcrypt, and calls `repository.CreateUser()`. It returns HTTP 201 with the created user; the model excludes the password hash from JSON. It currently detects duplicate emails by searching the database error message and returns HTTP 400. Email format validation is not implemented.

`LoginHandler()` serves `POST /auth/login`. It looks up the user by email and compares the submitted password with the stored bcrypt hash. It returns the same HTTP 401 response for an unknown email or incorrect password. On success, it signs an HS256 JWT containing `user_id`, `email`, and an expiration 24 hours in the future, then returns the token as JSON.

### `internal/middleware/auth_middleware.go`

`AuthMiddleware()` requires an `Authorization` header in `Bearer <token>` form, parses the JWT using the configured secret, accepts only HS256 tokens, checks token validity, reads the `user_id` claim, and stores that ID in Gin's context before calling the next handler. Missing, malformed, invalid, or expired tokens receive HTTP 401 and the request is aborted. It is applied to the entire `/todos` route group and to `GET /protected-test`. The middleware also performs a manual expiration check when `exp` is a numeric claim.

`TestProtectedHandler()` reads `user_id` from Gin's context and returns it with a success message. It exists to demonstrate the middleware-to-handler flow.

### Database migrations

The project now uses sequential migration filenames instead of timestamp versions:

- `migrations/000001_create_todos_api_table.up.sql` creates the `todos` table with an ID, title, completion flag, and creation and update timestamps. Its down migration drops `todos`.
- `migrations/000002_create_users_api_table.up.sql` creates the `users` table with a UUID ID, unique email, password field, and timestamps. It also creates an index on email. Its down migration drops `users`.
- `migrations/000003_add_user_id_to_todos_table.up.sql` adds a required `user_id` UUID to each Todo and a foreign key to `users(id)` with `ON DELETE CASCADE`. Its down migration removes the foreign key and column.

All three migrations have been applied in the `todo_api` database, which reported migration version `3` at the latest check. The database had the `user_id` column and two Todo rows.

### `scripts/migrate.ps1`

This PowerShell helper loads settings from `.env` and runs the `migrate` CLI for `up`, `down`, `create`, and `force` commands. The create command uses `-seq`, matching the project's sequential migration filenames. It currently reads `.env` and refers to `migrations` relative to the shell's current directory, so run it from the API project directory. It does not currently provide a `version` command or validate the migration CLI's exit status.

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
    Router --> TodoAuth[JWT middleware for /todos]
    TodoAuth --> Create
    Create --> Handler[Bind and validate input]
    Handler --> Repository[Insert Todo]
    Repository --> Database[(PostgreSQL todos table)]
    Database --> Repository
    Repository --> Handler
    Handler --> Created[Return Todo JSON]
    Client --> List[GET /todos]
    TodoAuth --> List
    List --> ListHandler[Get all Todos]
    ListHandler --> ListRepository[Select Todo rows]
    ListRepository --> Database
    Database --> ListRepository
    ListRepository --> ListHandler
    ListHandler --> ListResponse[Return Todo list JSON]
    Client --> Detail[GET /todos/:id]
    TodoAuth --> Detail
    Detail --> DetailHandler[Parse ID and get Todo]
    DetailHandler --> DetailRepository[Select Todo by ID]
    DetailRepository --> Database
    Database --> DetailRepository
    DetailRepository --> DetailHandler
    DetailHandler --> DetailResponse[Return Todo or error]
    Client --> Update[PUT /todos/:id with JSON]
    TodoAuth --> Update
    Update --> UpdateHandler[Validate ID and partial input]
    UpdateHandler --> DetailRepository
    UpdateHandler --> UpdateRepository[Update Todo row]
    UpdateRepository --> Database
    Database --> UpdateRepository
    UpdateRepository --> UpdatedResponse[Return updated Todo]
    Client --> Delete[DELETE /todos/:id]
    TodoAuth --> Delete
    Delete --> DeleteHandler[Parse ID and delete Todo]
    DeleteHandler --> DeleteRepository[Delete Todo row]
    DeleteRepository --> Database
    Database --> DeleteRepository
    DeleteRepository --> DeleteHandler
    DeleteHandler --> DeleteResponse[Return success or error]
    Client --> Register[POST /auth/register with JSON]
    Router --> Register
    Register --> RegisterHandler[Validate email and password]
    RegisterHandler --> Hash[Hash password with bcrypt]
    Hash --> UserRepository[Insert user]
    UserRepository --> UserDatabase[(PostgreSQL users table)]
    UserDatabase --> UserRepository
    UserRepository --> RegisterHandler
    RegisterHandler --> RegisterResponse[Return user without password hash]
    Client --> Login[POST /auth/login with JSON]
    Router --> Login
    Login --> LoginHandler[Look up user and compare password]
    LoginHandler --> UserRepository
    LoginHandler --> SignJWT[Sign 24-hour JWT]
    SignJWT --> LoginResponse[Return token]
    Client --> ProtectedTest[GET /protected-test with Bearer token]
    Router --> ProtectedTest
    ProtectedTest --> AuthMiddleware[Validate JWT]
    AuthMiddleware --> ProtectedHandler[Read user_id from context]
    ProtectedHandler --> ProtectedResponse[Return protected response]
```

The application connects to PostgreSQL before starting the HTTP server. `GET /` returns status without querying the database. Requests to the `/todos` route group pass through JWT middleware, which places the authenticated user ID in the request context. Repository queries use that ID to limit Todo reads and changes to the owner's records. Registration hashes and stores the password. Login verifies the password against the stored bcrypt hash and returns an HS256 JWT that expires after 24 hours. `GET /protected-test` also demonstrates access to the user ID claim.

## Local configuration

The project expects these environment variables. Keep the real `.env` file private and out of Git. Use a long, random value for `JWT_SECRET`.

```dotenv
# Replace placeholders locally. URL-encode reserved characters in the password.
DATABASE_URL=postgres://USER:URL_ENCODED_PASSWORD@localhost:5432/DB_NAME?sslmode=disable
PORT=3000
JWT_SECRET=REPLACE_WITH_A_LONG_RANDOM_SECRET
```

When a password is embedded in the URL, reserved URL characters must be percent-encoded. For example, encode `@` as `%40`. This applies because the password is part of a URL.

## Not implemented yet

- Correct error handling and missing `return` statements in the Create, Get, Update, and Delete handlers.
- Validation for whitespace-only titles and consistent API error responses.
- Configuration validation and error handling for `router.Run()`.
- Graceful server shutdown, structured logging, and automated tests.
- Email format validation and a stronger password policy.
- JWT secret validation and additional API hardening.

The middleware package contains JWT validation and is already wired to the Todo route group.

## Suggested next steps

1. Add the missing `return` statements after errors in the Create, Get, Update, and Delete handlers.
2. Replace Delete handler's string-based not-found detection with a typed error.
3. Inspect JSON returned by the Todo endpoints and validate blank or whitespace-only titles.
4. Validate configuration, handle server errors, and add tests as each layer is introduced.
5. Validate `JWT_SECRET` and continue hardening authentication and authorization.
