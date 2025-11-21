# Design: Key-Value Store

## Problem Statement

Design a simple key-value store like Redis, Memcached, or DynamoDB (simplified version).

**Requirements**:
1. Store and retrieve data using keys
2. Support basic operations: GET, PUT, DELETE
3. Data stored in memory for fast access
4. Handle concurrent requests
5. Optional: Persistence, expiration (TTL)

## What is a Key-Value Store?

A key-value store is like a giant hash map/dictionary:

```python
store = {
    "user:123": "{\"name\": \"John\", \"email\": \"john@example.com\"}",
    "session:abc": "user_id=123&expires=1234567890",
    "counter:views": "1523"
}
```

**Operations**:
- `GET key` → Return value
- `PUT key value` → Store key-value pair
- `DELETE key` → Remove key

## Step 1: Requirements

### Functional Requirements

✅ `PUT(key, value)` - Store key-value pair
✅ `GET(key)` - Retrieve value by key
✅ `DELETE(key)` - Remove key
✅ Support for different data types (strings, numbers, lists, hashes)
✅ Expiration (TTL) - Auto-delete after time

### Non-Functional Requirements

✅ Low latency (< 1ms)
✅ High availability
✅ Scalability (handle millions of keys)
✅ Durability (optional - persist to disk)
✅ Concurrent access (thread-safe)

## Step 2: API Design

```python
# Basic operations
PUT(key, value)
GET(key)
DELETE(key)

# With TTL (Time To Live)
PUT(key, value, ttl_seconds)

# Check existence
EXISTS(key)

# Examples
PUT("user:123", "John Doe")
GET("user:123")  # Returns "John Doe"
DELETE("user:123")

PUT("session:abc", "data", 3600)  # Expires in 1 hour
```

## Step 3: Simple In-Memory Implementation

### Version 1: Basic Python Dictionary

```python
class SimpleKeyValueStore:
    def __init__(self):
        self.store = {}

    def put(self, key, value):
        self.store[key] = value

    def get(self, key):
        return self.store.get(key)

    def delete(self, key):
        if key in self.store:
            del self.store[key]

    def exists(self, key):
        return key in self.store

# Usage
kv_store = SimpleKeyValueStore()
kv_store.put("name", "John")
print(kv_store.get("name"))  # "John"
kv_store.delete("name")
```

**Limitations**:
- Not thread-safe
- No expiration
- Lost on restart (no persistence)

### Version 2: With Expiration (TTL)

```python
import time

class KeyValueStore:
    def __init__(self):
        self.store = {}  # {key: (value, expiry_time)}

    def put(self, key, value, ttl=None):
        """
        Store key-value pair
        ttl: Time to live in seconds (None = no expiration)
        """
        expiry_time = time.time() + ttl if ttl else None
        self.store[key] = (value, expiry_time)

    def get(self, key):
        """Retrieve value by key"""
        if key not in self.store:
            return None

        value, expiry_time = self.store[key]

        # Check if expired
        if expiry_time and time.time() > expiry_time:
            del self.store[key]
            return None

        return value

    def delete(self, key):
        """Remove key"""
        if key in self.store:
            del self.store[key]

    def exists(self, key):
        """Check if key exists (and not expired)"""
        return self.get(key) is not None

# Usage
kv = KeyValueStore()

# No expiration
kv.put("user:123", "John Doe")
print(kv.get("user:123"))  # "John Doe"

# With expiration
kv.put("session:abc", "session_data", ttl=5)
print(kv.get("session:abc"))  # "session_data"
time.sleep(6)
print(kv.get("session:abc"))  # None (expired)
```

### Version 3: Thread-Safe

```python
import threading
import time

class ThreadSafeKeyValueStore:
    def __init__(self):
        self.store = {}
        self.lock = threading.RLock()  # Reentrant lock

    def put(self, key, value, ttl=None):
        expiry_time = time.time() + ttl if ttl else None

        with self.lock:
            self.store[key] = (value, expiry_time)

    def get(self, key):
        with self.lock:
            if key not in self.store:
                return None

            value, expiry_time = self.store[key]

            if expiry_time and time.time() > expiry_time:
                del self.store[key]
                return None

            return value

    def delete(self, key):
        with self.lock:
            if key in self.store:
                del self.store[key]

# Usage with threads
kv = ThreadSafeKeyValueStore()

def writer():
    for i in range(100):
        kv.put(f"key{i}", f"value{i}")

def reader():
    for i in range(100):
        kv.get(f"key{i}")

# Run concurrently
threads = []
for _ in range(10):
    threads.append(threading.Thread(target=writer))
    threads.append(threading.Thread(target=reader))

for t in threads:
    t.start()
for t in threads:
    t.join()
```

