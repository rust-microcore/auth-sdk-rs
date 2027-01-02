> Russian version: [README.ru.md](README.ru.md)

# 🦀 Microcore Auth SDK (Rust)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **In development — nothing to use yet.** This is a Rust port of the original
> [Microcore Auth SDK](https://github.com/go-microcore/auth-sdk), written in Go.
> For now the repository holds the project rules, the checks and a draft spec. There is no crate code: it appears once the spec is
> approved. The API and the structure will change.

Microcore Auth is the service that issues tokens and stores roles and access policies. This
SDK lets a Rust service check access by those rules. The auth service itself stays in Go and
is not rewritten.

## What it will do
- **Access check:** the policy of an operation, the token, roles, MFA and the token type.
- **Caller context:** lets a handler see who is calling, an account or another service.
- **gRPC:** checks incoming calls, unary and streaming.
- **Message bus:** checks incoming messages.
- **Local snapshots:** policies, roles and service tokens are kept in memory and updated through the bus.

## How it will be connected
The SDK builds on the [Microcore runtime for Rust](https://github.com/rust-microcore/runtime-rs) and on
[controller-sdk-rs](https://github.com/rust-microcore/controller-sdk-rs).
Until the crates are published, they are connected from git. The planned form, which does
not work yet:

```toml
[dependencies]
microcore-runtime = { git = "https://github.com/rust-microcore/runtime-rs" }
microcore-auth-sdk = { git = "https://github.com/rust-microcore/auth-sdk-rs" }
```

A service connects only the parts it needs.

## Original (source of truth)
[github.com/go-microcore/auth-sdk](https://github.com/go-microcore/auth-sdk),
tag `v1.0.0-rc.6`. If anything diverges — the original's code is authoritative.

## Where to start
- **[`specs/project.md`](specs/project.md)** — the project rules, the original structure and
  the planned crates. Read it first.
- [`specs/auth-sdk.md`](specs/auth-sdk.md) — the draft spec of the SDK.
- `make check` — every check, the same as in CI.

## License

This project is licensed under the terms of the [MIT License](LICENSE).

Copyright (c) 2025 Microcore (the original, in Go)\
Copyright (c) 2026 rust-microcore (this port)
