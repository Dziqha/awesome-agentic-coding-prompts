# Event-Driven Microservices Architecture

## Objective

Design and implement a production-grade event-driven microservices architecture using message brokers (Kafka/RabbitMQ) with Saga pattern for distributed transactions. The system must be resilient, scalable, and maintain data consistency across service boundaries.

---

## Core Architecture Principles

### Mandatory Requirements

1. **Event-Driven Communication**: Services communicate exclusively through asynchronous events, never direct HTTP calls between services
2. **Saga Pattern**: Implement choreography-based or orchestration-based Saga for distributed transactions
3. **Event Sourcing**: Store state changes as immutable event log for audit and replay capabilities
4. **CQRS**: Separate read and write models for optimal performance and scalability
5. **Idempotency**: All event handlers must be idempotent to handle duplicate messages

---

## Technology Stack

### Message Broker Selection

**Apache Kafka** (High-throughput, event streaming):
- Use for: Event sourcing, real-time analytics, high-volume event streams
- Retention: Configure based on replay requirements (7-30 days typical)
- Partitioning: Partition by aggregate ID for ordering guarantees

**RabbitMQ** (Flexible routing, traditional messaging):
- Use for: Task queues, RPC patterns, complex routing scenarios
- Exchanges: Topic exchange for event broadcasting, direct exchange for commands
- Dead Letter Queues: Configure DLQ for failed message handling

### Core Components

- **Event Store**: EventStoreDB or custom implementation on PostgreSQL
- **Schema Registry**: Confluent Schema Registry or AWS Glue for event schema versioning
- **Service Mesh**: Istio or Linkerd for observability and traffic management
- **Distributed Tracing**: Jaeger or Zipkin for request flow visualization
- **Monitoring**: Prometheus + Grafana for metrics, ELK stack for logs

---

## Event Design Standards

### Event Structure

```json
{
  "eventId": "uuid-v4",
  "eventType": "OrderCreated",
  "aggregateId": "order-123",
  "aggregateType": "Order",
  "version": 1,
  "timestamp": "2024-05-18T10:30:00Z",
  "causationId": "parent-event-id",
  "correlationId": "trace-id",
  "metadata": {
    "userId": "user-456",
    "source": "order-service",
    "environment": "production"
  },
  "payload": {
    "orderId": "order-123",
    "customerId": "customer-789",
    "items": [
      {
        "productId": "prod-001",
        "quantity": 2,
        "price": 29.99
      }
    ],
    "totalAmount": 59.98,
    "currency": "USD"
  }
}
```

### Event Naming Conventions

- **Past tense**: Events represent facts that already happened
- **Domain language**: Use ubiquitous language from domain model
- **Specific**: `OrderCreated`, `PaymentProcessed`, `InventoryReserved` (not `OrderEvent`)
- **Versioned**: Include version in event type for schema evolution (`OrderCreatedV2`)

### Event Categories

1. **Domain Events**: Business-significant state changes (`OrderPlaced`, `PaymentCompleted`)
2. **Integration Events**: Cross-bounded-context communication (`CustomerRegistered`)
3. **System Events**: Technical events (`ServiceStarted`, `HealthCheckFailed`)

---

## Saga Pattern Implementation

### Choreography-Based Saga

Services react to events and publish new events autonomously.

**Example: Order Processing Saga**

```
OrderService: OrderCreated
    ↓
PaymentService: PaymentProcessed / PaymentFailed
    ↓
InventoryService: InventoryReserved / InventoryUnavailable
    ↓
ShippingService: ShipmentScheduled / ShipmentFailed
    ↓
OrderService: OrderCompleted / OrderCancelled
```

**Compensation Flow (PaymentFailed)**:
```
PaymentService: PaymentFailed
    ↓
OrderService: OrderCancelled
    ↓
NotificationService: CustomerNotified
```

**Implementation Pattern**:

