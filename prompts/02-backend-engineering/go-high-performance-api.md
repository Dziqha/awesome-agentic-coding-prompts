# High-Performance Go API

## Objective

Build an ultra-fast HTTP API in Golang optimized for maximum throughput and minimal latency. The implementation must leverage fasthttp, connection pooling, zero-allocation patterns, and graceful shutdown mechanisms.

---

## Core Performance Requirements

### Mandatory Targets

- **Latency**: p99 under 10ms for simple endpoints
- **Throughput**: Handle 50,000+ requests/second on 4-core machine
- **Memory**: Zero-allocation hot paths where possible
- **CPU**: Efficient goroutine management, no goroutine leaks
- **Connections**: Reuse database and HTTP client connections

---

## Technology Stack

### HTTP Framework

**fasthttp** (not net/http):
- 10x faster than net/http for high-load scenarios
- Zero-allocation request/response handling
- Built-in connection pooling

### Database

- **pgx**: Native PostgreSQL driver (faster than database/sql)
- **Connection Pool**: Configured for high concurrency
- **Prepared Statements**: Reuse query plans

### Serialization

- **sonic**: Fastest JSON library for Go (JIT-based)
- **msgpack**: Binary serialization for internal services

### Monitoring

- **pprof**: CPU and memory profiling
- **Prometheus**: Metrics collection
- **OpenTelemetry**: Distributed tracing

---

## Project Structure

```
high-performance-api/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── handler/
│   │   ├── user.go
│   │   └── health.go
│   ├── service/
│   │   └── user_service.go
│   ├── repository/
│   │   └── user_repository.go
│   ├── middleware/
│   │   ├── logger.go
│   │   ├── metrics.go
│   │   └── recovery.go
│   └── pool/
│       ├── db.go
│       └── http_client.go
├── pkg/
│   ├── response/
│   │   └── json.go
│   └── validator/
│       └── validator.go
├── config/
│   └── config.go
├── Dockerfile
├── go.mod
└── go.sum
```

---

## fasthttp Implementation

### Main Server

```go
// cmd/api/main.go
package main

import (
    "context"
    "log"
    "os"
    "os/signal"
    "syscall"
    "time"
    
    "github.com/valyala/fasthttp"
    "your-module/internal/handler"
    "your-module/internal/middleware"
    "your-module/internal/pool"
)

func main() {
    // Initialize database pool
    dbPool, err := pool.NewDBPool(context.Background())
    if err != nil {
        log.Fatalf("Failed to create DB pool: %v", err)
    }
    defer dbPool.Close()
    
    // Initialize handlers
    userHandler := handler.NewUserHandler(dbPool)
    
    // Create router
    router := createRouter(userHandler)
    
    // Configure server
    server := &fasthttp.Server{
        Handler:            router,
        Name:               "high-performance-api",
        Concurrency:        256 * 1024,  // Max concurrent connections
        ReadTimeout:        10 * time.Second,
        WriteTimeout:       10 * time.Second,
        MaxRequestBodySize: 4 * 1024 * 1024,  // 4MB
        ReduceMemoryUsage:  true,
        DisableKeepalive:   false,
    }
    
    // Start server in goroutine
    go func() {
        log.Println("Server starting on :8080")
        if err := server.ListenAndServe(":8080"); err != nil {
            log.Fatalf("Server error: %v", err)
        }
    }()
    
    // Graceful shutdown
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
    
    log.Println("Shutting down server...")
    
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    if err := server.ShutdownWithContext(ctx); err != nil {
        log.Fatalf("Server forced to shutdown: %v", err)
    }
    
    log.Println("Server exited")
}

func createRouter(userHandler *handler.UserHandler) fasthttp.RequestHandler {
    // Apply middleware chain
    return middleware.Chain(
        middleware.Recovery(),
        middleware.Logger(),
        middleware.Metrics(),
    )(routeHandler(userHandler))
}

func routeHandler(userHandler *handler.UserHandler) fasthttp.RequestHandler {
    return func(ctx *fasthttp.RequestCtx) {
        path := string(ctx.Path())
        method := string(ctx.Method())
        
        switch {
        case method == "GET" && path == "/health":
            handler.HealthCheck(ctx)
        case method == "POST" && path == "/users":
            userHandler.CreateUser(ctx)
        case method == "GET" && path == "/users":
            userHandler.GetUsers(ctx)
        default:
            ctx.SetStatusCode(fasthttp.StatusNotFound)
            ctx.SetBodyString(`{"error":"Not found"}`)
        }
    }
}
```

### Zero-Allocation Handler

