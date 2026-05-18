# Rust gRPC Services with Tonic

## Objective

Build high-performance gRPC microservices in Rust using Tonic framework. The implementation must leverage Rust's zero-cost abstractions, memory safety, and concurrency primitives for maximum throughput and reliability.

---

## Core Requirements

### Performance Targets

- **Latency**: p99 under 5ms for unary calls
- **Throughput**: 100,000+ requests/second per core
- **Memory**: Predictable memory usage with no garbage collection pauses
- **Concurrency**: Efficient async/await with Tokio runtime
- **Type Safety**: Compile-time guarantees for protocol correctness

---

## Technology Stack

- **gRPC Framework**: Tonic v0.11+
- **Async Runtime**: Tokio v1.35+
- **Serialization**: Protocol Buffers (protobuf)
- **Database**: sqlx for PostgreSQL with compile-time query verification
- **Tracing**: tracing + tracing-subscriber for structured logging
- **Metrics**: prometheus-client for metrics export

---

## Project Structure

```
rust-grpc-service/
├── proto/
│   └── user/
│       └── v1/
│           └── user.proto
├── src/
│   ├── main.rs
│   ├── server.rs
│   ├── services/
│   │   └── user_service.rs
│   ├── repository/
│   │   └── user_repository.rs
│   ├── models/
│   │   └── user.rs
│   ├── middleware/
│   │   ├── auth.rs
│   │   └── logging.rs
│   └── config.rs
├── build.rs
├── Cargo.toml
├── Dockerfile
└── .sqlx/
```

---

## Protocol Buffers Definition

```protobuf
// proto/user/v1/user.proto
syntax = "proto3";

package user.v1;

service UserService {
  rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
  rpc UpdateUser(UpdateUserRequest) returns (UpdateUserResponse);
  rpc DeleteUser(DeleteUserRequest) returns (DeleteUserResponse);
  
  // Server streaming
  rpc StreamUsers(StreamUsersRequest) returns (stream User);
  
  // Bidirectional streaming
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}

message User {
  int64 id = 1;
  string email = 2;
  string name = 3;
  int64 created_at = 4;
  int64 updated_at = 5;
}

message CreateUserRequest {
  string email = 1;
  string name = 2;
}

message CreateUserResponse {
  User user = 1;
}

message GetUserRequest {
  int64 id = 1;
}

message GetUserResponse {
  User user = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
  int32 page_token = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  int32 next_page_token = 2;
  int32 total_count = 3;
}

message UpdateUserRequest {
  int64 id = 1;
  optional string email = 2;
  optional string name = 3;
}

message UpdateUserResponse {
  User user = 1;
}

message DeleteUserRequest {
  int64 id = 1;
}

message DeleteUserResponse {
  bool success = 1;
}

message StreamUsersRequest {
  int32 batch_size = 1;
}

message ChatMessage {
  string user_id = 1;
  string message = 2;
  int64 timestamp = 3;
}
```

---

## Build Configuration

```toml
# Cargo.toml
[package]
name = "rust-grpc-service"
version = "0.1.0"
edition = "2021"

[dependencies]
tonic = "0.11"
prost = "0.12"
tokio = { version = "1.35", features = ["full"] }
tokio-stream = "0.1"
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "postgres", "chrono", "uuid"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
anyhow = "1.0"
thiserror = "1.0"
chrono = { version = "0.4", features = ["serde"] }
uuid = { version = "1.6", features = ["v4", "serde"] }
dotenv = "0.15"
prometheus-client = "0.22"

[build-dependencies]
tonic-build = "0.11"

[profile.release]
opt-level = 3
lto = true
codegen-units = 1
strip = true
```

```rust
// build.rs
fn main() -> Result<(), Box<dyn std::error::Error>> {
    tonic_build::configure()
        .build_server(true)
        .build_client(false)
        .compile(&["proto/user/v1/user.proto"], &["proto"])?;
    
    Ok(())
}
```

---

## Service Implementation