```python
# Event Handler with Compensation
class PaymentService:
    async def handle_order_created(self, event: OrderCreated):
        try:
            payment = await self.process_payment(
                order_id=event.order_id,
                amount=event.total_amount
            )
            
            await self.publish_event(PaymentProcessed(
                payment_id=payment.id,
                order_id=event.order_id,
                amount=payment.amount
            ))
        except PaymentError as e:
            await self.publish_event(PaymentFailed(
                order_id=event.order_id,
                reason=str(e)
            ))
```

### Orchestration-Based Saga

Central orchestrator coordinates the saga flow.

```python
class OrderSagaOrchestrator:
    def __init__(self):
        self.state_machine = {
            'STARTED': self.process_payment,
            'PAYMENT_COMPLETED': self.reserve_inventory,
            'INVENTORY_RESERVED': self.schedule_shipment,
            'SHIPMENT_SCHEDULED': self.complete_order,
            'FAILED': self.compensate
        }
    
    async def execute(self, order_id: str):
        saga = await self.load_saga(order_id)
        
        while saga.state != 'COMPLETED' and saga.state != 'COMPENSATED':
            handler = self.state_machine[saga.state]
            saga = await handler(saga)
            await self.save_saga(saga)
    
    async def process_payment(self, saga: Saga):
        try:
            result = await self.payment_service.process(saga.order_id)
            saga.state = 'PAYMENT_COMPLETED'
            saga.payment_id = result.payment_id
        except Exception as e:
            saga.state = 'FAILED'
            saga.error = str(e)
        return saga
    
    async def compensate(self, saga: Saga):
        # Execute compensation in reverse order
        if saga.payment_id:
            await self.payment_service.refund(saga.payment_id)
        saga.state = 'COMPENSATED'
        return saga
```

---

## Event Sourcing Implementation

### Event Store Design

```sql
CREATE TABLE events (
    event_id UUID PRIMARY KEY,
    aggregate_id VARCHAR(255) NOT NULL,
    aggregate_type VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    version INTEGER NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    causation_id UUID,
    correlation_id UUID,
    metadata JSONB,
    payload JSONB NOT NULL,
    UNIQUE(aggregate_id, version)
);

CREATE INDEX idx_events_aggregate ON events(aggregate_id, version);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_timestamp ON events(timestamp);
```

### Aggregate Reconstruction

```python
class Order:
    def __init__(self, order_id: str):
        self.order_id = order_id
        self.version = 0
        self.status = None
        self.items = []
        self.total_amount = 0
    
    @classmethod
    async def load(cls, order_id: str, event_store: EventStore):
        """Reconstruct aggregate from event stream"""
        order = cls(order_id)
        events = await event_store.get_events(order_id)
        
        for event in events:
            order.apply(event)
        
        return order
    
    def apply(self, event):
        """Apply event to update aggregate state"""
        if isinstance(event, OrderCreated):
            self.status = 'CREATED'
            self.items = event.items
            self.total_amount = event.total_amount
        elif isinstance(event, PaymentProcessed):
            self.status = 'PAID'
        elif isinstance(event, OrderCancelled):
            self.status = 'CANCELLED'
        
        self.version += 1
```

### Optimistic Concurrency Control

```python
async def save_events(aggregate_id: str, expected_version: int, events: List[Event]):
    """Save events with version check to prevent conflicts"""
    try:
        for event in events:
            await db.execute("""
                INSERT INTO events (
                    event_id, aggregate_id, aggregate_type, 
                    event_type, version, payload
                ) VALUES ($1, $2, $3, $4, $5, $6)
            """, 
            event.event_id, aggregate_id, event.aggregate_type,
            event.event_type, expected_version + 1, event.payload)
            expected_version += 1
    except UniqueViolationError:
        raise ConcurrencyError("Aggregate version conflict")
```

---

## CQRS Implementation

### Write Model (Command Side)

