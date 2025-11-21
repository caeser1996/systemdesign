# Scalability Principles

## What is Scalability?

Scalability is the capability of a system to handle a growing amount of work by adding resources to the system.

## Types of Scaling

### Vertical Scaling (Scale Up)
Adding more power to an existing machine (CPU, RAM, Storage).

**Pros**:
- Simple to implement
- No code changes required
- Data consistency is easier
- Inter-process communication is faster

**Cons**:
- Hardware limits (can only scale so much)
- Single point of failure
- Downtime during upgrades
- Expensive at high end

**When to Use**:
- Small to medium applications
- When you need strong consistency
- When managing distributed systems is not feasible

### Horizontal Scaling (Scale Out)
Adding more machines to your pool of resources.

**Pros**:
- No theoretical limit to scaling
- Better fault tolerance
- Cost-effective (commodity hardware)
- Gradual scaling possible

**Cons**:
- Complex architecture
- Data consistency challenges
- Network latency between servers
- Load balancing required

**When to Use**:
- Large-scale applications
- When high availability is critical
- When you expect massive growth

## Scalability Dimensions

### 1. Request Load
Number of concurrent requests the system can handle.

**Solutions**:
- Load balancers
- Multiple application servers
- Auto-scaling groups

### 2. Data Volume
Amount of data the system can store and process.

**Solutions**:
- Database sharding
- Data partitioning
- Distributed databases
- Object storage

### 3. Geographic Distribution
Serving users across different regions.

**Solutions**:
- Multiple data centers
- CDNs
- Geo-routing
- Edge computing

## Scaling Patterns

### 1. Stateless Architecture
Services don't store session data locally.

**Implementation**:
```
Client Request → Load Balancer → Any Server → Database/Cache
```

**Benefits**:
- Easy to scale horizontally
- Any server can handle any request
- Simple failover

**Session Management**:
- Store in Redis/Memcached
- Use JWT tokens
- Sticky sessions (not recommended)

### 2. Caching Layer
Store frequently accessed data in memory.

**Levels**:
- **Client-side**: Browser cache, mobile app cache
- **CDN**: Static content caching
- **Application**: Redis, Memcached
- **Database**: Query cache, buffer pool

**Cache Strategies**:
- Cache-aside (Lazy loading)
- Write-through
- Write-back
- Refresh-ahead

### 3. Database Scaling

#### Read Replicas
- Master handles writes
- Replicas handle reads
- Asynchronous replication

```
Write → Master → Replicate → Replica 1, Replica 2, ...
Read → Load Balancer → Any Replica
```

#### Sharding (Horizontal Partitioning)
Split data across multiple databases.

**Sharding Strategies**:

**a) Range-based**:
- User IDs 1-1M → Shard 1
- User IDs 1M-2M → Shard 2

**b) Hash-based**:
- hash(user_id) % number_of_shards → Shard

**c) Geographic**:
- US users → US Shard
- EU users → EU Shard

**d) Directory-based**:
- Lookup table maps keys to shards

**Challenges**:
- Joins across shards
- Rebalancing data
- Celebrity/hotspot problem

### 4. Asynchronous Processing

Move time-consuming tasks to background workers.

```
Client → API → Queue → Workers → Database
         ↓
      Return immediately
```

**Use Cases**:
- Email sending
- Image processing
- Report generation
- Video transcoding

**Technologies**:
- RabbitMQ, Kafka, SQS
- Celery, Sidekiq, Bull

### 5. Microservices

Break monolith into smaller, independent services.

**Benefits**:
- Independent scaling
- Technology diversity
- Faster deployments
- Better fault isolation

**Challenges**:
- Network latency
- Data consistency
- Service discovery
- Monitoring complexity

## Performance Optimization Techniques

### 1. Database Optimization

**Indexing**:
- Create indexes on frequently queried columns
- Composite indexes for multi-column queries
- Avoid over-indexing (slows writes)

**Query Optimization**:
- Use EXPLAIN to analyze queries
- Avoid N+1 queries
- Select only needed columns
- Use pagination for large result sets

**Connection Pooling**:
- Reuse database connections
- Reduce connection overhead
- Configure pool size appropriately

### 2. Caching Strategies

