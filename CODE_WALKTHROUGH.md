# Beginner's Code Walkthrough

This document explains what the code means and how the pieces work together. It assumes you're learning Go and backend development, so it explains terms such as *route*, *handler*, *repository*, *pointer*, and *middleware* as they appear.

For the build stages and setup steps, start with [PROJECT_GUIDE.md](PROJECT_GUIDE.md). For a short progress snapshot, see [PROJECT_STATUS.md](PROJECT_STATUS.md).

## 1. The request's journey through the app

When a user sends an HTTP request, it travels through these layers:

```text
HTTP request
    -> Gin router chooses a route
    -> JWT middleware checks the token for /todos routes
    -> Handler reads the request and decides what should happen
    -> Repository runs SQL against PostgreSQL
    -> Handler turns the result into an HTTP response
```

The **router** matches a method and URL, such as `GET /todos/4`. A **middleware** is code that runs before a handler; here it checks authentication. A **handler** translates between HTTP and Go values. A **repository** talks to the database. A **model** is a Go struct describing data such as a Todo or user.

## Go syntax you'll see throughout this project

- `package handlers` says which Go package owns the file. Files in one directory normally share a package and can use each other's exported names.
- `import (...)` lists code from the standard library or downloaded modules that this file uses.
- Names beginning with a capital letter, such as `CreateTodo`, can be used from another package. Lowercase names are private to their package.
- `func Name(input Type) (Output, error)` declares a function, its inputs, and its return values. Multiple returns are common in Go so a function can return both a result and an error.
- `if err != nil` checks whether a returned error exists. The code usually handles an error and returns early before proceeding.
- `:=` declares and assigns local variables. `=` assigns to variables that already exist. `var x Type` declares a variable without setting an initial value.
- A zero value is Go's default for a variable: `false` for bool, `0` for numbers, `""` for strings, and `nil` for pointers, maps, slices, and interfaces.
- `&value` takes a pointer to a value; `*pointer` reads the value through a pointer. JSON binding needs a pointer so it can fill a struct.
- `defer` schedules a call for when the current function returns. The project uses it to close the pool or cancel a timeout context.
- A function can be passed as a value. Gin uses this for route handlers and middleware; a handler can also return another function that captures values such as the database pool.

## 2. How the program starts: `cmd/api/main.go`

`main()` is where Go starts running this program. It prepares configuration and the database before it accepts requests.

### Load configuration

```go
cfg, err := config.Load()
if err != nil {
    log.Fatal("Unable to load configuration:", err)
}
```

- `config.Load()` returns two values: a pointer to a `Config` and an `error`.
- `cfg` will hold settings such as the database URL, port, and JWT secret.
- `err` tells the caller whether loading failed. In Go, errors are ordinary returned values; they are commonly checked with `if err != nil`.
- `log.Fatal` writes a message and exits the process. The server cannot safely continue without configuration.

The source currently declares these variables with `var` before assigning them. That is valid Go. The shorter `:=` form both declares and assigns a new variable, for example `cfg, err := config.Load()`.

### Connect to PostgreSQL

```go
pool, err = database.Connect(cfg.DatabaseURL)
if err != nil {
    log.Fatal("Failed to connect to the database:", err)
}
defer pool.Close()
```

- `database.Connect` receives the configured URL and returns a PostgreSQL connection pool.
- A **connection pool** manages reusable database connections, rather than opening a new connection for every SQL query.
- `defer pool.Close()` schedules cleanup for when `main()` returns. This lets the application release database connections on exit.

### Create the router and register routes

```go
router := gin.Default()
router.SetTrustedProxies(nil)
router.GET("/", rootHandler)
```

`gin.Default()` creates a Gin router with request logging and panic-recovery middleware. `SetTrustedProxies(nil)` tells Gin not to trust forwarded client IP headers from proxy servers. `router.GET` registers a handler for GET requests at `/`.

The actual root handler is an anonymous function: a function value written where it is used, rather than given a separate name. It calls `c.JSON(200, gin.H{...})` to send JSON with HTTP status 200. `gin.H` is a convenient map type for JSON key/value pairs. The root route's `database: connected` value reflects the successful startup ping; it does not ping the database again on each request.

### Register public and protected routes