## Step 4: Advanced Features

### 1. Automatic Cleanup of Expired Keys

**Problem**: Expired keys stay in memory until accessed

**Solution**: Background cleanup thread

```python
import threading
import time

class KeyValueStoreWithCleanup:
    def __init__(self):
        self.store = {}
        self.lock = threading.RLock()

        # Start cleanup thread
        self.cleanup_thread = threading.Thread(target=self._cleanup_loop, daemon=True)
        self.cleanup_thread.start()

    def put(self, key, value, ttl=None):
        expiry_time = time.time() + ttl if ttl else None
        with self.lock:
            self.store[key] = (value, expiry_time)

    def get(self, key):
        with self.lock:
            if key not in self.store:
                return None

            value, expiry_time = self.store[key]

            if expiry_time and time.time() > expiry_time:
                del self.store[key]
                return None

            return value

    def _cleanup_loop(self):
        """Background thread to remove expired keys"""
        while True:
            time.sleep(60)  # Run every minute

            with self.lock:
                now = time.time()
                expired_keys = []

                for key, (value, expiry_time) in self.store.items():
                    if expiry_time and now > expiry_time:
                        expired_keys.append(key)

                for key in expired_keys:
                    del self.store[key]

                if expired_keys:
                    print(f"Cleaned up {len(expired_keys)} expired keys")
```

### 2. Persistence (Save to Disk)

**Approaches**:
1. **Snapshot**: Periodically save entire store to disk
2. **Append-Only Log (AOF)**: Log every write operation

**Snapshot Implementation**:

```python
import pickle
import threading
import time

class PersistentKeyValueStore:
    def __init__(self, filename='kv_store.db'):
        self.store = {}
        self.lock = threading.RLock()
        self.filename = filename

        # Load from disk
        self._load()

        # Start snapshot thread
        self.snapshot_thread = threading.Thread(target=self._snapshot_loop, daemon=True)
        self.snapshot_thread.start()

    def put(self, key, value, ttl=None):
        expiry_time = time.time() + ttl if ttl else None
        with self.lock:
            self.store[key] = (value, expiry_time)

    def get(self, key):
        with self.lock:
            if key not in self.store:
                return None
            value, expiry_time = self.store[key]
            if expiry_time and time.time() > expiry_time:
                del self.store[key]
                return None
            return value

    def _load(self):
        """Load store from disk"""
        try:
            with open(self.filename, 'rb') as f:
                self.store = pickle.load(f)
            print(f"Loaded {len(self.store)} keys from disk")
        except FileNotFoundError:
            print("No existing data file found, starting fresh")

    def _snapshot_loop(self):
        """Periodically save to disk"""
        while True:
            time.sleep(300)  # Every 5 minutes
            self._save()

    def _save(self):
        """Save store to disk"""
        with self.lock:
            with open(self.filename, 'wb') as f:
                pickle.dump(self.store, f)
            print(f"Saved {len(self.store)} keys to disk")

    def close(self):
        """Save before shutdown"""
        self._save()
```

**Append-Only Log (AOF)**:

```python
class AOFKeyValueStore:
    def __init__(self, aof_file='operations.aof'):
        self.store = {}
        self.aof_file = aof_file

        # Replay log on startup
        self._replay_aof()

    def put(self, key, value):
        self.store[key] = value

        # Append to log
        with open(self.aof_file, 'a') as f:
            f.write(f"PUT {key} {value}\n")

    def get(self, key):
        return self.store.get(key)

    def delete(self, key):
        if key in self.store:
            del self.store[key]

            # Append to log
            with open(self.aof_file, 'a') as f:
                f.write(f"DELETE {key}\n")

    def _replay_aof(self):
        """Replay all operations from log"""
        try:
            with open(self.aof_file, 'r') as f:
                for line in f:
                    parts = line.strip().split(' ', 2)
                    command = parts[0]

                    if command == 'PUT':
                        key, value = parts[1], parts[2]
                        self.store[key] = value
                    elif command == 'DELETE':
                        key = parts[1]
                        if key in self.store:
                            del self.store[key]

            print(f"Replayed AOF log, {len(self.store)} keys loaded")
        except FileNotFoundError:
            print("No AOF file found, starting fresh")
```

