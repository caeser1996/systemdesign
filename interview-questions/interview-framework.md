# System Design Interview Framework

## The RESHADED Framework

A step-by-step approach to tackle any system design interview:

**R**equirements
**E**stimation
**S**chema (API + Database)
**H**igh-level design
**A**lgorithms & Data structures
**D**eep dive
**E**xtensions & Edge cases
**D**iscuss bottlenecks

## Step 1: Requirements (5 minutes)

### Clarify Functional Requirements

Ask: "What should the system do?"

**Example (URL Shortener)**:
- ✅ Shorten long URLs to short URLs?
- ✅ Redirect short URLs to original URLs?
- ❓ Custom short URLs?
- ❓ Analytics (click tracking)?
- ❓ Expiration of URLs?

### Clarify Non-Functional Requirements

Ask: "What are the quality attributes?"

**Common NFRs**:
- **Scale**: How many users? How much data?
- **Performance**: Latency requirements? (< 100ms)
- **Availability**: Uptime needs? (99.9%, 99.99%?)
- **Consistency**: Strong or eventual?
- **Durability**: Data loss acceptable?

**Example**:
- 100M URLs per month
- 10:1 read-to-write ratio
- Low latency (< 100ms for redirects)
- High availability (99.99%)
- Eventual consistency acceptable

### Define Scope

Be explicit about what's out of scope:

**Example**:
- ❌ User authentication (assume we have it)
- ❌ Analytics dashboard UI
- ❌ Billing/payments
- ✅ Focus on core shortening & redirect

**Template**:
```
"Let me confirm the requirements:
1. Users can shorten URLs
2. Users can access original URL via short URL
3. We expect X million users
4. Latency should be under Y ms
5. We need Z% availability

Out of scope:
- User management
- Payment processing
- Advanced analytics

Does this sound right?"
```

## Step 2: Estimation (5 minutes)

### Traffic Estimation

**Calculate QPS (Queries Per Second)**:

```
Writes per month → Daily → Hourly → Per second

Example:
100M URLs/month
= 100M / 30 days
= 3.3M URLs/day
= 3.3M / 24 hours
= 138K URLs/hour
= 138K / 3600 seconds
≈ 40 URLs/second (write)

Read-to-write ratio: 10:1
= 40 × 10
= 400 URLs/second (read)

Peak traffic (2x):
Write: 80/sec
Read: 800/sec
```

### Storage Estimation

**Calculate storage needs**:

```
Number of records × Size per record × Time period

Example:
100M URLs/month × 12 months × 5 years = 6B URLs
Each URL entry: 500 bytes
Total: 6B × 500 bytes = 3 TB

With replication (3x):
3 TB × 3 = 9 TB
```

### Bandwidth Estimation

```
Write bandwidth:
40 URLs/sec × 500 bytes = 20 KB/sec

Read bandwidth:
400 redirects/sec × 500 bytes = 200 KB/sec
```

### Memory Estimation

**For caching**:

```
80-20 rule: 20% of URLs get 80% of traffic
Cache 20% of daily requests:

Daily read requests: 400/sec × 86,400 sec = 34.5M
Cache 20%: 6.9M requests
Size: 6.9M × 500 bytes ≈ 3.5 GB
```

### Quick Reference Numbers

```
Seconds in a day: 86,400 (~100K)
Seconds in a month: 2.6M (~2.5M)
Seconds in a year: 31.5M (~30M)

Memory sizes:
KB = 1,000 bytes (10^3)
MB = 1,000,000 bytes (10^6)
GB = 1,000,000,000 bytes (10^9)
TB = 10^12 bytes

Latency:
L1 cache: 0.5 ns
RAM: 100 ns
SSD: 150 μs
Disk: 10 ms
Network (same DC): 0.5 ms
Network (cross-continent): 150 ms
```

## Step 3: Schema (API + Database) (5 minutes)

### API Design

**REST Example**:
```http
POST /api/shorten
{
  "long_url": "https://example.com/...",
  "custom_alias": "my-link" (optional)
}

Response:
{
  "short_url": "http://short.ly/abc123"
}

GET /{short_code}
→ 301 Redirect to long_url
```

**gRPC Example**:
```protobuf
service URLShortener {
  rpc ShortenURL (ShortenRequest) returns (ShortenResponse);
  rpc GetURL (GetURLRequest) returns (GetURLResponse);
}
```

### Database Schema

**SQL Example**:
```sql
CREATE TABLE urls (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  short_code VARCHAR(10) UNIQUE NOT NULL,
  long_url TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  click_count INT DEFAULT 0,
  INDEX idx_short_code (short_code)
);
```

**NoSQL Example (MongoDB)**:
```json
{
  "_id": "ObjectId",
  "short_code": "abc123",
  "long_url": "https://example.com/...",
  "created_at": "ISODate",
  "expires_at": "ISODate",
  "click_count": 0
}
```

## Step 4: High-Level Design (10 minutes)

### Draw Main Components