The application registers registration and login directly on the router, so clients can reach them without an existing token. Todo routes are grouped:

```go
protected := router.Group("/todos")
protected.Use(middleware.AuthMiddleware(cfg))
protected.POST("", handlers.CreateTodoHandler(pool))
protected.GET("", handlers.GetAllTodosHandler(pool))
protected.GET("/:id", handlers.GetToDoByIDHandler(pool))
protected.PUT("/:id", handlers.UpdateToDoHandler(pool))
protected.DELETE("/:id", handlers.DeleteToDoHandler(pool))
```

The group prefix `/todos` is combined with each relative path. For example, `protected.GET("/:id", ...)` becomes `GET /todos/:id`. `Use` attaches authentication middleware to every route in this group. The `pool` and `cfg` values are passed into handler and middleware factory functions so the returned handlers can use them for requests.

`GET /protected-test` also uses the middleware. It is a demonstration route; the normal Todo routes are protected too.

Finally, `router.Run(":" + cfg.Port)` starts listening on the configured port, such as `:3000`. The current code ignores the error returned by `Run`; a future cleanup should check that error.

## 3. Configuration: `internal/config/config.go`

The `Config` struct is a named group of related settings:

```go
type Config struct {
    DatabaseURL string
    Port        string
    JWTSecret   string
}
```

`string` is Go's text type. The fields hold the database connection URL, HTTP port, and signing secret for JWTs.

`config.Load()` first calls `godotenv.Load()`. That package reads a local `.env` file and puts its key/value pairs into process environment variables. If loading fails, the code logs a warning; the app can still use variables already provided by the operating system. `os.Getenv("PORT")` reads one environment variable as a string.

The current loader does not check that these values are present. This means a missing `JWT_SECRET` can result in signing/verifying tokens with an empty key, and missing database or port values fail later. Configuration validation is unfinished.

## 4. Database connection: `internal/database/postgres.go`

`database.Connect(databaseURL string)` returns `(*pgxpool.Pool, error)`. The `*` means the return value is a pointer to a pool; the function returns a reference to the pool rather than copying the whole pool value.

The function follows these steps:

1. Makes a context with `context.Background()`. A **context** carries cancellation and deadlines through operations.
2. Parses the URL using `pgxpool.ParseConfig`.
3. Creates the pool with `pgxpool.NewWithConfig`.
4. Calls `pool.Ping(ctx)` to check that PostgreSQL can be reached.
5. Closes the pool and returns an error if the ping fails; otherwise, returns the pool.

Each database operation in the repositories uses a timeout context. The startup ping currently uses a background context without a deadline, so it may wait longer than desired if the server is unreachable.

## 5. Models: the data shapes

### `internal/models/todo.go`

`Todo` has fields for the database row: integer ID, title, completed flag, timestamps, and owner ID. A struct tag is text written after a field that tells another package how to treat that field.

```go
Title string `json:"title" db:"title"`
```

The `json:"title"` part tells Go's JSON encoder/decoder to use the JSON property `title`. The separate `db:"title"` tag labels the database column for libraries that use those tags. The current repository uses explicit `Scan` destinations, so pgx does not rely on these `db` tags.

### `internal/models/user.go`

`User` stores the UUID as a string in Go and also contains the email, password hash, and timestamps. The password field has `json:"-"`. A dash means JSON should omit the field. The hash can still be used by repository and login code without being returned to the client.

## 6. Repositories: SQL and database rows

