> English version (authoritative): [README.md](README.md)

# 🦀 Microcore Auth SDK (Rust)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **В разработке, пользоваться пока нечем.** Это порт на Rust оригинального
> [Microcore Auth SDK](https://github.com/go-microcore/auth-sdk), написанного на Go.
> Пока в репозитории правила проекта, проверки и черновик спеки. Кода крейтов
> нет: он появится после одобрения спеки. API и структура будут меняться.

Microcore Auth — сервис, который выпускает токены и хранит роли и политики доступа. Этот
SDK позволяет сервису на Rust проверять доступ по этим правилам. Сам сервис auth остаётся
на Go и не переписывается.

## Что будет уметь
- **Проверка доступа:** политика операции, токен, роли, MFA и тип токена.
- **Контекст вызова:** обработчик видит, кто его вызвал, аккаунт или другой сервис.
- **gRPC:** проверяет входящие вызовы, обычные и потоковые.
- **Шина сообщений:** проверяет входящие сообщения.
- **Локальные снимки:** политики, роли и сервисные токены лежат в памяти и обновляются через шину.

## Как будет подключаться
SDK опирается на [рантайм Microcore для Rust](https://github.com/rust-microcore/runtime-rs) и на
[controller-sdk-rs](https://github.com/rust-microcore/controller-sdk-rs).
Пока крейты не опубликованы, они подключаются из git. Планируемый вид, сейчас ещё не
работает:

```toml
[dependencies]
microcore-runtime = { git = "https://github.com/rust-microcore/runtime-rs" }
microcore-auth-sdk = { git = "https://github.com/rust-microcore/auth-sdk-rs" }
```

Сервис подключает только те части, которые ему нужны.

## Оригинал (источник правды)
[github.com/go-microcore/auth-sdk](https://github.com/go-microcore/auth-sdk),
тег `v1.0.0-rc.6`. Если что-то расходится — верен код оригинала.

## С чего начать
- **[`specs/project.ru.md`](specs/project.ru.md)** — правила проекта, исходная структура и
  планируемые крейты. Читать первой.
- [`specs/auth-sdk.ru.md`](specs/auth-sdk.ru.md) — черновик спеки SDK.
- `make check` — все проверки, те же, что в CI.

## License

This project is licensed under the terms of the [MIT License](LICENSE).

Copyright (c) 2025 Microcore (оригинал на Go)\
Copyright (c) 2026 rust-microcore (этот порт)
