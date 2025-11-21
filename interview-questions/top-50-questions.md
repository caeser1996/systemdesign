# Top 50 System Design Interview Questions

## How to Use This Guide

For each question:
1. Clarify requirements (5 min)
2. Back-of-envelope calculations (5 min)
3. High-level design (10-15 min)
4. Deep dive (10-15 min)
5. Bottlenecks and trade-offs (5 min)

## Junior Level (0-2 Years)

### 1. Design a URL Shortener
**Companies**: Amazon, Microsoft, Google
**Key Concepts**: Hashing, Base62 encoding, databases, caching
**Solution**: See `/junior-level/url-shortener.md`

**Quick Answer**:
- Use auto-increment ID, convert to Base62
- Database: id, short_code, long_url, created_at
- Cache popular URLs in Redis
- Scale: Read replicas, CDN

### 2. Design a Key-Value Store
**Companies**: Amazon, Meta, Google
**Key Concepts**: Hash maps, TTL, persistence
**Solution**: See `/junior-level/key-value-store.md`

**Quick Answer**:
- In-memory hash map for O(1) operations
- TTL with lazy expiration
- Persistence: Snapshot or AOF
- Scale: Sharding + Replication

### 3. Design a Rate Limiter
**Companies**: Stripe, Shopify, Amazon
**Key Concepts**: Token bucket, sliding window, Redis

**Quick Answer**:
```python
# Token Bucket Algorithm
class RateLimiter:
    def __init__(self, max_requests, window_seconds):
        self.max_requests = max_requests
        self.window = window_seconds

    def allow_request(self, user_id):
        key = f"rate_limit:{user_id}"
        current = redis.incr(key)
        if current == 1:
            redis.expire(key, self.window)
        return current <= self.max_requests
```

**Scale**:
- Use Redis for distributed rate limiting
- Sliding window for accuracy
- Different limits per API endpoint

### 4. Design a Pastebin
**Companies**: Meta, Amazon
**Key Concepts**: Similar to URL shortener, file storage

**Quick Answer**:
- Generate unique paste ID (random or hash)
- Store content in S3/object storage
- Metadata in database (paste_id, user_id, created_at, expires_at)
- Cache popular pastes
- Syntax highlighting on client-side

### 5. Design a Simple Cache
**Companies**: All companies
**Key Concepts**: LRU, eviction policies, TTL

**Quick Answer**:
- LRU: HashMap + Doubly Linked List
- O(1) get/put operations
- Evict least recently used when capacity full
- TTL for automatic expiration

## Mid Level (2-5 Years)

### 6. Design Instagram
**Companies**: Meta, Google, Amazon
**Key Concepts**: Image storage, feed generation, followers

**Quick Answer**:
- **Image Upload**: Client → App Server → S3, metadata to DB
- **Feed**: Pull model (load on read) or Push model (pre-compute)
- **Storage**: S3 for images, PostgreSQL for metadata
- **Feed Generation**: Fanout on write to followers' feeds
- **Cache**: Redis for hot feeds
- **Scale**: Sharding by user_id, CDN for images

**Database Schema**:
```sql
users: id, username, email
posts: id, user_id, image_url, caption, created_at
followers: follower_id, followee_id
likes: user_id, post_id
```

### 7. Design Twitter
**Companies**: Twitter, Meta, Amazon
**Key Concepts**: Timeline, followers, high write throughput

**Quick Answer**:
- **Tweet**: Store in tweets table, fanout to followers
- **Timeline**: Hybrid approach
  - Celebrities: Pull on read (too many followers for fanout)
  - Regular users: Push to timeline cache
- **Storage**: Cassandra for tweets (high write), Redis for timelines
- **Search**: Elasticsearch for tweet search
- **Trending**: Stream processing (Kafka + Spark) for real-time trends

**Optimization**:
- Fanout limit: If > 1M followers, don't fanout (pull on read instead)
- Cache celebrity tweets separately
- Precompute timelines for active users

### 8. Design a Web Crawler
**Companies**: Google, Microsoft, Amazon
**Key Concepts**: BFS, politeness, deduplication

**Quick Answer**:
- **URL Frontier**: Queue of URLs to crawl (priority queue)
- **Fetcher**: Download pages (respect robots.txt, rate limits)
- **Parser**: Extract links, content
- **Deduplication**: BloomFilter or URL hash set
- **Storage**: Distributed file system for pages
- **Politeness**: Rate limit per domain (1 req/sec)

**Architecture**:
```
URL Frontier (Queue) → Fetcher (Workers) → Parser → Storage
                                ↓
                        Deduplication Filter
                                ↓
                        New URLs → Back to Queue
```