```rust
// src/services/user_service.rs
use tonic::{Request, Response, Status};
use tracing::{info, error};
use crate::repository::UserRepository;

pub mod user_service {
    tonic::include_proto!("user.v1");
}

use user_service::{
    user_service_server::UserService,
    CreateUserRequest, CreateUserResponse,
    GetUserRequest, GetUserResponse,
    ListUsersRequest, ListUsersResponse,
    UpdateUserRequest, UpdateUserResponse,
    DeleteUserRequest, DeleteUserResponse,
    StreamUsersRequest, User,
};

pub struct UserServiceImpl {
    repository: UserRepository,
}

impl UserServiceImpl {
    pub fn new(repository: UserRepository) -> Self {
        Self { repository }
    }
}

#[tonic::async_trait]
impl UserService for UserServiceImpl {
    async fn create_user(
        &self,
        request: Request<CreateUserRequest>,
    ) -> Result<Response<CreateUserResponse>, Status> {
        let req = request.into_inner();
        
        info!("Creating user: email={}", req.email);
        
        // Validate input
        if req.email.is_empty() || req.name.is_empty() {
            return Err(Status::invalid_argument("Email and name are required"));
        }
        
        // Create user
        let user = self.repository
            .create(&req.email, &req.name)
            .await
            .map_err(|e| {
                error!("Failed to create user: {}", e);
                Status::internal("Failed to create user")
            })?;
        
        Ok(Response::new(CreateUserResponse {
            user: Some(user.into()),
        }))
    }
    
    async fn get_user(
        &self,
        request: Request<GetUserRequest>,
    ) -> Result<Response<GetUserResponse>, Status> {
        let req = request.into_inner();
        
        info!("Getting user: id={}", req.id);
        
        let user = self.repository
            .get_by_id(req.id)
            .await
            .map_err(|e| {
                error!("Failed to get user: {}", e);
                Status::internal("Failed to get user")
            })?
            .ok_or_else(|| Status::not_found("User not found"))?;
        
        Ok(Response::new(GetUserResponse {
            user: Some(user.into()),
        }))
    }
    
    async fn list_users(
        &self,
        request: Request<ListUsersRequest>,
    ) -> Result<Response<ListUsersResponse>, Status> {
        let req = request.into_inner();
        
        let page_size = req.page_size.max(1).min(100) as i64;
        let offset = (req.page_token as i64) * page_size;
        
        info!("Listing users: page_size={}, offset={}", page_size, offset);
        
        let (users, total) = self.repository
            .list(page_size, offset)
            .await
            .map_err(|e| {
                error!("Failed to list users: {}", e);
                Status::internal("Failed to list users")
            })?;
        
        let next_page_token = if (offset + page_size) < total {
            req.page_token + 1
        } else {
            0
        };
        
        Ok(Response::new(ListUsersResponse {
            users: users.into_iter().map(|u| u.into()).collect(),
            next_page_token,
            total_count: total as i32,
        }))
    }
    
    async fn update_user(
        &self,
        request: Request<UpdateUserRequest>,
    ) -> Result<Response<UpdateUserResponse>, Status> {
        let req = request.into_inner();
        
        info!("Updating user: id={}", req.id);
        
        let user = self.repository
            .update(req.id, req.email.as_deref(), req.name.as_deref())
            .await
            .map_err(|e| {
                error!("Failed to update user: {}", e);
                Status::internal("Failed to update user")
            })?
            .ok_or_else(|| Status::not_found("User not found"))?;
        
        Ok(Response::new(UpdateUserResponse {
            user: Some(user.into()),
        }))
    }
    
    async fn delete_user(
        &self,
        request: Request<DeleteUserRequest>,
    ) -> Result<Response<DeleteUserResponse>, Status> {
        let req = request.into_inner();
        
        info!("Deleting user: id={}", req.id);
        
        let deleted = self.repository
            .delete(req.id)
            .await
            .map_err(|e| {
                error!("Failed to delete user: {}", e);
                Status::internal("Failed to delete user")
            })?;
        
        if !deleted {
            return Err(Status::not_found("User not found"));
        }
        
        Ok(Response::new(DeleteUserResponse { success: true }))
    }
    
    // Server streaming
    type StreamUsersStream = tokio_stream::wrappers::ReceiverStream<Result<User, Status>>;
    
    async fn stream_users(
        &self,
        request: Request<StreamUsersRequest>,
    ) -> Result<Response<Self::StreamUsersStream>, Status> {
        let req = request.into_inner();
        let batch_size = req.batch_size.max(1).min(100) as i64;
        
        let (tx, rx) = tokio::sync::mpsc::channel(100);
        let repository = self.repository.clone();
        
        tokio::spawn(async move {
            let mut offset = 0;
            
            loop {
                match repository.list(batch_size, offset).await {
                    Ok((users, total)) => {
                        for user in users {
                            if tx.send(Ok(user.into())).await.is_err() {
                                return;
                            }
                        }
                        
                        offset += batch_size;
                        if offset >= total {
                            break;
                        }
                    }
                    Err(e) => {
                        let _ = tx.send(Err(Status::internal(e.to_string()))).await;
                        break;
                    }
                }
            }
        });
        
        Ok(Response::new(tokio_stream::wrappers::ReceiverStream::new(rx)))
    }
    
    // Bidirectional streaming
    type ChatStream = tokio_stream::wrappers::ReceiverStream<Result<ChatMessage, Status>>;
    
    async fn chat(
        &self,
        request: Request<tonic::Streaming<ChatMessage>>,
    ) -> Result<Response<Self::ChatStream>, Status> {
        let mut stream = request.into_inner();
        let (tx, rx) = tokio::sync::mpsc::channel(100);
        
        tokio::spawn(async move {
            while let Ok(Some(msg)) = stream.message().await {
                info!("Received chat message from {}: {}", msg.user_id, msg.message);
                
                // Echo message back
                let response = ChatMessage {
                    user_id: "server".to_string(),
                    message: format!("Echo: {}", msg.message),
                    timestamp: chrono::Utc::now().timestamp(),
                };
                
                if tx.send(Ok(response)).await.is_err() {
                    break;
                }
            }
        });
        
        Ok(Response::new(tokio_stream::wrappers::ReceiverStream::new(rx)))
    }
}
```

