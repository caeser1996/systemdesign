# Design: URL Shortener (like bit.ly)

## Problem Statement

Design a URL shortening service like bit.ly, TinyURL, or goo.gl.

**Requirements**:
1. Shorten long URLs to short URLs
2. Redirect short URLs to original URLs
3. Handle millions of URLs
4. URLs should be as short as possible
5. Analytics (optional): track click counts

## Step 1: Requirements Clarification

### Functional Requirements

✅ Given a long URL, return a short URL
✅ Given a short URL, redirect to original URL
✅ Short URLs should expire after a default timespan
✅ Custom short URLs (optional)

### Non-Functional Requirements

✅ Highly available (system should always work)
✅ Low latency (redirects should be fast < 100ms)
✅ Short URLs should not be predictable/guessable
✅ Handle high read traffic (10:1 read-to-write ratio)

## Step 2: Back-of-the-Envelope Calculations

### Traffic Estimates

**Assumptions**:
- 100 million new URLs per month
- 10:1 read-to-write ratio (10 reads per write)

**Write Operations** (URL shortening):
```
100M URLs/month
= 100M / (30 days × 24 hours × 3600 seconds)
= 100M / 2,592,000 seconds
≈ 40 URLs/second
```

**Read Operations** (redirects):
```
40 writes/sec × 10 (read-to-write ratio)
= 400 reads/second
```

**Peak Traffic** (assume 2x):
- Write: 80 URLs/second
- Read: 800 redirects/second

### Storage Estimates

**Assumptions**:
- Each URL entry: 500 bytes (original URL + short code + metadata)
- Store for 5 years

**Storage needed**:
```
100M URLs/month × 12 months × 5 years = 6 billion URLs
6B × 500 bytes = 3 TB
```

### Bandwidth Estimates

**Writes** (incoming):
```
40 URLs/sec × 500 bytes = 20 KB/second
```

**Reads** (outgoing):
```
400 redirects/sec × 500 bytes = 200 KB/second
```

## Step 3: High-Level Design

### API Design

**Shorten URL**:
```http
POST /api/shorten
Content-Type: application/json

{
  "long_url": "https://www.example.com/very/long/url/that/needs/shortening",
  "custom_alias": "my-link" (optional),
  "expiry_date": "2025-12-31" (optional)
}

Response:
{
  "short_url": "http://short.ly/abc123",
  "long_url": "https://www.example.com/very/long/url/that/needs/shortening",
  "created_at": "2024-01-15T10:30:00Z",
  "expires_at": "2025-12-31T23:59:59Z"
}
```

**Redirect**:
```http
GET /{short_code}

Response: 301 Redirect to original URL
Location: https://www.example.com/very/long/url/that/needs/shortening
```

**Get Stats** (optional):
```http
GET /api/stats/{short_code}

Response:
{
  "short_url": "http://short.ly/abc123",
  "long_url": "https://www.example.com...",
  "click_count": 1523,
  "created_at": "2024-01-15T10:30:00Z"
}
```

### System Architecture

```
                    ┌─────────────────┐
                    │   Load Balancer  │
                    └────────┬─────────┘
                             │
                 ┌───────────┴───────────┐
                 │                       │
          ┌──────▼──────┐         ┌─────▼──────┐
          │  App Server │         │ App Server │
          │   (Create)  │         │ (Redirect) │
          └──────┬──────┘         └─────┬──────┘
                 │                       │
          ┌──────▼──────┐         ┌─────▼──────┐
          │  Database   │         │   Cache    │
          │ (PostgreSQL)│         │   (Redis)  │
          └─────────────┘         └────────────┘
```

## Step 4: Detailed Design

### Core Challenge: Generating Short URLs

#### Option 1: Hash-Based

Use hash function (MD5, SHA-256):

```python
import hashlib

def generate_short_code(long_url):
    # MD5 hash of URL
    hash_value = hashlib.md5(long_url.encode()).hexdigest()

    # Take first 7 characters
    short_code = hash_value[:7]

    return short_code

# Example
long_url = "https://www.example.com/very/long/url"
short_code = generate_short_code(long_url)
# Result: "a3c7e2f"
```