### 9. Design a Notification System
**Companies**: Amazon, Uber, DoorDash
**Key Concepts**: Push notifications, email, SMS

**Quick Answer**:
- **Types**: Email, SMS, Push, In-app
- **Flow**: Event → Notification Service → Provider (SendGrid, Twilio, FCM)
- **Queue**: Kafka/SQS for async processing
- **Preferences**: User settings (email: true, sms: false)
- **Rate Limiting**: Prevent spam
- **Retry**: Dead letter queue for failures
- **Templates**: Parameterized notification templates

**Scale**:
- Worker pool to process notifications
- Priority queue (urgent vs normal)
- Batching for efficiency

### 10. Design YouTube
**Companies**: Google, Amazon, Netflix
**Key Concepts**: Video storage, streaming, CDN

**Quick Answer**:
- **Upload**: Chunked upload → Transcoding (multiple qualities) → CDN
- **Storage**: Object storage (S3) for videos, metadata in DB
- **Streaming**: Adaptive bitrate streaming (HLS/DASH)
- **CDN**: Serve videos from edge locations
- **Recommendations**: ML model, precomputed for users
- **Comments**: Sharded by video_id

**Optimizations**:
- Transcode to multiple formats: 4K, 1080p, 720p, 480p, 360p
- Thumbnail generation
- Subtitle/caption support
- View count: Async updates, eventual consistency

## Senior Level (5-10 Years)

### 11. Design Uber
**Companies**: Uber, Lyft, DoorDash
**Key Concepts**: Geospatial indexing, real-time matching, payments

**Quick Answer**:
- **Location Tracking**: Drivers send GPS every 4 sec → Kafka → Update location
- **Matching**: QuadTree or Geohash to find nearby drivers
- **Ride Request**: Find drivers within radius → Send requests → First to accept
- **Routing**: Google Maps API or in-house routing engine
- **Payments**: Stripe integration, transaction records
- **Surge Pricing**: Supply-demand algorithm

**Geospatial Indexing**:
```
QuadTree: Divide map into quadrants recursively
- Fast lookup of nearby drivers
- Update driver location in tree

Geohash: Encode lat/long into string
- "9q5" represents an area
- Nearby locations have similar prefixes
```

**Scale**:
- Separate services: Matching, Routing, Payments, Notifications
- Event-driven: Kafka for location updates
- Redis for active drivers/riders
- PostgreSQL for trips, payments

### 12. Design Netflix
**Companies**: Netflix, Amazon Prime, Disney+
**Key Concepts**: Video streaming, recommendations, global CDN

**Quick Answer**:
- **Content Delivery**: Multi-tier CDN, edge caching
- **Encoding**: Transcode to multiple bitrates, codecs
- **Adaptive Streaming**: Client selects quality based on bandwidth
- **Recommendations**: Collaborative filtering, precomputed
- **Viewing Progress**: Track playback position
- **Download**: Offline viewing with DRM

**Architecture**:
```
User → CDN Edge → Origin Server
            ↓
    Video Files (S3)

Recommendations: Spark ML jobs → Precompute → Redis cache
```

**Optimizations**:
- Predict popular content, pre-warm CDN
- P2P for large releases (BitTorrent-like)
- Different CDNs for different regions

### 13. Design WhatsApp
**Companies**: Meta, Signal, Telegram
**Key Concepts**: Real-time messaging, end-to-end encryption, presence

**Quick Answer**:
- **Messaging**: WebSocket for bi-directional communication
- **Storage**: Messages in Cassandra (partitioned by chat_id)
- **Delivery**: Store-and-forward (retry until delivered)
- **Encryption**: E2E encryption (Signal Protocol)
- **Media**: Upload to S3, send URL in message
- **Groups**: Fanout message to all members
- **Presence**: "Last seen" tracked in Redis

**Message Flow**:
```
Sender → WebSocket → Server → Store in DB
                              → Send to Receiver (if online)
                              → Push notification (if offline)
```

**Scale**:
- Shard by user_id or chat_id
- Separate clusters per region
- Message retention policy (delete after 30 days)

### 14. Design Zoom
**Companies**: Zoom, Microsoft Teams, Google Meet
**Key Concepts**: WebRTC, video conferencing, real-time

**Quick Answer**:
- **Video**: WebRTC for peer-to-peer (P2P) or server-mediated
- **Architecture**:
  - Small meetings (< 4): P2P
  - Large meetings: SFU (Selective Forwarding Unit)
- **Audio**: Opus codec, prioritize over video
- **Screen Share**: Separate video stream
- **Recording**: Transcode and store in cloud
- **Chat**: Separate WebSocket connection