```
┌─────────┐
│ Client  │
└────┬────┘
     │
┌────▼────────────┐
│ Load Balancer   │
└────┬────────────┘
     │
     ├────────────┬────────────┐
     │            │            │
┌────▼───┐   ┌───▼────┐  ┌───▼────┐
│App Srv1│   │App Srv2│  │App Srv3│
└────┬───┘   └───┬────┘  └───┬────┘
     │           │            │
     └───────────┼────────────┘
                 │
        ┌────────┴────────┐
        │                 │
   ┌────▼──────┐    ┌────▼──────┐
   │  Database │    │   Cache   │
   │(PostgreSQL)    │  (Redis)  │
   └───────────┘    └───────────┘
```

### Data Flow

**Write Flow** (Shorten URL):
```
1. Client → POST /shorten
2. Load Balancer → App Server
3. App Server → Generate short code
4. App Server → Save to Database
5. App Server → Return short URL
```

**Read Flow** (Redirect):
```
1. Client → GET /{short_code}
2. Load Balancer → App Server
3. App Server → Check Cache
4. If miss → Query Database
5. App Server → 301 Redirect
6. Update cache (if was miss)
```

### Component Responsibilities

**Load Balancer**:
- Distribute traffic
- Health checks
- SSL termination

**Application Servers**:
- Business logic
- API handling
- Short code generation

**Database**:
- Persistent storage
- ACID transactions
- Query execution

**Cache**:
- Fast lookups
- Reduce DB load
- TTL expiration

## Step 5: Algorithms & Data Structures (5 minutes)

### Choose Core Algorithm

**For URL Shortener - Short Code Generation**:

**Option 1: Hash (MD5/SHA)**
```python
import hashlib
short_code = hashlib.md5(long_url.encode()).hexdigest()[:7]
```
- Pros: Deterministic, fast
- Cons: Collisions, predictable

**Option 2: Base62 Encoding** ✅
```python
def base62_encode(num):
    base62 = "0-9a-zA-Z"
    result = ""
    while num > 0:
        result = base62[num % 62] + result
        num //= 62
    return result

short_code = base62_encode(auto_increment_id)
```
- Pros: No collisions, short
- Cons: Sequential (predictable)

**Option 3: Random**
```python
import random, string
short_code = ''.join(random.choices(string.ascii_letters + string.digits, k=7))
```
- Pros: Unpredictable
- Cons: Collision possible, need retry

### Data Structure Choices

**For different problems**:
- **Caching**: LRU (HashMap + Doubly Linked List)
- **Typeahead**: Trie
- **Nearby search**: QuadTree or Geohash
- **Rate Limiting**: Token Bucket (Queue)
- **Feed**: Skip List or B-Tree (sorted by time)

## Step 6: Deep Dive (15 minutes)

### Pick 2-3 Components to Detail

**Example 1: Caching Strategy**

**Cache-Aside Pattern**:
```python
def get_long_url(short_code):
    # Check cache
    url = cache.get(short_code)
    if url:
        return url  # Cache hit

    # Cache miss
    url = db.query("SELECT long_url FROM urls WHERE short_code = ?", short_code)

    if url:
        # Cache for 1 hour
        cache.setex(short_code, 3600, url)

    return url
```

**Cache Invalidation**:
- TTL: 1 hour for normal URLs
- Event-based: Invalidate on update
- Popular URLs: Longer TTL

**Example 2: Database Sharding**

**Shard by short_code**:
```python
def get_shard(short_code):
    shard_id = hash(short_code) % num_shards
    return db_shards[shard_id]

# Route to correct shard
db = get_shard(short_code)
url = db.query("SELECT long_url WHERE short_code = ?", short_code)
```

**Example 3: Rate Limiting**

**Sliding Window Log**:
```python
def is_rate_limited(user_id, limit=100, window=60):
    now = time.time()
    key = f"rate_limit:{user_id}"

    # Remove old requests
    redis.zremrangebyscore(key, 0, now - window)

    # Count requests in window
    count = redis.zcard(key)

    if count < limit:
        redis.zadd(key, {str(uuid.uuid4()): now})
        return False

    return True  # Rate limited
```

### Discuss Trade-offs

**Every design decision has trade-offs**:

**SQL vs NoSQL**:
| Aspect | SQL | NoSQL |
|--------|-----|-------|
| Schema | Rigid | Flexible |
| Transactions | ACID | BASE |
| Scalability | Vertical | Horizontal |
| Queries | Complex JOIN | Limited |

**Sync vs Async Replication**:
| Aspect | Synchronous | Asynchronous |
|--------|-------------|--------------|
| Consistency | Strong | Eventual |
| Latency | Higher | Lower |
| Availability | Lower | Higher |

**CDN vs Origin**:
| Aspect | CDN | Origin |
|--------|-----|--------|
| Latency | Low (edge) | Higher |
| Cost | Bandwidth cost | Cheaper |
| Freshness | Cached (stale?) | Always fresh |

## Step 7: Extensions & Edge Cases (5 minutes)

### Common Extensions

**Analytics**:
- Track clicks asynchronously
- Aggregate stats (daily, monthly)
- Separate analytics service

**Custom URLs**:
- Check availability
- Prevent abuse (reserved words)
- Premium feature

