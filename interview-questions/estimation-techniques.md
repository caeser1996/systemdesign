# Back-of-the-Envelope Estimation Techniques

## Why Estimations Matter

System design interviews require you to:
- Estimate scale and capacity
- Make informed technology choices
- Identify bottlenecks early
- Demonstrate quantitative thinking

## Key Numbers to Memorize

### Time

```
1 second = 1,000 milliseconds (ms)
1 ms = 1,000 microseconds (μs)
1 μs = 1,000 nanoseconds (ns)

Seconds in a day: 86,400 ≈ 100,000 (10^5)
Seconds in a month: 2,592,000 ≈ 2.5 million (2.5 × 10^6)
Seconds in a year: 31,536,000 ≈ 30 million (3 × 10^7)
```

### Storage

```
1 Byte = 8 bits
1 KB (Kilobyte) = 1,000 bytes = 10^3 bytes
1 MB (Megabyte) = 1,000 KB = 10^6 bytes
1 GB (Gigabyte) = 1,000 MB = 10^9 bytes
1 TB (Terabyte) = 1,000 GB = 10^12 bytes
1 PB (Petabyte) = 1,000 TB = 10^15 bytes
```

### Latency Numbers

```
L1 cache reference: 0.5 ns
Branch mispredict: 5 ns
L2 cache reference: 7 ns
Mutex lock/unlock: 25 ns
Main memory reference: 100 ns
Compress 1KB with Zippy: 3,000 ns = 3 μs
Send 1KB over 1 Gbps network: 10,000 ns = 10 μs
Read 4KB randomly from SSD: 150,000 ns = 150 μs
Read 1MB sequentially from memory: 250,000 ns = 250 μs
Round trip within datacenter: 500,000 ns = 0.5 ms
Read 1MB sequentially from SSD: 1,000,000 ns = 1 ms
Disk seek: 10,000,000 ns = 10 ms
Read 1MB sequentially from disk: 20,000,000 ns = 20 ms
Send packet CA→Netherlands→CA: 150,000,000 ns = 150 ms
```

**Key Takeaways**:
- Memory is fast (100 ns)
- SSD random read (150 μs) - 1000x slower than memory
- Disk seek (10 ms) - 100,000x slower than memory
- Network within DC (0.5 ms)
- Cross-continent (150 ms)

### Availability Numbers

```
99% availability = 3.65 days downtime/year
99.9% (3 nines) = 8.76 hours downtime/year
99.99% (4 nines) = 52.56 minutes downtime/year
99.999% (5 nines) = 5.26 minutes downtime/year
99.9999% (6 nines) = 31.5 seconds downtime/year
```

## Estimation Framework

### 1. Traffic Estimation

**Formula**: Total requests → Requests per second (QPS)

**Example: URL Shortener**
```
Given:
- 100 million new URLs per month
- 10:1 read-to-write ratio

Calculate Write QPS:
100M URLs/month
÷ 30 days
= 3.33M URLs/day

÷ 24 hours
= 138K URLs/hour

÷ 3600 seconds
= 38.4 URLs/second
≈ 40 URLs/second

Calculate Read QPS:
40 writes/sec × 10 (ratio)
= 400 reads/second

Peak Traffic (assume 2x):
- Write: 80 URLs/second
- Read: 800 redirects/second
```

**Quick Mental Math Tricks**:
```
Per month → Per second:
Divide by 2.5M (or 2,592,000)

Example:
100M/month ÷ 2.5M = 40/sec

Per day → Per second:
Divide by 100K (or 86,400)

Example:
1M/day ÷ 100K = 10/sec
```

### 2. Storage Estimation

**Formula**: Number of records × Size per record × Time period

**Example: URL Shortener**
```
Given:
- 100M new URLs/month
- Store for 5 years
- Each URL entry: 500 bytes

Calculate:
100M URLs/month
× 12 months/year
× 5 years
= 6,000M URLs
= 6 billion URLs

Storage needed:
6B URLs × 500 bytes
= 3,000B bytes
= 3,000 GB
= 3 TB

With replication (3 copies):
3 TB × 3 = 9 TB
```

**Data Size Estimates**:
```
User ID: 8 bytes (BIGINT)
Timestamp: 8 bytes
Short string (50 chars): 50 bytes
URL (2000 chars): 2 KB
Small image: 100 KB
Profile picture: 500 KB - 1 MB
High-res photo: 2-5 MB
1 minute video (720p): 10-20 MB
1 minute video (1080p): 30-50 MB
```

### 3. Bandwidth Estimation

**Formula**: Data per second × Request rate

