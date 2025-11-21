# Common System Design Interview Mistakes

## Critical Mistakes That Cost You the Job

### 1. Not Asking Clarifying Questions

❌ **Mistake**: Immediately jumping into design without understanding requirements.

**Example**:
```
Interviewer: "Design Twitter"
Candidate: *Immediately draws architecture diagram*
```

✅ **Correct Approach**:
```
Interviewer: "Design Twitter"
Candidate: "Let me clarify a few things first:
- Should we support tweeting, timeline, and following?
- What about direct messages?
- What's the expected scale - how many users?
- Any specific features to prioritize?
- Should I focus more on the feed algorithm or the infrastructure?"
```

**Why it matters**: Shows you gather requirements before coding in real work.

### 2. Not Defining Scope

❌ **Mistake**: Trying to design every possible feature.

**Example**:
```
*Tries to include: tweets, DMs, notifications, trending, ads, analytics, video,
live streaming, spaces, communities, payments, etc. in 45 minutes*
```

✅ **Correct Approach**:
```
"For this interview, I'll focus on:
1. Posting tweets
2. Following users
3. Timeline generation

Out of scope:
- Direct messages
- Video streaming
- Advertisements
- Analytics dashboard

Does this sound good?"
```

**Why it matters**: Shows you can prioritize and manage scope.

### 3. Not Doing Back-of-Envelope Calculations

❌ **Mistake**: Skipping capacity estimation or using vague terms.

**Bad**:
```
"We'll need a lot of storage"
"Traffic will be high"
"We need multiple servers"
```

✅ **Correct Approach**:
```
"Let me calculate:
- 300M DAU × 2 tweets/day = 600M tweets/day
- That's 600M / 86,400 = ~7,000 tweets/sec
- At 200 bytes each, that's 1.4 MB/sec write throughput
- Storage for 5 years: 600M × 365 × 5 × 200 bytes = 219 TB"
```

**Why it matters**: Demonstrates quantitative thinking and ability to estimate scale.

### 4. Over-Engineering Simple Problems

❌ **Mistake**: Using complex technologies for simple use cases.

**Example (URL Shortener)**:
```
"We'll use Kubernetes with 20 microservices, Kafka for event streaming,
Cassandra for storage, Elasticsearch for search, Redis for caching,
machine learning for fraud detection..."
```

✅ **Correct Approach**:
```
"For a URL shortener, we can start simple:
- PostgreSQL for storage (handles millions of QPS with proper indexing)
- Redis for caching popular URLs
- Load balancer + multiple app servers for availability
- We can add complexity later if needed"
```

**Why it matters**: Shows you start simple and add complexity only when needed.

### 5. Not Discussing Trade-offs

❌ **Mistake**: Presenting one solution without considering alternatives.

**Example**:
```
"We'll use NoSQL because it scales better."
*Doesn't explain why or discuss SQL alternatives*
```

✅ **Correct Approach**:
```
"For database choice, we have a few options:

Option 1: PostgreSQL (SQL)
- Pros: ACID transactions, complex queries, proven
- Cons: Harder to scale horizontally

Option 2: Cassandra (NoSQL)
- Pros: Excellent write throughput, horizontal scaling
- Cons: Limited query flexibility, eventual consistency

For Twitter, I'd choose Cassandra because:
- Write-heavy workload (millions of tweets/sec)
- Eventual consistency is acceptable for tweets
- Need to scale horizontally

However, for user accounts, I'd use PostgreSQL because we need ACID guarantees."
```

**Why it matters**: Shows deep understanding and ability to make informed decisions.

### 6. Ignoring Single Points of Failure

❌ **Mistake**: Design has SPOFs without acknowledgment.

**Example**:
```
Client → Load Balancer → Single Database
```

**Issues**:
- What if database goes down?
- What if load balancer fails?

✅ **Correct Approach**:
```
"Let me identify potential SPOFs:

1. Load Balancer - SPOF
   Solution: Active-passive LB pair

2. Database - SPOF
   Solution: Master-slave replication

3. App Servers - Not SPOF (multiple instances)
   ✓ Good

4. Cache - Could be SPOF
   Solution: Redis Sentinel or Cluster mode
```

**Why it matters**: Production systems need high availability.

### 7. Not Considering Failures

❌ **Mistake**: Designing happy path only.

**Missing considerations**:
- What if network partitions?
- What if database is slow?
- What if third-party API is down?
- What if disk is full?

✅ **Correct Approach**:
```
"Let's discuss failure scenarios:

1. Database failure:
   - Failover to replica
   - Return cached data if possible
   - Graceful degradation

2. Network partition:
   - Use circuit breaker pattern
   - Return stale data from cache
   - Queue writes for retry

3. Third-party API timeout:
   - Set aggressive timeouts (5 sec)
   - Fallback to default values
   - Async retry with exponential backoff"
```

