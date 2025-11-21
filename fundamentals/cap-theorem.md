# CAP Theorem

## What is CAP Theorem?

CAP Theorem states that in a distributed system, you can only guarantee **TWO** of the following three properties:

- **C**onsistency: All nodes see the same data at the same time
- **A**vailability: Every request receives a response (success or failure)
- **P**artition Tolerance: System continues to operate despite network partitions

## The Three Properties

### Consistency (C)

**Definition**: All nodes have the same data at the same time. Every read receives the most recent write.

**Example**:
```
User updates profile → All servers immediately see the update
```

**Strong Consistency**:
- Read always returns latest write
- May block if data is being written
- Like reading from a single database

**Eventual Consistency**:
- System becomes consistent over time
- Reads may return stale data temporarily
- Better availability and performance

### Availability (A)

**Definition**: Every request (read/write) gets a response, even if it's not the latest data.

**Example**:
```
Even if some servers are down, requests still get answered
```

**Characteristics**:
- No request fails due to system state
- May return stale data
- System remains operational

### Partition Tolerance (P)

**Definition**: System continues to function even when network is partitioned (nodes can't communicate).

**Example**:
```
Network split: [Server A] ←X→ [Server B, C]
System still serves requests on both sides
```

**Reality**: Network partitions WILL happen in distributed systems
- Hardware failures
- Network issues
- Data center problems

**Therefore**: In practice, you must choose P, so the real choice is between C and A during partitions.

## CAP Combinations

### CP (Consistency + Partition Tolerance)

**Sacrifice**: Availability during partitions

**Behavior**:
```
Network partition occurs → Some nodes become unavailable
Users may get error responses → But data remains consistent
```

**Examples**:
- **MongoDB** (default config)
- **HBase**
- **Redis** (with synchronous replication)
- **Zookeeper**
- **Etcd**

**Use Cases**:
- Financial transactions
- Inventory management
- Atomic counters
- Distributed locks

**Example Scenario**:
```
Bank Account System:
- Network partition between data centers
- System refuses writes to prevent inconsistency
- Users see "Service temporarily unavailable"
- Better than showing wrong balance
```

### AP (Availability + Partition Tolerance)

**Sacrifice**: Consistency during partitions

**Behavior**:
```
Network partition occurs → All nodes remain available
Users always get responses → But data may be stale or conflicting
Eventually consistent after partition heals
```

**Examples**:
- **Cassandra**
- **DynamoDB**
- **CouchDB**
- **Riak**

**Use Cases**:
- Social media feeds
- Product catalogs
- User profiles
- Analytics data
- Content management

**Example Scenario**:
```
Social Media Likes:
- Network partition between regions
- US users see like count: 100
- EU users see like count: 95
- After partition heals, reconcile to: 105
- Brief inconsistency acceptable
```

### CA (Consistency + Availability)

**Sacrifice**: Partition tolerance

**Reality**: Not possible in distributed systems!

**Examples**:
- **Traditional RDBMS** (single node)
- **PostgreSQL** (single instance)
- **MySQL** (single instance)

**Note**: These are NOT partition-tolerant because they're not distributed. If you run them in distributed mode, you're back to choosing CP or AP.

## Beyond CAP: PACELC

CAP only describes behavior during partitions. **PACELC** extends this:

**PACELC**:
- **P**artition: Choose **A** (availability) or **C** (consistency)
- **E**lse (no partition): Choose **L** (latency) or **C** (consistency)

### Examples:

**PA/EL** (Cassandra):
- During partition: Prioritize Availability
- Normal operation: Prioritize Low Latency
- Eventual consistency in both cases

**PC/EC** (HBase, BigTable):
- During partition: Prioritize Consistency
- Normal operation: Prioritize Consistency
- May sacrifice latency for strong consistency

**PA/EC** (MongoDB with certain configs):
- During partition: Prioritize Availability
- Normal operation: Prioritize Consistency
- Mixed approach

## Consistency Models

### 1. Strong Consistency

**Guarantee**: Read always returns latest write

**Implementation**:
```
Client → Write to Master → Wait for all replicas → Acknowledge
```

**Pros**:
- Simple application logic
- No conflicts
- Predictable behavior

**Cons**:
- Higher latency
- Lower availability
- Reduced partition tolerance

**Use Cases**:
- Financial systems
- Inventory management
- Booking systems

### 2. Eventual Consistency

**Guarantee**: If no new updates, all replicas eventually converge to same value

**Implementation**:
```
Client → Write to Master → Acknowledge immediately
Master → Asynchronously replicate to replicas
```

**Pros**:
- Low latency
- High availability
- Better partition tolerance

**Cons**:
- Temporary inconsistency
- Conflict resolution needed
- Complex application logic

**Use Cases**:
- Social media
- Caching
- Recommendation engines

### 3. Causal Consistency

**Guarantee**: Causally related operations seen in order by all nodes

**Example**:
```
User posts message → Guaranteed to see before replies
No guarantee on order of unrelated posts
```

### 4. Read-Your-Writes Consistency

**Guarantee**: User sees their own writes immediately

**Implementation**:
```
User writes → Track version → Subsequent reads use that version or newer
```

### 5. Monotonic Reads

**Guarantee**: If user reads value X, subsequent reads won't return older values

### 6. Monotonic Writes

**Guarantee**: Writes from same user applied in order

## Strategies for Handling Inconsistency

### 1. Last-Write-Wins (LWW)

**Strategy**: Use timestamp, keep latest write

```python
def merge(value1, value2):
    if value1.timestamp > value2.timestamp:
        return value1
    return value2
```

**Pros**: Simple
**Cons**: May lose data, clock synchronization issues

### 2. Version Vectors

**Strategy**: Track version per node, detect conflicts

```python
# Node A writes: {A: 1}
# Node B writes: {B: 1}
# Conflict detected: {A: 1, B: 1}
# Requires manual resolution
```

**Pros**: Detects all conflicts
**Cons**: Requires conflict resolution logic

### 3. CRDTs (Conflict-Free Replicated Data Types)

**Strategy**: Data structures that merge automatically

**Examples**:
- **G-Counter** (Grow-only counter): Only increments
- **PN-Counter** (Positive-Negative): Increments and decrements
- **G-Set** (Grow-only set): Only additions
- **OR-Set**: Additions and removals

```python
class GCounter:
    def __init__(self):
        self.counts = {}  # {node_id: count}

    def increment(self, node_id):
        self.counts[node_id] = self.counts.get(node_id, 0) + 1

    def merge(self, other):
        for node_id, count in other.counts.items():
            self.counts[node_id] = max(
                self.counts.get(node_id, 0),
                count
            )

    def value(self):
        return sum(self.counts.values())
```

**Pros**: Automatic conflict resolution
**Cons**: Limited data types, memory overhead

### 4. Application-Level Resolution

**Strategy**: Let application decide

```python
# Shopping cart merge
def merge_carts(cart1, cart2):
    merged = {}
    for item in cart1.items + cart2.items:
        if item.id in merged:
            merged[item.id].quantity += item.quantity
        else:
            merged[item.id] = item
    return merged
```

## Real-World Examples

### Amazon DynamoDB (AP)

**Design Choices**:
- Eventual consistency by default
- Optional strong consistency
- Always available for writes
- Uses vector clocks for versioning

**Scenario**:
```
Shopping cart across regions:
1. User in US adds item A
2. User in EU adds item B
3. Network partition occurs
4. Both operations succeed locally
5. Partition heals → Merge both items
```

### Google Spanner (CP with high availability)

**Design Choices**:
- External consistency (stronger than strong)
- Uses TrueTime (GPS + atomic clocks)
- Globally distributed
- Sacrifices some latency for consistency

**How it achieves "CA"**:
- Not truly CA (still chooses CP)
- But availability is very high due to redundancy
- Uses Paxos for consensus

### Cassandra (AP)

**Design Choices**:
- Tunable consistency
- Available during partitions
- Eventually consistent
- Multi-datacenter replication

**Consistency Levels**:
```
Write: ONE, QUORUM, ALL
Read: ONE, QUORUM, ALL

Consistency = (Write nodes + Read nodes) > Replication factor

Example:
Replication factor = 3
Write to 2 nodes + Read from 2 nodes = Consistency
```

### MongoDB (CP by default)

**Design Choices**:
- Primary-secondary replication
- Writes go to primary
- Reads from secondary may be stale
- During partition, secondary can't become primary until majority vote

## Practical Considerations

### When to Choose CP

**Scenarios**:
- Money transactions
- Seat reservations
- Inventory management
- Atomic counters
- User authentication

**Pattern**:
```python
# Strong consistency required
def deduct_inventory(product_id, quantity):
    with transaction():
        current = db.get_inventory(product_id)
        if current >= quantity:
            db.update_inventory(product_id, current - quantity)
            return True
        return False
```

### When to Choose AP

**Scenarios**:
- Social media feeds
- Likes, views, comments
- User profiles
- Product catalogs
- Recommendation engines
- Analytics

**Pattern**:
```python
# Eventual consistency acceptable
def increment_view_count(product_id):
    # Increment locally, sync later
    cache.incr(f"views:{product_id}")
    queue.enqueue("sync_views", product_id)
```

### Hybrid Approaches

**Pattern**: CP for critical data, AP for non-critical

```python
# User balance (CP - strong consistency)
def transfer_money(from_user, to_user, amount):
    with transaction():
        db.deduct_balance(from_user, amount)
        db.add_balance(to_user, amount)

# User profile (AP - eventual consistency)
def update_profile(user_id, bio):
    cache.set(f"profile:{user_id}", bio)
    queue.enqueue("sync_profile", user_id, bio)
```

## Common Misconceptions

### Myth 1: "CAP means choose 2 of 3"

**Reality**: You must choose P (partition tolerance) in distributed systems. Real choice is CP or AP during partitions.

### Myth 2: "NoSQL = AP, SQL = CP"

**Reality**:
- MongoDB (NoSQL) → CP
- Cassandra (NoSQL) → AP
- PostgreSQL (SQL) → Can be configured for replication (CP or AP)

### Myth 3: "CAP is all that matters"

**Reality**: Also consider:
- Latency
- Throughput
- Durability
- Operational complexity
- Cost

## Best Practices

1. **Understand Your Requirements**:
   - Critical vs non-critical data
   - Consistency needs
   - Availability needs

2. **Design for Partitions**:
   - Assume network will fail
   - Plan behavior during partitions
   - Test partition scenarios

3. **Use Appropriate Databases**:
   - Match database to data type
   - Consider hybrid approaches
   - Don't force one database for everything

4. **Monitor and Alert**:
   - Track replication lag
   - Monitor partition events
   - Alert on consistency violations

5. **Document Trade-offs**:
   - Why you chose CP or AP
   - Known limitations
   - Acceptable inconsistency windows

6. **Test Edge Cases**:
   - Network partitions
   - Node failures
   - Clock skew
   - Conflicting writes

## Interview Tips

- Always mention CAP when discussing distributed systems
- Explain which properties your design prioritizes
- Justify trade-offs based on requirements
- Mention partition tolerance is mandatory
- Discuss consistency levels (strong vs eventual)
- Give real-world examples