```go
// internal/handler/user.go
package handler

import (
    "github.com/bytedance/sonic"
    "github.com/valyala/fasthttp"
    "your-module/internal/repository"
)

type UserHandler struct {
    repo *repository.UserRepository
}

func NewUserHandler(dbPool *pgxpool.Pool) *UserHandler {
    return &UserHandler{
        repo: repository.NewUserRepository(dbPool),
    }
}

// CreateUser handles user creation with zero allocations in hot path
func (h *UserHandler) CreateUser(ctx *fasthttp.RequestCtx) {
    // Reuse request body buffer (no allocation)
    body := ctx.PostBody()
    
    // Parse JSON with sonic (fastest JSON parser)
    var req CreateUserRequest
    if err := sonic.Unmarshal(body, &req); err != nil {
        respondError(ctx, fasthttp.StatusBadRequest, "Invalid JSON")
        return
    }
    
    // Validate request
    if err := validateCreateUserRequest(&req); err != nil {
        respondError(ctx, fasthttp.StatusBadRequest, err.Error())
        return
    }
    
    // Create user
    user, err := h.repo.Create(ctx, &req)
    if err != nil {
        respondError(ctx, fasthttp.StatusInternalServerError, "Failed to create user")
        return
    }
    
    // Respond with JSON
    respondJSON(ctx, fasthttp.StatusCreated, user)
}

// GetUsers with pagination
func (h *UserHandler) GetUsers(ctx *fasthttp.RequestCtx) {
    // Parse query params (zero allocation)
    limit := ctx.QueryArgs().GetUintOrZero("limit")
    if limit == 0 || limit > 100 {
        limit = 20
    }
    
    offset := ctx.QueryArgs().GetUintOrZero("offset")
    
    // Fetch users
    users, err := h.repo.List(ctx, int(limit), int(offset))
    if err != nil {
        respondError(ctx, fasthttp.StatusInternalServerError, "Failed to fetch users")
        return
    }
    
    respondJSON(ctx, fasthttp.StatusOK, users)
}

// Response helpers
func respondJSON(ctx *fasthttp.RequestCtx, statusCode int, data interface{}) {
    ctx.SetContentType("application/json")
    ctx.SetStatusCode(statusCode)
    
    // Use sonic for fast JSON encoding
    body, _ := sonic.Marshal(data)
    ctx.SetBody(body)
}

func respondError(ctx *fasthttp.RequestCtx, statusCode int, message string) {
    ctx.SetContentType("application/json")
    ctx.SetStatusCode(statusCode)
    
    // Pre-allocated error response
    ctx.SetBodyString(`{"error":"` + message + `"}`)
}
```

---

## Database Connection Pool

### pgx Pool Configuration

```go
// internal/pool/db.go
package pool

import (
    "context"
    "fmt"
    "time"
    
    "github.com/jackc/pgx/v5/pgxpool"
)

func NewDBPool(ctx context.Context) (*pgxpool.Pool, error) {
    config, err := pgxpool.ParseConfig(getDatabaseURL())
    if err != nil {
        return nil, fmt.Errorf("parse config: %w", err)
    }
    
    // Optimize pool settings for high concurrency
    config.MaxConns = 100                          // Max connections
    config.MinConns = 10                           // Min idle connections
    config.MaxConnLifetime = time.Hour             // Recycle connections
    config.MaxConnIdleTime = 30 * time.Minute      // Close idle connections
    config.HealthCheckPeriod = time.Minute         // Health check interval
    config.ConnConfig.ConnectTimeout = 5 * time.Second
    
    // Create pool
    pool, err := pgxpool.NewWithConfig(ctx, config)
    if err != nil {
        return nil, fmt.Errorf("create pool: %w", err)
    }
    
    // Verify connection
    if err := pool.Ping(ctx); err != nil {
        return nil, fmt.Errorf("ping database: %w", err)
    }
    
    return pool, nil
}

func getDatabaseURL() string {
    return fmt.Sprintf(
        "postgres://%s:%s@%s:%s/%s?pool_max_conns=100",
        getEnv("DB_USER", "postgres"),
        getEnv("DB_PASSWORD", "password"),
        getEnv("DB_HOST", "localhost"),
        getEnv("DB_PORT", "5432"),
        getEnv("DB_NAME", "mydb"),
    )
}
```

### Repository with Prepared Statements

