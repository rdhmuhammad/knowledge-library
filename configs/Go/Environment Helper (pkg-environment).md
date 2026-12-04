---
title: Go Typed Environment Variable and Feature Flag Helper (pkg/environment)
tags: configs, backend, golang, env, feature-flags
when: reading typed environment variables, defaults, or boolean feature flags via pkg/environment
---

# Go Typed Environment Variable and Feature Flag Helper (`pkg/environment`)

`pkg/environment/environment.go` wraps `os.Getenv` and `strconv` conversions in a stateless `ENV` struct constructed via `environment.NewEnvironment()`.

## API Reference (`ENV`)

| Method | Signature | Behavior & Fallback |
| --- | --- | --- |
| `NewEnvironment` | `NewEnvironment() ENV` | Returns zero-value `ENV{}` wrapper. |
| `Get` | `(ENV).Get(key string) string` | Direct `os.Getenv(key)` wrapper (empty string if unset). |
| `CheckFlag` | `(e ENV).CheckFlag(flag string) bool` | Parses `os.Getenv(flag)` via `strconv.ParseBool`; returns `false` on error or unset. |
| `GetInt` | `(e ENV).GetInt(key string, defaultValue int) int` | Parses base-10 signed integer via `strconv.ParseInt`; prints `"featureflag.ENV.GetInt:"` to stdout and returns `defaultValue` on error. |
| `GetUint` | `(e ENV).GetUint(key string, defaultValue uint) uint` | Parses base-10 unsigned integer via `strconv.ParseUint`; prints `"featureflag.ENV.GetUint:"` to stdout and returns `defaultValue` on error. |
| `GetFloat` | `(e ENV).GetFloat(key string, defaultValue float64) float64` | Parses float64 via `strconv.ParseFloat`; prints `"featureflag.ENV.GetFloat:"` to stdout and returns `defaultValue` on error. |
| `GetBranchID` | `(e ENV).GetBranchID() uint` | Convenience getter returning `e.GetUint("BRANCH_ID", 1)`. |

## Usage Example

```go
env := environment.NewEnvironment()
fallbackLang := env.Get("FALLBACK_LANG")
isEnabled := env.CheckFlag("FEATURE_X_ENABLED")
timeoutSec := env.GetInt("TIMEOUT_IN_SECOND", 5)
```

## Notes & Caveats

- Missing or empty numeric environment variables emit `"featureflag.ENV.Get*:"` error lines to stdout via `fmt.Println` every time `GetInt`, `GetUint`, or `GetFloat` falls back to `defaultValue`.
- `GetBranchID()` (`pkg/environment/environment.go:28-30`) is a multi-branch template helper defaulting `BRANCH_ID` to `1`.

## Source Files Reviewed

- `base-be-golang/pkg/environment/environment.go` ([`base-be-golang`](https://github.com/rdhmuhammad/base-be-golang))