**Why it matters**: Real systems fail constantly.

### 8. Designing in Silence

❌ **Mistake**: Long periods of silence while thinking.

**Example**:
```
Candidate: *Silently draws diagram for 10 minutes*
Interviewer: *Doesn't know what you're thinking*
```

✅ **Correct Approach**:
```
"I'm thinking about the database schema...
Let me create a users table with id, username, and email.
For tweets, I'll need id, user_id, content, and timestamp.
I'm using user_id as a foreign key to link them..."
```

**Why it matters**: Interviews assess communication skills too.

### 9. Getting Stuck on Details Too Early

❌ **Mistake**: Spending 20 minutes on implementation details.

**Example**:
```
*Spends 15 minutes discussing specific hash function for sharding*
*Runs out of time for high-level design*
```

✅ **Correct Approach**:
```
"For sharding, I'll use consistent hashing to distribute data.
The details of the hash function can be MD5 or SHA, but the key point
is distributing load evenly. Let me move on to the caching layer..."
```

**Why it matters**: 45 minutes isn't enough for deep implementation details.

### 10. Not Scaling the Design

❌ **Mistake**: Design works for 1000 users but fails at 1M users.

**Example**:
```
Single server for everything:
- Web server
- Database
- Cache
- File storage

*Never discusses how to scale beyond single machine*
```

✅ **Correct Approach**:
```
"Initial design for 1K users:
- Single server running app + database

Scaling to 100K users:
- Separate database server
- Add Redis for caching
- Multiple app servers with load balancer

Scaling to 10M users:
- Database read replicas
- Sharding by user_id
- CDN for static assets
- Regional data centers"
```

**Why it matters**: System design is about building scalable systems.

### 11. Forgetting About Monitoring

❌ **Mistake**: No mention of observability.

✅ **Correct Approach**:
```
"We'll need monitoring for:
- Application: Request rate, latency (P50, P95, P99), error rate
- Database: Query time, connection pool, replication lag
- Cache: Hit rate, eviction rate, memory usage
- Alerts: Error rate > 1%, Latency P95 > 100ms, Cache hit rate < 70%"
```

**Why it matters**: Can't operate systems you can't observe.

### 12. Not Justifying Technology Choices

❌ **Mistake**: Naming technologies without reasoning.

**Bad**:
```
"We'll use Kafka."
*Interviewer: "Why Kafka?"*
"Because it's good for events."
```

✅ **Correct Approach**:
```
"For the message queue, I'll use Kafka because:
1. High throughput (millions of messages/sec)
2. Message persistence (can replay)
3. Multiple consumers can read same messages
4. Widely adopted with good tooling

Alternatives considered:
- RabbitMQ: Good but lower throughput
- SQS: Managed but vendor lock-in and higher latency"
```

**Why it matters**: Shows you make informed technology decisions.

### 13. Poor Time Management

❌ **Mistake**: Spending too long on one section.

**Example**:
```
- Requirements: 15 minutes (too long!)
- High-level design: 5 minutes (too short!)
- Deep dive: Not reached
```

✅ **Correct Approach**:
```
- Requirements: 5 minutes
- Estimation: 3 minutes
- High-level design: 12 minutes
- Deep dive: 20 minutes
- Bottlenecks: 5 minutes

Set a mental timer and move on if taking too long.
```

**Why it matters**: Interview has time constraints.

### 14. Being Defensive or Argumentative

❌ **Mistake**: Arguing when interviewer challenges your design.

**Example**:
```
Interviewer: "What if we use PostgreSQL instead of MongoDB?"
Candidate: "No, MongoDB is definitely better. PostgreSQL won't scale."
```

✅ **Correct Approach**:
```
Interviewer: "What if we use PostgreSQL instead of MongoDB?"
Candidate: "That's a good point. PostgreSQL has improved significantly:
- JSONB support for flexible schema
- Better transaction support
- More familiar to most teams

The trade-off is:
- PostgreSQL: Better transactions, more mature
- MongoDB: Better horizontal scaling, flexible schema

Given our need for ACID guarantees, PostgreSQL might actually be a better choice.
Good catch!"
```

**Why it matters**: Shows collaboration and openness to feedback.

### 15. Not Drawing Diagrams

❌ **Mistake**: Verbal description only.

**Example**:
```
"So the client calls the API, which goes through a load balancer,
then to the app server, which queries the cache, and if there's a miss,
it queries the database, then returns to the client..."
```

Hard to follow!

✅ **Correct Approach**:
```
*Draws clear diagram with boxes and arrows*

┌────────┐
│ Client │
└───┬────┘
    │
┌───▼──────────┐
│Load Balancer │
└───┬──────────┘
    │
┌───▼────┐
│App Srv │
└─┬───┬──┘
  │   │
┌─▼─┐ ┌▼─────┐
│Cache│ │ DB │
└─────┘ └─────┘
```

