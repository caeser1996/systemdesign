# Caching Strategies

## What is Caching?

Caching is storing copies of frequently accessed data in high-speed storage (usually RAM) to reduce latency and database load.

**Benefits**:
- Reduced latency (microseconds vs milliseconds)
- Lower database load
- Better scalability
- Cost savings (fewer database queries)

**When to Cache**:
- Data read frequently
- Expensive to compute
- Doesn't change often
- Same data requested by many users

## Cache Levels

### 1. Client-Side Cache
**Browser Cache**:
- HTML, CSS, JavaScript, images
- Controlled by HTTP headers
- Reduces server requests

**Mobile App Cache**:
- API responses
- Images and assets
- User preferences

### 2. CDN (Content Delivery Network)
- Static assets (images, videos, CSS, JS)
- Geographically distributed
- Edge caching

### 3. Application Cache
- **In-Memory**: Redis, Memcached
- **Application-Level**: Local cache in app
- Session data, user data, computed results

### 4. Database Cache
- Query cache
- Buffer pool (InnoDB)
- Result set caching

## Caching Patterns

### 1. Cache-Aside (Lazy Loading)

**Flow**:
```
1. Check cache
2. If HIT: Return cached data
3. If MISS: Query database
4. Store in cache
5. Return data
```

**Implementation**:
```python
def get_user(user_id):
    # Check cache
    cache_key = f"user:{user_id}"
    user = cache.get(cache_key)

    if user is not None:
        return user  # Cache hit

    # Cache miss - query database
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # Store in cache (1 hour TTL)
    cache.set(cache_key, user, ttl=3600)

    return user
```

**Pros**:
- Only cache requested data
- Cache failures don't break app
- Data model can differ from DB

**Cons**:
- First request is slow (cache miss)
- Stale data possible
- Cache and DB can diverge

**Use Cases**:
- Read-heavy workloads
- Expensive queries
- User profiles, product catalogs

### 2. Write-Through Cache

**Flow**:
```
1. Write to cache
2. Cache writes to database synchronously
3. Return success
```

**Implementation**:
```python
def update_user(user_id, data):
    cache_key = f"user:{user_id}"

    # Update database
    db.update("UPDATE users SET ... WHERE id = ?", user_id, data)

    # Update cache
    cache.set(cache_key, data, ttl=3600)

    return data
```

**Pros**:
- Cache always consistent with DB
- No stale data
- Read performance good

**Cons**:
- Higher write latency
- Data written but never read wastes cache
- Still need cache-aside for reads

**Use Cases**:
- Strong consistency required
- Data read soon after write
- Critical data integrity

### 3. Write-Behind (Write-Back) Cache

**Flow**:
```
1. Write to cache immediately
2. Return success
3. Asynchronously write to database later
```

**Implementation**:
```python
def update_user(user_id, data):
    cache_key = f"user:{user_id}"

    # Update cache immediately
    cache.set(cache_key, data, ttl=3600)

    # Queue database write
    queue.enqueue('update_db', user_id, data)

    return data  # Return before DB write
```

**Pros**:
- Very low write latency
- Can batch database writes
- Absorbs write spikes

**Cons**:
- Risk of data loss if cache fails
- Complex implementation
- Eventual consistency

**Use Cases**:
- Write-heavy workloads
- Tolerates eventual consistency
- Gaming leaderboards, analytics

### 4. Refresh-Ahead Cache

**Flow**:
```
1. Predict data will be needed
2. Refresh cache before expiration
3. Always serve from cache
```

**Implementation**:
```python
def get_popular_products():
    cache_key = "popular_products"
    products = cache.get(cache_key)

    # Check if close to expiration
    ttl_remaining = cache.ttl(cache_key)
    if ttl_remaining < 300:  # Less than 5 minutes
        # Refresh in background
        queue.enqueue('refresh_popular_products')

    return products
```

**Pros**:
- Always fast responses
- No cache misses for predictable data
- Smooth performance

**Cons**:
- Complex prediction logic
- May refresh unused data
- More cache memory needed

**Use Cases**:
- Predictable access patterns
- Real-time dashboards
- Popular content

## Cache Eviction Policies

### 1. LRU (Least Recently Used)
Evicts least recently accessed items.

**When to Use**:
- General purpose
- Default for most caches
- Access patterns have temporal locality

