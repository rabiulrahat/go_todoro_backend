# Go Todoro Backend

A small Go REST API for managing todo tasks, built with Gorilla Mux.

## Features

- REST API with Gorilla Mux routing
- Retrieve all tasks
- Retrieve one task by ID
- Placeholder routes for creating, updating, and deleting tasks
- JSON responses
- In-memory task storage

## Routes

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | API homepage |
| `GET` | `/gettasks` | Get all tasks |
| `GET` | `/gettask/{id}` | Get a task by ID |
| `POST` | `/createtask` | Create a task |
| `PUT` | `/update/{id}` | Update a task |
| `DELETE` | `/deletetask/{id}` | Delete a task |

The server runs on port `8082`.

## Requirements

- Go 1.18 or later
- Internet access during the initial dependency download

## Getting Started

Clone the repository:

```bash
git clone https://github.com/rabiulrahat/go_todoro_backend.git
cd go_todoro_backend
```

Install dependencies:

```bash
go mod tidy
```

Start the server:

```bash
go run ./src
```

The API is then available at:

```text
http://localhost:8082
```

## API Examples

### Get all tasks

```bash
curl http://localhost:8082/gettasks
```

Example response:

```json
[
  {
    "id": "1",
    "task_name": "New projects",
    "task_detail": "You must lead the project and finish it",
    "date": "2024-01-22"
  },
  {
    "id": "2",
    "task_name": "power project",
    "task_detail": "You must lead the project and finish it",
    "date": "2024-01-22"
  }
]
```

### Get a task

```bash
curl http://localhost:8082/gettask/1
```

## Project Structure

```text
go_todoro_backend/
├── go.mod
├── go.sum
└── src/
    ├── main.go
    ├── practice.go
    └── tempCodeRunnerFile.go
```

- `src/main.go` contains the API routes and server setup.
- `src/practice.go` contains Go practice examples for arrays, loops, structs, and embedding.
- `go.mod` declares the module and Gorilla Mux dependency.

## Limitations

- Tasks are stored only in memory and reset when the server restarts.
- The create, update, and delete handlers are placeholders.
- There is no database integration or authentication.
- There is no automated test suite yet.

## Dependencies

- [Gorilla Mux](https://github.com/gorilla/mux) — HTTP request routing

## License

No license has been specified for this repository.
