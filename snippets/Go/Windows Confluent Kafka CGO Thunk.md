---
title: Windows MinGW-w64 CGO Thunk for confluent-kafka-go
tags: golang, kafka, windows, cgo, mingw, librdkafka
when: when compiling github.com/confluentinc/confluent-kafka-go/v2 on Windows with MinGW-w64 against MSVC-built librdkafka_windows.a
---

# Windows MinGW-w64 CGO Thunk for `confluent-kafka-go`

> **Status in `base-be-golang`**: [`https://github.com/rdhmuhammad/base-be-golang`](https://github.com/rdhmuhammad/base-be-golang) uses pure-Go `github.com/segmentio/kafka-go` in `pkg/kafka/` (no CGO needed). Keep this snippet only for projects that use `github.com/confluentinc/confluent-kafka-go/v2` on Windows.

## Problem

`github.com/confluentinc/confluent-kafka-go/v2/kafka` bundles a pre-built MSVC static library (`librdkafka_windows.a`) on Windows. MSVC-compiled objects emit indirect calls through Universal CRT import thunks (`__imp__vsnprintf` and `__imp__vsnprintf_s`), which MinGW-w64 does not export natively with the `__imp__` prefix—causing `undefined reference` linker errors during `go build` / `go run` with `CGO_ENABLED=1`.

## Solution

Place both files inside the package that imports `confluent-kafka-go` (e.g. `pkg/kafka/`):

### 1. Build-Tagged CGO Trigger (`pkg/kafka/compat_windows.go`)

```go
//go:build windows

package kafka

import "C"
```

### 2. `.rdata` Function-Pointer Thunks (`pkg/kafka/compat_windows.c`)

```c
// compat_windows.c — Provides MSVC CRT import thunks for librdkafka_windows.a
#include <stdarg.h>
#include <stdio.h>

typedef int (vsnprintf_fn)(char *, size_t, const char *, va_list);

static int vsnprintf_wrapper(char *str, size_t size, const char *format, va_list ap) {
    return vsnprintf(str, size, format, ap);
}

__attribute__((section(".rdata")))
vsnprintf_fn *__imp__vsnprintf = vsnprintf_wrapper;

__attribute__((section(".rdata")))
vsnprintf_fn *__imp__vsnprintf_s = vsnprintf_wrapper;
```

## Critical Implementation Detail

- `__imp__vsnprintf` and `__imp__vsnprintf_s` **must be DATA symbols (function pointers)** in `.rdata`, not regular C function bodies. MSVC emits indirect `call [__imp__vsnprintf]` instructions that dereference the symbol address as a pointer; defining them as C functions would jump to instruction bytes as an address and crash at runtime.

## Applicability

This workaround applies only when compiling `github.com/confluentinc/confluent-kafka-go/v2` with `CGO_ENABLED=1` on Windows using MinGW-w64. `base-be-golang` avoids this requirement by using pure-Go `segmentio/kafka-go`.
