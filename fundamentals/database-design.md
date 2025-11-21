# Database Design

## SQL vs NoSQL

### SQL (Relational Databases)

**Examples**: PostgreSQL, MySQL, Oracle, SQL Server

**Characteristics**:
- Structured schema
- ACID transactions
- Relationships via foreign keys
- SQL query language
- Vertical scaling primarily

**Pros**:
- Strong consistency
- Complex queries (JOINs)
- Data integrity
- Mature ecosystem
- Standardized (SQL)

**Cons**:
- Schema rigidity
- Difficult horizontal scaling
- Expensive at scale
- Performance with massive data

**Use Cases**:
- Financial transactions
- E-commerce orders
- User authentication
- Inventory management
- Data with complex relationships

### NoSQL Databases

#### Document Databases
**Examples**: MongoDB, CouchDB

**Structure**:
```json
{
  "_id": "user123",
  "name": "John Doe",
  "email": "john@example.com",
  "addresses": [
    {"type": "home", "city": "NYC"},
    {"type": "work", "city": "SF"}
  ]
}
```

**Pros**:
- Flexible schema
- Easy horizontal scaling
- Good for hierarchical data
- Fast reads/writes

**Cons**:
- No JOINs (embed or reference)
- Data duplication
- Eventual consistency

**Use Cases**:
- Content management
- User profiles
- Product catalogs
- Real-time analytics

#### Key-Value Stores
**Examples**: Redis, DynamoDB, Riak

**Structure**:
```
user:123 → {"name": "John", "email": "john@example.com"}
session:abc → {"userId": 123, "expires": 1234567890}
```

**Pros**:
- Extremely fast
- Simple model
- Easy scaling
- High availability

**Cons**:
- Limited queries
- No complex operations
- Simple data model only

**Use Cases**:
- Caching
- Session management
- Real-time data
- Shopping carts

#### Column-Family Stores
**Examples**: Cassandra, HBase, ScyllaDB

**Structure**:
```
Row Key: user123
Columns:
  name: John Doe
  email: john@example.com
  created_at: 2023-01-01
```

**Pros**:
- Write-optimized
- Excellent scalability
- Time-series data
- High availability

**Cons**:
- Eventually consistent
- Complex data modeling
- Limited queries

**Use Cases**:
- Time-series data
- IoT sensor data
- Logging and analytics
- Messaging apps

#### Graph Databases
**Examples**: Neo4j, Amazon Neptune

**Structure**:
```
(User:John)-[:FOLLOWS]->(User:Jane)
(User:John)-[:LIKES]->(Post:123)
```

**Pros**:
- Relationship-focused
- Complex queries on relationships
- Flexible schema
- Performance with connected data

**Cons**:
- Not for simple queries
- Smaller ecosystem
- Specialized use case

**Use Cases**:
- Social networks
- Recommendation engines
- Fraud detection
- Knowledge graphs

## Database Patterns

### 1. Replication

**Master-Slave (Primary-Replica)**:
```
Write → Master → Replicate → Slave 1, Slave 2, ...
Read → Load Balance → Any Slave
```

**Synchronous Replication**:
- Write waits for replicas
- Strong consistency
- Higher latency
- Lower availability (if replica down)

**Asynchronous Replication**:
- Write returns immediately
- Eventual consistency
- Lower latency
- Higher availability

**Use Cases**:
- Read-heavy workloads
- Geographic distribution
- High availability

### 2. Sharding (Horizontal Partitioning)

**Strategies**:

**a) Range-Based Sharding**:
```
User ID 1-1M → Shard 1
User ID 1M-2M → Shard 2
User ID 2M-3M → Shard 3
```

**Pros**: Easy to implement, range queries efficient
**Cons**: Uneven distribution, hotspots

**b) Hash-Based Sharding**:
```python
shard_id = hash(user_id) % num_shards
```

**Pros**: Even distribution
**Cons**: Range queries difficult, resharding complex

**c) Directory-Based Sharding**:
```
Lookup Table:
  user123 → Shard 2
  user456 → Shard 1
```

**Pros**: Flexible, easy to rebalance
**Cons**: Lookup overhead, directory is SPOF

**Challenges**:
- Cross-shard queries
- Distributed transactions
- Rebalancing data
- Celebrity/hotspot problem

**Solutions**:
- Denormalize data
- Use database middleware
- Consistent hashing
- Application-level joins

### 3. Partitioning

**Vertical Partitioning**:
Split table by columns.

```
Users Table:
  - Core: id, name, email → DB1
  - Profile: bio, avatar, preferences → DB2
  - Activity: last_login, login_count → DB3
```

**Horizontal Partitioning**:
Split table by rows (same as sharding).

### 4. Indexing

**Types**:

**Primary Index**:
- On primary key
- Automatic, unique
- Clustered (data sorted by index)

**Secondary Index**:
- On other columns
- Can be non-unique
- Usually unclustered

**Composite Index**:
```sql
CREATE INDEX idx_user_email_created ON users(email, created_at);
```

**Useful for**:
```sql
-- Uses index
SELECT * FROM users WHERE email = 'john@example.com' AND created_at > '2023-01-01';

-- Uses index (prefix)
SELECT * FROM users WHERE email = 'john@example.com';

-- Doesn't use index fully
SELECT * FROM users WHERE created_at > '2023-01-01';
```

**Best Practices**:
- Index columns used in WHERE, JOIN, ORDER BY
- Don't over-index (slows writes)
- Composite index order matters
- Use EXPLAIN to analyze queries
- Monitor index usage