---

## Repository Layer

```rust
// src/repository/user_repository.rs
use sqlx::{PgPool, FromRow};
use chrono::{DateTime, Utc};
use anyhow::Result;

#[derive(Debug, Clone, FromRow)]
pub struct UserModel {
    pub id: i64,
    pub email: String,
    pub name: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

impl From<UserModel> for crate::services::user_service::User {
    fn from(model: UserModel) -> Self {
        Self {
            id: model.id,
            email: model.email,
            name: model.name,
            created_at: model.created_at.timestamp(),
            updated_at: model.updated_at.timestamp(),
        }
    }
}

#[derive(Clone)]
pub struct UserRepository {
    pool: PgPool,
}

impl UserRepository {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }
    
    pub async fn create(&self, email: &str, name: &str) -> Result<UserModel> {
        let user = sqlx::query_as::<_, UserModel>(
            r#"
            INSERT INTO users (email, name, created_at, updated_at)
            VALUES ($1, $2, NOW(), NOW())
            RETURNING id, email, name, created_at, updated_at
            "#
        )
        .bind(email)
        .bind(name)
        .fetch_one(&self.pool)
        .await?;
        
        Ok(user)
    }
    
    pub async fn get_by_id(&self, id: i64) -> Result<Option<UserModel>> {
        let user = sqlx::query_as::<_, UserModel>(
            "SELECT id, email, name, created_at, updated_at FROM users WHERE id = $1"
        )
        .bind(id)
        .fetch_optional(&self.pool)
        .await?;
        
        Ok(user)
    }
    
    pub async fn list(&self, limit: i64, offset: i64) -> Result<(Vec<UserModel>, i64)> {
        let users = sqlx::query_as::<_, UserModel>(
            r#"
            SELECT id, email, name, created_at, updated_at
            FROM users
            ORDER BY id DESC
            LIMIT $1 OFFSET $2
            "#
        )
        .bind(limit)
        .bind(offset)
        .fetch_all(&self.pool)
        .await?;
        
        let total: (i64,) = sqlx::query_as("SELECT COUNT(*) FROM users")
            .fetch_one(&self.pool)
            .await?;
        
        Ok((users, total.0))
    }
    
    pub async fn update(
        &self,
        id: i64,
        email: Option<&str>,
        name: Option<&str>,
    ) -> Result<Option<UserModel>> {
        let user = sqlx::query_as::<_, UserModel>(
            r#"
            UPDATE users
            SET email = COALESCE($2, email),
                name = COALESCE($3, name),
                updated_at = NOW()
            WHERE id = $1
            RETURNING id, email, name, created_at, updated_at
            "#
        )
        .bind(id)
        .bind(email)
        .bind(name)
        .fetch_optional(&self.pool)
        .await?;
        
        Ok(user)
    }
    
    pub async fn delete(&self, id: i64) -> Result<bool> {
        let result = sqlx::query("DELETE FROM users WHERE id = $1")
            .bind(id)
            .execute(&self.pool)
            .await?;
        
        Ok(result.rows_affected() > 0)
    }
}
```

