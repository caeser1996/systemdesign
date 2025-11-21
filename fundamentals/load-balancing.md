# Load Balancing

## What is Load Balancing?

Load balancing is the process of distributing network traffic across multiple servers to ensure no single server bears too much load, improving:
- **Performance**: Faster response times
- **Availability**: No single point of failure
- **Scalability**: Easy to add/remove servers

## Load Balancer Types

### Layer 4 (Transport Layer)
Routes based on IP and TCP/UDP port.

**Characteristics**:
- Faster (simple routing decisions)
- No packet inspection
- Cannot route based on content
- Lower latency

**Use Cases**:
- High-performance requirements
- Simple routing needs
- TCP/UDP load balancing

### Layer 7 (Application Layer)
Routes based on application data (HTTP headers, URLs, cookies).

**Characteristics**:
- Content-based routing
- SSL termination
- URL/path-based routing
- Header manipulation
- Higher latency than L4

**Use Cases**:
- Microservices routing
- A/B testing
- API versioning
- Content-based routing

## Load Balancing Algorithms

### 1. Round Robin
Distributes requests sequentially across servers.

```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (cycle repeats)
```

**Pros**:
- Simple to implement
- Equal distribution
- No server tracking needed

**Cons**:
- Doesn't consider server load
- All servers must have equal capacity
- Long-running requests can cause imbalance

**When to Use**:
- Servers have equal capacity
- Requests have similar processing time
- Stateless applications

### 2. Weighted Round Robin
Assigns weights based on server capacity.

```
Server 1 (weight 3): Gets 3 requests
Server 2 (weight 2): Gets 2 requests
Server 3 (weight 1): Gets 1 request
```

**Pros**:
- Accounts for different server capacities
- Better resource utilization

**Cons**:
- Still doesn't consider current load
- Requires manual weight configuration

**When to Use**:
- Heterogeneous server capacities
- Known server performance differences

### 3. Least Connections
Routes to server with fewest active connections.

```python
def select_server(servers):
    return min(servers, key=lambda s: s.active_connections)
```

**Pros**:
- Considers current server load
- Better for long-lived connections
- Adapts to changing conditions

**Cons**:
- More complex tracking
- Slightly higher overhead

**When to Use**:
- Varying request processing times
- Long-lived connections (WebSocket, streaming)
- Database connection pooling

### 4. Least Response Time
Routes to server with lowest average response time.

**Pros**:
- Performance-aware routing
- Automatically adapts to slow servers

**Cons**:
- Requires response time tracking
- More complex implementation

**When to Use**:
- Performance-critical applications
- Servers in different locations
- Variable network conditions

### 5. IP Hash
Routes based on client IP address hash.

```python
def select_server(client_ip, servers):
    hash_value = hash(client_ip)
    return servers[hash_value % len(servers)]
```

**Pros**:
- Session persistence (same client → same server)
- No session storage needed
- Cache locality

**Cons**:
- Uneven distribution possible
- Server changes affect routing
- Not suitable for proxy/NAT scenarios

**When to Use**:
- Session affinity required
- Cache warming benefits
- Stateful applications (not recommended)

### 6. Consistent Hashing
Minimizes redistribution when servers are added/removed.

**How it Works**:
1. Hash servers and requests onto a ring
2. Route request to next server clockwise
3. Adding/removing servers affects only neighbors

**Pros**:
- Minimal disruption when scaling
- Better for distributed caches
- Even distribution

**Cons**:
- More complex to implement
- Requires virtual nodes for balance

**When to Use**:
- Distributed caching systems
- Frequently changing server pool
- Sharded databases

## Advanced Load Balancing Techniques

### 1. Health Checks

**Active Health Checks**:
```yaml
Health Check Configuration:
  Interval: 30 seconds
  Timeout: 5 seconds
  Unhealthy Threshold: 3 consecutive failures
  Healthy Threshold: 2 consecutive successes

Endpoint: /health
Expected Response: 200 OK
```

**Passive Health Checks**:
- Monitor actual traffic
- Mark server unhealthy after X failed requests
- Less intrusive than active checks

**Implementation**:
```python
class HealthChecker:
    def check_server(self, server):
        try:
            response = requests.get(f"{server}/health", timeout=5)
            return response.status_code == 200
        except:
            return False

    def update_pool(self, servers):
        healthy_servers = []
        for server in servers:
            if self.check_server(server):
                healthy_servers.append(server)
        return healthy_servers
```

### 2. Session Persistence (Sticky Sessions)

**Cookie-Based**:
```
Client Request → LB inserts cookie → Server
Client Request 2 → LB reads cookie → Same Server
```

**Pros**:
- Simple to implement
- Works with stateful apps

**Cons**:
- Reduces load balancing effectiveness
- Server failure loses sessions
- Not truly scalable

**Better Alternative**:
Use centralized session store (Redis).

### 3. SSL/TLS Termination

**Benefits**:
- Offload CPU-intensive SSL from backend
- Centralized certificate management
- Enable content-based routing

**Architecture**:
```
Client (HTTPS) → Load Balancer (SSL termination) → Servers (HTTP)
```

