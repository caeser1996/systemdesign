# API Design

## API Design Principles

### 1. Consistency
- Use standard conventions
- Predictable naming
- Uniform error handling
- Consistent response formats

### 2. Simplicity
- Easy to understand
- Intuitive endpoints
- Clear documentation
- Minimal learning curve

### 3. Flexibility
- Support different use cases
- Allow customization
- Future-proof design
- Extensible structure

### 4. Security
- Authentication/Authorization
- Input validation
- Rate limiting
- Encrypted communication (HTTPS)

## REST API Design

### Resource Naming

**Use nouns, not verbs**:
```
✅ GET /users
✅ GET /users/123
✅ POST /users
✅ DELETE /users/123

❌ GET /getUsers
❌ POST /createUser
❌ DELETE /deleteUser
```

**Use plural nouns**:
```
✅ /users
✅ /products
✅ /orders

❌ /user
❌ /product
```

**Hierarchical resources**:
```
/users/123/posts
/users/123/posts/456
/users/123/posts/456/comments
```

### HTTP Methods

| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Retrieve resource | Yes | Yes |
| POST | Create resource | No | No |
| PUT | Update/Replace resource | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Remove resource | Yes | No |

**Examples**:
```http
# Get all users
GET /users

# Get specific user
GET /users/123

# Create new user
POST /users
Content-Type: application/json
{
  "name": "John Doe",
  "email": "john@example.com"
}

# Update user (full replacement)
PUT /users/123
{
  "name": "John Smith",
  "email": "john.smith@example.com"
}

# Partial update
PATCH /users/123
{
  "email": "newemail@example.com"
}

# Delete user
DELETE /users/123
```

### Status Codes

**Success (2xx)**:
- **200 OK**: Request succeeded
- **201 Created**: Resource created successfully
- **202 Accepted**: Request accepted, processing async
- **204 No Content**: Success but no response body

**Client Errors (4xx)**:
- **400 Bad Request**: Invalid request
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Authenticated but not authorized
- **404 Not Found**: Resource doesn't exist
- **409 Conflict**: Conflict with current state
- **422 Unprocessable Entity**: Validation failed
- **429 Too Many Requests**: Rate limit exceeded

**Server Errors (5xx)**:
- **500 Internal Server Error**: Generic server error
- **502 Bad Gateway**: Invalid response from upstream
- **503 Service Unavailable**: Server temporarily unavailable
- **504 Gateway Timeout**: Upstream timeout

### Response Format

**Standard structure**:
```json
{
  "data": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "version": "1.0"
  }
}
```

**Error format**:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": [
      {
        "field": "email",
        "issue": "Must be valid email address"
      }
    ]
  }
}
```

**List responses with pagination**:
```json
{
  "data": [
    {"id": 1, "name": "User 1"},
    {"id": 2, "name": "User 2"}
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 100,
    "total_pages": 5
  },
  "links": {
    "self": "/users?page=1",
    "next": "/users?page=2",
    "last": "/users?page=5"
  }
}
```

### Filtering, Sorting, Pagination

**Filtering**:
```
GET /users?status=active
GET /users?role=admin&status=active
GET /products?category=electronics&price_min=100&price_max=500
```

**Sorting**:
```
GET /users?sort=created_at
GET /users?sort=-created_at  (descending)
GET /users?sort=name,created_at  (multiple fields)
```

**Pagination**:
```
# Offset-based
GET /users?page=2&per_page=20
GET /users?offset=20&limit=20

# Cursor-based (better for large datasets)
GET /users?cursor=abc123&limit=20
```

**Field selection**:
```
GET /users?fields=id,name,email
```

**Search**:
```
GET /users?q=john
GET /products?search=laptop
```

### Versioning

**URL versioning** (most common):
```
https://api.example.com/v1/users
https://api.example.com/v2/users
```

**Header versioning**:
```http
GET /users
Accept: application/vnd.example.v1+json
```

**Query parameter versioning**:
```
GET /users?version=1
```

**Best Practice**: URL versioning for major changes, headers for minor

### Rate Limiting

**Response headers**:
```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1609459200
```

**Rate limit exceeded**:
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 3600

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Try again in 1 hour."
  }
}
```

