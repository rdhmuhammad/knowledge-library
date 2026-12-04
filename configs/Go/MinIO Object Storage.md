---
title: Go MinIO Object Storage Config
tags: configs, backend, golang, minio, storage, s3, docker
when: configuring MinIO object storage client, file upload/download, or MinIO Docker setup in Go
---

# Go MinIO Object Storage Config

In [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang), MinIO integration is implemented in `pkg/miniostorage/storage.go` using `github.com/minio/minio-go/v7`.

## Environment Variables

| Variable | Example | Purpose |
| --- | --- | --- |
| `MINIO_ENDPOINT` | `localhost:9000` (`minio:9000` in Docker) | MinIO S3 API endpoint (`host:port`, no scheme) |
| `MINIO_BUCKET` | `base-be-dev` | Target bucket name |
| `MINIO_ACCESS_KEY` | `minioadmin` | Static V4 access key |
| `MINIO_SECRET_KEY` | `minioadmin` | Static V4 secret key |

## Client Initialization

`shared/api/default.go` constructs `StorageMinio` via `miniostorage.NewConnection(miniostorage.Conn{...})`:

```go
client, err := minio.New(conn.Endpoint, &minio.Options{
    Creds:  credentials.NewStaticV4(conn.AccessKey, conn.SecretKey, ""),
    Secure: false,
})
```

- `Secure` is hardcoded to `false` (plain HTTP inside local/Docker network; no TLS toggle).
- `NewConnection` panics if `minio.New` returns an error.

## `StorageMinio` Operations (`pkg/miniostorage/storage.go:36-62`)

- `StoreFile(ctx context.Context, fileName string, file io.Reader, fileSize int64) (minio.UploadInfo, error)` — calls `PutObject` with empty `PutObjectOptions{}` and returns `minio.UploadInfo`.
- `GetFile(ctx context.Context, fileName string) (*bytes.Buffer, error)` — calls `GetObject` and buffers content into `*bytes.Buffer` via `buf.ReadFrom(obj)`.
- `DeleteFile(ctx context.Context, fileName string) error` — calls `RemoveObject`.

> [!note]
> `StorageMinio` in `base-be-golang` does **not** currently implement `HealthCheck(ctx)` (even though `shared/base/port.go` `StorageService` interface lists `HealthCheck(ctx context.Context) error` and `StoreFile(...) (string, error)`).

## Optional Docker MinIO Setup Pattern

> [!note]
> Docker Compose files are not included in `base-be-golang`; below is a standard local Docker setup for MinIO:

- **Env vars for container**: `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`.
- **Init step**: Ensure `$MINIO_BUCKET` exists (`mc mb -p`) and set private access (`mc anonymous set private`).
