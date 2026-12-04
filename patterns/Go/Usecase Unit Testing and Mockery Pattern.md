---
title: Go Usecase TDD, Unit Testing, Mockery, and Test Organization
tags: patterns, backend, golang, testing, tdd, mockery, unit-test, mocks, clean-architecture
when: implementing Go usecases via TDD, writing unit tests for Go usecases, generating mocks with mockery, or organizing test and mock files across layers
---

# Go Usecase TDD, Unit Testing, Mockery, and Test Organization

> **Reference implementation in `base-be-golang`**: [`iam_module/internal/core/usecase/registration/usecase_test.go`](https://github.com/rdhmuhammad/base-be-golang) and `shared/base/mock_*.go`.

This pattern adopts **Test-Driven Development (TDD)**: define usecase contracts, interfaces, and failing unit tests **before** implementing business logic in `usecase.go`. Test the **real `Usecase` struct** directly while mocking only external I/O boundaries (repositories, cache, encryption, env, mailing, clock) using interfaces and `mockery`.

> Never create a `fakeUsecase` for business logic under test—only dependencies crossing system or I/O boundaries are mocked.

## 1. Usecase Interface Decoupling

Define narrow interfaces in the usecase package declaring **only** the methods that usecase calls, while reusing shared `base.Port` interfaces (`base.Generator`, `base.Environment`, `base.Cache`, `base.Clock`, `base.Mailing`, `base.ErrHandler`, `base.Security`):

```go
//go:generate mockery --all --inpackage --case snake

package registration

type UserRepository interface {
	IsExistCondition(ctx context.Context, cond []clause.Expression) (bool, error)
	Store(ctx context.Context, data domain.User) (domain.User, error)
	UpdateSelectedCols(ctx context.Context, data domain.User, columns ...string) error
	FindOneByExpression(ctx context.Context, cond []clause.Expression) (domain.User, error)
	FindOneByID(ctx context.Context, id interface{}) (domain.User, error)
	FindOneByExpSelection(ctx context.Context, entity interface{}, cond []clause.Expression) error
}

type Usecase struct {
	userRepo UserRepository
	base.Port
}
```

Because Go interfaces are satisfied implicitly, `NewUsecase` keeps passing `db.NewGenericeRepo[domain.User](dbConn, domain.User{})` with zero runtime behavior changes.

## 2. Generating Mocks with `mockery`

Add `//go:generate mockery --all --inpackage --case snake` to files defining mockable interfaces (e.g., `usecase.go` and `shared/base/port.go`), then run:

```bash
go generate ./...
```

Mockery generates `mock_<interface>.go` with `NewMock<Interface>(t)`, which registers `t.Cleanup(func() { mock.AssertExpectations(t) })` automatically.

## 3. TDD Cycle & Unit Test Structure (Red -> Green -> Refactor)

Adopt a **Red -> Green -> Refactor** workflow for every new or modified usecase method:

1. **Contract & mocks first (pre-Red):** Define the DTOs, narrow dependency interfaces (Section 1), and a stub `Usecase` method signature so tests compile, then run `go generate ./...` (Section 2).
2. **Red (write failing tests first):** Before implementing business logic in `usecase.go`, write the table-driven test in `usecase_test.go` using the four-step Input -> Result -> Scenarios design, and run `go test` to verify it fails:
   1. Define **input** (request DTO) and **expected result** (response DTO or error).
   2. Identify external dependencies and methods invoked.
   3. Instantiate `NewMock*(t)` (and `base.NewMock*(t)`) and configure `.On(...).Return(...)` per case.
   4. Build a **table-driven test** covering:
      - **Happy flow:** inspect mutated entities sent to external deps with `mock.MatchedBy(...)` (e.g., encrypted password, `CreatedBy`, flags).
      - **Business rules:** domain/validation rejections returning `localerror.InvalidData(...)` before reaching persistence.
      - **Edge cases & external failures:** DB errors, encryption errors, update failures.
3. **Green (implement minimum logic):** Write only the production logic in `usecase.go` (plus entity setters/getters and `resource/message` error constants per `rules/Go/Usecase Pattern.md`) needed to pass all test cases.
4. **Refactor:** Simplify logic or extract entity methods per SRP while keeping `go test` green.

```go
func TestUsecase_Register(t *testing.T) {
	tests := []struct {
		name    string
		setup   func(repo *MockUserRepository, dav *base.MockGenerator, env *base.MockEnvironment)
		want    RegisterResponse
		wantErr error
	}{
		{
			name: "happy flow: new user is stored encrypted then auto-verified",
			setup: func(repo *MockUserRepository, dav *base.MockGenerator, env *base.MockEnvironment) {
				repo.On("IsExistCondition", mock.Anything, mock.Anything).Return(false, nil)
				env.On("Get", "ENCRYPT_MESSAGE_PASSWORD").Return("secret-key")
				dav.On("EncryptMessage", []byte("secret-key"), []byte("secret")).Return("enc_secret", nil)
				repo.On("Store", mock.Anything, mock.MatchedBy(func(u domain.User) bool {
					return u.Password == "enc_secret" && u.CreatedBy == "system"
				})).Return(domain.User{BaseEntity: domain.BaseEntity{ID: 7}}, nil)
				env.On("CheckFlag", "EMAIL_VERIFICATION_OFF").Return(true)
				repo.On("UpdateSelectedCols", mock.Anything, mock.MatchedBy(func(u domain.User) bool {
					return u.ID == 7 && u.IsVerified == 1
				}), "is_verified").Return(nil)
			},
			want: RegisterResponse{UserID: 7},
		},
		{
			name: "rule: verified email already registered -> RegisterEmailUsed",
			setup: func(repo *MockUserRepository, _ *base.MockGenerator, _ *base.MockEnvironment) {
				repo.On("IsExistCondition", mock.Anything, mock.Anything).Return(true, nil)
			},
			wantErr: localerror.InvalidData(constant2.RegisterEmailUsed.String()),
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			repo := NewMockUserRepository(t)
			dav := base.NewMockGenerator(t)
			env := base.NewMockEnvironment(t)
			if tt.setup != nil {
				tt.setup(repo, dav, env)
			}

			uc := Usecase{userRepo: repo, Port: base.Port{Davinci: dav, Env: env}}
			got, err := uc.Register(context.Background(), RegisterRequest{FullName: "Jane Doe", Email: "jane@mail.com", Password: "secret"})
			if tt.wantErr != nil {
				assert.Equal(t, tt.wantErr, err)
				assert.Equal(t, RegisterResponse{}, got)
				return
			}
			assert.NoError(t, err)
			assert.Equal(t, tt.want, got)
		})
	}
}
```

## 4. Test & Mock File Placement by Layer

| Layer | Test File Location | Strategy |
| :--- | :--- | :--- |
| **Domain / Entity** | `internal/core/domain/<entity>_test.go` | Pure unit test; zero mocks. |
| **Usecase** | `internal/core/usecase/<module>/usecase_test.go` | Real `Usecase`; mocked repo and `base.Port` deps. |
| **Controller (HTTP)** | `internal/adapter/controller/<module>_test.go` | `httptest.NewRecorder()` + Gin test context; mocked usecase interface. |
| **Repository (DB)** | `internal/adapter/repository/<module>_test.go` | Integration test (in-memory SQLite / test DB); do not mock GORM. |
| **Shared / Pkg** | `pkg/<pkg>/<file>_test.go` | Unit test; `--inpackage` mocks when needed. |
| **API / E2E HTTP** | `resource/apidocs/tests/<module>.http` | IntelliJ HTTP Client requests (see `rules/Go/HTTP Test Case Rules.md`). |

### Mock Placement Rules
- **Single-package or shared infra/ports (`shared/base`, `pkg/*`, feature-private interfaces):** use `--inpackage` (`mock_<interface>.go` in the same package).
- **Cross-package shared mocks (reused across multiple usecases or controllers):** output to a dedicated `test/mocks/` (`outpkg: mocks`) via root `.mockery.yaml` to prevent duplicate mocks and import cycles.
