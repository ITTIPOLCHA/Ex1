This is the directory structure of this Rust web application, generated from `git ls-tree -r --name-only HEAD`:

```
.
├── .gitignore
├── Cargo.lock
├── Cargo.toml
├── Dockerfile
├── README.md
├── repo-structure.md
└── src
    ├── main.rs
    ├── handlers
    │   ├── mod.rs
    │   ├── cart_handler.rs
    │   └── shipping_handler.rs
    ├── models
    │   ├── mod.rs
    │   └── product.rs
    └── routes
        ├── mod.rs
        ├── cart_routes.rs
        └── shipping_routes.rs
```

- `main.rs`: Actix-web entry point, binds `0.0.0.0:8080`, wires `cart_routes` and `shipping_routes`.
- `handlers/`: Request handlers for `/cart`, `/cart/{id}`, `/shipping`.
- `models/product.rs`: `Product` struct used by the cart handler.
- `routes/`: Actix `ServiceConfig` wiring for cart and shipping handlers.
- `Dockerfile`: Builds and runs the release binary on port 8080 (not wired to any CI/CD).
