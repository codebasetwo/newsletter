# Newsletter Application

A production-ready newsletter service built with Rust, showcasing modern web development practices with a focus on **concurrency**, **idempotency**, and **continuous deployment**.

## Overview

This application demonstrates how to build a scalable, robust newsletter system from zero to production. It handles user subscriptions, newsletter delivery, and email notifications while maintaining high availability and fault tolerance through concurrent task processing and idempotent operations.

## Key Features

### 🚀 **Concurrency**
- **Multi-threaded async runtime** using Tokio with `rt-multi-thread` feature
- **Concurrent API server and background worker** running simultaneously using `tokio::select!`
- **Non-blocking I/O** for all database and email operations
- **Task spawning** for independent execution of API and worker processes
- Fully leverages modern Rust async/await patterns for high throughput with minimal resource overhead

### 🔄 **Idempotency**
- **Request deduplication** to safely handle retried requests
- **Idempotency key middleware** ensures operations are only executed once, even if the same request is received multiple times
- **Persisted idempotency state** in PostgreSQL for reliability across restarts
- Critical for financial operations and guaranteed delivery semantics
- Implements `NextAction` pattern to track whether a request has been processed

### 📦 **Continuous Deployment (Rolling Updates)**
- **Multi-stage Docker build** optimized for efficient CI/CD pipelines
- **Dependency caching** using `cargo-chef` to speed up builds and reduce deployment time
- **Stateless application design** enabling seamless horizontal scaling and zero-downtime deployments
- **Health check endpoint** for load balancer integration
- **Database migrations** managed by SQLx with offline mode support for containerized deployments
- Production-ready Dockerfile with minimal runtime image (Debian Bookworm Slim)

## Architecture

```
┌─────────────────────────────────────────────┐
│           HTTP Server (Actix-web)           │
│  ├─ Authentication & Authorization          │
│  ├─ Subscription Management                 │
│  ├─ Admin Dashboard                         │
│  └─ Session Management (Redis)              │
└──────────────┬──────────────────────────────┘
               │
        ┌──────┴──────────────────┐
        │                         │
┌───────▼────────────┐   ┌──────▼────────────────┐
│   PostgreSQL DB    │   │ Background Worker     │
│  ├─ Users          │   │ ├─ Issue Queue       │
│  ├─ Subscriptions  │   │ ├─ Email Delivery   │
│  ├─ Newsletters    │   │ └─ Job Polling      │
│  ├─ Idempotency    │   └─────────────────────┘
│  └─ Delivery Queue │            │
└────────────────────┘     ┌──────▼─────┐
                           │Email Client│
                           └────────────┘

Redis Session Store (Distributed Sessions)
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Runtime** | Tokio (async, multi-threaded) |
| **Web Framework** | Actix-web 4 |
| **Database** | PostgreSQL with SQLx |
| **Session Storage** | Redis |
| **Authentication** | Password hashing (Argon2), session tokens |
| **Email** | HTTP-based email client with retries |
| **Logging** | Tracing with Bunyan formatting |
| **Validation** | Validator crate with custom domain types |
| **Container** | Docker with multi-stage builds |

## Prerequisites

- **Rust 1.80.1+** (via [rustup](https://rustup.rs/))
- **Docker & Docker Compose** (for containerized setup)
- **PostgreSQL 14+**
- **Redis 6+**

## Getting Started

### 1. Clone and Setup

```bash
git clone <repository>
cd newsletter
```

### 2. Install Dependencies

Ensure Rust is installed:
```bash
rustup update
```

### 3. Configure Environment

Create a `.env` file or use the provided configuration files:
```bash
# For local development
cp configuration/local.yaml configuration/local.yaml

# Edit with your settings
```

### 4. Start Services (Docker)

```bash
# PostgreSQL + Redis
docker-compose up -d

# Run migrations
./scripts/init_db.sh
./scripts/init_redis.sh
```

### 5. Build the Application

```bash
# Debug build
cargo build

# Release build (optimized)
cargo build --release
```

### 6. Run the Application

```bash
# Development
cargo run

# The application will start:
# - API server on http://0.0.0.0:8000
# - Background worker for newsletter delivery
# - Both run concurrently in the same process
```

### 7. Verify Installation

```bash
# Health check
curl http://localhost:8000/health_check

