# Microservices vs Monolith

## Monolithic Architecture

### What is a Monolith?

A single unified application where all components are tightly coupled and deployed as one unit.

```
┌─────────────────────────────────────┐
│         Monolithic Application       │
├─────────────────────────────────────┤
│  ┌────────┐  ┌────────┐  ┌────────┐ │
│  │  User  │  │Product │  │ Order  │ │
│  │Service │  │Service │  │Service │ │
│  └────────┘  └────────┘  └────────┘ │
│                                      │
│      ┌─────────────────────┐        │
│      │   Single Database    │        │
│      └─────────────────────┘        │
└─────────────────────────────────────┘
```

### Pros of Monolith

**1. Simple to Develop**:
- Single codebase
- Easy to navigate
- Standard tools
- Clear structure

**2. Easy to Deploy**:
- One deployment unit
- No coordination needed
- Simple rollback
- Fewer moving parts

**3. Easy to Test**:
- End-to-end testing straightforward
- No network issues
- Single environment
- Easier debugging

**4. Performance**:
- No network latency between components
- In-memory calls are fast
- No serialization overhead
- Shared resources

**5. Simpler Operations**:
- One application to monitor
- Centralized logging
- Single technology stack
- Fewer servers

### Cons of Monolith

**1. Scaling Limitations**:
- Must scale entire application
- Cannot scale components independently
- Inefficient resource usage
- Memory and CPU constraints

**2. Technology Lock-in**:
- Stuck with initial tech choices
- Difficult to adopt new technologies
- Entire rewrite needed for changes
- All teams use same stack

**3. Slower Development**:
- Large codebase hard to understand
- Long build and deployment times
- Changes affect entire app
- Coordination bottleneck

**4. Reliability**:
- Single point of failure
- Bug in one module crashes entire app
- No fault isolation
- Risky deployments

**5. Team Scalability**:
- Hard to parallelize work
- Merge conflicts increase
- Code ownership unclear
- Onboarding difficult

## Microservices Architecture

### What are Microservices?

Independent, loosely coupled services that communicate over a network. Each service owns its data and can be deployed independently.

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  User    │     │ Product  │     │  Order   │
│ Service  │     │ Service  │     │ Service  │
├──────────┤     ├──────────┤     ├──────────┤
│ User DB  │     │Product DB│     │ Order DB │
└──────────┘     └──────────┘     └──────────┘
      │                │                │
      └────────────────┴────────────────┘
              API Gateway / Service Mesh
```

### Pros of Microservices

**1. Independent Scaling**:
```
High traffic on product catalog → Scale only product service
Low traffic on user service → Save costs
```

**2. Technology Freedom**:
- Choose best tool for each service
- Upgrade independently
- Experiment with new tech
- Polyglot architecture

```
User Service → Node.js
Product Service → Go
Order Service → Python
Search Service → Java + Elasticsearch
```

**3. Faster Development**:
- Small, focused codebases
- Independent deployments
- Parallel team work
- Faster iterations

**4. Better Fault Isolation**:
```
Payment service down → Checkout fails
But → Users can still browse products
```

**5. Team Scalability**:
- Clear ownership
- Smaller teams per service
- Less coordination
- Autonomous teams

### Cons of Microservices

**1. Complexity**:
- Distributed system challenges
- Network latency and failures
- Data consistency issues
- Debugging distributed traces

**2. Operational Overhead**:
- Multiple deployments
- Service discovery needed
- Monitoring many services
- More infrastructure

**3. Data Management**:
- No distributed transactions
- Eventual consistency
- Data duplication
- Cross-service queries difficult

**4. Network Overhead**:
- HTTP/gRPC calls slower than in-memory
- Serialization/deserialization cost
- Potential cascading failures
- Circuit breakers needed

**5. Testing Challenges**:
- Integration testing complex
- Need service mocking
- Environment setup harder
- End-to-end tests fragile

## When to Use What?

### Use Monolith When:

✅ **Small team** (< 10 developers)
✅ **Simple application** with limited scope
✅ **MVP or startup** (speed to market)
✅ **Well-defined domain** unlikely to change
✅ **Limited resources** for operations
✅ **Strong consistency** requirements

**Example**:
- Small SaaS application
- Internal tool
- Blog or CMS
- Simple e-commerce

### Use Microservices When:

✅ **Large team** (multiple teams)
✅ **Complex domain** needing separation
✅ **Different scaling** requirements per component
✅ **Technology diversity** needed
✅ **Frequent deployments** required
✅ **High availability** critical

**Example**:
- Large e-commerce platform (Amazon)
- Streaming service (Netflix)
- Social network (Twitter)
- SaaS with many features (Salesforce)

## Migration Strategy: Monolith to Microservices

### 1. Strangler Fig Pattern

Gradually replace parts of monolith with microservices.

```
                   ┌──────────────┐