Repository functions live in `internal/repository`. They receive the connection pool and use SQL to read or change rows. Current queries use a five-second timeout:

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
```

`WithTimeout` creates a context that expires after five seconds. `cancel` releases its resources when the query finishes. `defer cancel()` ensures cleanup even when the function returns early.

### Creating a Todo

`CreateTodo` receives the title, completion flag, and owner ID. Its SQL uses placeholders:

```sql
INSERT INTO todos (title, completed, user_id)
VALUES ($1, $2, $3)
RETURNING id, title, completed, created_at, updated_at, user_id
```

`$1`, `$2`, and `$3` are parameter placeholders. pgx supplies the values separately from the SQL text, which helps prevent SQL injection. `RETURNING` asks PostgreSQL to send back the newly created row, including its generated ID and timestamps.

`pool.QueryRow(...).Scan(...)` runs a query expected to return one row and copies each returned column into the matching Go field. Column order and scan-destination order must match. The owner ID is taken from the authenticated context by the handler, not accepted from the request body.

### Listing and fetching Todos

`GetAllTodos` uses `pool.Query` because multiple rows may be returned. It filters with `WHERE user_id = $1`, iterates with `rows.Next()`, copies each row with `rows.Scan(...)`, checks `rows.Err()` for errors encountered while reading, and closes the result rows with `defer rows.Close()`.

`GetToDoByID` filters on both `id` and `user_id`. If a Todo does not exist or belongs to another user, the query returns no row. The handler maps that result to a 404 response.

### Updating and deleting Todos

`UpdateToDo` sets the title, completion flag, and current `updated_at` value. It also filters by both Todo ID and owner ID. `RETURNING` gives the handler the updated row.

`DeleteToDo` uses `pool.Exec` because it needs to run a DELETE but does not need row contents. `RowsAffected()` tells it whether any row matched. Zero rows means no Todo belonging to that user was found. The current repository reports this using `fmt.Errorf`; the handler identifies it by matching error text, which is brittle.

### User repository functions

`CreateUser` inserts an email and bcrypt password hash, then scans the generated UUID and timestamps into the `User`. `GetUserByEmail` selects the user and password hash so the login handler can compare the submitted password. The handler's response encoding omits the hash because of the model's JSON tag.

## 7. Handlers: translating HTTP into Go calls

Gin passes a `*gin.Context` to each handler. This context contains the request, response writer, URL parameters, JSON-binding methods, and values shared by middleware and handlers.

### Reading the authenticated user ID

Protected Todo handlers call:

```go
userIDValue, exists := c.Get("user_id")
```

The middleware placed this value in the context after validating the token. `exists` is `false` if no such value was stored. The handler then converts the interface value to a string, because the token's user ID claim is a UUID string. The middleware currently guarantees this type, though a safer handler can use a checked type assertion: `userID, ok := userIDValue.(string)`.

### Binding request JSON

`ShouldBindJSON(&input)` decodes the JSON request body into a Go struct and checks validation tags such as `binding:"required"`. The `&` means the function receives a pointer, allowing it to fill in the struct fields. Invalid JSON or a missing required field should return HTTP 400.

For example, Todo creation expects:

```json
{
  "title": "Learn Go",
  "completed": false
}
```

`completed` is a Go `bool`, so when omitted it has the zero value `false`. In `UpdateTodoInput`, `Title` and `Completed` are pointers. A nil pointer means the field was omitted; a pointer to `false` means the client explicitly requested `false`. This distinction lets PUT preserve fields the client did not send.

### Mapping outcomes to HTTP statuses

- `200 OK`: request succeeded, for example listing or updating Todos.
- `201 Created`: a new Todo or user was created.
- `400 Bad Request`: JSON or an ID is invalid, or required input is absent.
- `401 Unauthorized`: token or login credentials are missing/invalid.
- `404 Not Found`: no Todo owned by this user matches the requested ID.
- `500 Internal Server Error`: unexpected database or server error.

The current handlers have a few control-flow issues to fix: some write a 400 or 500 response but do not immediately `return`. A `return` stops the handler, preventing it from continuing and attempting to write a second response. In `CreateTodoHandler`, a database error is written as 500 but execution currently continues to the 201 response. Similar missing returns occur after some Get, Update, and Delete errors.

## 8. Registration and login

### Registration

`CreateUserHandler` reads `email` and `password` from JSON. It currently checks that the password has at least six characters, calls `bcrypt.GenerateFromPassword`, and passes the resulting hash to `repository.CreateUser`. Bcrypt is a password-hashing algorithm designed for passwords; the original password is not stored. Registration returns the new user with HTTP 201 and does not serialize the hash.

The unique email constraint is enforced by PostgreSQL. The current handler searches the returned error text for words like `duplicate` or `unique` to identify an existing email. A typed PostgreSQL error check would be more robust than searching error text.

### Login and JWT creation

`LoginHandler` reads email and password, calls `GetUserByEmail`, then uses `bcrypt.CompareHashAndPassword`. Unknown email and wrong password both return the same 401 response so the API does not reveal which part was wrong.

If the password matches, the handler builds claims such as:

- `user_id`: the UUID of the authenticated user.
- `email`: their email.
- `exp`: the token's expiry time, 24 hours after issue.

It signs the claims with HS256 using `JWT_SECRET`. The client receives a token string. A JWT is signed, not encrypted: clients can read its claims, but cannot change them without invalidating the signature. Do not put secrets such as passwords into claims.

## 9. Middleware: `internal/middleware/auth_middleware.go`

Middleware runs before the route handler. `AuthMiddleware`:

1. Reads the `Authorization` header.
2. Requires the form `Bearer <token>`.
3. Parses the token using `JWT_SECRET` and rejects signing algorithms other than HS256.
4. Rejects invalid or expired tokens and requires a string `user_id` claim.
5. Stores `user_id` using `c.Set`, then calls `c.Next()` to continue to the handler.

When a check fails, it writes a 401 response, calls `c.Abort()`, and returns. `Abort` prevents later handlers in the chain from running. The client obtains a token by logging in and sends it like this:

```http
Authorization: Bearer eyJ...
```

The secret must be the same for login signing and middleware validation. The application currently reads `JWT_SECRET` but does not validate that it is present or strong enough at startup.

## 10. SQL migrations and why order matters

Migration files are named with a sequential version and paired up/down files:

```text
000001_create_todos_api_table.up.sql
000001_create_todos_api_table.down.sql
000002_create_users_api_table.up.sql
000002_create_users_api_table.down.sql
000003_add_user_id_to_todos_table.up.sql
000003_add_user_id_to_todos_table.down.sql
```

The **up** file applies a change; the **down** file reverses it. `000003` depends on `users` and `todos` already existing, so it must run after migrations 1 and 2. `golang-migrate` records the latest version in the database's migration table. The recorded version must match the filenames so the tool can find the corresponding down migration when rolling back.

The script supports `up`, `down`, `create`, and `force`. `force` changes the recorded migration version without executing SQL; use it only when you understand the actual database schema and migration history. The wrapper reads `.env` and uses relative migration paths, so run it from the project root.

## 11. Running and trying the app

1. Start PostgreSQL and ensure the target database exists.
2. Put `DATABASE_URL`, `PORT`, and `JWT_SECRET` in the local `.env` file.
3. From this project directory, apply migrations with `.\scripts\migrate.ps1 up`.
4. Start the API with `go run ./cmd/api` (or `air` if Air is installed).
5. Register an account at `POST /auth/register`.
6. Log in at `POST /auth/login` and save the returned `token`.
7. Send `Authorization: Bearer <token>` with requests to `/todos`.

Example request bodies:

```json
{"email":"learner@example.com","password":"change-this-password"}
```

The object above is the body for both register and login. Todo creation uses a different shape:

```json
{"title":"Learn PostgreSQL","completed":false}
```

For an update, send one or both editable fields to `PUT /todos/{id}`. For example, `{"completed":true}` changes the completion state and leaves the title as it was.

## 12. Current limitations to keep in mind

- `router.Run()`'s returned error is ignored, and configuration values are not validated.
- Some handlers fail to return after writing an error response; fix those branches before relying on error statuses.
- The delete handler matches a not-found error by its text rather than a typed error.
- The minimum password length is six characters and email format validation is not implemented.
- `JWT_SECRET` is not checked at startup.
- No automated test files are present yet.

These are useful next learning steps: trace each error branch, add the missing returns, validate configuration, then write tests for owner isolation and invalid or expired tokens.

## 13. Supporting project files

### `go.mod`

`go.mod` names the module `todo_api`, declares the Go language/toolchain version, and lists third-party modules the program imports. Imports such as `todo_api/internal/handlers` use the module name plus the directory path. Direct dependencies include Gin for HTTP routing, pgx for PostgreSQL, godotenv for `.env` loading, bcrypt from `x/crypto`, and JWT libraries for token creation and parsing.

`go.sum` records checksums for downloaded modules. Go uses it to verify that dependency contents match the versions recorded by the project.

### `scripts/migrate.ps1`

The script reads `.env` lines into PowerShell environment variables, stores the first command argument in `$command` and the optional second argument in `$name`, then uses `switch` to select a migration operation. `up` applies pending migrations; `down` asks before rolling back one migration by default; `create` makes a sequential up/down file pair; `force` changes the version recorded in the database without running SQL. The script uses paths relative to the current directory, so start PowerShell in this project directory before running it.

### `.air.toml`

Air watches source files and rebuilds the program when Go files change. The general build command is `go build -o ./tmp/main ./cmd/api`; the Windows override writes `tmp/main.exe`. `stop_on_error = true` prevents Air from launching an executable after a failed build.

### `.gitignore`

Git ignores `.env` because it contains local credentials and secrets. It also ignores generated build output and logs under `tmp`. A `.gitignore` rule prevents new untracked files from being added by default; if a secret file was already tracked, the ignore rule alone would not remove it from Git history.

## 14. Function-by-function walkthrough

The earlier sections explain the overall design and the main Go concepts. This section follows each important function in the order it runs and explains the decisions it makes.

### `main()` in `cmd/api/main.go`

1. `config.Load()` reads the environment values into `cfg`. The `err` check stops startup if loading returns an error.
2. `database.Connect(cfg.DatabaseURL)` opens and checks the PostgreSQL pool. Another `if err != nil` exits if the app cannot connect.
3. `defer pool.Close()` arranges cleanup after the server stops.
4. `gin.Default()` creates the router and its default logging and recovery middleware.
5. `router.SetTrustedProxies(nil)` disables trusted proxy IP forwarding.
6. `router.GET("/", func(c *gin.Context) { ... })` registers a GET route. `c` is the request context; the inner `c.JSON` writes a status code and a Go map that Gin serializes as JSON.
7. `router.POST("/auth/register", ...)` and `router.POST("/auth/login", ...)` connect public auth routes to handlers. The second argument is a handler function returned by a factory that captures the shared pool and config.
8. `router.Group("/todos")` creates a route group with a common prefix. `protected.Use(AuthMiddleware(cfg))` adds the token check to every route registered in the group.
9. `protected.POST("")` becomes `POST /todos`; `protected.GET("")` becomes `GET /todos`; and `protected.GET("/:id")`, `PUT`, and `DELETE` become the item routes. `:id` means Gin extracts that part of the URL as a path parameter.
10. The separate `/protected-test` route uses the same middleware to show how the authenticated ID reaches a handler.
11. `router.Run(":" + cfg.Port)` starts listening. The `+` joins the colon and port into a string like `:3000`. The returned error is currently ignored.

### `Load()` in `internal/config/config.go`

1. `godotenv.Load()` reads `.env` and adds its variables to the process environment. It does not return the values directly; the program reads them afterward with `os.Getenv`.
2. If loading `.env` fails, `log.Println` warns that process environment variables may be used instead.
3. The `&Config{...}` expression creates a `Config` value and returns its address. Each field gets a value from `os.Getenv`.
4. `return config, nil` returns the pointer and a nil error. `nil` means “no error” for this `error` return value.

This function currently does not return an error for missing values. It returns an empty string for an environment variable that is unset, so required-value checks are still needed.

### `Connect()` in `internal/database/postgres.go`

1. `context.Background()` creates a root context with no deadline. Database calls can receive a context so they can be canceled or timed out.
2. `pgxpool.ParseConfig(databaseURL)` checks and parses the PostgreSQL connection URL into pgx settings.
3. If parsing fails, the function logs the cause and returns `nil, err`. `nil` is returned because there is no usable pool.
4. `pgxpool.NewWithConfig(ctx, config)` creates the pool. The next error check handles failure to create it.
5. `pool.Ping(ctx)` sends a small check to PostgreSQL. A reachable server alone is not enough if authentication or database selection fails; ping confirms this connection works.
6. If ping fails, `pool.Close()` releases resources before `nil, err` is returned.
7. On success, the function logs the connection and returns `pool, nil`.

### `Todo` and `User` model structs

Each field corresponds to a piece of data the API or database uses. `int` represents the serial Todo ID; `bool` represents completion; `string` represents text and the UUID in this code; and `time.Time` represents timestamps.

The syntax `` `json:"title" db:"title"` `` is a raw string literal used as a struct tag. The JSON package reads the `json` part. A database package could read the `db` part, although current repository code uses positional `Scan` calls instead. The User password's `json:"-"` tag ensures that even though the handler returns a User value, JSON output omits the stored bcrypt hash.

### Todo repository functions

All repository functions receive `pool *pgxpool.Pool`. The `*` indicates a pointer; callers pass the same shared pool made at startup.

#### `CreateTodo`

1. It receives `title`, `completed`, and `userID` from the handler.
2. `context.WithTimeout(..., 5*time.Second)` creates a query deadline. `cancel` is deferred for cleanup.
3. The SQL inserts the three supplied values into `title`, `completed`, and `user_id`.
4. `$1`, `$2`, and `$3` are placeholders, filled by the separate arguments to `QueryRow`. They are values, not SQL fragments.
5. The `RETURNING` list states exactly which columns PostgreSQL sends back and their order.
6. `Scan(&todo.ID, ...)` must list destinations in that same order. Each `&` lets `Scan` write into a field.
7. On error it returns `nil, err`; otherwise it returns a pointer to the populated Todo and a nil error.

#### `GetAllTodos`

1. It makes the same five-second context.
2. `SELECT` names the columns to return. `WHERE user_id = $1` limits rows to the logged-in user.
3. `ORDER BY created_at DESC` sorts latest timestamps first; `DESC` means descending order.
4. `pool.Query` returns a rows iterator because the query may match many Todos.
5. `defer rows.Close()` closes the iterator on every return path.
6. `for rows.Next()` advances one row at a time. Each `rows.Scan` copies its column values into the matching fields of a new Todo.
7. `append(todos, todo)` adds that Todo to the result slice.
8. `rows.Err()` checks whether an error occurred during iteration. The function returns an empty, initialized slice if there were no rows.

#### `GetToDoByID`

The query filters on `id = $1 AND user_id = $2`. Both conditions are important: knowing another user's integer Todo ID does not grant access to their row. `QueryRow` expects one match; `Scan` returns `pgx.ErrNoRows` when none exists. The handler decides how that becomes an HTTP 404.

#### `UpdateToDo`

The query changes `title`, `completed`, and `updated_at`. `CURRENT_TIMESTAMP` is calculated by PostgreSQL. The `WHERE` clause includes both Todo ID and owner ID, and `RETURNING` sends the updated record back. If the record is not owned by this user or does not exist, scanning returns a no-rows error.

#### `DeleteToDo`

`pool.Exec` executes a statement without requesting returned row data. The returned command tag contains the number of affected rows. If that number is zero, no Todo owned by this user matched. The repository creates an error with `fmt.Errorf`; the current handler compares its text to decide whether to return 404.

### User repository functions

#### `CreateUser`

The handler has already hashed the password. The repository inserts the email and hash with parameter placeholders. `RETURNING` gives it the generated UUID and timestamps. Notice that it does not return the password column; the User object already contains the hash from the handler, but its JSON tag hides it from responses.

#### `GetUserByEmail`

The query selects the password hash as well as the public fields because login needs the hash for bcrypt comparison. It uses `QueryRow` because email is unique and can match at most one user. The repository returns the hash to trusted server-side code; the handler does not send it back to the client.

### Todo handlers

The handlers are closures returned by functions such as `CreateTodoHandler(pool)`. This lets the route be registered once with the pool, while each request later receives its own `*gin.Context`.

#### `CreateTodoHandler`

1. `c.Get("user_id")` reads a value previously set by JWT middleware. It returns an `interface{}` value and a boolean telling whether the key exists.
2. The current code returns HTTP 500 if the context key is missing. Normally the group middleware should ensure it is present.
3. `userIDInterface.(string)` is a type assertion. It says “treat this interface value as a string.” If the stored value had another type, this form would panic; a checked type assertion is safer.
4. `ShouldBindJSON(&input)` reads and validates request JSON. The title's `binding:"required"` tag means it cannot be absent or empty. `completed` is optional and defaults to false.
5. The handler passes the title, flag, and trusted context user ID to `CreateTodo`.
6. A repository error currently writes a 500 response but does not return. That is a bug: the handler then continues and attempts a 201 response. Add `return` after the 500 response.
7. On success, `c.JSON(http.StatusCreated, todo)` sends 201 and serializes the Todo.

#### `GetAllTodosHandler`

The handler reads the authenticated user ID, calls `GetAllTodos(pool, userID)`, returns a 500 and stops if the query fails, or writes the user's Todo slice as JSON with 200. The repository, rather than the client, decides which user's rows can be returned.

#### `GetToDoByIDHandler`

The handler gets the `id` text from `c.Param("id")`. `strconv.Atoi` converts decimal text such as `"12"` into an `int`; invalid text produces an error and a 400. It then asks the repository for that ID belonging to the authenticated user. `pgx.ErrNoRows` maps to 404. The current unexpected-error branch writes a 500 but needs a `return` before the later success response.

#### `UpdateToDoHandler`

The update model uses `*string` and `*bool`. A nil pointer means “the JSON field was not provided”; a non-nil pointer contains the supplied value, including `false` for `completed`. The handler loads the existing owned Todo, starts with its current title and completion state, replaces only fields whose pointers are non-nil, then calls `UpdateToDo`.

The current invalid-ID branch writes 400 but doesn't return. Without a return it keeps binding JSON and may query the database with the zero-value ID. Stop immediately after writing that error.

#### `DeleteToDoHandler`

The handler parses the path ID, calls the owner-filtered delete repository, maps a matching not-found error to 404, and returns a success message on deletion. Its invalid-ID and unexpected database-error branches also need immediate returns. Its string comparison is coupled to the exact wording in `DeleteToDo`; a typed error would avoid that coupling.

### User handlers

#### `CreateUserHandler`

1. It binds required `email` and `password` JSON properties.
2. `len(password) < 6` enforces the current minimum. This counts bytes, so it isn't a full password-policy or Unicode-character check.
3. `bcrypt.GenerateFromPassword` turns the plain-text input into a salted bcrypt hash. Only the returned hash is put into the User sent to the repository.
4. It calls `CreateUser`. If the database error text contains `duplicate` or `unique`, it assumes the email already exists and returns 400. Matching text is brittle; a PostgreSQL error code check would be more reliable.
5. On success, it sends 201 and the User. The password hash remains omitted because of `json:"-"`.

#### `LoginHandler`

1. It binds required email and password fields.
2. It loads the account by email. A lookup error returns the same 401 used for a wrong password, avoiding a response that reveals whether an email is registered.
3. `bcrypt.CompareHashAndPassword(storedHash, submittedPassword)` checks the password without storing or comparing a plain-text database password.
4. It builds JWT claims. A **claim** is a value carried inside the token; `exp` is the expiration time expressed as Unix seconds.
5. `jwt.NewWithClaims(jwt.SigningMethodHS256, claims)` creates an unsigned token object using the HS256 algorithm.
6. `token.SignedString([]byte(cfg.JWTSecret))` signs it using the configured secret bytes. The token is returned as JSON. JWT content is signed, not encrypted, so claims can be read by whoever holds the token.

### `AuthMiddleware`

1. `c.GetHeader("Authorization")` reads the header from the request.
2. `strings.TrimPrefix(authHeader, "Bearer ")` removes the expected prefix. The following comparison catches a header that did not have that prefix.
3. `jwt.Parse` decodes the token and calls the supplied key function. The key function rejects algorithms other than HS256 and returns the configured secret.
4. Parse errors and invalid tokens get HTTP 401. `c.Abort()` stops Gin from running the route handler; `return` stops this middleware function.
5. The code interprets the claims as `jwt.MapClaims`, reads `user_id` as a string, and checks numeric `exp` against the current time.
6. `c.Set("user_id", userID)` shares the verified identity with the handler. `c.Next()` resumes the route chain.

The middleware imports the older `github.com/golang-jwt/jwt` path, while the login handler imports `github.com/golang-jwt/jwt/v5`. Both implement JWT, but using one major version consistently would simplify dependency management.

### SQL migrations

Each migration changes the PostgreSQL schema, not the Go structs directly. Go code and database schema must agree about names, types, nullability, and ownership fields.

- Migration 1 creates the Todo columns used by the first Todo repository queries.
- Migration 2 creates users and the unique email constraint used by registration.
- Migration 3 adds `todos.user_id` and its foreign key. `ON DELETE CASCADE` means PostgreSQL automatically removes a user's Todo rows when that user row is deleted.

The down file for migration 3 drops the foreign key and then the owner column. This erases the ownership association, so rolling it back should be an intentional development/database operation.
