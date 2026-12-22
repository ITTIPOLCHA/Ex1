# Ex1 — Rust Project Template

สรุปภาษาไทย: โปรเจกต์ตัวอย่าง REST API ด้วย Actix-web แสดง route cart/shipping เป็น template ยังไม่มี test หรือ CI

Repository Structure: [repo-structure.md](repo-structure.md)

## What it does

A minimal Actix-web REST API server (`src/main.rs`, binds `0.0.0.0:8080`) exposing:
- `GET /cart` and `GET /cart/{id}` (`src/handlers/cart_handler.rs`, `src/routes/cart_routes.rs`)
- `GET /shipping` (`src/handlers/shipping_handler.rs`, `src/routes/shipping_routes.rs`)

## Tech stack

- Rust 2021, crate `web-server` (`Cargo.toml`)
- `actix-web` 4.3.1, `env_logger` 0.10, `log` 0.4.17, `serde`/`serde_json` 1.0 (`Cargo.toml`)
- `Dockerfile`: `FROM rust`, `cargo build --release`, exposes port 8080 (no CI/CD pipeline deploys it — not pushed anywhere)

## Features/skills demonstrated

- Actix-web routing via `ServiceConfig` (`src/routes/cart_routes.rs`, `src/routes/shipping_routes.rs`)
- Path extractors and JSON responses (`src/handlers/cart_handler.rs`)
- Request logging via `middleware::Logger` + `env_logger` (`src/main.rs`)
- Simple data model (`src/models/product.rs`)

## Status

Rust project template/learning exercise: no tests, no CI (no `.github/workflows`), minimal hard-coded handler logic. Confirmed by file inspection — matches prior "Rust Project Template" label.

## Authors

- sikiryl <saritrat.206@gmail.com>
- ittipol <s6303051623101@email.kmutnb.ac.th>
- ichar <icharoenphol2001@gmail.com>

## How to run (not verified)

1. Install Rust (stable toolchain)
2. Clone this repository
3. Run `cargo run`
4. Server listens on `http://0.0.0.0:8080`
5. Test with `curl http://localhost:8080/cart`

Or with Docker:

1. Run `docker build -t ex1 .`
2. Run `docker run -p 8080:8080 ex1`