### 2. LFU (Least Frequently Used)
Evicts least frequently accessed items.

**When to Use**:
- Long-term popularity matters
- Clear hot and cold data

### 3. FIFO (First In First Out)
Evicts oldest items first.

**When to Use**:
- Time-based data
- Simple cache needs

### 4. TTL (Time To Live)
Items expire after fixed time.

**When to Use**:
- Data has known freshness period
- Combined with other policies

### 5. Random Replacement
Evicts random items.

**When to Use**:
- No clear access pattern
- Simple implementation needed

## Cache Invalidation Strategies

> "There are only two hard things in Computer Science: cache invalidation and naming things." - Phil Karlton

### 1. TTL-Based
Set expiration time on cache entries.

```python
cache.set("key", value, ttl=3600)  # Expires in 1 hour
```

**Pros**:
- Simple implementation
- Automatic cleanup
- Predictable memory usage

**Cons**:
- May serve stale data
- May evict fresh data
- Not event-driven

### 2. Event-Based
Invalidate when source data changes.

```python
def update_user(user_id, data):
    db.update("UPDATE users SET ... WHERE id = ?", user_id, data)

    # Invalidate cache
    cache.delete(f"user:{user_id}")
```

**Pros**:
- Always fresh data
- No stale data served
- Efficient cache usage

**Cons**:
- Complex to implement at scale
- Must track all dependencies
- Race conditions possible

### 3. Write-Through + TTL
Combine both approaches.

```python
def update_user(user_id, data):
    db.update("UPDATE users SET ... WHERE id = ?", user_id, data)

    # Update cache with TTL as backup
    cache.set(f"user:{user_id}", data, ttl=3600)
```

## Distributed Caching

### Redis

**Features**:
- Data structures: strings, lists, sets, hashes, sorted sets
- Persistence options (AOF, RDS)
- Pub/sub messaging
- Lua scripting
- Replication

**Architecture**:
```
Application Servers → Redis Cluster (Master + Replicas)
```

**Configuration Example**:
```python
import redis

# Single instance
r = redis.Redis(host='localhost', port=6379, db=0)

# Set with expiration
r.setex('key', 3600, 'value')

# Get
value = r.get('key')

# Hash operations
r.hset('user:1', 'name', 'John')
r.hset('user:1', 'email', 'john@example.com')
user = r.hgetall('user:1')

# Lists (for queues)
r.lpush('queue', 'item1')
item = r.rpop('queue')
```

### Memcached

**Features**:
- Simple key-value store
- Multi-threaded
- No persistence
- Very fast

**When to Use**:
- Simple caching needs
- No persistence required
- Multi-threaded benefit

**Configuration Example**:
```python
import memcache

mc = memcache.Client(['127.0.0.1:11211'])

# Set
mc.set('key', 'value', time=3600)

# Get
value = mc.get('key')

# Delete
mc.delete('key')
```

## Cache Consistency Patterns

### 1. Cache-Aside with Write-Through
```python
def update_user(user_id, data):
    # Write to DB first
    db.update("UPDATE users SET ... WHERE id = ?", user_id, data)

    # Invalidate or update cache
    cache.set(f"user:{user_id}", data, ttl=3600)
```

### 2. Two-Phase Commit
```python
def update_user(user_id, data):
    # Start transaction
    with db.transaction():
        db.update("UPDATE users SET ... WHERE id = ?", user_id, data)
        cache.delete(f"user:{user_id}")
        # Commit if both succeed
```

### 3. Event-Driven Invalidation
```python
# Producer
def update_user(user_id, data):
    db.update("UPDATE users SET ... WHERE id = ?", user_id, data)
    event_bus.publish('user.updated', {'user_id': user_id})

# Consumer
def on_user_updated(event):
    user_id = event['user_id']
    cache.delete(f"user:{user_id}")
```

## Caching Anti-Patterns

### 1. Cache Stampede (Thundering Herd)

**Problem**:
```
Cache expires → 1000 requests miss → 1000 DB queries
```