```python
class OrderCommandHandler:
    def __init__(self, event_store: EventStore, event_bus: EventBus):
        self.event_store = event_store
        self.event_bus = event_bus
    
    async def handle_create_order(self, command: CreateOrderCommand):
        # Validate command
        if not command.items:
            raise ValidationError("Order must have items")
        
        # Create events
        events = [
            OrderCreated(
                order_id=command.order_id,
                customer_id=command.customer_id,
                items=command.items,
                total_amount=self.calculate_total(command.items)
            )
        ]
        
        # Save to event store
        await self.event_store.save_events(
            aggregate_id=command.order_id,
            expected_version=0,
            events=events
        )
        
        # Publish to event bus
        for event in events:
            await self.event_bus.publish(event)
```

### Read Model (Query Side)

```python
class OrderQueryHandler:
    def __init__(self, read_db: Database):
        self.read_db = read_db
    
    async def get_order(self, order_id: str) -> OrderView:
        """Query optimized read model"""
        return await self.read_db.fetch_one("""
            SELECT 
                o.order_id,
                o.customer_id,
                o.status,
                o.total_amount,
                o.created_at,
                json_agg(
                    json_build_object(
                        'product_id', oi.product_id,
                        'quantity', oi.quantity,
                        'price', oi.price
                    )
                ) as items
            FROM orders o
            LEFT JOIN order_items oi ON o.order_id = oi.order_id
            WHERE o.order_id = $1
            GROUP BY o.order_id
        """, order_id)

# Projection to update read model
class OrderProjection:
    async def handle_order_created(self, event: OrderCreated):
        await self.read_db.execute("""
            INSERT INTO orders (order_id, customer_id, status, total_amount, created_at)
            VALUES ($1, $2, $3, $4, $5)
        """, event.order_id, event.customer_id, 'CREATED', 
            event.total_amount, event.timestamp)
        
        for item in event.items:
            await self.read_db.execute("""
                INSERT INTO order_items (order_id, product_id, quantity, price)
                VALUES ($1, $2, $3, $4)
            """, event.order_id, item.product_id, item.quantity, item.price)
```

---

## Kafka Configuration

### Producer Configuration

```python
from confluent_kafka import Producer

producer_config = {
    'bootstrap.servers': 'kafka-1:9092,kafka-2:9092,kafka-3:9092',
    'client.id': 'order-service-producer',
    'acks': 'all',  # Wait for all replicas
    'retries': 3,
    'max.in.flight.requests.per.connection': 1,  # Preserve ordering
    'compression.type': 'snappy',
    'linger.ms': 10,  # Batch messages for efficiency
    'batch.size': 16384,
    'enable.idempotence': True  # Exactly-once semantics
}

producer = Producer(producer_config)

def publish_event(event: Event):
    producer.produce(
        topic=event.event_type,
        key=event.aggregate_id.encode('utf-8'),
        value=event.to_json().encode('utf-8'),
        headers={
            'event-id': event.event_id,
            'correlation-id': event.correlation_id
        },
        callback=delivery_callback
    )
    producer.flush()
```

### Consumer Configuration

```python
from confluent_kafka import Consumer

consumer_config = {
    'bootstrap.servers': 'kafka-1:9092,kafka-2:9092,kafka-3:9092',
    'group.id': 'payment-service-consumer',
    'auto.offset.reset': 'earliest',
    'enable.auto.commit': False,  # Manual commit for exactly-once
    'max.poll.interval.ms': 300000,
    'session.timeout.ms': 10000,
    'isolation.level': 'read_committed'  # Only read committed transactions
}

consumer = Consumer(consumer_config)
consumer.subscribe(['OrderCreated', 'OrderCancelled'])

while True:
    msg = consumer.poll(timeout=1.0)
    if msg is None:
        continue
    
    try:
        event = parse_event(msg.value())
        await handle_event(event)
        consumer.commit(message=msg)  # Commit after successful processing
    except Exception as e:
        logger.error(f"Failed to process event: {e}")
        # Send to DLQ or retry
```

---

## Idempotency Implementation

### Idempotency Key Storage

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    aggregate_id VARCHAR(255) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    handler_name VARCHAR(100) NOT NULL
);

