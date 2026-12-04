# Todo REST API - Project Status

## Purpose

This document describes what is implemented in the Go, Gin, and PostgreSQL Todo API, how the current code works, and what remains to be built. The API supports Todo CRUD operations, user registration, login, and a JWT-protected test route. Todo routes are not protected yet.

## Current status

- The API starts a Gin HTTP server after loading configuration and connecting to PostgreSQL.
- It has a `GET /` status route, Todo create/list/detail/update/delete routes, and `POST /auth/register` and `POST /auth/login` authentication routes.
- Migrations now use six-digit sequential versions: `000001` creates `todos`, and `000002` creates `users`.
- At the latest database check, the migration CLI reported version `2`; both the `todos` and `users` tables existed in the `todo_api` database.
- `POST /todos` accepts JSON, inserts a Todo row, and returns the inserted Todo.
- `GET /todos` reads all Todo rows from PostgreSQL, ordered newest first, and returns them as JSON.
- `GET /todos/:id` retrieves one Todo by ID; `PUT /todos/:id` updates its title and/or completion state.
- `DELETE /todos/:id` calls PostgreSQL to remove the matching Todo. Its current not-found error handling needs correction; see the review notes below.
- `POST /auth/register` validates a password, hashes it with bcrypt, inserts the new user, and returns the created user without its password hash.
- `POST /auth/login` looks up a user by email, verifies the submitted password with bcrypt, and returns a signed JWT on success.
- `GET /protected-test` uses JWT middleware to check a bearer token and returns the authenticated user ID from Gin's request context.

## Implemented code

### `cmd/api/main.go`

This is the program entry point. It loads settings with `config.Load()`, connects to PostgreSQL using `database.Connect()`, and closes the connection pool when the program exits. It creates a Gin router, disables trusted proxy settings, registers the root route, Todo routes, `POST /auth/register`, `POST /auth/login`, and `GET /protected-test`, then starts the HTTP server on the configured port. The protected test route uses `middleware.AuthMiddleware(cfg)`; the Todo routes currently do not.

The root handler returns JSON with a message, a success status, and `database: connected`. The database connection is checked during startup; the root handler does not query PostgreSQL for every request. The Todo handler receives the connection pool so it can access the database. `router.Run()` currently has its returned error ignored, so a server startup or runtime error is not handled by the application.

### `internal/config/config.go`

`Config` holds `DatabaseURL`, `Port`, and `JWTSecret`, read from the `DATABASE_URL`, `PORT`, and `JWT_SECRET` environment variables. `config.Load()` uses `godotenv.Load()` to load values from a local `.env` file. If loading `.env` fails, it logs a warning and continues with environment variables already set in the process.

The function currently returns a config without checking whether settings are empty or valid. A missing or malformed database URL will fail later during connection setup. An empty or invalid port can prevent the server from starting correctly. A missing `JWT_SECRET` is not rejected, although login and middleware use it to sign and validate tokens.

### `internal/database/postgres.go`

`database.Connect()` parses the PostgreSQL URL, creates a `pgxpool.Pool`, and pings PostgreSQL. If parsing, pool creation, or pinging fails, it returns an error; if pinging fails, it closes the pool before returning. On success, it returns the pool. The pool is used by the Todo repository to execute database queries.

### `internal/models/todo.go`

The `models.Todo` struct represents a row from the `todos` table. It has fields for the ID, title, completion state, and creation and update timestamps. Its JSON tags control the response field names, and its separate database tags label the corresponding columns. The repository scans query results explicitly, so it does not currently rely on the database tags.

### `internal/models/user.go`

The `models.User` struct represents a user record with a string UUID, email, password hash, and timestamps. The timestamps use `time.Time`, matching PostgreSQL's timestamp columns. The password field has `json:"-"`, so it is omitted from JSON responses.

### `internal/repository/todo_repository.go`

`repository.CreateTodo()` takes a PostgreSQL connection pool, a title, and a completion state. It creates a context with a five-second timeout, runs a parameterized `INSERT`, and uses `RETURNING` to receive the new row's ID and timestamps along with the submitted values. It scans those values into a `models.Todo` and returns the populated Todo or the database error. Parameter placeholders (`$1`, `$2`) keep input values separate from the SQL text.

`repository.GetAllTodos()` also uses a five-second context timeout. It selects the Todo columns, sorts by `created_at DESC` (newest first), scans each row into a `models.Todo`, and checks for errors while iterating through the result rows. It returns an empty slice when there are no records.

`repository.GetTodoByID()` uses a parameterized query to select one Todo by its ID. It scans the result into a `models.Todo`; if the ID does not exist, PostgreSQL's no-row result is returned to the handler for a 404 response.

`repository.UpdateTodo()` uses a parameterized `UPDATE` query to replace the title and completion value for the matching ID, sets `updated_at` to the current time, and returns the updated row. It uses a five-second context timeout.

`repository.DeleteTodo()` runs a parameterized `DELETE` for the given ID. It checks `RowsAffected()` and returns an error if no row was deleted; otherwise it returns `nil`. It uses a five-second context timeout.

`repository.CreateUser()` inserts an email and password hash into the `users` table, then scans the generated user ID and timestamps into the user model. `repository.GetUserByEmail()` retrieves a user, including the password hash, by email; it provides groundwork for login but no login handler calls it yet.

### `internal/handlers/todo_handler.go`