### 5. Denormalization

**Normalization** (avoid data duplication):
```
Users: id, name, email
Posts: id, user_id, title, content
Comments: id, post_id, user_id, text
```

**Denormalization** (optimize reads):
```
Posts: id, user_id, user_name, title, content, comment_count
Comments: id, post_id, post_title, user_id, user_name, text
```

**Trade-offs**:
- Faster reads (no JOINs)
- Slower writes (update multiple places)
- Data duplication
- Potential inconsistency

**When to Use**:
- Read-heavy workloads
- Query performance critical
- Rare updates
- Acceptable eventual consistency

## ACID vs BASE

### ACID (SQL Databases)

**Atomicity**: All or nothing transactions
**Consistency**: Data integrity maintained
**Isolation**: Concurrent transactions don't interfere
**Durability**: Committed data persists

### BASE (NoSQL Databases)

**Basically Available**: System available most of the time
**Soft state**: State may change without input
**Eventual consistency**: System becomes consistent over time

## Database Optimization

### Query Optimization

**1. Use Indexes**:
```sql
-- Before: Full table scan
SELECT * FROM users WHERE email = 'john@example.com';

-- After: Index on email
CREATE INDEX idx_users_email ON users(email);
```

**2. Avoid SELECT \***:
```sql
-- Bad
SELECT * FROM users WHERE id = 123;

-- Good
SELECT id, name, email FROM users WHERE id = 123;
```

**3. Use LIMIT**:
```sql
-- Prevent loading millions of rows
SELECT * FROM posts ORDER BY created_at DESC LIMIT 20;
```

**4. Optimize JOINs**:
```sql
-- Ensure join columns are indexed
CREATE INDEX idx_posts_user_id ON posts(user_id);

SELECT u.name, p.title
FROM users u
JOIN posts p ON p.user_id = u.id
WHERE u.id = 123;
```

**5. Use EXPLAIN**:
```sql
EXPLAIN SELECT * FROM users WHERE email = 'john@example.com';
```

### N+1 Query Problem

**Problem**:
```python
# 1 query to get posts
posts = db.query("SELECT * FROM posts LIMIT 10")

# N queries to get user for each post
for post in posts:
    user = db.query("SELECT * FROM users WHERE id = ?", post.user_id)
```

**Solution 1: JOIN**:
```python
posts = db.query("""
    SELECT p.*, u.name, u.email
    FROM posts p
    JOIN users u ON p.user_id = u.id
    LIMIT 10
""")
```

**Solution 2: Eager Loading**:
```python
posts = db.query("SELECT * FROM posts LIMIT 10")
user_ids = [p.user_id for p in posts]
users = db.query("SELECT * FROM users WHERE id IN (?)", user_ids)
```

### Connection Pooling

**Problem**: Opening connection is expensive

**Solution**: Reuse connections
```python
from sqlalchemy import create_engine

# Create pool
engine = create_engine(
    'postgresql://user:pass@localhost/db',
    pool_size=10,  # Max connections
    max_overflow=20,  # Extra connections if needed
    pool_timeout=30,  # Wait time for connection
    pool_recycle=3600  # Refresh connections hourly
)
```

## Transactions

### Isolation Levels

**1. Read Uncommitted**:
- Dirty reads possible
- Highest concurrency, lowest consistency

**2. Read Committed**:
- No dirty reads
- Non-repeatable reads possible
- Default for PostgreSQL

**3. Repeatable Read**:
- No dirty reads
- No non-repeatable reads
- Phantom reads possible

**4. Serializable**:
- Strongest isolation
- Transactions appear sequential
- Lowest concurrency

**Example**:
```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
  SELECT balance FROM accounts WHERE id = 1;  -- $100
  UPDATE accounts SET balance = balance - 50 WHERE id = 1;
COMMIT;
```

### Distributed Transactions

**Two-Phase Commit (2PC)**:
```
Coordinator: Prepare phase
  → DB1: Can you commit?
  → DB2: Can you commit?

Both reply: Yes

Coordinator: Commit phase
  → DB1: Commit
  → DB2: Commit
```

**Challenges**:
- Coordinator failure
- Blocking protocol
- Network partitions

**Alternatives**:
- Saga pattern (compensating transactions)
- Event sourcing
- Eventual consistency

## Database Schema Design

### Example: Social Media Platform

```sql
-- Users
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(50) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_email (email),
  INDEX idx_username (username)
);

-- Posts
CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_id (user_id),
  INDEX idx_created_at (created_at)
);

-- Followers (Many-to-Many)
CREATE TABLE followers (
  follower_id BIGINT NOT NULL,
  followee_id BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (follower_id, followee_id),
  FOREIGN KEY (follower_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (followee_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_follower_id (follower_id),
  INDEX idx_followee_id (followee_id)
);

-- Likes
CREATE TABLE likes (
  user_id BIGINT NOT NULL,
  post_id BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (user_id, post_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
  INDEX idx_post_id (post_id)
);
```

## Best Practices

1. **Choose Right Database**: SQL vs NoSQL based on requirements
2. **Index Wisely**: Not too few, not too many
3. **Optimize Queries**: Use EXPLAIN, avoid N+1
4. **Use Connection Pooling**: Reduce overhead
5. **Plan for Scale**: Sharding strategy early
6. **Monitor Performance**: Slow query logs, metrics
7. **Backup Regularly**: Automated backups, test restores
8. **Version Migrations**: Track schema changes
9. **Security**: Parameterized queries, least privilege
10. **Document Schema**: Keep ER diagrams updated