### 3. Data Types Beyond Strings

```python
class AdvancedKeyValueStore:
    def __init__(self):
        self.store = {}

    # Strings
    def set(self, key, value):
        self.store[key] = {'type': 'string', 'value': value}

    def get(self, key):
        data = self.store.get(key)
        return data['value'] if data and data['type'] == 'string' else None

    # Numbers
    def incr(self, key, amount=1):
        """Increment counter"""
        if key not in self.store:
            self.store[key] = {'type': 'number', 'value': 0}

        if self.store[key]['type'] != 'number':
            raise TypeError("Key is not a number")

        self.store[key]['value'] += amount
        return self.store[key]['value']

    # Lists
    def lpush(self, key, value):
        """Add to left of list"""
        if key not in self.store:
            self.store[key] = {'type': 'list', 'value': []}

        if self.store[key]['type'] != 'list':
            raise TypeError("Key is not a list")

        self.store[key]['value'].insert(0, value)

    def lrange(self, key, start, end):
        """Get range from list"""
        data = self.store.get(key)
        if data and data['type'] == 'list':
            return data['value'][start:end+1]
        return []

    # Hashes (dictionaries)
    def hset(self, key, field, value):
        """Set hash field"""
        if key not in self.store:
            self.store[key] = {'type': 'hash', 'value': {}}

        if self.store[key]['type'] != 'hash':
            raise TypeError("Key is not a hash")

        self.store[key]['value'][field] = value

    def hget(self, key, field):
        """Get hash field"""
        data = self.store.get(key)
        if data and data['type'] == 'hash':
            return data['value'].get(field)
        return None

# Usage
kv = AdvancedKeyValueStore()

# Strings
kv.set("name", "John")
print(kv.get("name"))  # "John"

# Numbers
kv.incr("views")  # 1
kv.incr("views")  # 2
kv.incr("views", 5)  # 7

# Lists
kv.lpush("tasks", "task1")
kv.lpush("tasks", "task2")
print(kv.lrange("tasks", 0, -1))  # ["task2", "task1"]

# Hashes
kv.hset("user:123", "name", "John")
kv.hset("user:123", "email", "john@example.com")
print(kv.hget("user:123", "name"))  # "John"
```

## Step 5: Distributed Key-Value Store

### Partitioning (Sharding)

Split keys across multiple servers:

```python
class DistributedKeyValueStore:
    def __init__(self, num_shards=3):
        self.shards = [KeyValueStore() for _ in range(num_shards)]
        self.num_shards = num_shards

    def _get_shard(self, key):
        """Determine which shard to use"""
        hash_value = hash(key)
        shard_id = hash_value % self.num_shards
        return self.shards[shard_id]

    def put(self, key, value, ttl=None):
        shard = self._get_shard(key)
        shard.put(key, value, ttl)

    def get(self, key):
        shard = self._get_shard(key)
        return shard.get(key)

    def delete(self, key):
        shard = self._get_shard(key)
        shard.delete(key)

# Usage
distributed_kv = DistributedKeyValueStore(num_shards=3)

distributed_kv.put("user:123", "John")  # Goes to shard based on hash
distributed_kv.put("user:456", "Jane")  # May go to different shard

print(distributed_kv.get("user:123"))  # "John"
```

### Replication

Store copies on multiple servers for availability:

```python
class ReplicatedKeyValueStore:
    def __init__(self, replicas=3):
        self.replicas = [KeyValueStore() for _ in range(replicas)]

    def put(self, key, value, ttl=None):
        """Write to all replicas"""
        for replica in self.replicas:
            replica.put(key, value, ttl)

    def get(self, key):
        """Read from first available replica"""
        for replica in self.replicas:
            value = replica.get(key)
            if value is not None:
                return value
        return None

    def delete(self, key):
        """Delete from all replicas"""
        for replica in self.replicas:
            replica.delete(key)
```

