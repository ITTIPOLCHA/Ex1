
# Rust Project Template

Repository Structure
[Structure Link](repo-structure.md)

## Tech Stack

- **Language**: Rust (2021 edition)
- **Web framework**: Actix-web 4.3
- **Other deps**: `env_logger` + `log` (request logging), `serde` / `serde_json` (JSON
  (de)serialization)
- **Containerization**: `Dockerfile` — `cargo build --release`, exposes port 8080

## What this project demonstrates

- A minimal Actix-web REST API: route modules (`cart_routes`, `shipping_routes`) wired to
  handler functions
- Example endpoints: `GET /cart`, `GET /cart/{id}`, `GET /shipping`, returning JSON
- Request logging via `actix_web::middleware::Logger` + `env_logger`
- A Dockerized build for the service (not verified running)

## Status

Rust project template: originally created by @sikiryl ("feat: init template", "doc:
repository structure"), with one commit from this account ("hello-world:0.0.1") — shared /
template work, not solely authored by this account. No tests or CI are configured in this
repo.