**Rate limiting strategies**:
```python
# Fixed window
def is_allowed(user_id):
    key = f"rate_limit:{user_id}:{current_hour}"
    count = redis.incr(key)
    if count == 1:
        redis.expire(key, 3600)
    return count <= 1000

# Sliding window
def is_allowed(user_id):
    now = time.time()
    window = 3600  # 1 hour
    key = f"rate_limit:{user_id}"

    # Remove old requests
    redis.zremrangebyscore(key, 0, now - window)

    # Count requests in window
    count = redis.zcard(key)

    if count < 1000:
        redis.zadd(key, {str(uuid.uuid4()): now})
        redis.expire(key, window)
        return True

    return False
```

## GraphQL API Design

### Schema Definition

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  comments: [Comment!]!
}

type Query {
  user(id: ID!): User
  users(limit: Int, offset: Int): [User!]!
  post(id: ID!): Post
}

type Mutation {
  createUser(name: String!, email: String!): User!
  updateUser(id: ID!, name: String, email: String): User!
  deleteUser(id: ID!): Boolean!
}
```

### Query Examples

**Fetch specific fields**:
```graphql
query {
  user(id: "123") {
    name
    email
  }
}
```

**Nested queries**:
```graphql
query {
  user(id: "123") {
    name
    posts {
      title
      comments {
        text
        author {
          name
        }
      }
    }
  }
}
```

**Mutations**:
```graphql
mutation {
  createUser(name: "John Doe", email: "john@example.com") {
    id
    name
    email
  }
}
```

### GraphQL vs REST

| Feature | REST | GraphQL |
|---------|------|---------|
| Data fetching | Multiple endpoints | Single endpoint |
| Over-fetching | Common | Avoided |
| Under-fetching | Common (N+1) | Avoided |
| Versioning | URL versions | Schema evolution |
| Caching | HTTP caching | Complex |
| Learning curve | Lower | Higher |

**When to use GraphQL**:
- Complex data relationships
- Multiple client types (web, mobile)
- Need to minimize API requests
- Rapid frontend development

**When to use REST**:
- Simple CRUD operations
- Need HTTP caching
- Simpler infrastructure
- Stateless operations

## gRPC API Design

### Protocol Buffer Definition

```protobuf
syntax = "proto3";

package user;