`CreateTodoInput` defines the accepted JSON fields: a required title and an optional completion value. `CreateTodoHandler()` binds and validates the request body, calls the repository, returns HTTP 400 if binding or required-field validation fails, and returns HTTP 500 if the database insert fails. On success, it returns the Todo inside a `data` object with HTTP 200. HTTP 201 is the usual response for a successful resource creation and is a small improvement to make.

`GetAllTodosHandler()` calls `repository.GetAllTodos()`. It returns HTTP 500 if the query fails; otherwise, it returns the Todo slice inside a `data` object with HTTP 200.

`GetTodoByIDHandler()` reads the `id` path parameter and converts it to an integer. A value that cannot be parsed returns HTTP 400. A missing row returns HTTP 404, while a successful lookup returns the Todo with HTTP 200. **Review note:** the unexpected database-error branch sends HTTP 500 but does not return afterward, so the handler may continue and attempt to send a second HTTP 200 response. Add a `return` after sending the 500 response.

`UpdateTodoInput` uses pointers for `title` and `completed` so the handler can distinguish an omitted field from an explicit value such as `completed: false`. `UpdateTodoHandler()` parses the path ID, binds JSON, requires at least one editable field, loads the existing Todo to preserve omitted fields, then calls the update repository function. It returns 404 for an unknown Todo and 200 with the updated Todo on success. **Review note:** after sending HTTP 400 for an invalid ID, it needs a `return` so it does not continue processing the request.

`DeleteTodoHandler()` parses the path ID, calls the repository, and returns a success message after a successful delete. Its current error checks are incorrect: the handler compares an error string that does not match the string returned by `DeleteTodo()`, so a missing Todo becomes HTTP 500 instead of 404. Also, it does not return after sending HTTP 400 or HTTP 500, so it can continue and attempt another response. Compare errors with a typed/sentinel error or use `pgx.ErrNoRows`-style handling instead of matching message text.

### `internal/handlers/user_handler.go`

`CreateUserHandler()` serves `POST /auth/register`. It binds a JSON email and password, rejects passwords shorter than six characters, hashes accepted passwords with bcrypt, and calls `repository.CreateUser()`. It returns HTTP 201 with the created user; the model excludes the password hash from JSON. It currently detects duplicate emails by searching the database error message and returns HTTP 400. Email format validation is not implemented.

`LoginHandler()` serves `POST /auth/login`. It looks up the user by email and compares the submitted password with the stored bcrypt hash. It returns the same HTTP 401 response for an unknown email or incorrect password. On success, it signs an HS256 JWT containing `user_id`, `email`, and an expiration 24 hours in the future, then returns the token as JSON.

### `internal/middleware/auth_middleware.go`

`AuthMiddleware()` requires an `Authorization` header in `Bearer <token>` form, parses the JWT using the configured secret, accepts only HS256 tokens, checks token validity, reads the `user_id` claim, and stores that ID in Gin's context before calling the next handler. Missing, malformed, invalid, or expired tokens receive HTTP 401 and the request is aborted. Currently, this middleware is applied only to `GET /protected-test`; Todo endpoints remain public. The middleware also performs a manual expiration check when `exp` is a numeric claim.

`TestProtectedHandler()` reads `user_id` from Gin's context and returns it with a success message. It exists to demonstrate the middleware-to-handler flow.

### Database migrations

The project now uses sequential migration filenames instead of timestamp versions:

- `migrations/000001_create_todos_api_table.up.sql` creates the `todos` table with an ID, title, completion flag, and creation and update timestamps. Its down migration drops `todos`.
- `migrations/000002_create_users_api_table.up.sql` creates the `users` table with a UUID ID, unique email, password field, and timestamps. It also creates an index on email. Its down migration drops `users`.

Both migrations have been applied in the `todo_api` database, which reported migration version `2` at the last check. The users table supports registration and login.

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
    Client --> Update[PUT /todos/:id with JSON]
    Router --> Update
    Update --> UpdateHandler[Validate ID and partial input]
    UpdateHandler --> DetailRepository
    UpdateHandler --> UpdateRepository[Update Todo row]
    UpdateRepository --> Database
    Database --> UpdateRepository
    UpdateRepository --> UpdatedResponse[Return updated Todo]
    Client --> Delete[DELETE /todos/:id]
    Router --> Delete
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

The application connects to PostgreSQL before starting the HTTP server. `GET /` returns status without querying the database. Todo requests call the corresponding repository functions. Registration hashes and stores the password. Login verifies the password against the stored bcrypt hash and returns an HS256 JWT that expires after 24 hours. `GET /protected-test` validates a bearer token and demonstrates access to the user ID claim; Todo routes are not protected yet.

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

- Correct the error handling and missing `return` statements in the Get, Update, and Delete handlers.
- Validation for whitespace-only titles and consistent API error responses.
- HTTP 201 for successful Todo creation.
- Configuration validation and error handling for `router.Run()`.
- Graceful server shutdown, structured logging, and automated tests.
- Email format validation and a stronger password policy.
- JWT secret validation and applying JWT middleware to the Todo routes that should require login.

The middleware package currently contains JWT validation. The Todo routes still need a decision about which ones require authentication and then route-level middleware wiring.

## Suggested next steps

1. Correct the Delete handler's not-found detection and return after error responses.
2. Add the missing `return` statements in the Get and Update handlers.
3. Inspect JSON returned by the Todo endpoints and validate blank or whitespace-only titles.
4. Return HTTP 201 for successful Todo creation.
5. Validate configuration, handle server errors, and add tests as each layer is introduced.
6. Validate `JWT_SECRET` and apply the existing JWT middleware to the appropriate Todo routes.