```go
// internal/repository/user_repository.go
package repository

import (
    "context"
    "fmt"
    
    "github.com/jackc/pgx/v5"
    "github.com/jackc/pgx/v5/pgxpool"
)

type UserRepository struct {
    pool *pgxpool.Pool
}

func NewUserRepository(pool *pgxpool.Pool) *UserRepository {
    return &UserRepository{pool: pool}
}

type User struct {
    ID        int64     `json:"id"`
    Email     string    `json:"email"`
    Name      string    `json:"name"`
    CreatedAt time.Time `json:"createdAt"`
}

// Create user with prepared statement
func (r *UserRepository) Create(ctx context.Context, req *CreateUserRequest) (*User, error) {
    query := `
        INSERT INTO users (email, name, created_at)
        VALUES ($1, $2, NOW())
        RETURNING id, email, name, created_at
    `
    
    var user User
    err := r.pool.QueryRow(ctx, query, req.Email, req.Name).Scan(
        &user.ID,
        &user.Email,
        &user.Name,
        &user.CreatedAt,
    )
    
    if err != nil {
        return nil, fmt.Errorf("insert user: %w", err)
    }
    
    return &user, nil
}

// List users with pagination
func (r *UserRepository) List(ctx context.Context, limit, offset int) ([]*User, error) {
    query := `
        SELECT id, email, name, created_at
        FROM users
        ORDER BY id DESC
        LIMIT $1 OFFSET $2
    `
    
    rows, err := r.pool.Query(ctx, query, limit, offset)
    if err != nil {
        return nil, fmt.Errorf("query users: %w", err)
    }
    defer rows.Close()
    
    // Pre-allocate slice
    users := make([]*User, 0, limit)
    
    for rows.Next() {
        var user User
        if err := rows.Scan(&user.ID, &user.Email, &user.Name, &user.CreatedAt); err != nil {
            return nil, fmt.Errorf("scan user: %w", err)
        }
        users = append(users, &user)
    }
    
    if err := rows.Err(); err != nil {
        return nil, fmt.Errorf("rows error: %w", err)
    }
    
    return users, nil
}

// GetByID with connection from pool
func (r *UserRepository) GetByID(ctx context.Context, id int64) (*User, error) {
    query := `SELECT id, email, name, created_at FROM users WHERE id = $1`
    
    var user User
    err := r.pool.QueryRow(ctx, query, id).Scan(
        &user.ID,
        &user.Email,
        &user.Name,
        &user.CreatedAt,
    )
    
    if err == pgx.ErrNoRows {
        return nil, nil  // Not found
    }
    
    if err != nil {
        return nil, fmt.Errorf("query user: %w", err)
    }
    
    return &user, nil
}
```

---

## Middleware

### Recovery Middleware

```go
// internal/middleware/recovery.go
package middleware

import (
    "log"
    "runtime/debug"
    
    "github.com/valyala/fasthttp"
)

func Recovery() Middleware {
    return func(next fasthttp.RequestHandler) fasthttp.RequestHandler {
        return func(ctx *fasthttp.RequestCtx) {
            defer func() {
                if err := recover(); err != nil {
                    log.Printf("Panic recovered: %v\n%s", err, debug.Stack())
                    
                    ctx.SetStatusCode(fasthttp.StatusInternalServerError)
                    ctx.SetBodyString(`{"error":"Internal server error"}`)
                }
            }()
            
            next(ctx)
        }
    }
}
```

### Metrics Middleware

```go
// internal/middleware/metrics.go
package middleware

import (
    "time"
    
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
    "github.com/valyala/fasthttp"
)

var (
    httpRequestsTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "http_requests_total",
            Help: "Total number of HTTP requests",
        },
        []string{"method", "path", "status"},
    )
    
    httpRequestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "http_request_duration_seconds",
            Help:    "HTTP request duration in seconds",
            Buckets: prometheus.DefBuckets,
        },
        []string{"method", "path"},
    )
)

func Metrics() Middleware {
    return func(next fasthttp.RequestHandler) fasthttp.RequestHandler {
        return func(ctx *fasthttp.RequestCtx) {
            start := time.Now()
            
            next(ctx)
            
            duration := time.Since(start).Seconds()
            method := string(ctx.Method())
            path := string(ctx.Path())
            status := ctx.Response.StatusCode()
            
            httpRequestsTotal.WithLabelValues(method, path, fmt.Sprintf("%d", status)).Inc()
            httpRequestDuration.WithLabelValues(method, path).Observe(duration)
        }
    }
}
```

### Middleware Chain

```go
// internal/middleware/chain.go
package middleware

import "github.com/valyala/fasthttp"

type Middleware func(fasthttp.RequestHandler) fasthttp.RequestHandler

func Chain(middlewares ...Middleware) Middleware {
    return func(final fasthttp.RequestHandler) fasthttp.RequestHandler {
        for i := len(middlewares) - 1; i >= 0; i-- {
            final = middlewares[i](final)
        }
        return final
    }
}
```