## Step 6: Client-Server Architecture

**Server**:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)
kv_store = KeyValueStore()

@app.route('/put', methods=['POST'])
def put():
    data = request.json
    key = data['key']
    value = data['value']
    ttl = data.get('ttl')

    kv_store.put(key, value, ttl)
    return jsonify({'status': 'ok'})

@app.route('/get/<key>', methods=['GET'])
def get(key):
    value = kv_store.get(key)
    if value is None:
        return jsonify({'error': 'Key not found'}), 404
    return jsonify({'value': value})

@app.route('/delete/<key>', methods=['DELETE'])
def delete(key):
    kv_store.delete(key)
    return jsonify({'status': 'ok'})

if __name__ == '__main__':
    app.run(port=5000)
```

**Client**:

```python
import requests

class KeyValueClient:
    def __init__(self, server_url='http://localhost:5000'):
        self.server_url = server_url

    def put(self, key, value, ttl=None):
        response = requests.post(f'{self.server_url}/put', json={
            'key': key,
            'value': value,
            'ttl': ttl
        })
        return response.json()

    def get(self, key):
        response = requests.get(f'{self.server_url}/get/{key}')
        if response.status_code == 404:
            return None
        return response.json()['value']

    def delete(self, key):
        response = requests.delete(f'{self.server_url}/delete/{key}')
        return response.json()

# Usage
client = KeyValueClient()
client.put("user:123", "John Doe")
print(client.get("user:123"))  # "John Doe"
client.delete("user:123")
```

## Comparison: Redis vs Our Implementation

| Feature | Our Implementation | Redis |
|---------|-------------------|-------|
| Basic GET/PUT/DELETE | ✅ | ✅ |
| TTL Expiration | ✅ | ✅ |
| Thread-Safe | ✅ | ✅ |
| Persistence | ✅ (Simple) | ✅ (AOF + RDB) |
| Data Types | ✅ (Limited) | ✅ (Advanced) |
| Performance | 100K ops/sec | 100K+ ops/sec |
| Clustering | ❌ | ✅ |
| Pub/Sub | ❌ | ✅ |
| Transactions | ❌ | ✅ |

## Performance Optimization

### 1. Use Hash Map for O(1) Operations
```python
# Python dict is already a hash map
# GET/PUT/DELETE all O(1) average case
```

### 2. Lazy Deletion for Expiration
```python
# Don't actively scan for expired keys
# Delete when accessed (lazy deletion)
```

### 3. Lock-Free Reads (Advanced)
```python
# Use read-write locks
import threading

class OptimizedKeyValueStore:
    def __init__(self):
        self.store = {}
        self.lock = threading.RLock()

    def get(self, key):
        # No lock for read (risky but fast)
        return self.store.get(key)

    def put(self, key, value):
        with self.lock:
            self.store[key] = value
```

## Interview Tips

1. **Start Simple**: Begin with basic dict, add features incrementally
2. **Explain Trade-offs**: Memory vs persistence, speed vs durability
3. **Mention Thread Safety**: Show awareness of concurrency
4. **Discuss Scaling**: Sharding, replication, distributed systems
5. **Compare with Redis**: Show you know real-world solutions
6. **Talk About Use Cases**: Caching, session storage, counters

## Common Follow-Up Questions

**Q: How to handle server crashes?**
A: Persistence (snapshot or AOF), replication

**Q: How to scale beyond single server?**
A: Sharding (partition by key hash), multiple shards

**Q: How to ensure data isn't lost?**
A: Replication (multiple copies), synchronous writes, persistence

**Q: How to make it faster?**
A: Hash maps (O(1)), lazy expiration, lock-free reads

**Q: What if memory is full?**
A: Eviction policy (LRU, LFU), set max memory limit

## Summary

- **Core Data Structure**: Hash map/dictionary
- **Operations**: O(1) GET, PUT, DELETE
- **Thread Safety**: Use locks for concurrent access
- **Expiration**: TTL with lazy deletion
- **Persistence**: Snapshot or AOF
- **Scaling**: Sharding + Replication
- **Real-World**: Redis, Memcached implement these concepts