**Scalability**:
- Distribute meetings across servers
- Regional servers for low latency
- Auto-scale based on active meetings

### 15. Design TikTok
**Companies**: ByteDance, Meta (Reels), YouTube (Shorts)
**Key Concepts**: Video recommendations, infinite scroll, virality

**Quick Answer**:
- **Upload**: Video → CDN → Transcode → Multiple formats
- **Feed Algorithm**: Engagement-based ranking (likes, shares, watch time)
- **Infinite Scroll**: Preload next 3 videos
- **Recommendations**: Collaborative filtering + content-based
- **Hashtags**: Inverted index for search
- **Trending**: Real-time analytics (Kafka + Flink)

**Optimization**:
- First frame preview before full video
- Adaptive bitrate
- Geo-distributed CDN
- Cache trending videos

## Staff/Principal Level (10+ Years)

### 16. Design Google Search
**Companies**: Google, Bing
**Key Concepts**: Crawling, indexing, ranking, distributed search

**Quick Answer**:
- **Crawling**: Distributed crawlers → Petabytes of web pages
- **Indexing**: Inverted index (word → list of documents)
- **Ranking**: PageRank + hundreds of signals
- **Query Processing**: Parse → Index lookup → Rank → Return
- **Caching**: Multi-level cache (query cache, result cache)
- **Distributed**: Sharded by document ID
- **Real-time**: Separate index for recent documents

**Inverted Index**:
```
"hello" → [doc1, doc5, doc9]
"world" → [doc1, doc3, doc5]

Query "hello world" → Intersection [doc1, doc5]
```

**Scale**:
- Billions of pages indexed
- Thousands of queries per second
- Sub-second response time
- Geo-distributed data centers

### 17. Design Google Maps
**Companies**: Google, Apple Maps
**Key Concepts**: Routing, real-time traffic, geospatial

**Quick Answer**:
- **Map Data**: Road network as graph (nodes, edges)
- **Routing**: Dijkstra's or A* algorithm
- **Real-time Traffic**: Aggregate GPS data from users
- **ETA**: Historical + real-time traffic data
- **Storage**: Graph database, tiled map images
- **Search**: Geocoding (address → lat/long), POI search

**Optimizations**:
- Precompute popular routes
- Hierarchical routing (city-level → street-level)
- Cache tiles for map rendering
- Offline maps: Download tiles

### 18. Design Amazon S3
**Companies**: AWS, Azure, GCP
**Key Concepts**: Object storage, durability, replication

**Quick Answer**:
- **Storage**: Distributed file system, replicated 3x
- **Metadata**: Separate metadata service
- **Versioning**: Keep old versions of objects
- **Durability**: 99.999999999% (11 nines)
- **Availability Zones**: Replicate across AZs
- **Access Control**: IAM, bucket policies
- **Large Files**: Multipart upload

**Architecture**:
```
Client → API Gateway → Storage Nodes (replicated)
                    → Metadata Service
```

**Optimizations**:
- Erasure coding for storage efficiency
- Tiered storage (S3 Standard, Infrequent Access, Glacier)
- Lifecycle policies

### 19. Design Distributed Database (like Spanner)
**Companies**: Google, CockroachDB
**Key Concepts**: Distributed transactions, consensus, replication

**Quick Answer**:
- **Sharding**: Partition data across nodes
- **Replication**: Paxos/Raft for consensus
- **Transactions**: Two-phase commit (2PC)
- **Consistency**: Strong consistency via synchronized clocks
- **Global Distribution**: Multi-region replication
- **SQL Interface**: Standard SQL on distributed data

**Key Innovation (Spanner)**:
- TrueTime API (GPS + atomic clocks)
- External consistency (stronger than strong)

### 20. Design Global CDN
**Companies**: Cloudflare, Akamai, Fastly
**Key Concepts**: Edge locations, caching, routing

**Quick Answer**:
- **Edge Servers**: Distributed globally (100+ locations)
- **Routing**: Anycast or GeoDNS to nearest edge
- **Caching**: Multi-tier (edge → regional → origin)
- **Purge**: Invalidate cache on demand
- **SSL/TLS**: Terminate at edge
- **DDoS Protection**: Absorb attack at edge

**Optimizations**:
- Predict popular content, pre-warm cache
- Compression (gzip, Brotli)
- HTTP/2, HTTP/3 (QUIC)

## Additional Important Questions

### 21. Design Dropbox
- File sync, conflict resolution, chunking, deduplication

### 22. Design Ticketmaster
- High traffic spikes, seat selection, inventory management

### 23. Design Facebook News Feed
- Graph database, fanout, ranking algorithm

### 24. Design Airbnb
- Search (Elasticsearch), booking system, payments