---

## Server Setup

```rust
// src/main.rs
use tonic::transport::Server;
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};
use sqlx::postgres::PgPoolOptions;
use std::net::SocketAddr;

mod services;
mod repository;
mod config;

use services::user_service::{user_service_server::UserServiceServer, UserServiceImpl};
use repository::UserRepository;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Initialize tracing
    tracing_subscriber::registry()
        .with(tracing_subscriber::EnvFilter::new(
            std::env::var("RUST_LOG").unwrap_or_else(|_| "info".into()),
        ))
        .with(tracing_subscriber::fmt::layer())
        .init();
    
    // Load configuration
    dotenv::dotenv().ok();
    let database_url = std::env::var("DATABASE_URL")
        .expect("DATABASE_URL must be set");
    
    // Create database pool
    let pool = PgPoolOptions::new()
        .max_connections(100)
        .min_connections(10)
        .connect(&database_url)
        .await?;
    
    tracing::info!("Database connection established");
    
    // Run migrations
    sqlx::migrate!("./migrations").run(&pool).await?;
    
    // Create repository and service
    let repository = UserRepository::new(pool);
    let user_service = UserServiceImpl::new(repository);
    
    // Configure server address
    let addr: SocketAddr = "[::1]:50051".parse()?;
    
    tracing::info!("Starting gRPC server on {}", addr);
    
    // Start server
    Server::builder()
        .add_service(UserServiceServer::new(user_service))
        .serve(addr)
        .await?;
    
    Ok(())
}
```

---

## Middleware

### Authentication Interceptor

```rust
// src/middleware/auth.rs
use tonic::{Request, Status};

pub fn check_auth<T>(req: Request<T>) -> Result<Request<T>, Status> {
    let token = req
        .metadata()
        .get("authorization")
        .and_then(|v| v.to_str().ok())
        .ok_or_else(|| Status::unauthenticated("Missing authorization token"))?;
    
    if !token.starts_with("Bearer ") {
        return Err(Status::unauthenticated("Invalid authorization format"));
    }
    
    let token = &token[7..];
    
    // Validate token (implement your logic)
    if !validate_token(token) {
        return Err(Status::unauthenticated("Invalid token"));
    }
    
    Ok(req)
}

fn validate_token(token: &str) -> bool {
    // Implement JWT validation or other auth logic
    !token.is_empty()
}
```

---

## Critical Rules

- **Always use async/await**: Leverage Tokio for non-blocking I/O
- **Always use sqlx with compile-time verification**: Catch SQL errors at compile time
- **Always implement proper error handling**: Use Result and Status types
- **Always use structured logging**: Use tracing for observability
- **Always validate inputs**: Check protobuf message fields
- **Never block the runtime**: Use spawn_blocking for CPU-intensive tasks
- **Always use connection pooling**: Configure sqlx pool properly
- **Always implement graceful shutdown**: Handle SIGTERM/SIGINT
- **Always use streaming for large datasets**: Avoid loading everything in memory
- **Always add metrics**: Export Prometheus metrics for monitoring

---

## Expected Deliverables

1. Tonic-based gRPC server
2. Protocol Buffers definitions
3. Repository layer with sqlx
4. Unary and streaming RPC implementations
5. Authentication middleware
6. Structured logging with tracing
7. Database migrations
8. Dockerfile with multi-stage build
9. Load testing results (ghz)
10. Documentation with examples

---

## Success Criteria

- gRPC server handles 100,000+ requests/second
- p99 latency under 5ms
- Zero memory leaks
- Compile-time SQL query verification passes
- All RPCs implement proper error handling
- Streaming RPCs handle backpressure correctly
- Load test passes with 0% error rate
- Graceful shutdown completes within 10 seconds
- Metrics exported to Prometheus
- Code passes clippy lints with no warnings