**Pros**:
- Same URL always generates same short code
- Fast

**Cons**:
- Collision possible (different URLs → same hash)
- Predictable (security concern)
- Fixed length may be longer than needed

**Handling Collisions**:
```python
def generate_short_code_with_collision_handling(long_url):
    short_code = hashlib.md5(long_url.encode()).hexdigest()[:7]

    # Check if code already exists in database
    while db.exists(short_code):
        # Append counter and rehash
        long_url += "0"
        short_code = hashlib.md5(long_url.encode()).hexdigest()[:7]

    return short_code
```

#### Option 2: Base62 Encoding of Auto-Incrementing ID (RECOMMENDED)

**Base62**: Uses [0-9, a-z, A-Z] = 62 characters

**Why Base62?**
- URL-safe (no special characters)
- More compact than Base10 (decimal)
- 62^7 = 3.5 trillion unique URLs with 7 characters

```python
def base62_encode(num):
    base62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    if num == 0:
        return base62[0]

    result = []
    while num > 0:
        remainder = num % 62
        result.append(base62[remainder])
        num = num // 62

    return ''.join(reversed(result))

def base62_decode(code):
    base62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    num = 0
    for char in code:
        num = num * 62 + base62.index(char)
    return num

# Examples
base62_encode(1) # "1"
base62_encode(100) # "1C"
base62_encode(1000) # "g8"
base62_encode(1000000) # "4c92"
```

**Full Implementation**:
```python
def create_short_url(long_url):
    # 1. Insert into database, get auto-increment ID
    url_id = db.insert({
        'long_url': long_url,
        'created_at': datetime.now()
    })

    # 2. Encode ID to Base62
    short_code = base62_encode(url_id)

    # 3. Update database with short code
    db.update(url_id, {'short_code': short_code})

    return f"http://short.ly/{short_code}"

def redirect(short_code):
    # 1. Decode to ID
    url_id = base62_decode(short_code)

    # 2. Query database
    url_data = db.get(url_id)

    return url_data['long_url']
```

**Pros**:
- No collisions (ID is unique)
- Short codes (7 chars = 3.5 trillion URLs)
- Simple to implement

**Cons**:
- Sequential IDs are predictable
- Requires database write before returning short URL

**Optimization: Pre-generate IDs**
```python
# Pre-generate range of IDs
class IDGenerator:
    def __init__(self):
        self.current_id = db.get_max_id() + 1

    def get_next_id(self):
        id = self.current_id
        self.current_id += 1
        return id

# No database write needed for ID generation
id_gen = IDGenerator()
```

#### Option 3: Random String Generation

```python
import random
import string

def generate_random_code(length=7):
    chars = string.ascii_letters + string.digits  # a-z, A-Z, 0-9
    return ''.join(random.choice(chars) for _ in range(length))

def create_short_url(long_url):
    while True:
        short_code = generate_random_code()

        # Check if code already exists
        if not db.exists(short_code):
            db.insert({
                'short_code': short_code,
                'long_url': long_url
            })
            return f"http://short.ly/{short_code}"
```

**Pros**:
- Unpredictable
- Simple

**Cons**:
- Possible collisions (need retry loop)
- Not guaranteed to be shortest possible

### Database Schema

```sql
CREATE TABLE urls (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    long_url TEXT NOT NULL,
    user_id BIGINT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    click_count INT DEFAULT 0,

    INDEX idx_short_code (short_code),
    INDEX idx_user_id (user_id)
);

CREATE TABLE clicks (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    url_id BIGINT NOT NULL,
    clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address VARCHAR(45),
    user_agent TEXT,

    FOREIGN KEY (url_id) REFERENCES urls(id),
    INDEX idx_url_id (url_id),
    INDEX idx_clicked_at (clicked_at)
);
```

### Application Code