### 25. Design Slack
- Real-time messaging, channels, search, file sharing

### 26. Design LinkedIn
- Social graph, job recommendations, messaging

### 27. Design Reddit
- Voting system, subreddits, comment threads

### 28. Design Pinterest
- Image discovery, recommendations, boards

### 29. Design Spotify
- Music streaming, playlists, offline mode

### 30. Design Yelp
- Geospatial search, reviews, ratings

### 31. Design Twitch
- Live streaming, chat, low latency

### 32. Design GitHub
- Git hosting, code review, CI/CD

### 33. Design Stack Overflow
- Q&A, voting, tagging, search

### 34. Design Medium
- Blog platform, reading list, recommendations

### 35. Design Quora
- Q&A, topic following, answer ranking

### 36. Design Booking.com
- Hotel search, inventory, reservations

### 37. Design Food Delivery (DoorDash)
- Restaurant search, order tracking, driver matching

### 38. Design Online Judge (LeetCode)
- Code execution, test cases, sandboxing

### 39. Design Stock Exchange
- Order matching, low latency, fairness

### 40. Design Multiplayer Game Backend
- Real-time sync, matchmaking, leaderboards

### 41. Design Ad Click Aggregator
- Real-time analytics, counting, deduplication

### 42. Design Distributed Message Queue
- Pub/sub, at-least-once delivery, partitioning

### 43. Design Typeahead Suggestion
- Prefix search, trie, caching

### 44. Design Metrics Monitoring
- Time-series data, aggregation, alerting

### 45. Design Distributed Lock
- Consensus, leader election, timeout

### 46. Design Unique ID Generator
- Snowflake algorithm, distributed, time-ordered

### 47. Design Proximity Service
- Geohash, QuadTree, nearby search

### 48. Design Payment System
- Idempotency, retries, reconciliation

### 49. Design Hotel Reservation
- Double booking prevention, inventory management

### 50. Design API Rate Limiter (Advanced)
- Distributed, multiple limits, fair queuing

## Interview Framework

### 1. Requirements (5 min)
- Functional: What features?
- Non-functional: Scale, performance, availability?
- Out of scope: What NOT to include?

### 2. Estimation (5 min)
- Users, Traffic (QPS), Storage, Bandwidth

### 3. API Design (5 min)
- REST endpoints or gRPC methods
- Request/response formats

### 4. High-Level Design (10 min)
- Draw boxes and arrows
- Major components
- Data flow

### 5. Database Schema (5 min)
- Tables, relationships
- Indexes

### 6. Deep Dive (15 min)
- Pick 2-3 components to detail
- Algorithms, data structures
- Trade-offs

### 7. Bottlenecks (5 min)
- Identify weak points
- How to scale?
- Failure scenarios?

## Tips for Success

1. **Clarify First**: Don't assume, ask questions
2. **Think Out Loud**: Communicate your reasoning
3. **Start Simple**: Basic design first, then optimize
4. **Draw Diagrams**: Visual communication is key
5. **Know Your Numbers**: Latency, throughput, storage
6. **Discuss Trade-offs**: Every decision has pros/cons
7. **Be Ready to Pivot**: Interviewer may redirect
8. **Time Management**: Don't get stuck on one part
9. **Practice**: Do mock interviews
10. **Stay Calm**: It's a conversation, not an exam

## Common Mistakes

❌ **Jumping to solution** without requirements
❌ **Overengineering** simple problems
❌ **Ignoring constraints** (scale, budget, time)
❌ **Not considering failures** (what if DB goes down?)
❌ **Forgetting monitoring/logging**
❌ **Poor time management** (spending too long on one section)
❌ **Not communicating** thought process
❌ **Being defensive** when interviewer challenges design

## Resources

- **Books**:
  - "Designing Data-Intensive Applications" by Martin Kleppmann
  - "System Design Interview" by Alex Xu
- **Websites**:
  - system design primer (GitHub)
  - High Scalability blog
- **Practice**:
  - Pramp, Interviewing.io for mock interviews
  - Design systems you use daily

## Final Checklist

Before interview:
- [ ] Reviewed fundamentals (caching, load balancing, databases)
- [ ] Practiced 10+ design questions
- [ ] Can explain trade-offs clearly
- [ ] Know back-of-envelope calculations
- [ ] Prepared questions for interviewer
- [ ] Good night's sleep!

During interview:
- [ ] Asked clarifying questions
- [ ] Did capacity estimation
- [ ] Drew clear diagrams
- [ ] Discussed trade-offs
- [ ] Identified bottlenecks
- [ ] Proposed solutions
- [ ] Stayed within time limits
