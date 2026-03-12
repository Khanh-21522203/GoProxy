# Token Stores

## Assumptions

- Token store selection is determined by environment variables at startup
- Priority: PostgreSQL > Object Store > Git > File (default)
- Only one store is active at a time; the store is registered globally via `sdkAuth.RegisterTokenStore()`

## Code Files / Modules Referenced

- `internal/store/postgresstore.go` - PostgreSQL-backed token store
- `internal/store/objectstore.go` - S3-compatible object store
- `internal/store/gitstore.go` - Git repository-backed store
- `sdk/auth/` - TokenStore interface, FileStore default, Manager
- `cmd/goproxy/main.go` - Store detection and registration logic
- `.env.example` - Environment variable reference

## Overview

The token store system provides a **pluggable persistence backend** for authentication credentials. During startup, the system detects which store to use based on environment variables and registers it globally. The store is used by the watcher, synthesizer, and auth manager to persist and retrieve credential state (OAuth tokens, refresh tokens, session keys).

## Responsibilities

- Persist auth credential files (JSON) to durable storage
- Retrieve stored credentials on server startup
- Support CRUD operations on individual auth files
- Provide file listing and metadata for the management API
- Handle concurrent access safely

## Architecture Role

The token store is a **persistence adapter** that abstracts the storage backend. It sits below the watcher and auth manager, providing durable storage for credentials that survive server restarts.

## Component Structure Diagram

```
+=====================================================================+
|                    Token Store System                                 |
+=====================================================================+
|                                                                      |
|  +-------------------------------+                                   |
|  | TokenStore Interface          |                                   |
|  +-------------------------------+                                   |
|  | Read(name) ([]byte, error)    |                                   |
|  | Write(name, data) error       |                                   |
|  | Delete(name) error            |                                   |
|  | List() ([]string, error)      |                                   |
|  | SetBaseDir(dir)               |                                   |
|  +-------------------------------+                                   |
|         ^          ^          ^          ^                            |
|         |          |          |          |                            |
|  +------+--+ +----+----+ +---+-----+ +--+-------+                   |
|  | FileStore| | PGStore | | GitStore| | ObjStore |                   |
|  | (default)| | (pgx/v5)| | (go-git)| | (minio) |                   |
|  +----------+ +---------+ +---------+ +----------+                   |
|                                                                      |
|  Store Selection (main.go):                                          |
|  +--------------------------------------------------------------+   |
|  | [1] Check TOKEN_STORE_POSTGRES_URL                            |   |
|  |     -> PostgresStore(url)                                     |   |
|  |                                                               |   |
|  | [2] Check TOKEN_STORE_OBJECT_ENDPOINT +                       |   |
|  |         TOKEN_STORE_OBJECT_BUCKET                             |   |
|  |     -> ObjectStore(endpoint, bucket, accessKey, secretKey)    |   |
|  |                                                               |   |
|  | [3] Check TOKEN_STORE_GIT_URL                                 |   |
|  |     -> GitStore(url, branch, path, sshKey)                    |   |
|  |                                                               |   |
|  | [4] Default                                                   |   |
|  |     -> FileStore (local filesystem, auth directory)           |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Store Detection and Registration

```
  main()
    |
    +-- [1] Read environment variables
    |
    +-- [2] Check TOKEN_STORE_POSTGRES_URL
    |     |
    |     +-- [set] Connect to PostgreSQL
    |     |         Create table if not exists
    |     |         Register PostgresStore
    |     |         Log: "Using PostgreSQL token store"
    |     |
    |     +-- [not set] Continue to [3]
    |
    +-- [3] Check TOKEN_STORE_OBJECT_ENDPOINT + BUCKET
    |     |
    |     +-- [both set] Initialize MinIO client
    |     |              Verify bucket access
    |     |              Register ObjectStore
    |     |              Log: "Using Object Store token store"
    |     |
    |     +-- [not set] Continue to [4]
    |
    +-- [4] Check TOKEN_STORE_GIT_URL
    |     |
    |     +-- [set] Clone/open git repository
    |     |         Register GitStore
    |     |         Log: "Using Git token store"
    |     |
    |     +-- [not set] Continue to [5]
    |
    +-- [5] Default: FileStore
    |        Uses auth directory on local filesystem
    |        Register FileStore (implicit default)
    |
    +-- [6] sdkAuth.RegisterTokenStore(store)
```

### Store Operations

```
  Write Flow (OAuth login or config sync):
    |
    +-- Caller: authManager.PersistAuth(auth)
    +-- Serialize auth to JSON
    +-- store.Write(filename, jsonBytes)
    |     |
    |     +-- [FileStore]    os.WriteFile(authDir/filename, data, 0644)
    |     +-- [PostgresStore] INSERT/UPDATE INTO tokens (name, data)
    |     +-- [ObjectStore]   minioClient.PutObject(bucket, key, data)
    |     +-- [GitStore]      Write file, git add, git commit, git push
    |
    +-- Return error or nil

  Read Flow (startup or reload):
    |
    +-- Caller: watcher synthesizer
    +-- store.List() -> filenames
    +-- For each filename:
    |     store.Read(filename) -> jsonBytes
    |     Parse JSON -> auth struct
    |
    +-- Return auth list

  Delete Flow (management API):
    |
    +-- Caller: management handler
    +-- store.Delete(filename)
    |     |
    |     +-- [FileStore]    os.Remove(authDir/filename)
    |     +-- [PostgresStore] DELETE FROM tokens WHERE name = ?
    |     +-- [ObjectStore]   minioClient.RemoveObject(bucket, key)
    |     +-- [GitStore]      git rm, git commit, git push