**Expiration**:
- TTL for URLs
- Cleanup job for expired URLs
- Email notification before expiration

**Security**:
- Rate limiting (prevent abuse)
- CAPTCHA for suspicious activity
- Blacklist malicious URLs

### Edge Cases

**For URL Shortener**:
- ❓ What if same long URL shortened twice?
  - Return existing short URL or create new?
- ❓ What if short code already exists (collision)?
  - Retry with new code
- ❓ What if URL is malicious?
  - Scan with safe browsing API
- ❓ What if database is down?
  - Return 503, retry logic
- ❓ What if user deletes URL?
  - Soft delete or hard delete?
- ❓ What about internationalization?
  - URL encoding, Unicode support

**General Edge Cases**:
- Network partitions
- Server failures
- Data corruption
- Race conditions
- Duplicate requests (idempotency)
- Time zone handling
- Malicious users

## Step 8: Discuss Bottlenecks (5 minutes)

### Identify Single Points of Failure

**SPOF Examples**:
- ❌ Single database server
  - ✅ Solution: Master-slave replication
- ❌ Single load balancer
  - ✅ Solution: Active-passive LB pair
- ❌ Single app server
  - ✅ Solution: Multiple servers

### Scalability Bottlenecks

**Database**:
- Symptoms: Slow queries, high CPU
- Solutions:
  - Indexing
  - Read replicas
  - Caching
  - Sharding

**Application**:
- Symptoms: High latency, CPU bottleneck
- Solutions:
  - Horizontal scaling (more servers)
  - Load balancing
  - Async processing
  - Caching

**Network**:
- Symptoms: High bandwidth usage
- Solutions:
  - CDN
  - Compression
  - Regional servers

### Monitoring & Alerting

**Key Metrics**:
- Request rate (QPS)
- Latency (P50, P95, P99)
- Error rate (%)
- Database connections
- Cache hit rate

**Alerts**:
- High error rate (> 1%)
- High latency (P95 > 100ms)
- Low cache hit rate (< 70%)
- Database replica lag (> 5 sec)

## Interview Best Practices

### DO:
✅ Ask clarifying questions
✅ State assumptions clearly
✅ Draw diagrams
✅ Think out loud
✅ Discuss trade-offs
✅ Consider scale
✅ Mention monitoring
✅ Be open to feedback
✅ Manage time well

### DON'T:
❌ Jump to implementation
❌ Over-engineer
❌ Ignore constraints
❌ Design in silence
❌ Argue with interviewer
❌ Spend too long on one part
❌ Forget error handling
❌ Ignore availability/reliability

## Time Management

**45-minute interview breakdown**:
- Requirements: 5 min (10%)
- Estimation: 5 min (10%)
- API/Schema: 5 min (10%)
- High-level design: 10 min (20%)
- Deep dive: 15 min (35%)
- Bottlenecks/Extensions: 5 min (15%)

**Adjust based on interviewer**:
- Some interviewers skip estimation
- Some go deep on one component
- Stay flexible, follow their lead

## Example Dialogue

**You**: "Let me start by clarifying the requirements. We're designing a URL shortener. Should it support custom short URLs?"

**Interviewer**: "Yes, but let's keep it simple for now."

**You**: "Great. What about scale? How many URLs do we expect to shorten per month?"

**Interviewer**: "Let's say 100 million."

**You**: "And what's the read-to-write ratio?"

**Interviewer**: "Assume 10:1."

**You**: "Perfect. Let me quickly estimate the numbers... [calculates]... So we need to handle 40 writes and 400 reads per second, with 3TB of storage for 5 years. Does that sound reasonable?"

**Interviewer**: "Yes, continue."

**You**: "Let me draw the high-level architecture... [draws diagram]... We have clients connecting through a load balancer to multiple app servers, backed by a database and cache. For the short code generation, I'm thinking Base62 encoding of auto-increment IDs. Would you like me to deep dive into any specific component?"

**Interviewer**: "Tell me more about caching."

**You**: "Sure. We'll use Redis with a cache-aside pattern... [explains in detail]"

## Cheat Sheet

**Quick Numbers**:
- 1M requests/day ≈ 12 requests/sec
- 100M requests/day ≈ 1,150 requests/sec
- 1 billion users, 10% DAU = 100M active users
- 80-20 rule: 20% of data gets 80% of traffic

**Quick Estimates**:
- Text: 1 KB
- Image: 1 MB
- Video (1 min): 10 MB

**Common Patterns**:
- Read heavy → Caching
- Write heavy → Queue, async processing
- Global users → CDN, geo-distribution
- Real-time → WebSocket, server-sent events
- Analytics → Stream processing (Kafka)
- Search → Elasticsearch, inverted index

**Technologies**:
- **Database**: PostgreSQL, MySQL, Cassandra, MongoDB
- **Cache**: Redis, Memcached
- **Queue**: Kafka, RabbitMQ, SQS
- **Storage**: S3, GCS, HDFS
- **CDN**: Cloudflare, Akamai, CloudFront
- **Load Balancer**: Nginx, HAProxy, AWS ELB