CREATE INDEX idx_processed_events_aggregate ON processed_events(aggregate_id);
```

### Idempotent Handler Pattern

```python
class IdempotentEventHandler:
    async def handle(self, event: Event):
        # Check if already processed
        if await self.is_processed(event.event_id):
            logger.info(f"Event {event.event_id} already processed, skipping")
            return
        
        async with self.db.transaction():
            # Process event
            await self.do_handle(event)
            
            # Mark as processed
            await self.mark_processed(event.event_id, event.aggregate_id)
    
    async def is_processed(self, event_id: str) -> bool:
        result = await self.db.fetch_one(
            "SELECT 1 FROM processed_events WHERE event_id = $1",
            event_id
        )
        return result is not None
    
    async def mark_processed(self, event_id: str, aggregate_id: str):
        await self.db.execute("""
            INSERT INTO processed_events (event_id, aggregate_id, handler_name)
            VALUES ($1, $2, $3)
        """, event_id, aggregate_id, self.__class__.__name__)
```

---

## Monitoring and Observability

### Key Metrics

```python
from prometheus_client import Counter, Histogram, Gauge

# Event metrics
events_published = Counter(
    'events_published_total',
    'Total events published',
    ['event_type', 'service']
)

events_processed = Counter(
    'events_processed_total',
    'Total events processed',
    ['event_type', 'service', 'status']
)

event_processing_duration = Histogram(
    'event_processing_duration_seconds',
    'Event processing duration',
    ['event_type', 'handler']
)

# Saga metrics
saga_duration = Histogram(
    'saga_duration_seconds',
    'Saga execution duration',
    ['saga_type', 'status']
)

active_sagas = Gauge(
    'active_sagas',
    'Number of active sagas',
    ['saga_type']
)
```

### Distributed Tracing

```python
from opentelemetry import trace
from opentelemetry.propagate import extract

tracer = trace.get_tracer(__name__)

async def handle_event(event: Event):
    # Extract trace context from event metadata
    ctx = extract(event.metadata.get('trace_context', {}))
    
    with tracer.start_as_current_span(
        f"handle_{event.event_type}",
        context=ctx,
        attributes={
            'event.id': event.event_id,
            'event.type': event.event_type,
            'aggregate.id': event.aggregate_id
        }
    ) as span:
        try:
            await process_event(event)
            span.set_status(trace.Status(trace.StatusCode.OK))
        except Exception as e:
            span.set_status(trace.Status(
                trace.StatusCode.ERROR,
                str(e)
            ))
            raise
```

---

## Critical Rules

- **Never block event handlers**: Use async processing for long-running operations
- **Always version events**: Include version in event schema for backward compatibility
- **Always implement idempotency**: Handlers must handle duplicate events gracefully
- **Always use correlation IDs**: Track request flow across service boundaries
- **Never lose events**: Configure message broker persistence and replication
- **Always implement compensation**: Design rollback logic for each saga step
- **Never expose internal events**: Use integration events for cross-context communication
- **Always monitor event lag**: Alert on consumer lag exceeding threshold
- **Never trust event order across partitions**: Only guarantee order within partition
- **Always implement circuit breakers**: Prevent cascade failures in event processing

---

## Expected Deliverables

1. Event-driven microservices with Kafka/RabbitMQ integration
2. Saga implementation (choreography or orchestration)
3. Event store with aggregate reconstruction
4. CQRS with separate read/write models
5. Idempotent event handlers
6. Schema registry for event versioning
7. Distributed tracing configuration
8. Monitoring dashboards for event metrics
9. Documentation of event flows and saga patterns
10. Load testing results demonstrating scalability

---

## Success Criteria

- All services communicate exclusively through events
- Saga compensations execute correctly on failures
- Event handlers are idempotent (duplicate events handled)
- Read models are eventually consistent with write models
- Event processing latency under 100ms (p99)
- Zero message loss under normal operation
- Distributed traces show complete request flow
- System handles 10,000+ events per second
- Recovery from broker failure within 30 seconds
- All events are versioned and backward compatible
