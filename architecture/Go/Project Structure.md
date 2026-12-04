---
title: Go service skeleton
tags: backend, golang, code-structure, initiate, restructure
when: when initiate new project or restructuring project with golang
---

### Summary

We use architecture design called hexagonal, in which the separation of concern is based on layers called adapter, repository, domain. As for termed name and layer are diverse to each person, i define my architecture to has these layers:

- **Adapter**: Open a communication gateway, inside **adapter** can have multiple folder grouping each gateway protocol eg; (controller for restapi), (socket for websocket, socket.io), (procedure for grpc) and (handler for messaging handler).
- **Repository**: Handle data persistence operation, which we can handle non-sql, caching db, file storage and sql database. In this repository folder you just need to put repo method that is exists only for unique case, while commonly use repo like crud or any method will not place to this folder. Because generically used method will be handled by generic repository.
- **Core**: This is where business logic lives, its has two component which are **domain** and **usecase**. Whereas domain is represent business entity while usecase keep business logic.

The following is the structure from [`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) (`D:\learning\base-be-golang`). Comments describe the role of each area.

```txt
base-be-golang/
├── cmd/                              # Executable entry points; each command has its own main package.
│   ├── api/                          # HTTP API server entrypoint (cmd/api/api.go)
│   └── consumer/                     # Kafka main & retry worker entrypoint (cmd/consumer/main.go, worker.go)
├── iam_module/                       # Nested Go module for identity and access management.
│   ├── internal/
│   │   ├── adapter/
│   │   │   └── repository/
│   │   └── core/
│   │       ├── constant/
│   │       ├── domain/               # BaseEntity, User, UserAdmin, MasterRole, UserEntityInterface
│   │       └── usecase/
│   │           ├── registration/
│   │           └── usermanagement/
│   ├── pkg/
│   │   ├── middleware/               # Auth.Validate, Auth.Authorize, Redis session helpers
│   │   └── security/                 # HS256 JWT generation
│   └── shared/
│       ├── adapter/
│       │   └── controller/           # AuthController, UserManagementController
│       └── constant/
├── internal/                         # Application-specific code kept inside this project.
│   ├── adapter/                      # Feature adapters (add controller/, repository/ per feature)
│   ├── constant/                     # App-wide constants (datetime, errors, general)
│   └── core/
│       ├── domain/                   # Feature domain models (added per feature)
│       └── usecase/                  # Business operations grouped by feature
├── pkg/                              # Reusable packages used across app entry points/modules.
│   ├── cache/                        # Redis client wrapper
│   ├── clock/                        # Timezone-aware clock utilities
│   ├── davinci/                      # Hashing, encryption, OTP, unique key generators
│   ├── db/                           # MySQL GORM connection, GenericRepository[T], DBTransaction
│   ├── environment/                  # Env var & feature flag helpers
│   ├── fcm/                          # Firebase Cloud Messaging client
│   ├── inetproto/                    # HTTP client utilities
│   ├── kafka/                        # segmentio/kafka-go Producer, Consumer, Envelope, DeadLetter
│   ├── localerror/                   # InvalidDataError, AccessControlError, InternalError, HandleError
│   ├── localize/                     # go-i18n message localization
│   ├── logger/                       # ReZero (zerolog), OpenTelemetry & Sentry bridge
│   ├── mailing/                      # Brevo / SendInBlue transactional email client
│   ├── mapper/                       # Error-to-HTTP response mapper & helpers
│   ├── middleware/                   # CORS, Sentry, in-memory Idempotent, Enigma validator
│   ├── miniostorage/                 # MinIO object storage client
│   ├── sentry/                       # Sentry helpers
│   └── time/                         # Time parsing/formatting helpers
├── resource/
│   ├── diagram/                      # PlantUML diagrams
│   └── message/                      # i18n JSON bundles (en.json, id.json)
└── shared/                           # Types and adapters shared between app layers.
    ├── api/                          # Server bootstrap (Default, Register, Start)
    ├── base/                         # Port, BaseController, Security interface, EmptyAuth
    └── payload/                      # Shared request/response, pagination & IAM payloads
```

### Minimal dependency path

For one small HTTP feature, the call path can be as short as:

```txt
cmd/api/api.go
  └── shared/api (Default + Register)
        └── internal/adapter/controller/<feature>_controller.go
              └── internal/core/usecase/<feature>/usecase.go
                    └── shared/base (Port) + pkg/db (GenericRepository)
```

`cmd/api/api.go` wires controllers via `shared/api.Register(...)`, the controller calls a use-case interface, and the feature's use case performs the operation using `base.Port` and `pkg/db`. Add `internal/adapter/repository` when a feature needs project-specific SQL queries beyond `GenericRepository`; common database and infrastructure packages live under `pkg`.

Keep each business feature in its own `internal/core/usecase/<feature>` package rather than collecting unrelated operations in one usecase package. The `iam_module/` directory has its own `go.mod` (`github.com/rdhmuhammad/base-be-golang/iam-module`) wired via `go.work` and repeats the `internal`, `pkg`, and `shared` layout for the separate IAM module.

### Reference to example setup
- CMD -> [[CMD]]