Client → Proxy →  │  Monolith    │
                   └──────────────┘

          ↓ Extract service

                   ┌──────────────┐
              ┌──→ │   Service 1  │
Client → Proxy ┤    └──────────────┘
              └──→ │  Monolith    │
                   └──────────────┘

          ↓ Continue

                   ┌──────────────┐
              ┌──→ │   Service 1  │
              │    └──────────────┘
Client → Proxy ┼──→ │   Service 2  │
              │    └──────────────┘
              └──→ │  Remaining   │
                   └──────────────┘
```

**Steps**:
1. Identify bounded context
2. Create new microservice
3. Route requests via proxy
4. Migrate data
5. Decommission from monolith

### 2. Database Decomposition

**Problem**: Shared database couples services

**Solution**:
```
Phase 1: Separate schemas in same DB
users_schema.users
products_schema.products

Phase 2: Separate databases
users_db → users table
products_db → products table

Phase 3: Service ownership
User Service owns users_db
Product Service owns products_db
```

**Handle data dependencies**:
- API calls between services
- Event-driven architecture
- Data replication
- CQRS pattern

## Microservices Patterns

### 1. API Gateway

Single entry point for all clients.

```
Mobile App ─┐
Web App ────┤
            │     ┌──────────────┐
            └───→ │ API Gateway  │
                  └──────┬───────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
    ┌───▼───┐      ┌────▼────┐     ┌────▼────┐
    │Users  │      │Products │     │ Orders  │
    │Service│      │ Service │     │ Service │
    └───────┘      └─────────┘     └─────────┘
```

**Responsibilities**:
- Request routing
- Authentication/Authorization
- Rate limiting
- Request/Response transformation
- Protocol translation

**Technologies**: Kong, AWS API Gateway, Azure API Management

### 2. Service Discovery

Services need to find each other dynamically.

**Client-Side Discovery**:
```
Service A → Registry (get Service B location) → Service B
```

**Server-Side Discovery**:
```
Service A → Load Balancer → Service B (LB queries registry)
```

**Technologies**: Consul, Eureka, Etcd, Zookeeper

### 3. Circuit Breaker

Prevent cascading failures.

```python
class CircuitBreaker:
    def __init__(self, threshold=5, timeout=60):
        self.threshold = threshold
        self.timeout = timeout
        self.failures = 0
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
        self.last_failure_time = None

    def call(self, func):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpen("Service unavailable")

        try:
            result = func()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failures = 0
            return result
        except Exception as e:
            self.failures += 1
            self.last_failure_time = time.time()
            if self.failures >= self.threshold:
                self.state = "OPEN"
            raise e
```

**States**:
- **CLOSED**: Normal operation
- **OPEN**: Fail fast, don't call service
- **HALF_OPEN**: Try one request to see if recovered

### 4. Saga Pattern

Distributed transactions across services.

**Choreography** (Event-driven):
```
Order Service → Order Created Event
  → Payment Service → Payment Processed Event
    → Inventory Service → Inventory Reserved Event
      → Shipping Service → Shipped Event

If fails → Compensation events
```

**Orchestration** (Central coordinator):
```
Saga Orchestrator:
  1. Create Order
  2. Process Payment (if fails → cancel order)
  3. Reserve Inventory (if fails → refund payment)
  4. Ship Order (if fails → release inventory)
```

### 5. CQRS (Command Query Responsibility Segregation)

Separate read and write models.

```
Commands (Writes):
  Client → Command Service → Write DB

Queries (Reads):
  Client → Query Service → Read DB (optimized)

Write DB → Event → Sync → Read DB
```

**Benefits**:
- Optimize read and write separately
- Scale independently
- Different data models

**Use Cases**:
- Event sourcing
- Complex queries
- High read/write ratio difference

### 6. Event Sourcing

Store all changes as events.

```
User Registered → Event 1
Email Updated → Event 2
Password Changed → Event 3