---

## Performance Optimization

### Memory Pooling

```go
// Use sync.Pool for frequently allocated objects
var requestPool = sync.Pool{
    New: func() interface{} {
        return &CreateUserRequest{}
    },
}

func (h *UserHandler) CreateUser(ctx *fasthttp.RequestCtx) {
    // Get from pool
    req := requestPool.Get().(*CreateUserRequest)
    defer func() {
        // Reset and return to pool
        *req = CreateUserRequest{}
        requestPool.Put(req)
    }()
    
    // Use req...
}
```

### String to Bytes Conversion (Zero-Copy)

```go
import "unsafe"

// StringToBytes converts string to byte slice without allocation
func StringToBytes(s string) []byte {
    return unsafe.Slice(unsafe.StringData(s), len(s))
}

// BytesToString converts byte slice to string without allocation
func BytesToString(b []byte) string {
    return unsafe.String(unsafe.SliceData(b), len(b))
}
```

### Batch Processing

```go
// Batch insert users
func (r *UserRepository) CreateBatch(ctx context.Context, users []*CreateUserRequest) error {
    batch := &pgx.Batch{}
    
    query := `INSERT INTO users (email, name) VALUES ($1, $2)`
    for _, user := range users {
        batch.Queue(query, user.Email, user.Name)
    }
    
    results := r.pool.SendBatch(ctx, batch)
    defer results.Close()
    
    for range users {
        if _, err := results.Exec(); err != nil {
            return fmt.Errorf("batch insert: %w", err)
        }
    }
    
    return nil
}
```

---

## Profiling and Benchmarking

### pprof Integration

```go
import (
    "net/http"
    _ "net/http/pprof"
)

// Start pprof server
go func() {
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()

// Access profiles:
// CPU: http://localhost:6060/debug/pprof/profile?seconds=30
// Memory: http://localhost:6060/debug/pprof/heap
// Goroutines: http://localhost:6060/debug/pprof/goroutine
```

### Benchmarking

```go
// user_handler_test.go
func BenchmarkCreateUser(b *testing.B) {
    handler := setupHandler()
    
    body := []byte(`{"email":"test@example.com","name":"Test User"}`)
    
    b.ResetTimer()
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            ctx := &fasthttp.RequestCtx{}
            ctx.Request.SetBody(body)
            ctx.Request.Header.SetMethod("POST")
            
            handler.CreateUser(ctx)
            
            if ctx.Response.StatusCode() != fasthttp.StatusCreated {
                b.Fatalf("unexpected status: %d", ctx.Response.StatusCode())
            }
        }
    })
}
```

---

## Load Testing

### vegeta Configuration

```bash
# Create targets file
cat > targets.txt <<EOF
POST http://localhost:8080/users
Content-Type: application/json
@body.json

GET http://localhost:8080/users?limit=20&offset=0
EOF

# Create request body
cat > body.json <<EOF
{
  "email": "user@example.com",
  "name": "Test User"
}
EOF

# Run load test
echo "POST http://localhost:8080/users" | \
  vegeta attack -duration=30s -rate=10000 -body=body.json | \
  vegeta report -type=text
```

---

## Critical Rules

- **Always use fasthttp**: Never use net/http for high-performance APIs
- **Always reuse connections**: Use connection pools for database and HTTP clients
- **Always use sonic for JSON**: Fastest JSON library for Go
- **Always implement graceful shutdown**: Drain connections before exit
- **Always profile in production**: Use pprof to identify bottlenecks
- **Never allocate in hot paths**: Use sync.Pool and pre-allocated buffers
- **Never block goroutines**: Use context for cancellation
- **Always set timeouts**: Prevent resource leaks
- **Always use prepared statements**: Reuse query plans
- **Always benchmark**: Measure before and after optimizations

---

## Expected Deliverables

1. fasthttp-based API server
2. pgx connection pool with optimized settings
3. Zero-allocation request handlers
4. Middleware for logging, metrics, and recovery
5. Prometheus metrics integration
6. pprof profiling endpoints
7. Graceful shutdown implementation
8. Load testing results (vegeta/k6)
9. Benchmark results showing performance gains
10. Dockerfile with multi-stage build

---

## Success Criteria

- API handles 50,000+ requests/second
- p99 latency under 10ms
- Memory usage stable under load
- Zero goroutine leaks
- Graceful shutdown completes within 30 seconds
- Database connection pool utilization under 80%
- CPU usage under 70% at peak load
- Load test passes with 0% error rate
- Benchmark shows 10x improvement over net/http
- Production profiling shows no memory leaks
