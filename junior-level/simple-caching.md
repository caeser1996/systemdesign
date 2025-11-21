# Simple Caching

## What is Caching?

Caching is storing frequently accessed data in a fast-access location (usually memory) to avoid repeatedly fetching it from a slower source (like a database or API).

**Analogy**: Like keeping your favorite book on your desk instead of walking to the library every time you want to read it.

## Why Cache?

### Without Caching
```
User Request → Server → Database (50ms) → Server → User
Every request takes 50ms+
Database gets overloaded
```

### With Caching
```
User Request → Server → Cache (1ms) → Server → User
10-100x faster!
Database load reduced by 80-90%
```

## Where to Cache

### 1. Browser Cache
Your web browser stores images, CSS, JavaScript.

```html
<!-- Browser caches this image -->
<img src="logo.png">

<!-- Next visit: loads instantly from browser cache -->
```

**Controlled by HTTP headers**:
```http
Cache-Control: max-age=3600  (cache for 1 hour)
```

### 2. Application Cache
In your server's memory:

```python
# Global dictionary as cache
cache = {}

def get_user(user_id):
    # Check cache first
    if user_id in cache:
        return cache[user_id]  # Fast!

    # Cache miss - query database
    user = database.get_user(user_id)

    # Store in cache
    cache[user_id] = user

    return user
```

### 3. Database Cache
Database keeps frequently accessed data in memory.

```sql
-- MySQL query cache (deprecated in MySQL 8.0)
-- InnoDB buffer pool caches table data
```

### 4. CDN (Content Delivery Network)
Caches static files (images, videos) closer to users globally.

```
User in India → CDN Server in India (cached image)
instead of
User in India → Origin Server in USA
```

## Simple Caching Example

### Python Dictionary Cache

```python
# Simple in-memory cache
cache = {}

def get_product(product_id):
    # Step 1: Check if in cache
    if product_id in cache:
        print("Cache HIT!")
        return cache[product_id]

    # Step 2: Cache miss - fetch from database
    print("Cache MISS - querying database...")
    product = database.query(f"SELECT * FROM products WHERE id = {product_id}")

    # Step 3: Store in cache for next time
    cache[product_id] = product

    return product

# First call - cache miss
get_product(123)  # Queries database

# Second call - cache hit
get_product(123)  # Returns from cache (fast!)
```

### With Expiration (TTL)

```python
import time

cache = {}

def get_user(user_id):
    now = time.time()

    # Check if cached and not expired
    if user_id in cache:
        cached_data, expiry_time = cache[user_id]
        if now < expiry_time:
            return cached_data  # Cache hit
        else:
            del cache[user_id]  # Expired, remove

    # Fetch from database
    user = database.get_user(user_id)

    # Cache for 5 minutes (300 seconds)
    cache[user_id] = (user, now + 300)

    return user
```

## Cache Strategies

### 1. Cache-Aside (Lazy Loading)

Most common pattern.

```python
def get_data(key):
    # Try cache first
    data = cache.get(key)
    if data:
        return data

    # Not in cache - fetch from DB
    data = database.get(key)

    # Put in cache
    cache.set(key, data)

    return data
```

**When to use**: General purpose, read-heavy workloads

### 2. Write-Through Cache

Write to cache AND database together.

```python
def update_user(user_id, data):
    # Update database
    database.update(user_id, data)

    # Update cache
    cache.set(user_id, data)
```

**Pros**: Cache always up-to-date
**Cons**: Slower writes

### 3. Write-Behind Cache

Write to cache first, database later.

```python
def update_user(user_id, data):
    # Update cache immediately
    cache.set(user_id, data)

    # Queue database update for later
    queue.add_job('update_database', user_id, data)
```

**Pros**: Very fast writes
**Cons**: Risk of data loss if cache fails

## Redis - Popular Caching Tool

Redis is an in-memory data store commonly used for caching.

### Installation
```bash
# Start Redis server
redis-server

# Redis runs on port 6379
```

### Basic Usage

```python
import redis

# Connect to Redis
r = redis.Redis(host='localhost', port=6379)

# Set value (cache for 1 hour)
r.setex('user:123', 3600, 'John Doe')

# Get value
name = r.get('user:123')  # Returns 'John Doe'

# Check if exists
exists = r.exists('user:123')  # Returns True

# Delete
r.delete('user:123')
```

