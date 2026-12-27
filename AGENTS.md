# notes_server — Blood package

A REST API for notes built in Blood 0.0.23.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/notes` | List all notes |
| `POST` | `/notes` | Create a note |
| `GET` | `/notes/{id}` | Get a note by ID |
| `PUT` | `/notes/{id}` | Update a note |
| `DELETE` | `/notes/{id}` | Delete a note |

## Example session

```bash
# Start the server
./notes_server.exe

# Create a note
curl -X POST http://localhost:8080/notes -H "Content-Type: application/json" \
  -d '{"title":"Buy milk","content":"From the store"}'

# List all notes
curl http://localhost:8080/notes

# Get a specific note
curl http://localhost:8080/notes/1

# Update a note
curl -X PUT http://localhost:8080/notes/1 -H "Content-Type: application/json" \
  -d '{"title":"Buy milk and eggs","done":true}'

# Delete a note
curl -X DELETE http://localhost:8080/notes/1
```

## Build and run

```bash
# Build (native binary, requires Clang 16+ on Windows)
blood build notes_server.main -o ./notes_server.exe

# Run
./notes_server.exe

# Run tests
blood test
# or without Clang:
blood test --engine vm
```

## Environment

| Variable | Required | Description |
|----------|----------|-------------|
| `BLOOD_STD_STORE` | Yes | Path to Blood std store (Windows path) |
| `BLOOD_CC` | Yes | Path to clang.exe (Clang 16+) |

## Blood features demonstrated

- `@derive(http.Api)` — typed HTTP routing with generated client
- `@derive(std.Json, Eq, Show)` — JSON serialization
- `std.sys.Fs.read_text` / `std.sys.write_text` — file I/O
- `std.sync.Mutex` — shared mutable state in layers
- `std.sync.Atomic` — atomic counter for ID generation
- `needs { std.sys.Stdio, std.sys.Host }` — explicit capability declaration
- `fails { std.sys.IoError, std.NotFound, http.RouteConflict }` — explicit error types
- `http.Call.Loopback` — in-process test client
- `test "name" { ... }` + `assert` — built-in testing

## Project structure

```
package.blood       # Package manifest (name, version, entry, caps, deps, grants)
main.blood          # Source with Note struct, NotesApi service, NotesLayer, tests
AGENTS.md           # This file
```

## Verification

```
blood check   ✅ ok
blood test    ✅ 5/5 passed
blood build   ✅ notes_server.exe
curl          ✅ all 5 endpoints verified manually
```

## Version

Blood 0.0.23 (toolchain at `$HOME/.blood/toolchains/v0.0.23`)