```

## Runtime Sequence Flow

```
  Server startup with PostgresStore:

  [1] main() detects TOKEN_STORE_POSTGRES_URL
      |
      v
  [2] store.NewPostgresStore(url)
      |  Connect to PostgreSQL
      |  CREATE TABLE IF NOT EXISTS goproxy_tokens (
      |    name TEXT PRIMARY KEY,
      |    data BYTEA NOT NULL,
      |    updated_at TIMESTAMP DEFAULT NOW()
      |  )
      v
  [3] sdkAuth.RegisterTokenStore(pgStore)
      v
  [4] service.Run()
      |
      v
  [5] coreManager.Load(ctx)
      |  store.List() -> ["gemini_abc.json", "claude_def.json"]
      |  For each:
      |    store.Read(name) -> JSON bytes
      |    Parse -> Auth struct
      |    Register in memory
      v
  [6] Server operational, using PG-backed credentials
      |
      v
  [7] OAuth login via management API
      |  New credential persisted:
      |  store.Write("claude_new.json", jsonBytes)
      |  -> INSERT INTO goproxy_tokens VALUES (...)
```

## Data Flow Diagram

```
  +-------------------+     +------------------+     +-------------------+
  | Auth Manager      |     | TokenStore       |     | Storage Backend   |
  | (persist/load)    | --> | Interface        | --> |                   |
  +-------------------+     +------------------+     | [FileStore]       |
                                   |                 |   ~/.goproxy|
  +-------------------+            |                 | [PostgresStore]   |
  | Watcher/Synth.    |            |                 |   PostgreSQL DB   |
  | (read/list)       | -----------+                 | [ObjectStore]     |
  +-------------------+                              |   S3 bucket       |
                                                     | [GitStore]        |
  +-------------------+                              |   Git repository  |
  | Management API    |                              +-------------------+
  | (upload/delete)   | ---> TokenStore.Write/Delete
  +-------------------+
```

## Dependencies

### PostgresStore
- `github.com/jackc/pgx/v5` - PostgreSQL driver
- `github.com/jackc/pgx/v5/pgxpool` - Connection pooling

### ObjectStore
- `github.com/minio/minio-go/v7` - S3-compatible client
- `github.com/minio/minio-go/v7/pkg/credentials` - S3 auth

### GitStore
- `github.com/go-git/go-git/v6` - Git operations
- SSH key support for private repositories

### FileStore
- Standard library `os` - File I/O

## Error Handling

- **Connection failure** (PG/Object/Git): Error logged at startup, fallback behavior depends on caller
- **Write failure**: Error propagated to caller; in-memory state may diverge from store
- **Read failure**: Individual file errors logged, other files still loaded
- **Concurrent access**: PostgresStore uses connection pooling; GitStore serializes via mutex
- **Network partition**: Remote stores may become temporarily unavailable; cached in-memory state continues

## Security Considerations

- PostgreSQL connection string may contain credentials (use env vars, not config file)
- S3 credentials (access key, secret key) stored in environment variables
- Git SSH keys should have restricted file permissions
- FileStore relies on OS-level file permissions for access control
- Auth files contain sensitive tokens; encrypt at rest where possible

## Configuration

| Environment Variable | Store | Description |
|---|---|---|
| `TOKEN_STORE_POSTGRES_URL` | PostgresStore | PostgreSQL connection string |
| `TOKEN_STORE_OBJECT_ENDPOINT` | ObjectStore | S3 endpoint URL |
| `TOKEN_STORE_OBJECT_BUCKET` | ObjectStore | S3 bucket name |
| `TOKEN_STORE_OBJECT_ACCESS_KEY` | ObjectStore | S3 access key |
| `TOKEN_STORE_OBJECT_SECRET_KEY` | ObjectStore | S3 secret key |
| `TOKEN_STORE_OBJECT_SSL` | ObjectStore | Use SSL (true/false) |
| `TOKEN_STORE_OBJECT_PREFIX` | ObjectStore | Key prefix in bucket |
| `TOKEN_STORE_GIT_URL` | GitStore | Git repository URL |
| `TOKEN_STORE_GIT_BRANCH` | GitStore | Branch name |
| `TOKEN_STORE_GIT_PATH` | GitStore | Subdirectory in repo |
| `TOKEN_STORE_GIT_SSH_KEY` | GitStore | SSH private key path |

## Edge Cases

- **PostgreSQL table missing**: Auto-created on first connection
- **S3 bucket missing**: Error at startup (bucket must exist)
- **Git repo not cloned**: Auto-cloned on first access
- **Git push conflict**: Retry with pull-rebase
- **Store migration**: No built-in migration between stores; manual export/import needed
- **FileStore with remote stores**: FileStore acts as local cache; remote store is source of truth
- **Config file in remote store**: Only auth files stored remotely; config.yaml always local