### Caching Database Queries

```python
import redis
import json

r = redis.Redis()

def get_user(user_id):
    cache_key = f"user:{user_id}"

    # Check cache
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    # Query database
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # Cache for 1 hour
    r.setex(cache_key, 3600, json.dumps(user))

    return user
```

### Caching API Responses

```python
def get_weather(city):
    cache_key = f"weather:{city}"

    # Check cache
    cached = r.get(cache_key)
    if cached:
        return cached

    # Call external API (slow)
    weather = weather_api.get(city)

    # Cache for 10 minutes
    r.setex(cache_key, 600, weather)

    return weather
```

## Cache Invalidation

> "There are only two hard things in Computer Science: cache invalidation and naming things." - Phil Karlton

### Problem
Cached data can become stale (outdated).

### Solutions

**1. Time-Based (TTL - Time To Live)**
```python
# Cache expires after 1 hour
cache.set('key', 'value', ttl=3600)
```

**Pros**: Simple, automatic cleanup
**Cons**: May serve stale data

**2. Event-Based**
```python
def update_user(user_id, data):
    # Update database
    database.update(user_id, data)

    # Invalidate cache
    cache.delete(f"user:{user_id}")
```

**Pros**: Always fresh data
**Cons**: More complex

**3. Hybrid**
```python
def update_user(user_id, data):
    database.update(user_id, data)

    # Update cache with new data + TTL
    cache.setex(f"user:{user_id}", 3600, data)
```

## What to Cache?

### Good Candidates

✅ **Database query results**
```python
# Expensive query
top_products = cache_or_query("top_products",
    "SELECT * FROM products ORDER BY sales DESC LIMIT 10")
```

✅ **API responses**
```python
# External API calls
weather = cache_or_api_call(f"weather:{city}", weather_api.get, city)
```

✅ **Computed values**
```python
# Expensive calculation
statistics = cache_or_compute("daily_stats", calculate_statistics)
```

✅ **User sessions**
```python
# User session data
session = cache.get(f"session:{session_id}")
```

✅ **Static content**
```python
# Homepage HTML (changes rarely)
homepage = cache.get("homepage_html")
```

### Poor Candidates

❌ **Frequently changing data**
- Real-time stock prices
- Live sports scores

❌ **User-specific data (unless properly keyed)**
- Shopping cart (cache per user)

❌ **Large objects**
- Entire database tables
- Large files

## Cache Metrics

### Hit Rate
Percentage of requests served from cache.

```python
hits = 80
misses = 20
total = hits + misses

hit_rate = hits / total * 100  # 80%
```

**Good hit rate**: 70-90%

### Cache Size
Monitor memory usage.

```python
# Redis
info = r.info('memory')
used_memory = info['used_memory_human']  # e.g., "100MB"
```

## Common Caching Patterns

### Pattern 1: User Profile

```python
def get_user_profile(user_id):
    key = f"profile:{user_id}"

    # Check cache
    profile = cache.get(key)
    if profile:
        return json.loads(profile)

    # Fetch from DB
    profile = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # Cache for 30 minutes
    cache.setex(key, 1800, json.dumps(profile))

    return profile
```

### Pattern 2: Product Catalog

```python
def get_products(category):
    key = f"products:{category}"

    products = cache.get(key)
    if products:
        return json.loads(products)

    products = db.query(
        "SELECT * FROM products WHERE category = ? ORDER BY name",
        category
    )

    # Cache for 1 hour
    cache.setex(key, 3600, json.dumps(products))

    return products
```

### Pattern 3: Computed Dashboard

```python
def get_dashboard_stats():
    key = "dashboard:stats"

    stats = cache.get(key)
    if stats:
        return json.loads(stats)

    # Expensive computation
    stats = {
        'total_users': db.count("SELECT COUNT(*) FROM users"),
        'total_orders': db.count("SELECT COUNT(*) FROM orders"),
        'revenue': db.sum("SELECT SUM(total) FROM orders")
    }

    # Cache for 5 minutes
    cache.setex(key, 300, json.dumps(stats))

    return stats
```

## Cache Best Practices

### 1. Set Expiration (TTL)

Always set TTL to avoid stale data:

```python
# Good
cache.setex('key', 3600, 'value')  # Expires in 1 hour

# Bad
cache.set('key', 'value')  # Never expires!
```

### 2. Use Meaningful Keys

```python
# Good
cache.set('user:123:profile', data)
cache.set('product:456:details', data)

# Bad
cache.set('u123', data)
cache.set('p456', data)
```

### 3. Handle Cache Failures

```python
def get_data(key):
    try:
        # Try cache
        data = cache.get(key)
        if data:
            return data
    except Exception as e:
        # Cache failure - log but continue
        logger.error(f"Cache error: {e}")

    # Fallback to database
    return database.get(key)
```

### 4. Monitor Hit Rate

```python
class CacheMetrics:
    def __init__(self):
        self.hits = 0
        self.misses = 0

    def record_hit(self):
        self.hits += 1

    def record_miss(self):
        self.misses += 1

    def hit_rate(self):
        total = self.hits + self.misses
        return (self.hits / total * 100) if total > 0 else 0

metrics = CacheMetrics()

def get_data(key):
    data = cache.get(key)
    if data:
        metrics.record_hit()
        return data

    metrics.record_miss()
    data = database.get(key)
    cache.set(key, data)
    return data
```

### 5. Cache Small Objects

```python
# Good - cache individual users
cache.set('user:123', user_data)

# Bad - cache entire table
cache.set('all_users', all_users)  # Too large!
```

## Simple Implementation

Complete example with a class:

```python
import time

class SimpleCache:
    def __init__(self):
        self.cache = {}

    def get(self, key):
        if key in self.cache:
            value, expiry = self.cache[key]
            if time.time() < expiry:
                return value
            else:
                # Expired
                del self.cache[key]
        return None

    def set(self, key, value, ttl=3600):
        expiry = time.time() + ttl
        self.cache[key] = (value, expiry)

    def delete(self, key):
        if key in self.cache:
            del self.cache[key]

    def clear(self):
        self.cache = {}

# Usage
cache = SimpleCache()

cache.set('user:123', {'name': 'John'}, ttl=60)

user = cache.get('user:123')  # Returns {'name': 'John'}

time.sleep(61)  # Wait for expiration

user = cache.get('user:123')  # Returns None (expired)
```

## Interview Questions

### Q1: What is caching and why use it?

**Answer**: Caching stores frequently accessed data in fast storage (memory) to reduce latency and database load. It's used to improve performance and scalability.

### Q2: Where can you cache data?

**Answer**:
- Browser cache (client-side)
- Application cache (server memory)
- Distributed cache (Redis, Memcached)
- CDN (static content)
- Database cache (query cache, buffer pool)

### Q3: What is cache invalidation?

**Answer**: Removing or updating stale data in the cache. Main strategies:
- TTL (time-based expiration)
- Event-based (invalidate on update)
- Manual purging

### Q4: What is the difference between cache hit and cache miss?

**Answer**:
- **Cache hit**: Data found in cache (fast)
- **Cache miss**: Data not in cache, must fetch from source (slow)

### Q5: When should you NOT cache?

**Answer**:
- Frequently changing data
- Real-time data requirements
- Very large objects
- Data that's queried rarely

## Real-World Example

E-commerce product page:

```python
import redis
import json

r = redis.Redis()

def get_product_page(product_id):
    cache_key = f"product:{product_id}:page"

    # Try cache
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    # Build page (expensive)
    product = db.query("SELECT * FROM products WHERE id = ?", product_id)
    reviews = db.query("SELECT * FROM reviews WHERE product_id = ?", product_id)
    recommendations = get_recommendations(product_id)  # ML model

    page_data = {
        'product': product,
        'reviews': reviews,
        'recommendations': recommendations
    }

    # Cache for 10 minutes
    r.setex(cache_key, 600, json.dumps(page_data))

    return page_data
```

**Without cache**: 200ms (DB + ML model)
**With cache**: 2ms (from Redis)
**100x faster!**

## Summary

- **Caching** = Storing frequently accessed data in fast storage
- **Why**: Speed (10-100x faster) and reduce database load
- **Where**: Browser, application, Redis, CDN
- **When**: Read-heavy, expensive queries, external APIs
- **Remember**: Always set TTL, handle cache failures gracefully
- **Goal**: 70-90% cache hit rate
