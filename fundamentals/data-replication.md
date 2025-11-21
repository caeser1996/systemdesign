# Data Replication

## What is Data Replication?

Data replication is the process of copying and maintaining data across multiple servers to improve:
- **Availability**: Data accessible even if servers fail
- **Reliability**: Data not lost if hardware fails
- **Performance**: Data closer to users (reduced latency)
- **Scalability**: Distribute read load across replicas

## Replication Types

### Master-Slave (Primary-Replica)

**Architecture**:
```
        Master (Writes)
          ↓ replicate
    ┌─────┴─────┐
    ↓           ↓
  Slave 1    Slave 2  (Reads)
```

**Characteristics**:
- One master handles all writes
- Slaves handle reads
- Asynchronous or synchronous replication
- Slaves can be promoted to master

**Pros**:
- Simple to understand
- Read scalability
- Data redundancy

**Cons**:
- Write bottleneck (single master)
- Replication lag (eventual consistency)
- Failover complexity

**Use Cases**:
- Read-heavy workloads
- Reporting databases
- Geographic distribution

**Example: MySQL Replication**:
```sql
-- On Master
CHANGE MASTER TO
    MASTER_HOST='master_host',
    MASTER_USER='replication_user',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=107;

START SLAVE;
```

### Master-Master (Multi-Master)

**Architecture**:
```
   Master 1 ←→ Master 2
   (Writes)    (Writes)
      ↓           ↓
   Slaves      Slaves
```

**Characteristics**:
- Multiple masters accept writes
- Masters sync with each other
- Conflict resolution needed
- Better write availability

**Pros**:
- No single write bottleneck
- High availability
- Geographic distribution
- Zero write downtime

**Cons**:
- Complex conflict resolution
- Potential data conflicts
- Higher complexity

**Conflict Resolution**:
```python
# Last Write Wins (LWW)
def merge_conflict(value1, value2):
    if value1.timestamp > value2.timestamp:
        return value1
    return value2

# Application-Level
def merge_conflict(cart1, cart2):
    # Merge shopping carts by combining items
    return cart1.items + cart2.items
```

**Use Cases**:
- Multi-datacenter deployments
- High write throughput
- Zero downtime requirements

### Peer-to-Peer (Leaderless)

**Architecture**:
```
  Node 1 ←→ Node 2
    ↕         ↕
  Node 3 ←→ Node 4
```

**Characteristics**:
- No master/slave distinction
- Quorum-based reads/writes
- Eventual consistency
- High availability

**Examples**: Cassandra, DynamoDB, Riak

**Quorum Reads/Writes**:
```
N = Total replicas (e.g., 3)
W = Write quorum (e.g., 2)
R = Read quorum (e.g., 2)

Consistency if W + R > N

Example:
N=3, W=2, R=2 → 2+2>3 → Consistent
N=3, W=1, R=1 → 1+1<3 → Eventually consistent
```

**Pros**:
- No single point of failure
- High availability
- Handles partitions well

**Cons**:
- Eventual consistency
- Complex conflict resolution
- Higher read/write latency

## Replication Methods

### Synchronous Replication

**Process**:
```
1. Client sends write to master
2. Master writes locally
3. Master sends to ALL replicas
4. Wait for ALL replicas to acknowledge
5. Return success to client
```

**Pros**:
- Strong consistency
- No data loss
- All replicas up-to-date

**Cons**:
- Higher write latency
- Reduced availability (if replica down, writes fail)
- Performance impact

**Use Cases**:
- Financial transactions
- Critical data integrity
- Small number of replicas

### Asynchronous Replication

**Process**:
```
1. Client sends write to master
2. Master writes locally
3. Return success to client immediately
4. Master asynchronously sends to replicas
```

**Pros**:
- Low write latency
- High availability
- Doesn't block on replica failures

**Cons**:
- Eventual consistency
- Potential data loss
- Replication lag

**Use Cases**:
- Social media
- Content management
- Analytics
- Large-scale applications

### Semi-Synchronous Replication

**Process**:
```
1. Client sends write to master
2. Master writes locally
3. Wait for AT LEAST ONE replica
4. Return success
5. Other replicas updated asynchronously
```

**Pros**:
- Balance between performance and durability
- At least one backup before acknowledging
- Better availability than sync

**Cons**:
- Still some lag on other replicas
- More complex

**MySQL Example**:
```sql
-- Enable semi-sync on master
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_master_timeout = 1000;  -- 1 second

-- Enable on slave
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = 1;
```

