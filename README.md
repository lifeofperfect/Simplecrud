# Simple CRUD — Movies REST API (Go)

A minimal, dependency-light REST API written in **Go**, demonstrating the four
CRUD operations (Create, Read, Update, Delete) over an in-memory collection of
movies. It uses the Go standard library's `net/http` server together with
[`gorilla/mux`](https://github.com/gorilla/mux) for path-based routing.

This project is intentionally small and self-contained — it's a great reference
for learning how routing, JSON (de)serialization, and HTTP handlers fit together
in idiomatic Go.

---

## Features

- Full CRUD over a `Movie` resource
- Path parameters via `gorilla/mux` (e.g. `/movie/{id}`)
- JSON request/response bodies using `encoding/json`
- Proper HTTP status codes (`200`, `400`, `404`)
- Zero external services — data is held in memory (resets on restart)

---

## Tech stack

| Concern        | Choice                                   |
| -------------- | ---------------------------------------- |
| Language       | Go 1.24                                  |
| HTTP server    | `net/http` (standard library)            |
| Routing        | `github.com/gorilla/mux`                 |
| Serialization  | `encoding/json` (standard library)       |
| Persistence    | In-memory slice (no database)            |

---

## Data model

```go
type Movie struct {
    ID       string    `json:"id"`
    Isbn     string    `json:"isbn"`
    Title    string    `json:"title"`
    Director *Director `json:"director"`
}

type Director struct {
    Firstname string `json:"firstname"`
    Lastname  string `json:"lastname"`
}
```

---

## Getting started

### Prerequisites

- [Go 1.24+](https://go.dev/dl/)

### Run

```bash
# Clone the repo
git clone https://github.com/lifeofperfect/Simplecrud.git
cd Simplecrud

# Download dependencies
go mod download

# Start the server (listens on :8000)
go run main.go
```

You should see:

```
Starting server at port 8000
```

### Build a binary

```bash
go build -o crud .
./crud
```

---

## API reference

Base URL: `http://localhost:8000`

| Method   | Endpoint        | Description                  | Body required |
| -------- | --------------- | ---------------------------- | ------------- |
| `GET`    | `/movies`       | List all movies              | No            |
| `GET`    | `/movie/{id}`   | Get a single movie by ID     | No            |
| `POST`   | `/movie`        | Create a new movie           | Yes           |
| `PUT`    | `/movie/{id}`   | Update an existing movie      | Yes           |
| `DELETE` | `/movie/{id}`   | Delete a movie by ID         | No            |

### Responses

- `200 OK` — successful read/create/update/delete
- `400 Bad Request` — malformed JSON in the request body
- `404 Not Found` — no movie matches the supplied `{id}`

---

## Example requests

> The server is seeded with two movies (`id: 1` and `id: 2`) on startup.

**List all movies**

```bash
curl http://localhost:8000/movies
```

**Get one movie**

```bash
curl http://localhost:8000/movie/1
```

**Create a movie** (the server assigns a random `id`)

```bash
curl -X POST http://localhost:8000/movie \
  -H "Content-Type: application/json" \
  -d '{
        "isbn": "44552",
        "title": "The New One",
        "director": { "firstname": "Ada", "lastname": "Lovelace" }
      }'
```

**Update a movie**

```bash
curl -X PUT http://localhost:8000/movie/1 \
  -H "Content-Type: application/json" \
  -d '{
        "isbn": "12345",
        "title": "Movie 1 (Remastered)",
        "director": { "firstname": "John", "lastname": "Doe" }
      }'
```

**Delete a movie**

```bash
curl -X DELETE http://localhost:8000/movie/2
```

---

## Project structure

```
.
├── main.go      # Server, routes, models, and all CRUD handlers
├── go.mod       # Module definition and dependencies
├── go.sum       # Dependency checksums
├── .gitignore
└── README.md
```

---

## Notes & limitations

- **Data is in-memory.** Everything resets when the process restarts — there is
  no database. This keeps the project focused on HTTP/REST fundamentals.
- **Generated IDs are random**, not guaranteed unique. Fine for a demo; you'd
  use a real ID strategy (UUIDs, DB auto-increment) in production.
- Not concurrency-safe for heavy use — the shared `movies` slice has no mutex.
  Acceptable for a learning project; add a `sync.Mutex` if you extend it.

---

## License

Released for educational use. Feel free to fork and experiment.