Current State = Replay all events
```

**Benefits**:
- Complete audit trail
- Time travel (rebuild state at any point)
- Event-driven architecture

**Challenges**:
- Complexity
- Eventual consistency
- Event schema evolution

## Inter-Service Communication

### Synchronous (REST/gRPC)

**REST**:
```python
# Service A calls Service B
response = requests.get('http://service-b/api/products/123')
product = response.json()
```

**Pros**:
- Simple
- Request/response clear
- Immediate feedback

**Cons**:
- Tight coupling
- Cascading failures
- Higher latency

**gRPC**:
```protobuf
service ProductService {
  rpc GetProduct (ProductRequest) returns (Product);
}
```

**Pros**:
- Faster than REST
- Strong typing
- Bidirectional streaming

**Cons**:
- Less human-readable
- More complex setup

### Asynchronous (Message Queue)

**Event-Driven**:
```python
# Service A publishes event
event_bus.publish('order.created', order_data)

# Service B subscribes
@event_bus.subscribe('order.created')
def handle_order_created(order_data):
    process_payment(order_data)
```

**Pros**:
- Loose coupling
- Better fault tolerance
- Handles traffic spikes

**Cons**:
- Eventually consistent
- Complex debugging
- Message ordering challenges

**Technologies**: RabbitMQ, Kafka, AWS SQS, Google Pub/Sub

## Data Management

### Database per Service

**Pattern**: Each microservice has its own database.

**Pros**:
- Data encapsulation
- Independent scaling
- Technology choice

**Cons**:
- Data duplication
- No distributed transactions
- Complex queries

### Shared Database (Anti-pattern)

**Why it's bad**:
- Tight coupling
- Schema changes affect all services
- Difficult to scale
- No clear ownership

**Sometimes acceptable**:
- Migration phase
- Read-only shared data
- Legacy constraints

## Monitoring and Observability

### Distributed Tracing

Track request across services.

```
Request ID: abc123
Trace:
  API Gateway → 2ms
  → User Service → 10ms
    → Database → 50ms
  → Product Service → 15ms
    → Cache → 2ms
  → Order Service → 30ms
Total: 109ms
```

**Tools**: Jaeger, Zipkin, AWS X-Ray

### Centralized Logging

Aggregate logs from all services.

```
Service A → Logs → Elasticsearch
Service B → Logs → Elasticsearch
Service C → Logs → Elasticsearch

Kibana → Query and visualize
```

**Tools**: ELK Stack, Splunk, Datadog

### Metrics

**Service-Level Metrics**:
- Request rate
- Error rate
- Response time (P50, P95, P99)
- Resource usage (CPU, memory)

**Business Metrics**:
- Orders per minute
- Revenue
- Active users

**Tools**: Prometheus + Grafana, Datadog, New Relic

## Best Practices

### Microservices

1. **Design around business domains** (DDD)
2. **Keep services small** and focused
3. **Automate everything** (CI/CD, testing)
4. **Design for failure** (circuit breakers, retries)
5. **Use API gateways** for client routing
6. **Implement distributed tracing**
7. **Centralize logging**
8. **Version your APIs**
9. **Use asynchronous communication** when possible
10. **Document service dependencies**

### Monolith

1. **Modular design** (even in monolith)
2. **Clear layer separation**
3. **Avoid tight coupling**
4. **Good test coverage**
5. **Automated deployment**
6. **Plan for future microservices** (if needed)

## Real-World Example: E-commerce Evolution

### Phase 1: Monolith (Year 1)
```
Single Rails app
PostgreSQL database
5 developers
100 requests/second
```

### Phase 2: Monolith + Cache (Year 2)
```
Same monolith
+ Redis for caching
+ CDN for static assets
10 developers
1,000 requests/second
```

### Phase 3: Extract Critical Services (Year 3)
```
Monolith (checkout, user management)
+ Payment Service (microservice)
+ Search Service (Elasticsearch)
+ Recommendation Service (microservice)
20 developers
10,000 requests/second
```

### Phase 4: Full Microservices (Year 4+)
```
API Gateway
User Service
Product Service
Order Service
Payment Service
Inventory Service
Shipping Service
Notification Service
Recommendation Service
50+ developers
100,000 requests/second
```

## Decision Framework

| Criteria | Monolith | Microservices |
|----------|----------|---------------|
| Team size | < 10 | 10+ |
| Product complexity | Low-Medium | High |
| Deployment frequency | Weekly/Monthly | Daily/Hourly |
| Scalability needs | Uniform | Variable |
| Time to market | Fast (MVP) | Slower (setup) |
| Operational maturity | Low-Medium | High |
| Budget | Limited | Substantial |

**Rule of Thumb**: Start with a well-structured monolith, extract microservices when clear pain points emerge.