**Create Short URL**:
```python
from flask import Flask, request, redirect, jsonify
import psycopg2

app = Flask(__name__)
db = psycopg2.connect("postgresql://localhost/shortener")

@app.route('/api/shorten', methods=['POST'])
def shorten():
    data = request.json
    long_url = data['long_url']

    # Validate URL
    if not is_valid_url(long_url):
        return jsonify({'error': 'Invalid URL'}), 400

    # Insert into database
    cursor = db.cursor()
    cursor.execute(
        "INSERT INTO urls (long_url) VALUES (%s) RETURNING id",
        (long_url,)
    )
    url_id = cursor.fetchone()[0]

    # Generate short code
    short_code = base62_encode(url_id)

    # Update with short code
    cursor.execute(
        "UPDATE urls SET short_code = %s WHERE id = %s",
        (short_code, url_id)
    )
    db.commit()

    short_url = f"http://short.ly/{short_code}"

    return jsonify({
        'short_url': short_url,
        'long_url': long_url
    })

@app.route('/<short_code>')
def redirect_url(short_code):
    # Try cache first
    long_url = cache.get(f"url:{short_code}")

    if not long_url:
        # Cache miss - query database
        cursor = db.cursor()
        cursor.execute(
            "SELECT long_url FROM urls WHERE short_code = %s",
            (short_code,)
        )
        result = cursor.fetchone()

        if not result:
            return "URL not found", 404

        long_url = result[0]

        # Cache for 1 hour
        cache.setex(f"url:{short_code}", 3600, long_url)

    # Increment click count (async)
    queue.enqueue('increment_clicks', short_code)

    # 301 redirect
    return redirect(long_url, code=301)
```

### Caching Strategy

**Why Cache?**
- Redirects are read-heavy (10:1 ratio)
- Reduce database load
- Faster response time

**What to Cache**:
- Short code → Long URL mappings
- Popular URLs (most clicked)

**Implementation**:
```python
import redis

cache = redis.Redis(host='localhost', port=6379)

def get_long_url(short_code):
    # Check cache
    cached = cache.get(f"url:{short_code}")
    if cached:
        return cached.decode('utf-8')

    # Cache miss - query database
    long_url = db.query(
        "SELECT long_url FROM urls WHERE short_code = %s",
        short_code
    )

    if long_url:
        # Cache for 1 hour
        cache.setex(f"url:{short_code}", 3600, long_url)

    return long_url
```

**Cache Hit Rate**: Expect 80-90% for popular URLs

## Step 5: Scaling

### Read Scaling

**Problem**: 800 reads/second

**Solutions**:
1. **Caching** (Redis)
   - Cache popular URLs
   - 80-90% cache hit rate
   - Reduces DB load by 80%

2. **Database Replicas**
   - Master for writes
   - Multiple read replicas
   - Load balance reads

3. **CDN**
   - Cache redirects at edge
   - Even faster for global users

### Write Scaling

**Problem**: 80 writes/second

**Solutions**:
1. **Connection Pooling**
   - Reuse database connections
   - Handle concurrent writes

2. **Async Processing**
   - Return short URL immediately
   - Process analytics async

3. **Sharding** (if needed)
   - Partition by short code
   - e.g., A-M → Shard 1, N-Z → Shard 2

### High Availability

**Single Point of Failure Elimination**:

```
                  ┌─────────────┐
                  │ Load Balancer│
                  └──────┬──────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    ┌────▼────┐     ┌────▼────┐    ┌────▼────┐
    │ App 1   │     │ App 2   │    │ App 3   │
    └────┬────┘     └────┬────┘    └────┬────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
                   ┌─────▼──────┐
                   │ DB Master  │
                   └─────┬──────┘
                         │
              ┌──────────┴──────────┐
              │                     │
         ┌────▼────┐          ┌────▼────┐
         │ Replica │          │ Replica │
         └─────────┘          └─────────┘
```

## Step 6: Additional Features

### Custom Aliases

Allow users to choose their own short code:

```python
@app.route('/api/shorten', methods=['POST'])
def shorten():
    data = request.json
    long_url = data['long_url']
    custom_alias = data.get('custom_alias')

    if custom_alias:
        # Check if alias available
        if db.exists(custom_alias):
            return jsonify({'error': 'Alias already taken'}), 400

        short_code = custom_alias
    else:
        # Auto-generate
        url_id = db.insert_and_get_id(long_url)
        short_code = base62_encode(url_id)

    # Save to database
    db.save(short_code, long_url)

    return jsonify({'short_url': f"http://short.ly/{short_code}"})
```

### Expiration