# Response should be: {"status":"ok"}
```

## API Endpoints

### Health & Status
- `GET /health_check` - Application health status

### Home & UI
- `GET /` - Home page
- `GET /login` - Login form
- `POST /login` - Submit login credentials

### Subscriptions
- `POST /subscriptions` - Create a new subscription
- `GET /subscriptions/confirm?subscription_token=<token>` - Confirm subscription via email link

### Admin (Requires Authentication)
- `GET /admin/dashboard` - Admin dashboard
- `POST /admin/newsletters` - Send newsletter to all subscribers
- `GET /admin/password` - Change password form
- `POST /admin/password` - Submit password change
- `POST /admin/logout` - Logout

## Project Structure

```
.
├── src/
│   ├── main.rs                 # Entry point - spawns API & worker
│   ├── lib.rs                  # Library root
│   ├── startup.rs              # Application initialization
│   ├── configuration.rs        # Config management
│   ├── email_client.rs         # Email sending
│   ├── telemetry.rs            # Logging setup
│   │
│   ├── routes/                 # HTTP endpoints
│   │   ├── health_check.rs     # Health endpoint
│   │   ├── subscriptions.rs    # Subscribe endpoint
│   │   ├── subscriptions_confirm.rs # Confirmation link
│   │   ├── admin/              # Admin routes
│   │   ├── home/               # Home page
│   │   └── login/              # Auth routes
│   │
│   ├── authentication/         # Auth logic
│   │   ├── middleware.rs       # Session middleware
│   │   ├── password.rs         # Password hashing (Argon2)
│   │   └── mod.rs
│   │
│   ├── domain/                 # Domain models
│   │   ├── new_subscriber.rs   # Subscription validation
│   │   ├── subscriber_email.rs # Email validation
│   │   ├── subscriber_name.rs  # Name validation
│   │   └── mod.rs
│   │
│   ├── idempotency/            # Idempotency implementation
│   │   ├── key.rs              # Idempotency key types
│   │   ├── persistence.rs      # DB storage of idempotent ops
│   │   └── mod.rs
│   │
│   ├── issue_delivery_worker.rs # Background job queue processor
│   ├── session_state.rs        # Session management
│   └── utils.rs                # Utility functions
│
├── tests/
│   └── api/                    # Integration tests
│       ├── health_check.rs
│       ├── subscriptions.rs
│       ├── login.rs
│       ├── newsletter.rs
│       └── helpers.rs          # Test utilities
│
├── migrations/                 # Database migrations (SQLx managed)
├── configuration/              # Config files
│   ├── base.yaml
│   ├── local.yaml
│   └── production.yaml
│
├── Dockerfile                  # Multi-stage production image
├── Cargo.toml                  # Dependencies & metadata
└── README.md                   # This file
```

## Database Schema Highlights

### Idempotency Table
Stores idempotency keys and responses to prevent duplicate processing:
```sql
CREATE TABLE idempotency (
    idempotency_key TEXT NOT NULL PRIMARY KEY,
    user_id uuid NOT NULL,
    response_status_code SMALLINT NOT NULL,
    response_headers TEXT NOT NULL,
    response_body BYTEA NOT NULL,
    created_at timestamptz NOT NULL
);
```

### Issue Delivery Queue
Background task queue for newsletter delivery:
```sql
CREATE TABLE issue_delivery_queue (
    newsletter_issue_id uuid NOT NULL,
    subscriber_id uuid NOT NULL,
    queue_id uuid PRIMARY KEY
);
```

## Concurrency Model

The application demonstrates modern Rust concurrency patterns:

1. **API Server** - Async request handlers in Actix-web
2. **Background Worker** - Independent async task processor
3. **Task Spawning** - Both run concurrently via `tokio::spawn()`
4. **Select Pattern** - `tokio::select!` monitors both tasks

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let application_task = tokio::spawn(application.run_until_stopped());
    let worker_task = tokio::spawn(run_worker_until_stopped(configuration));

    tokio::select! {
        o = application_task => report_exit("API", o),
        o = worker_task => report_exit("Background worker", o),
    };
    Ok(())
}
```

## Idempotency Implementation

The idempotency middleware ensures that:
- Each request with the same idempotency key returns the same response
- Duplicate requests don't trigger duplicate operations
- State is persisted in PostgreSQL for durability
- Responses are cached and returned on retries

This is especially critical for:
- Newsletter subscription creation
- Newsletter delivery operations
- Payment-like transactions

## Deployment

### Docker Build

```bash
# Build the production image
docker build -t newsletter:latest .

# Run the container
docker run -p 8000:8000 \
  -e DATABASE_URL=postgresql://... \
  -e REDIS_URI=redis://... \
  newsletter:latest
```

### Rolling Updates
The application supports zero-downtime deployments:
1. **Stateless design** - No request affinity needed
2. **Health checks** - Readiness probes integrated
3. **Graceful shutdown** - In-flight requests complete
4. **Load balancing** - Multiple instances can run simultaneously

## Testing

Run the test suite:

```bash
# All tests
cargo test

# With logging
RUST_LOG=debug cargo test -- --nocapture

# Specific test
cargo test test_name
```

Integration tests cover:
- Health check endpoints
- Subscription flow
- Authentication & authorization
- Newsletter delivery
- Idempotency behavior

## Troubleshooting

### Database Connection Issues
```bash
# Check PostgreSQL is running
psql -U postgres -h localhost -d newsletter

# Run migrations
sqlx migrate run
```

### Redis Connection Issues
```bash
# Check Redis is running
redis-cli ping
```

### Port Already in Use
```bash
# Check what's running on port 8000
lsof -i :8000
# Kill the process if needed
kill -9 <PID>
```

## Performance Characteristics

- **Requests/sec**: Handles thousands of concurrent connections
- **Latency**: Sub-millisecond response times (typical)
- **Resource Usage**: Minimal memory footprint with Tokio async runtime
- **Database**: Connection pooling with SQLx
- **Background Jobs**: Distributed task processing with no single point of failure

## License

Licensed under MIT License - see [LICENSE-MIT](LICENSE-MIT) file for details.

## Contributing

Contributions are welcome! Please ensure:
- Code compiles without warnings
- All tests pass
- Formatting is correct: `cargo fmt`
- Linting passes: `cargo clippy`

```bash
# Before submitting
cargo fmt --all
cargo clippy -- -D warnings
cargo test
```

## References

- [Tokio Documentation](https://tokio.rs/)
- [Actix-web Guide](https://actix.rs/)
- [SQLx Documentation](https://github.com/launchbadge/sqlx)
- [Rust Async Book](https://rust-lang.github.io/async-book/)

---

**Built with Rust 🦀** | From Zero to Production
