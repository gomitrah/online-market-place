# online-market-place

A Go REST API for a simple marketplace: user signup/login with JWT-based auth, and product CRUD.

Built with [Gin](https://github.com/gin-gonic/gin), [GORM](https://gorm.io/) (Postgres), and [logrus](https://github.com/sirupsen/logrus).

## Requirements

- Go 1.25+
- PostgreSQL

## Setup

1. Create a `.env` file in the project root with:

   ```
   DB_USER=<postgres user>
   DB_PASS=<postgres password>
   DB_HOST=<postgres host>
   DB_PORT=<postgres port>
   DB_NAME=<database name>
   SecretKey=<AES key used to encrypt passwords, 16/24/32 bytes>
   ```

   For running tests, also create a `<DB_NAME>_test` database — the test suite connects to `<DB_NAME>_test`.

2. Install dependencies:

   ```
   go mod download
   ```

3. Run the server:

   ```
   go run main.go
   ```

   On startup, the app connects to Postgres and auto-migrates the `User` and `Product` tables. The server listens on `:8080` by default. Request/response logs are written to `online_marketplace_error.log`.

## API

All responses are wrapped in:

```json
{
  "Data": {},
  "Message": "Success",
  "Duration": "1.2ms"
}
```

### Auth

| Method | Path      | Auth | Body                            |
|--------|-----------|------|----------------------------------|
| POST   | `/signup` | none | `{"username": "", "password": ""}` |
| POST   | `/login`  | none | `{"username": "", "password": ""}` |

`POST /login` returns a JWT in `Data.token` on success. Pass it as `Authorization: Bearer <token>` on protected routes.

### Products

| Method | Path            | Auth required |
|--------|-----------------|---------------|
| GET    | `/products`     | no            |
| GET    | `/products/:id` | no            |
| POST   | `/products`     | yes           |
| PUT    | `/products/:id` | yes           |
| DELETE | `/products/:id` | yes           |

Product body: `{"name": "", "description": "", "price": 0}`

### Health

`GET /health` — returns `{"data": "welcome..."}`.

## Testing

```
go test ./...
```

Uses the `<DB_NAME>_test` database configured via `.env`.

## Project layout

```
controller/   HTTP handlers
driver/       DB connection and queries (GORM/Postgres)
helper/       response wrapper, AES encryption, JWT, logging
model/        GORM models (User, Product)
router/       route definitions and auth middleware
```