**Why it matters**: Visual communication is clearer.

### 16. Not Handling Edge Cases

❌ **Mistake**: Ignoring edge cases and error scenarios.

**Missed cases**:
- What if same URL is shortened twice?
- What if user provides malicious URL?
- What if short code collides?
- What about URL with special characters?
- What if user deletes an active URL?

✅ **Correct Approach**:
```
"Let me think about edge cases:

1. Duplicate URLs:
   - Check if URL exists, return existing short code

2. Malicious URLs:
   - Integrate with Google Safe Browsing API
   - Block if flagged

3. Collision (rare with Base62):
   - Retry with new ID

4. Special characters:
   - URL encode before storage

5. Deleted URLs:
   - Soft delete (mark as deleted, return 410 Gone)"
```

**Why it matters**: Production systems handle edge cases.

### 17. Not Considering Security

❌ **Mistake**: No mention of authentication, authorization, or security.

✅ **Correct Approach**:
```
"Security considerations:

1. Authentication:
   - JWT tokens for API access
   - Expire after 1 hour

2. Authorization:
   - Users can only delete their own URLs
   - Admin role for moderation

3. Rate Limiting:
   - 100 requests per hour per IP
   - Prevent abuse and DDoS

4. Input Validation:
   - Validate URL format
   - Max URL length: 2000 chars
   - Sanitize inputs to prevent XSS

5. HTTPS:
   - Encrypt data in transit
   - SSL/TLS termination at load balancer"
```

**Why it matters**: Security is critical.

### 18. Using Buzzwords Without Understanding

❌ **Mistake**: Name-dropping technologies you don't understand.

**Example**:
```
"We'll use blockchain for immutability and machine learning for optimization
and quantum computing for speed..."
```

✅ **Correct Approach**:
```
Only mention technologies you can explain if asked:
- "We'll use Redis because..." *Can explain how Redis works*
- "Sharding will help because..." *Can explain sharding strategies*
```

**Why it matters**: Interviewer will probe deeper if you mention something.

### 19. Not Iterating on the Design

❌ **Mistake**: First design is final design.

✅ **Correct Approach**:
```
"Let me start with a basic design...
[Draws v1]

Now, if we need to handle 10x more traffic:
[Iterates to v2 with caching]

And for global users:
[Iterates to v3 with CDN and regional DCs]"
```

**Why it matters**: Shows iterative problem-solving.

### 20. Giving Up Too Easily

❌ **Mistake**: "I don't know" without trying.

**Example**:
```
Interviewer: "How would you handle concurrency?"
Candidate: "I'm not sure. I haven't dealt with that."
```

✅ **Correct Approach**:
```
Interviewer: "How would you handle concurrency?"
Candidate: "I haven't implemented this before, but here's my thinking:
- Database transactions with optimistic locking
- Or use distributed locks with Redis
- Or queue writes to serialize them
Which approach would you like me to explore?"
```

**Why it matters**: Shows problem-solving ability.

## Red Flags in Interview

**Interviewer sees these as negative signals**:
- Silence for long periods
- Not asking questions
- Ignoring feedback
- Overconfidence ("This is definitely the only way")
- Underconfidence ("I don't know anything")
- Vague hand-waving
- No trade-off discussions
- Can't explain own design choices

## Good Signals

**Interviewer sees these as positive**:
- Asks clarifying questions
- States assumptions
- Thinks out loud
- Draws diagrams
- Discusses trade-offs
- Considers failures
- Mentions monitoring
- Open to feedback
- Manages time well
- Shows depth in some areas

## Before Interview Checklist

- [ ] Reviewed common system designs (URL shortener, Twitter, etc.)
- [ ] Practiced drawing diagrams
- [ ] Memorized latency numbers
- [ ] Can do back-of-envelope calculations
- [ ] Know when to use SQL vs NoSQL
- [ ] Understand caching strategies
- [ ] Familiar with load balancing
- [ ] Can explain CAP theorem
- [ ] Know common design patterns
- [ ] Prepared questions for interviewer

## During Interview Checklist

- [ ] Asked clarifying questions (5 min)
- [ ] Defined scope explicitly
- [ ] Did capacity estimation
- [ ] Drew high-level diagram
- [ ] Explained trade-offs
- [ ] Discussed failure scenarios
- [ ] Mentioned monitoring
- [ ] Identified bottlenecks
- [ ] Suggested optimizations
- [ ] Stayed within time limits

## Summary

**Top 5 Mistakes**:
1. Not asking questions
2. Skipping capacity estimation
3. Not discussing trade-offs
4. Ignoring failures
5. Poor time management

**Top 5 Good Practices**:
1. Clarify requirements first
2. Think out loud
3. Draw diagrams
4. Discuss alternatives
5. Iterate on design

**Remember**: It's not about the "perfect" solution. It's about your thought process, communication, and problem-solving approach.

Good luck! 🚀