## Replication Lag

### What is Replication Lag?

Time between write on master and availability on replica.

```
Master write at t=0
Replica sees it at t=100ms
Lag = 100ms
```

### Causes

1. **Network latency**: Distance between servers
2. **High write volume**: Replica can't keep up
3. **Heavy queries on replica**: Blocks replication
4. **Resource constraints**: CPU, disk I/O

### Monitoring

```python
# MySQL
def check_replication_lag():
    cursor.execute("SHOW SLAVE STATUS")
    result = cursor.fetchone()
    seconds_behind = result['Seconds_Behind_Master']
    return seconds_behind

# Alert if lag > 5 seconds
if check_replication_lag() > 5:
    send_alert("Replication lag detected")
```

### Handling Lag

**1. Read-Your-Writes Consistency**:
```python
def update_profile(user_id, data):
    # Write to master
    master_db.update(user_id, data)

    # Read from master for this user's next request
    cache.set(f"read_from_master:{user_id}", True, ttl=5)

def get_profile(user_id):
    if cache.exists(f"read_from_master:{user_id}"):
        return master_db.get(user_id)  # Read from master
    else:
        return replica_db.get(user_id)  # Read from replica
```

**2. Route Reads Based on Lag**:
```python
def get_db_connection():
    lag = check_replication_lag()
    if lag < 1:
        return replica_db  # Low lag, use replica
    else:
        return master_db  # High lag, use master
```

**3. Use Timestamps**:
```python
def get_user(user_id, min_timestamp=None):
    user = replica_db.get(user_id)

    if min_timestamp and user.updated_at < min_timestamp:
        # Replica is stale, read from master
        user = master_db.get(user_id)

    return user
```

## Cross-Datacenter Replication

### Challenges

1. **Network Latency**: Long distance = high latency
2. **Bandwidth**: Large data transfer costs
3. **Consistency**: Hard to maintain across DCs
4. **Failover**: Complex cross-DC failover

### Patterns

**1. Active-Passive**:
```
Primary DC (Active) → Replicate → Secondary DC (Passive)

Normal: All traffic to Primary
Failover: Switch to Secondary
```

**Pros**: Simple, consistent
**Cons**: Wasted resources, failover delay

**2. Active-Active**:
```
DC 1 (Active) ←→ DC 2 (Active)

US users → DC 1
EU users → DC 2
```

**Pros**: Low latency globally, efficient
**Cons**: Complex, conflict resolution

**3. Multi-Region with Leader**:
```
Leader (Primary DC)
  ↓ replicate
Follower DC 1
Follower DC 2

Writes → Leader
Reads → Local follower
```

**Example: AWS RDS**:
```
Primary Region: us-east-1
Read Replicas:
  - us-west-2
  - eu-west-1
  - ap-southeast-1
```

## Replication Topologies

### 1. Star Topology

```
        Master
       /  |  \
      /   |   \
   Slave Slave Slave
```

**Pros**: Simple
**Cons**: Single point of failure

### 2. Chain Topology

```
Master → Slave 1 → Slave 2 → Slave 3
```

**Pros**: Reduces load on master
**Cons**: Higher lag down the chain, cascading failures

### 3. Tree Topology

```
          Master
         /      \
    Slave 1    Slave 2
      |          |
   Slave 3   Slave 4
```

**Pros**: Hierarchical distribution
**Cons**: Complex, potential lag

## Conflict Resolution

### Versioning

**Vector Clocks**:
```python
# Track versions per node
{
  "nodeA": 1,  # Node A made 1 write
  "nodeB": 2,  # Node B made 2 writes
  "nodeC": 1   # Node C made 1 write
}

# Detect conflicts
version1 = {"A": 1, "B": 1}
version2 = {"A": 1, "B": 2}  # version2 > version1 (no conflict)

version1 = {"A": 2, "B": 1}
version2 = {"A": 1, "B": 2}  # Conflict! (concurrent writes)
```

### Strategies

**1. Last Write Wins (LWW)**:
```python
def resolve(value1, value2):
    return value1 if value1.timestamp > value2.timestamp else value2
```

**Pros**: Simple
**Cons**: Data loss possible, clock sync issues

**2. Application-Specific**:
```python
# Shopping cart merge
def resolve(cart1, cart2):
    merged = {}
    for item in cart1.items + cart2.items:
        if item.id in merged:
            merged[item.id].quantity += item.quantity
        else:
            merged[item.id] = item
    return Cart(merged.values())
```