**Considerations**:
- Internal network must be secure
- Compliance requirements may require end-to-end encryption
- Use SSL between LB and servers in untrusted networks

### 4. Connection Draining

Gracefully remove servers from pool.

**Process**:
1. Mark server as "draining"
2. Stop sending new connections
3. Wait for existing connections to complete
4. Remove server after timeout or all connections done

**Configuration**:
```yaml
Connection Draining:
  Enabled: true
  Timeout: 300 seconds
  Force Close: false
```

## Load Balancer Deployment

### 1. Hardware Load Balancers
**Examples**: F5, Citrix NetScaler, A10 Networks

**Pros**:
- High performance
- Advanced features
- Dedicated support

**Cons**:
- Expensive
- Vendor lock-in
- Limited flexibility

### 2. Software Load Balancers
**Examples**: Nginx, HAProxy, Apache

**Pros**:
- Cost-effective
- Flexible configuration
- Easy to scale

**Cons**:
- Requires server resources
- Manual management

### 3. Cloud Load Balancers
**Examples**: AWS ELB/ALB, GCP Load Balancer, Azure Load Balancer

**Pros**:
- Fully managed
- Auto-scaling
- High availability
- Pay-as-you-go

**Cons**:
- Cloud vendor lock-in
- Less control
- Cost can scale

## High Availability Patterns

### 1. Active-Passive
- One load balancer active
- Backup in standby mode
- Failover on failure

**Pros**:
- Simple failover
- No split-brain issues

**Cons**:
- Wasted resources in passive mode
- Failover time required

### 2. Active-Active
- Multiple load balancers active
- DNS or anycast routing
- All handle traffic

**Pros**:
- Better resource utilization
- No failover delay
- Higher capacity

**Cons**:
- More complex setup
- Potential split-brain
- Requires coordination

## Load Balancing Layers

### 1. DNS Load Balancing
Route via DNS responses.

```
DNS Query for api.example.com
Returns: 1.2.3.4, 1.2.3.5, 1.2.3.6
```

**Pros**:
- Geographic distribution
- Simple implementation
- No single point of failure

**Cons**:
- DNS caching issues
- Slow failover (TTL dependent)
- Unaware of server health

### 2. Global Server Load Balancing (GSLB)
Route users to nearest data center.

**Factors**:
- Geographic location
- Data center health
- Server capacity
- Network latency

### 3. Internal Load Balancing
Between microservices.

**Service Mesh** (e.g., Istio, Linkerd):
- Client-side load balancing
- Service discovery
- Circuit breaking
- Retry logic

## Real-World Configurations

### Nginx Configuration

```nginx
upstream backend {
    least_conn;  # Least connections algorithm

    server backend1.example.com:8080 weight=3 max_fails=3 fail_timeout=30s;
    server backend2.example.com:8080 weight=2;
    server backend3.example.com:8080 backup;  # Only used if others fail

    keepalive 32;  # Connection pooling
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Health check
        proxy_next_upstream error timeout http_500 http_502 http_503;
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
    }
}
```

### HAProxy Configuration

```haproxy
global
    maxconn 4096

defaults
    mode http
    timeout connect 5s
    timeout client 50s
    timeout server 50s

frontend http_front
    bind *:80
    default_backend http_back

backend http_back
    balance leastconn
    option httpchk GET /health
    http-check expect status 200

    server server1 192.168.1.1:8080 check inter 2s fall 3 rise 2
    server server2 192.168.1.2:8080 check inter 2s fall 3 rise 2
    server server3 192.168.1.3:8080 check inter 2s fall 3 rise 2 backup
```

## Monitoring and Metrics

**Key Metrics**:
- **Request Rate**: Requests per second
- **Error Rate**: Failed requests percentage
- **Response Time**: P50, P95, P99 latency
- **Active Connections**: Current connections
- **Backend Health**: Number of healthy servers
- **Traffic Distribution**: Requests per backend

**Alerting**:
- Backend servers down
- High error rate (> 1%)
- High latency (P95 > threshold)
- Uneven distribution

## Best Practices

1. **Use Health Checks**: Remove unhealthy servers automatically
2. **Enable Connection Pooling**: Reduce overhead
3. **Set Appropriate Timeouts**: Prevent hanging connections
4. **Monitor Actively**: Track metrics and set alerts
5. **Test Failover**: Regularly verify failover works
6. **Use Multiple Layers**: Combine DNS, L4, and L7
7. **Implement Gradual Rollouts**: Use weighted routing
8. **Plan for Peak Load**: Size for 2-3x normal traffic
9. **Document Configuration**: Keep runbooks updated
10. **Use Managed Services**: When possible (less operational overhead)

## Common Pitfalls

1. **Session Stickiness Overuse**: Use stateless design instead
2. **No Health Checks**: Dead servers receive traffic
3. **Single Load Balancer**: Becomes single point of failure
4. **Wrong Algorithm**: Round robin with varying request times
5. **No Connection Limits**: Server overload possible
6. **Insufficient Monitoring**: Issues detected too late
7. **No Graceful Shutdown**: Connections abruptly terminated
