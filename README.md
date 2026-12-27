# notes_server

A REST API server for notes built in [Blood 0.0.23](https://github.com/anomalyco/blood) — a fast, memory-safe systems language with no garbage collector.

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
# Start the server (listens on port 8082)
./notes_server.exe

# Create a note
curl -X POST http://localhost:8082/notes -H "Content-Type: application/json" \
  -d '{"title":"Buy milk","content":"From the store"}'

# Create another note
curl -X POST http://localhost:8082/notes -H "Content-Type: application/json" \
  -d '{"title":"Call mom","content":"Birthday wish"}'

# List all notes
curl http://localhost:8082/notes

# Get a specific note
curl http://localhost:8082/notes/1

# Update a note
curl -X PUT http://localhost:8082/notes/1 -H "Content-Type: application/json" \
  -d '{"title":"Buy milk and eggs","done":true}'

# Delete a note
curl -X DELETE http://localhost:8082/notes/2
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

## Environment setup

Blood 0.0.23 requires Clang 16+ for native compilation on Windows. Install via:

```bash
winget install LLVM.LLVM
```

Set up environment variables:

```bash
# Git Bash / MSYS:
export BLOOD_CC="C:/Program Files/LLVM/bin/clang.exe"
export BLOOD_STD_STORE="$HOME/.blood/toolchains/v0.0.23/std-store"

# PowerShell:
$env:BLOOD_CC = "C:\Program Files\LLVM\bin\clang.exe"
$env:BLOOD_STD_STORE = "$HOME\.blood\toolchains\v0.0.23\std-store"
```

Replace `$HOME` / `%USERPROFILE%` with your actual Windows username if needed.

## Blood features demonstrated

| Feature | Usage |
|---------|-------|
| `@derive(http.Api)` | Typed HTTP routing with generated router + typed client |
| `@derive(std.Json, Eq, Show)` | JSON serialization + equality + display |
| `std.sync.Mutex<T>` | Shared mutable state in layer (layer fields are immutable) |
| `std.sync.Atomic<T>` | Atomic counter for ID generation |
| `needs { std.sys.Stdio, std.sys.Host }` | Explicit capability declaration |
| `fails { std.sys.IoError, std.NotFound, http.RouteConflict }` | Explicit error type declaration |
| `http.Call.Loopback` | In-process test client (no sockets needed) |
| `test "name" { ... }` + `assert` | Built-in testing |

## Project structure

```
package.blood       # Package manifest (name, version, entry, caps, deps, grants)
main.blood          # Source: Note struct, CreateNote/UpdateNote, NotesApi service,
                    # NotesLayer implementation, main(), 5 tests
AGENTS.md           # Project documentation for AI agents
```

## Verification

```
blood check   ✅ ok
blood test    ✅ 5/5 passed
blood build   ✅ notes_server.exe (818 KB)
curl          ✅ all 5 endpoints verified manually
```

## Version

Blood 0.0.23 (toolchain at `$HOME/.blood/toolchains/v0.0.23`)

## About Blood

Blood is early pre-alpha — breaking changes expected before 1.0. Cryptography and TLS are unaudited; not for production security.

This project is part of hands-on exploration of Blood. See the [Blood repository](https://github.com/anomalyco/blood) for the language itself.