**What to Cache**:
- Database query results
- Computed data
- Session data
- API responses
- Static content

**Cache Invalidation**:
- Time-based expiration (TTL)
- Event-based invalidation
- Manual purging

**Cache Patterns**:

**Cache-Aside**:
```python
def get_user(user_id):
    # Try cache first
    user = cache.get(f"user:{user_id}")
    if user:
        return user

    # Cache miss, fetch from DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    cache.set(f"user:{user_id}", user, ttl=3600)
    return user
```

**Write-Through**:
```python
def update_user(user_id, data):
    # Update DB first
    db.update("UPDATE users SET ... WHERE id = ?", user_id, data)

    # Then update cache
    cache.set(f"user:{user_id}", data, ttl=3600)
```

### 3. Load Balancing

**Algorithms**:
- **Round Robin**: Distribute evenly
- **Least Connections**: Send to server with fewest connections
- **Weighted**: Based on server capacity
- **IP Hash**: Same client → same server

**Health Checks**:
- Ping servers regularly
- Remove unhealthy servers from pool
- Add them back when healthy

### 4. Content Delivery Network (CDN)

**Benefits**:
- Reduce latency for global users
- Offload traffic from origin
- DDoS protection
- SSL/TLS termination

**What to Cache**:
- Images, videos, CSS, JavaScript
- API responses (when applicable)
- Static HTML pages

## Scalability Metrics

### 1. Response Time
Time to process a request.

**Target**:
- API: < 200ms (P95)
- Web page: < 2 seconds
- Database query: < 100ms

### 2. Throughput
Requests processed per second.

**Measurement**:
- QPS (Queries Per Second)
- TPS (Transactions Per Second)
- RPS (Requests Per Second)

### 3. Resource Utilization
How efficiently resources are used.

**Metrics**:
- CPU usage: < 70% average
- Memory usage: < 80%
- Disk I/O
- Network bandwidth

### 4. Error Rate
Percentage of failed requests.

**Target**:
- < 0.1% error rate
- Monitor 4xx and 5xx errors separately

## Common Bottlenecks

### 1. Database
**Symptoms**: Slow queries, connection pool exhaustion

**Solutions**:
- Add indexes
- Implement caching
- Use read replicas
- Database sharding

### 2. CPU
**Symptoms**: High CPU usage, slow processing

**Solutions**:
- Optimize algorithms
- Add more servers
- Use caching
- Offload to background jobs

### 3. Memory
**Symptoms**: Out of memory errors, swapping

**Solutions**:
- Optimize data structures
- Implement pagination
- Add more RAM
- Horizontal scaling

### 4. Network
**Symptoms**: High latency, bandwidth saturation

**Solutions**:
- Use CDN
- Compress data
- Batch requests
- Optimize payload size

### 5. Disk I/O
**Symptoms**: Slow read/write operations

**Solutions**:
- Use SSDs
- Implement caching
- Optimize file access patterns
- Use distributed file systems

## Real-World Example: Scaling Instagram

### Phase 1: Single Server (0-10K users)
- Single EC2 instance
- PostgreSQL on same server
- All-in-one deployment

### Phase 2: Separate DB (10K-100K users)
- Application on EC2
- Separate RDS instance
- CloudFront for static files

### Phase 3: Horizontal Scaling (100K-1M users)
- Multiple app servers
- Load balancer (ELB)
- Redis for caching
- S3 for media storage

### Phase 4: Service Separation (1M-10M users)
- Separate services (feed, user, media)
- Message queues (SQS)
- Read replicas for database
- Memcached cluster

### Phase 5: Global Scale (10M+ users)
- Multiple regions
- Cassandra for data
- CDN for global distribution
- Microservices architecture

## Best Practices

1. **Design for Horizontal Scaling** from the start
2. **Use Caching Aggressively** at every layer
3. **Make Services Stateless** when possible
4. **Async Everything** that doesn't need to be sync
5. **Monitor Everything** to identify bottlenecks early
6. **Plan for Failure** - design for redundancy
7. **Load Test Regularly** to understand limits
8. **Start Simple** - don't over-engineer early
9. **Measure Before Optimizing** - no premature optimization
10. **Document Capacity** - know your system limits