**Example: URL Shortener**
```
Write Bandwidth:
40 URLs/sec × 500 bytes = 20,000 bytes/sec = 20 KB/sec

Read Bandwidth:
400 redirects/sec × 500 bytes = 200,000 bytes/sec = 200 KB/sec

Total: 220 KB/sec ≈ 0.22 MB/sec
```

**Example: Video Streaming (YouTube-like)**
```
Given:
- 1 billion users
- 10% Daily Active Users (DAU) = 100M users
- Each user watches 5 videos/day
- Average video size: 10 MB

Total daily bandwidth:
100M users × 5 videos × 10 MB
= 5,000M MB
= 5,000 TB/day
= 5 PB/day

Per second:
5 PB/day ÷ 86,400 seconds
= 5,000,000 GB ÷ 86,400
≈ 58 GB/sec
```

### 4. Memory (Cache) Estimation

**80-20 Rule**: 20% of data generates 80% of traffic

**Example: URL Shortener**
```
Daily reads: 400/sec × 86,400 sec = 34.56M reads
Cache hot 20%: 34.56M × 0.2 = 6.9M URLs
Memory needed: 6.9M × 500 bytes = 3.45 GB ≈ 4 GB
```

**Example: Twitter Timeline**
```
Given:
- 200M Daily Active Users
- Each user checks timeline 5 times/day
- Timeline has 20 tweets
- Each tweet: 200 bytes

Daily timeline requests:
200M users × 5 requests = 1B requests

Cache recent timelines (20% of users):
200M × 0.2 = 40M users

Memory:
40M users × 20 tweets × 200 bytes
= 160,000M bytes
= 160 GB
```

## Practical Examples

### Example 1: Twitter

**Given**:
- 300M monthly active users (MAU)
- 50% daily active (150M DAU)
- Each user posts 2 tweets/day
- Each user views 100 tweets/day
- Tweet size: 200 bytes

**Estimate**:

**Write QPS**:
```
150M users × 2 tweets/day
= 300M tweets/day
÷ 86,400 seconds
≈ 3,500 tweets/second
```

**Read QPS**:
```
150M users × 100 tweets/day
= 15B tweet views/day
÷ 86,400 seconds
≈ 174,000 views/second
```

**Storage (5 years)**:
```
300M tweets/day × 365 days × 5 years
= 547.5B tweets

547.5B tweets × 200 bytes
= 109.5 TB ≈ 110 TB

With images (assume 20% have images, 500KB each):
547.5B × 0.2 × 500KB = 54,750 TB ≈ 55 PB
```

**Bandwidth**:
```
Write: 3,500 tweets/sec × 200 bytes = 700 KB/sec
Read: 174,000 tweets/sec × 200 bytes = 34.8 MB/sec
```

### Example 2: Instagram

**Given**:
- 1 billion MAU
- 300M DAU
- Each user uploads 1 photo/day
- Each user views 50 photos/day
- Photo size: 2 MB

**Estimate**:

**Write QPS**:
```
300M photos/day
÷ 86,400 seconds
≈ 3,500 photos/second
```

**Read QPS**:
```
300M users × 50 photos
= 15B photo views/day
÷ 86,400 seconds
≈ 174,000 views/second
```

**Storage (5 years)**:
```
300M photos/day × 365 days × 5 years
= 547.5B photos

547.5B photos × 2 MB
= 1,095,000 TB
= 1,095 PB
≈ 1 Exabyte (EB)
```

**Bandwidth**:
```
Write: 3,500 photos/sec × 2 MB = 7 GB/sec = 7,000 MB/sec
Read: 174,000 views/sec × 2 MB = 348 GB/sec
```

**Optimizations**:
- CDN reduces origin bandwidth
- Multiple resolutions (thumbnail, medium, original)
- Compression

### Example 3: WhatsApp

**Given**:
- 2 billion users
- 500M DAU
- Each user sends 50 messages/day
- Each message: 100 bytes
- 10% of messages have media (500 KB average)

**Estimate**:

**Message QPS**:
```
500M users × 50 messages/day
= 25B messages/day
÷ 86,400 seconds
≈ 289,000 messages/second
```

**Storage (1 year)**:
```
Text messages:
25B messages/day × 365 days × 100 bytes
= 912.5 TB

Media messages (10%):
25B × 0.1 × 365 days × 500 KB
= 2.5B × 365 × 500 KB
= 456,250 TB
≈ 456 PB

Total: 457 PB/year
```

**Bandwidth**:
```
Text: 289K msg/sec × 100 bytes = 28.9 MB/sec
Media: 289K × 0.1 × 500 KB = 14.45 GB/sec

Total: ~15 GB/sec
```

## Estimation Tips & Tricks

