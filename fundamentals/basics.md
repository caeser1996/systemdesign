# System Design Basics

## What is System Design?

System design is the process of defining the architecture, components, modules, interfaces, and data for a system to satisfy specified requirements. It involves making strategic decisions about:

- **Architecture**: Overall structure and organization
- **Components**: Individual parts and their responsibilities
- **Interfaces**: How components communicate
- **Data Flow**: How information moves through the system

## Core Principles

### 1. Scalability
The ability to handle increased load by adding resources.

### 2. Reliability
The system continues to work correctly even when things go wrong.

### 3. Availability
The system is operational and accessible when needed.

### 4. Efficiency
Optimal use of resources (time and space).

### 5. Maintainability
Easy to operate, update, and extend.

## System Design Process

### Step 1: Understand Requirements
- **Functional Requirements**: What the system should do
- **Non-Functional Requirements**: Performance, scalability, availability

### Step 2: Capacity Estimation
- Users (Daily Active Users - DAU)
- Traffic (Queries Per Second - QPS)
- Storage requirements
- Bandwidth needs

### Step 3: High-Level Design
- Draw major components
- Define data flow
- Identify interfaces

### Step 4: Detailed Design
- Dive into specific components
- Database schema
- API design
- Algorithm choices

### Step 5: Identify Bottlenecks
- Single points of failure
- Performance bottlenecks
- Scaling limitations

### Step 6: Trade-offs
- Discuss alternatives
- Justify decisions
- Consider cost vs benefit

## Common Components

### 1. Load Balancer
Distributes traffic across multiple servers.

### 2. Application Servers
Handle business logic and process requests.

### 3. Databases
Store and retrieve data (SQL or NoSQL).

### 4. Cache
Temporary storage for frequently accessed data.

### 5. Message Queue
Asynchronous communication between services.

### 6. CDN (Content Delivery Network)
Distribute static content globally.

### 7. Object Storage
Store files, images, videos (e.g., S3).

## Key Metrics

### Latency
Time taken to get a response (milliseconds).
- **P50**: 50th percentile latency
- **P95**: 95th percentile latency
- **P99**: 99th percentile latency

### Throughput
Number of operations per unit time (QPS).

### Availability
Percentage of time system is operational.
- **99.9%** (Three nines): ~8.76 hours downtime/year
- **99.99%** (Four nines): ~52.56 minutes downtime/year
- **99.999%** (Five nines): ~5.26 minutes downtime/year

## Numbers Every Engineer Should Know

```
L1 cache reference:              0.5 ns
Branch mispredict:               5 ns
L2 cache reference:              7 ns
Mutex lock/unlock:              25 ns
Main memory reference:         100 ns
Compress 1KB with Zippy:     3,000 ns (3 µs)
Send 1KB over 1 Gbps:       10,000 ns (10 µs)
Read 4KB randomly from SSD: 150,000 ns (150 µs)
Read 1MB sequentially from memory: 250,000 ns (250 µs)
Round trip within datacenter:  500,000 ns (0.5 ms)
Read 1MB sequentially from SSD: 1,000,000 ns (1 ms)
Disk seek:              10,000,000 ns (10 ms)
Read 1MB sequentially from disk: 20,000,000 ns (20 ms)
Send packet CA->Netherlands->CA: 150,000,000 ns (150 ms)
```

## Back-of-the-Envelope Calculations

### Traffic Estimation
- **DAU**: Daily Active Users
- **Requests per user**: Average requests each user makes
- **Total daily requests**: DAU × Requests per user
- **QPS**: Total daily requests / 86,400 (seconds in a day)
- **Peak QPS**: QPS × 2 (or 3 for safety)

### Storage Estimation
- **Data per request**: Size of data stored per request
- **Daily storage**: Total daily requests × Data per request
- **Yearly storage**: Daily storage × 365
- **With replication**: Yearly storage × Replication factor

### Bandwidth Estimation
- **Daily data transfer**: Total requests × Data size
- **Bandwidth**: Daily data transfer / 86,400

## Example: URL Shortener

### Requirements
- Shorten long URLs
- Redirect short URLs to original
- 100M new URLs per month

### Calculations
**Write QPS**:
- 100M / (30 days × 24 hours × 3600 seconds) ≈ 40 URLs/second

**Read QPS** (assuming 100:1 read-to-write ratio):
- 40 × 100 = 4000 URLs/second

**Storage** (for 5 years):
- 100M URLs/month × 12 months × 5 years = 6 billion URLs
- Each URL ~500 bytes
- Total: 6B × 500 bytes = 3 TB

**Bandwidth**:
- Write: 40 URLs/s × 500 bytes = 20 KB/s
- Read: 4000 URLs/s × 500 bytes = 2 MB/s

## Best Practices

1. **Always clarify requirements** before designing
2. **Make reasonable assumptions** and state them
3. **Think about scale** from the beginning
4. **Design for failure** - assume components will fail
5. **Start simple** then add complexity as needed
6. **Discuss trade-offs** for every decision
7. **Consider cost** vs performance balance

## Common Patterns

### 1. Separation of Concerns
Divide system into distinct sections.

### 2. Stateless Services
Services don't store client state (easier to scale).

### 3. Redundancy
Have backups for critical components.

### 4. Data Partitioning
Split data across multiple databases.

### 5. Asynchronous Processing
Use message queues for non-critical operations.

## Interview Tips

- Spend 3-5 minutes clarifying requirements
- Spend 5 minutes on back-of-envelope calculations
- Spend 10-15 minutes on high-level design
- Spend 10-15 minutes on deep dives
- Spend 5 minutes discussing bottlenecks and trade-offs
- Always communicate your thought process
- Ask for feedback and adjust accordingly