**Pros**: Correct for use case
**Cons**: Requires custom logic

**3. CRDT (Conflict-Free Replicated Data Types)**:
```python
# G-Counter (Grow-only counter)
class GCounter:
    def __init__(self, node_id):
        self.node_id = node_id
        self.counts = {}

    def increment(self):
        self.counts[self.node_id] = self.counts.get(self.node_id, 0) + 1

    def merge(self, other):
        for node, count in other.counts.items():
            self.counts[node] = max(self.counts.get(node, 0), count)

    def value(self):
        return sum(self.counts.values())
```

**Pros**: Automatic conflict resolution
**Cons**: Limited data types

## Database-Specific Replication

### PostgreSQL

**Streaming Replication**:
```bash
# On primary
wal_level = replica
max_wal_senders = 3
wal_keep_segments = 64

# On replica
standby_mode = 'on'
primary_conninfo = 'host=primary_host port=5432 user=replicator'
```

**Logical Replication** (selective):
```sql
-- On primary
CREATE PUBLICATION my_publication FOR TABLE users, posts;

-- On replica
CREATE SUBSCRIPTION my_subscription
    CONNECTION 'host=primary_host dbname=mydb'
    PUBLICATION my_publication;
```

### MongoDB

**Replica Set**:
```javascript
// Initialize replica set
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" },
    { _id: 2, host: "mongo3:27017" }
  ]
})

// Read from primary
db.collection.find().readPref("primary")

// Read from secondary
db.collection.find().readPref("secondary")
```

**Oplog**: MongoDB's replication log
- Capped collection
- Records all operations
- Replicas tail the oplog

### Cassandra

**Peer-to-Peer Replication**:
```cql
-- Create keyspace with replication
CREATE KEYSPACE my_keyspace
WITH REPLICATION = {
  'class': 'NetworkTopologyStrategy',
  'DC1': 3,  -- 3 replicas in DC1
  'DC2': 2   -- 2 replicas in DC2
};

-- Read with consistency level
SELECT * FROM users WHERE id = 123
WITH CONSISTENCY QUORUM;  -- Requires majority

-- Write with consistency level
INSERT INTO users (id, name) VALUES (123, 'John')
WITH CONSISTENCY ONE;  -- Requires 1 replica
```

## Best Practices

1. **Monitor Replication Lag**: Alert when lag exceeds threshold
2. **Test Failover**: Regularly practice failover procedures
3. **Choose Appropriate Consistency**: Balance between consistency and performance
4. **Use Connection Pooling**: Separate pools for master and replicas
5. **Implement Read-Your-Writes**: For user-specific data
6. **Plan Capacity**: Replicas need same capacity as master
7. **Secure Replication**: Encrypt replication traffic
8. **Document Topology**: Keep topology diagrams updated
9. **Automate Failover**: Use tools like Orchestrator, ProxySQL
10. **Monitor Disk Space**: Replication logs can grow large

## Failover Strategies

### Manual Failover

```bash
# 1. Verify replica is up-to-date
mysql> SHOW SLAVE STATUS\G
Seconds_Behind_Master: 0

# 2. Stop replication on replica
mysql> STOP SLAVE;

# 3. Promote replica to master
mysql> RESET MASTER;

# 4. Update application to point to new master
# 5. Reconfigure old master as slave (if recovered)
```

### Automatic Failover

**Using Orchestrator**:
```
1. Detect master failure
2. Find best replica (least lag, most up-to-date)
3. Promote replica to master
4. Update other replicas to follow new master
5. Update service discovery
```

**Using ProxySQL**:
```sql
-- ProxySQL routes traffic
-- Detects master failure
-- Automatically routes to new master
```

## Real-World Example: Instagram

**Architecture**:
```
PostgreSQL Master (Primary DC)
  ↓ sync replication
PostgreSQL Replica 1 (Same DC)
  ↓ async replication
PostgreSQL Replica 2 (Different DC)
  ↓ async replication
PostgreSQL Replica 3 (Reporting)

Writes → Master
Reads → Load balanced across replicas
Failover → Replica 1 promoted
```

**Configuration**:
- 1 master, 4-6 replicas
- Semi-sync to 1 replica in same DC
- Async to cross-DC replicas
- Separate replica for analytics
- Automatic failover with Orchestrator