Automatically delete old URLs:

```sql
-- Add expiration column
ALTER TABLE urls ADD COLUMN expires_at TIMESTAMP;

-- Cleanup job (run daily)
DELETE FROM urls WHERE expires_at < NOW();
```

### Analytics

Track clicks:

```python
@app.route('/<short_code>')
def redirect_url(short_code):
    long_url = get_long_url(short_code)

    # Log click (async to not slow down redirect)
    queue.enqueue('log_click', {
        'short_code': short_code,
        'ip': request.remote_addr,
        'user_agent': request.user_agent.string,
        'timestamp': datetime.now()
    })

    return redirect(long_url, code=301)

# Background worker
def log_click(data):
    db.execute("""
        INSERT INTO clicks (url_id, ip_address, user_agent, clicked_at)
        VALUES (
            (SELECT id FROM urls WHERE short_code = %s),
            %s, %s, %s
        )
    """, (data['short_code'], data['ip'], data['user_agent'], data['timestamp']))

    # Increment count
    db.execute(
        "UPDATE urls SET click_count = click_count + 1 WHERE short_code = %s",
        (data['short_code'],)
    )
```

## Complete Example

```python
# url_shortener.py
import hashlib
from flask import Flask, request, redirect, jsonify
import psycopg2
import redis

app = Flask(__name__)
db = psycopg2.connect("postgresql://localhost/shortener")
cache = redis.Redis()

BASE62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

def base62_encode(num):
    if num == 0:
        return BASE62[0]
    result = []
    while num > 0:
        result.append(BASE62[num % 62])
        num //= 62
    return ''.join(reversed(result))

def base62_decode(code):
    num = 0
    for char in code:
        num = num * 62 + BASE62.index(char)
    return num

@app.route('/api/shorten', methods=['POST'])
def shorten():
    long_url = request.json['long_url']

    cursor = db.cursor()
    cursor.execute(
        "INSERT INTO urls (long_url) VALUES (%s) RETURNING id",
        (long_url,)
    )
    url_id = cursor.fetchone()[0]

    short_code = base62_encode(url_id)

    cursor.execute(
        "UPDATE urls SET short_code = %s WHERE id = %s",
        (short_code, url_id)
    )
    db.commit()

    return jsonify({'short_url': f"http://short.ly/{short_code}"})

@app.route('/<short_code>')
def redirect_url(short_code):
    # Check cache
    long_url = cache.get(f"url:{short_code}")

    if not long_url:
        cursor = db.cursor()
        cursor.execute(
            "SELECT long_url FROM urls WHERE short_code = %s",
            (short_code,)
        )
        result = cursor.fetchone()

        if not result:
            return "Not found", 404

        long_url = result[0]
        cache.setex(f"url:{short_code}", 3600, long_url)

    return redirect(long_url, code=301)

if __name__ == '__main__':
    app.run()
```

## Interview Tips

1. **Start with requirements** - Clarify functional and non-functional
2. **Do calculations** - Show you understand scale
3. **Choose simple approach first** - Base62 encoding is good enough
4. **Explain trade-offs** - Hash vs Base62 vs Random
5. **Mention caching** - Critical for read-heavy workload
6. **Discuss scaling** - Replicas, sharding, CDN
7. **Consider analytics** - Optional but shows depth

## Common Follow-Up Questions

**Q: How to handle duplicates?**
A: Check if long URL already exists, return existing short URL

**Q: How to prevent abuse?**
A: Rate limiting, CAPTCHA, API keys

**Q: How to handle deleted URLs?**
A: Soft delete (mark as deleted), cleanup job

**Q: 301 vs 302 redirect?**
A: 301 (permanent) is cached by browsers, 302 (temporary) always hits server (better for analytics)

**Q: How to make it faster?**
A: Caching, CDN, database replicas, geographic distribution

## Summary

- **Encoding**: Base62 of auto-increment ID (simple, no collisions)
- **Database**: PostgreSQL with indexes on short_code
- **Caching**: Redis for popular URLs (80%+ hit rate)
- **Scaling**: Read replicas, CDN, load balancers
- **Analytics**: Async click tracking
- **Availability**: Multiple app servers, database replication