### 1. Round Numbers

**Bad**: 86,400 seconds in a day
**Good**: ~100,000 seconds (10^5)

**Bad**: 2,592,000 seconds in a month
**Good**: ~2.5 million (2.5 × 10^6)

Makes mental math easier!

### 2. Use Powers of 10

```
1K = 10^3 = 1,000
1M = 10^6 = 1,000,000
1B = 10^9 = 1,000,000,000
1T = 10^12
```

### 3. Break Down Complex Calculations

**Instead of**: 300M × 50 × 200 bytes (hard to calculate)

**Do this**:
```
300M × 50 = 15,000M = 15B
15B × 200 = 3,000B = 3TB
```

### 4. Verify Reasonableness

**Ask yourself**:
- Does 1TB/day sound reasonable?
- Is 1M QPS achievable?
- Do we really need 100 servers?

**Red flags**:
- Petabytes for a small app
- Thousands of servers for 1M users
- Millisecond latency from disk

### 5. State Assumptions

Always preface with:
- "Assuming X..."
- "Let's say..."
- "For simplicity..."

**Example**:
"Assuming each user generates 100 events per day and each event is 1KB..."

## Common Estimation Patterns

### Pattern 1: DAU from MAU

**Rule of Thumb**: 30-50% of MAU are daily active

```
1B MAU → 300-500M DAU
100M MAU → 30-50M DAU
```

### Pattern 2: Read-to-Write Ratio

**Common ratios**:
- Social media: 100:1 (mostly reading)
- Messaging: 1:1 (equal read/write)
- URL shortener: 10:1
- E-commerce: 100:1

### Pattern 3: Peak vs Average Traffic

**Assume 2-3x peak**:
```
Average: 1000 QPS
Peak: 2000-3000 QPS

Design for peak!
```

### Pattern 4: Cache Size

**Use 80-20 rule**:
```
Daily requests × 20% × Size per item = Cache size
```

### Pattern 5: Replication Factor

**Common**: 3x replication
```
Raw storage: 10 TB
With replication: 30 TB
```

## Interview Dialogue Example

**Interviewer**: "How much storage do we need for Instagram?"

**You**: "Let me estimate. First, I'll assume:
- 300 million Daily Active Users
- Each user uploads 1 photo per day on average
- Each photo is about 2 MB
- We'll store photos for 5 years

So daily storage:
300M users × 1 photo × 2 MB = 600M MB = 600 TB/day

For 5 years:
600 TB/day × 365 days × 5 years = 1,095,000 TB ≈ 1 PB

With 3x replication:
1 PB × 3 = 3 PB

So we'd need approximately 3 Petabytes of storage for 5 years.

However, this assumes original resolution. In practice, we'd also store thumbnails and multiple resolutions, which would increase storage but improve performance.

Does this estimation sound reasonable?"

**Interviewer**: "Yes, continue..."

## Cheat Sheet

### Quick Conversions

```
1M requests/day = ~12 requests/sec
10M requests/day = ~120 requests/sec
100M requests/day = ~1,200 requests/sec
1B requests/day = ~12,000 requests/sec

1 GB/day = ~12 KB/sec
10 GB/day = ~120 KB/sec
100 GB/day = ~1.2 MB/sec
1 TB/day = ~12 MB/sec
```

### Standard Assumptions

**Users**:
- 50% of MAU are DAU
- 10% of users are heavy users (80-20 rule)

**Data**:
- Text message: 100 bytes
- Tweet: 200 bytes
- Small image: 200 KB
- Photo: 2 MB
- 1-min video: 20 MB

**Availability**:
- Target: 99.99% (four nines)
- Acceptable downtime: < 1 hour/year

**Cache**:
- Hit rate target: 80%+
- Size: 20% of hot data

**Replication**:
- Database: 3 replicas
- Cross-region: 2-3 regions

## Practice Problems

### Problem 1: Design Spotify

Estimate:
- Storage for 50M songs
- Bandwidth for 100M DAU

### Problem 2: Design Uber

Estimate:
- Requests per second for location updates
- Storage for trip history

### Problem 3: Design YouTube

Estimate:
- Storage for videos
- CDN bandwidth

## Summary

**Remember**:
1. **Round numbers** (86K → 100K)
2. **State assumptions** clearly
3. **Show your work** (don't just give final answer)
4. **Sanity check** your estimates
5. **Be flexible** (interviewer may adjust assumptions)

**Key Formula**:
```
QPS = Total requests per time period / Seconds in period
Storage = Count × Size × Time
Bandwidth = QPS × Size per request
```

**Most Important**:
It's okay to be off by 2-3x. The process matters more than exact numbers!