service UserService {
  rpc GetUser (UserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (ListUsersResponse);
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc UpdateUser (UpdateUserRequest) returns (User);
  rpc DeleteUser (DeleteUserRequest) returns (DeleteUserResponse);
}

message User {
  string id = 1;
  string name = 2;
  string email = 3;
  int64 created_at = 4;
}

message UserRequest {
  string id = 1;
}

message ListUsersRequest {
  int32 page = 1;
  int32 per_page = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  int32 total = 2;
}
```

### gRPC vs REST

| Feature | REST | gRPC |
|---------|------|------|
| Protocol | HTTP/1.1 | HTTP/2 |
| Data format | JSON | Protocol Buffers |
| Performance | Slower | Faster |
| Streaming | No (SSE hack) | Yes (bidirectional) |
| Browser support | Native | Limited |
| Human-readable | Yes | No |

**When to use gRPC**:
- Microservices communication
- Real-time streaming
- Performance critical
- Polyglot environments

## API Security

### Authentication

**1. API Keys**:
```http
GET /users
Authorization: Bearer sk_live_abc123xyz
```

**Pros**: Simple
**Cons**: Not for user authentication, no expiration

**2. JWT (JSON Web Tokens)**:
```http
GET /users
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

**JWT Structure**:
```json
{
  "header": {"alg": "HS256", "typ": "JWT"},
  "payload": {
    "user_id": 123,
    "email": "john@example.com",
    "exp": 1609459200
  },
  "signature": "..."
}
```

**Pros**: Stateless, contains user info
**Cons**: Cannot revoke (until expiration), size

**3. OAuth 2.0**:
```http
# Authorization Code Flow
1. Redirect to authorization server
2. User grants permission
3. Receive authorization code
4. Exchange code for access token
5. Use access token for API calls
```

**4. API Key + Secret**:
```python
# HMAC signature
import hmac
import hashlib

def sign_request(secret, method, path, timestamp):
    message = f"{method}{path}{timestamp}"
    signature = hmac.new(
        secret.encode(),
        message.encode(),
        hashlib.sha256
    ).hexdigest()
    return signature

# Request
headers = {
    "X-API-Key": "public_key",
    "X-Timestamp": "1609459200",
    "X-Signature": sign_request(secret, "GET", "/users", "1609459200")
}
```

### Input Validation

```python
from pydantic import BaseModel, EmailStr, validator

class CreateUserRequest(BaseModel):
    name: str
    email: EmailStr
    age: int

    @validator('name')
    def name_length(cls, v):
        if len(v) < 2:
            raise ValueError('Name too short')
        return v

    @validator('age')
    def age_range(cls, v):
        if v < 18 or v > 120:
            raise ValueError('Invalid age')
        return v
```

### CORS (Cross-Origin Resource Sharing)

```http
# Preflight request
OPTIONS /users
Origin: https://example.com

# Response
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

## API Documentation

### OpenAPI (Swagger)

```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0

paths:
  /users:
    get:
      summary: List users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        email:
          type: string
```

**Tools**: Swagger UI, ReDoc, Postman

## Best Practices

### 1. Use HTTPS
Always encrypt API traffic.

### 2. Version Your API
Plan for changes from the start.

### 3. Use Standard HTTP Methods
GET for reads, POST for creates, etc.

### 4. Return Appropriate Status Codes
Don't return 200 for everything.

### 5. Implement Rate Limiting
Protect against abuse.

### 6. Paginate Large Responses
Don't return 10,000 items at once.

### 7. Provide Filtering and Sorting
Let clients customize queries.

### 8. Use Caching Headers
```http
Cache-Control: max-age=3600
ETag: "abc123"
```

### 9. Handle Errors Gracefully
```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User with ID 123 not found"
  }
}
```

### 10. Document Everything
- Endpoint descriptions
- Request/response examples
- Authentication requirements
- Rate limits
- Error codes

### 11. Use Idempotency Keys
For create operations that shouldn't duplicate:
```http
POST /orders
Idempotency-Key: uuid-abc-123
```

### 12. Implement Webhooks
For event notifications:
```json
POST https://client.example.com/webhook
{
  "event": "user.created",
  "data": {
    "id": 123,
    "name": "John Doe"
  }
}
```

## API Gateway Pattern

### Responsibilities

**1. Routing**:
```
/api/v1/users/* → User Service
/api/v1/products/* → Product Service
/api/v1/orders/* → Order Service
```

**2. Authentication**:
```
Validate JWT → Add user context → Forward to service
```

**3. Rate Limiting**:
```
Check rate limit → Allow or deny → Forward
```

**4. Request/Response Transformation**:
```
External format → Internal format
Internal format → External format
```

**5. Aggregation**:
```
Client request → Call multiple services → Combine responses
```

**6. Caching**:
```
Check cache → Return if hit → Call service if miss
```

**Example: Kong Configuration**:
```yaml
services:
  - name: user-service
    url: http://user-service:8080
    routes:
      - name: user-route
        paths:
          - /api/v1/users
    plugins:
      - name: rate-limiting
        config:
          minute: 100
      - name: jwt
```

## Real-World Example: Twitter API

```http
# Get tweets
GET https://api.twitter.com/2/tweets/search/recent?query=systemdesign

# Create tweet
POST https://api.twitter.com/2/tweets
{
  "text": "Learning system design!"
}

# Get user
GET https://api.twitter.com/2/users/by/username/twitter

# Rate limit headers
HTTP/1.1 200 OK
X-Rate-Limit-Limit: 15
X-Rate-Limit-Remaining: 14
X-Rate-Limit-Reset: 1609459200
```

**Key features**:
- REST API
- OAuth 2.0
- Rate limiting per endpoint
- Pagination (cursor-based)
- Webhooks for real-time events
- Comprehensive documentation