**Solution 1: Locking**
```python
def get_user(user_id):
    cache_key = f"user:{user_id}"
    lock_key = f"lock:{cache_key}"

    user = cache.get(cache_key)
    if user:
        return user

    # Try to acquire lock
    if cache.setnx(lock_key, 1, ttl=10):
        # Got lock - fetch from DB
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        cache.set(cache_key, user, ttl=3600)
        cache.delete(lock_key)
        return user
    else:
        # Someone else is fetching - wait and retry
        time.sleep(0.1)
        return get_user(user_id)
```

**Solution 2: Probabilistic Early Expiration**
```python
import random

def get_user(user_id):
    cache_key = f"user:{user_id}"
    user = cache.get(cache_key)

    ttl_remaining = cache.ttl(cache_key)
    # Randomly refresh before expiration
    if ttl_remaining < 300 and random.random() < 0.1:
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        cache.set(cache_key, user, ttl=3600)

    return user
```

### 2. Caching Large Objects

**Problem**: Wasted memory, slow serialization

**Solution**: Cache smaller, specific data
```python
# Bad
cache.set('user:1', entire_user_object)

# Good
cache.set('user:1:name', user.name)
cache.set('user:1:email', user.email)
```

### 3. No Eviction Policy

**Problem**: Cache grows indefinitely, OOM errors

**Solution**: Always set TTL or max memory with eviction policy
```python
# Redis config
maxmemory 2gb
maxmemory-policy allkeys-lru
```

## Cache Metrics and Monitoring

### Key Metrics

**Hit Rate**:
```
Hit Rate = Cache Hits / (Cache Hits + Cache Misses)
```
- Target: > 80% for most applications
- > 95% for heavily cached data

**Miss Rate**:
```
Miss Rate = 1 - Hit Rate
```

**Eviction Rate**:
Number of items evicted per second.
- High rate indicates insufficient cache size

**Memory Usage**:
- Monitor to prevent OOM
- Set alerts at 80% capacity

**Latency**:
- P50, P95, P99 response times
- Should be < 1ms for Redis/Memcached

### Monitoring Commands

**Redis**:
```bash
# Stats
redis-cli INFO stats

# Memory
redis-cli INFO memory

# Hit rate
hits=$(redis-cli INFO stats | grep keyspace_hits | cut -d: -f2)
misses=$(redis-cli INFO stats | grep keyspace_misses | cut -d: -f2)
```

## Best Practices

1. **Set Appropriate TTLs**: Balance freshness vs performance
2. **Monitor Hit Rates**: Optimize cache for better hit rates
3. **Handle Cache Failures Gracefully**: App should work without cache
4. **Use Namespacing**: Prefix keys to avoid collisions
5. **Compress Large Values**: Save memory and network
6. **Warm Up Cache**: Pre-populate critical data
7. **Set Maximum Memory**: Prevent OOM with eviction policy
8. **Version Cache Keys**: For schema changes
9. **Monitor Expiration**: Track TTL patterns
10. **Document Cache Strategy**: Team alignment on caching decisions

## Real-World Example: E-Commerce Product Catalog

```python
class ProductCache:
    def __init__(self, redis_client, db):
        self.cache = redis_client
        self.db = db
        self.ttl = 3600  # 1 hour

    def get_product(self, product_id):
        """Cache-aside pattern"""
        key = f"product:{product_id}"
        product = self.cache.get(key)

        if product:
            return json.loads(product)

        # Cache miss
        product = self.db.query(
            "SELECT * FROM products WHERE id = ?",
            product_id
        )

        if product:
            self.cache.setex(key, self.ttl, json.dumps(product))

        return product

    def update_product(self, product_id, data):
        """Write-through pattern"""
        self.db.update(
            "UPDATE products SET ... WHERE id = ?",
            product_id, data
        )

        # Update cache
        key = f"product:{product_id}"
        self.cache.setex(key, self.ttl, json.dumps(data))

    def get_popular_products(self):
        """Refresh-ahead pattern"""
        key = "popular_products"
        products = self.cache.get(key)

        if products:
            # Check if needs refresh
            if self.cache.ttl(key) < 300:
                self.refresh_popular_products.delay()  # Background job
            return json.loads(products)

        return self.refresh_popular_products()

    def refresh_popular_products(self):
        products = self.db.query(
            "SELECT * FROM products ORDER BY views DESC LIMIT 100"
        )
        self.cache.setex(
            "popular_products",
            self.ttl,
            json.dumps(products)
        )
        return products
```
