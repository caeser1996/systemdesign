# HTTP Basics: A Comprehensive Guide

## Introduction

HTTP (Hypertext Transfer Protocol) is the foundation of data communication on the World Wide Web. Understanding HTTP is essential for any software engineer working with web applications, APIs, or networked systems. This guide provides a comprehensive overview of HTTP fundamentals, suitable for junior engineers preparing for technical interviews.

## Table of Contents

1. [What is HTTP?](#what-is-http)
2. [How HTTP Works](#how-http-works)
3. [HTTP Methods](#http-methods)
4. [HTTP Status Codes](#http-status-codes)
5. [HTTP Headers](#http-headers)
6. [Request and Response Structure](#request-and-response-structure)
7. [HTTP Versions](#http-versions)
8. [HTTPS and Security](#https-and-security)
9. [Real-World Examples](#real-world-examples)
10. [Interview Questions](#interview-questions)

## What is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol for transmitting hypermedia documents, such as HTML. It's the foundation of any data exchange on the Web and follows a client-server model.

### Key Characteristics

1. **Stateless**: Each request is independent; server doesn't retain session information
2. **Text-based**: Human-readable protocol
3. **Request-Response**: Client sends request, server sends response
4. **Application Layer**: Operates at Layer 7 of OSI model
5. **TCP-based**: Typically uses TCP as transport protocol (port 80 for HTTP, 443 for HTTPS)

### HTTP vs HTTPS

```
HTTP (Port 80)                    HTTPS (Port 443)
┌──────────┐                      ┌──────────┐
│  Client  │──Plain Text Data────▶│  Server  │
└──────────┘                      └──────────┘
  Insecure

HTTPS (Port 443)
┌──────────┐                      ┌──────────┐
│  Client  │──Encrypted Data─────▶│  Server  │
└──────────┘  (TLS/SSL)           └──────────┘
  Secure
```

**Key Differences**:
- **Security**: HTTPS encrypts data; HTTP doesn't
- **Port**: HTTP uses 80; HTTPS uses 443
- **Certificates**: HTTPS requires SSL/TLS certificate
- **SEO**: Search engines prefer HTTPS
- **Trust**: Browsers show padlock for HTTPS

## How HTTP Works

### The Request-Response Cycle

```
Step 1: Client initiates request
┌─────────────┐
│   Browser   │
│ (Client)    │
└──────┬──────┘
       │
       │ DNS Lookup: www.example.com → 93.184.216.34
       │
       ▼
Step 2: TCP connection established
┌──────────────────────────────────┐
│  TCP Three-Way Handshake         │
│  1. Client → SYN → Server        │
│  2. Server → SYN-ACK → Client    │
│  3. Client → ACK → Server        │
└──────────────────────────────────┘
       │
       ▼
Step 3: HTTP request sent
┌──────────────────────────────────┐
│ GET /index.html HTTP/1.1         │
│ Host: www.example.com            │
│ User-Agent: Mozilla/5.0          │
│ Accept: text/html                │
└──────────────────────────────────┘
       │
       ▼
Step 4: Server processes request
┌──────────────────────────────────┐
│  - Parse request                  │
│  - Check authentication          │
│  - Execute business logic        │
│  - Query database                │
│  - Generate response             │
└──────────────────────────────────┘
       │
       ▼
Step 5: HTTP response sent
┌──────────────────────────────────┐
│ HTTP/1.1 200 OK                  │
│ Content-Type: text/html          │
│ Content-Length: 1234             │
│                                  │
│ <html>...</html>                 │
└──────────────────────────────────┘
       │
       ▼
Step 6: Connection closed (or kept alive)
```

## HTTP Methods

HTTP methods (also called verbs) indicate the desired action to be performed on a resource.

### Common HTTP Methods

#### 1. GET

**Purpose**: Retrieve data from server

**Characteristics**:
- **Safe**: Doesn't modify server state
- **Idempotent**: Multiple identical requests have same effect
- **Cacheable**: Responses can be cached
- **Parameters**: Sent in URL query string

**Example**:
```
GET /api/users/123 HTTP/1.1
Host: api.example.com
Accept: application/json
```

**Python Example**:
```python
import requests

# Get user by ID
response = requests.get('https://api.example.com/users/123')
user = response.json()
print(user)

# Get with query parameters
response = requests.get(
    'https://api.example.com/users',
    params={'role': 'admin', 'status': 'active'}
)
# URL: https://api.example.com/users?role=admin&status=active
users = response.json()
```

#### 2. POST

**Purpose**: Create new resource or submit data

**Characteristics**:
- **Not Safe**: Modifies server state
- **Not Idempotent**: Multiple requests create multiple resources
- **Not Cacheable** (usually)
- **Parameters**: Sent in request body

**Example**:
```
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Python Example**:
```python
import requests

# Create new user
new_user = {
    'name': 'John Doe',
    'email': 'john@example.com',
    'role': 'user'
}

response = requests.post(
    'https://api.example.com/users',
    json=new_user
)

if response.status_code == 201:
    created_user = response.json()
    print(f"User created with ID: {created_user['id']}")
```

#### 3. PUT

**Purpose**: Update existing resource (complete replacement)

**Characteristics**:
- **Not Safe**: Modifies server state
- **Idempotent**: Multiple identical requests have same effect
- **Not Cacheable**
- **Full Update**: Replaces entire resource

**Example**:
```
PUT /api/users/123 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "id": 123,
  "name": "John Doe Updated",
  "email": "john.updated@example.com",
  "role": "admin"
}
```

**Python Example**:
```python
import requests

# Update entire user resource
updated_user = {
    'id': 123,
    'name': 'John Doe Updated',
    'email': 'john.updated@example.com',
    'role': 'admin'
}

response = requests.put(
    'https://api.example.com/users/123',
    json=updated_user
)

if response.status_code == 200:
    print("User updated successfully")
```

#### 4. PATCH

**Purpose**: Partial update of resource

**Characteristics**:
- **Not Safe**: Modifies server state
- **Not Idempotent** (usually)
- **Not Cacheable**
- **Partial Update**: Only specified fields

**Example**:
```
PATCH /api/users/123 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "email": "new.email@example.com"
}
```

**Python Example**:
```python
import requests

# Update only email field
response = requests.patch(
    'https://api.example.com/users/123',
    json={'email': 'new.email@example.com'}
)

if response.status_code == 200:
    print("Email updated successfully")
```

#### 5. DELETE

**Purpose**: Delete resource

**Characteristics**:
- **Not Safe**: Modifies server state
- **Idempotent**: Deleting same resource multiple times has same effect
- **Not Cacheable**

**Example**:
```
DELETE /api/users/123 HTTP/1.1
Host: api.example.com
```

**Python Example**:
```python
import requests

# Delete user
response = requests.delete('https://api.example.com/users/123')

if response.status_code == 204:
    print("User deleted successfully")
elif response.status_code == 404:
    print("User not found")
```

#### 6. HEAD

**Purpose**: Get headers only (no body)

**Use Case**: Check if resource exists, get metadata

**Example**:
```python
import requests

# Check if resource exists without downloading content
response = requests.head('https://api.example.com/large-file.zip')

if response.status_code == 200:
    content_length = response.headers.get('Content-Length')
    print(f"File size: {content_length} bytes")
```

#### 7. OPTIONS

**Purpose**: Get allowed methods for resource

**Use Case**: CORS preflight requests

**Example**:
```
OPTIONS /api/users HTTP/1.1
Host: api.example.com
```

**Response**:
```
HTTP/1.1 200 OK
Allow: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

### Method Comparison Table

| Method | Safe | Idempotent | Cacheable | Request Body | Response Body |
|--------|------|------------|-----------|--------------|---------------|
| GET    | ✓    | ✓          | ✓         | ✗            | ✓             |
| POST   | ✗    | ✗          | ✗         | ✓            | ✓             |
| PUT    | ✗    | ✓          | ✗         | ✓            | ✓             |
| PATCH  | ✗    | ✗          | ✗         | ✓            | ✓             |
| DELETE | ✗    | ✓          | ✗         | ✗            | ✗             |
| HEAD   | ✓    | ✓          | ✓         | ✗            | ✗             |
| OPTIONS| ✓    | ✓          | ✗         | ✗            | ✓             |

## HTTP Status Codes

Status codes indicate the result of the HTTP request.

### Status Code Categories

```
1xx: Informational  (Request received, continuing process)
2xx: Success        (Request successfully received, understood, accepted)
3xx: Redirection    (Further action needed to complete request)
4xx: Client Error   (Request contains bad syntax or cannot be fulfilled)
5xx: Server Error   (Server failed to fulfill valid request)
```

### Common Status Codes

#### 2xx Success

**200 OK**: Request succeeded
```
GET /api/users/123 → 200 OK
{ "id": 123, "name": "John" }
```

**201 Created**: New resource created
```
POST /api/users → 201 Created
Location: /api/users/124
{ "id": 124, "name": "Jane" }
```

**204 No Content**: Success but no response body
```
DELETE /api/users/123 → 204 No Content
```

#### 3xx Redirection

**301 Moved Permanently**: Resource permanently moved
```
GET /old-page → 301 Moved Permanently
Location: /new-page
```

**302 Found**: Temporary redirect
```
GET /temp → 302 Found
Location: /temporary-location
```

**304 Not Modified**: Resource not modified (use cached version)
```
GET /api/users/123
If-None-Match: "abc123"
→ 304 Not Modified
```

#### 4xx Client Errors

**400 Bad Request**: Invalid request syntax
```python
# Missing required field
POST /api/users
{ "name": "John" }  # Missing email
→ 400 Bad Request
{ "error": "Email is required" }
```

**401 Unauthorized**: Authentication required
```python
GET /api/protected
# No Authorization header
→ 401 Unauthorized
{ "error": "Authentication required" }
```

**403 Forbidden**: Authenticated but not authorized
```python
DELETE /api/admin/users/123
# User is authenticated but not admin
→ 403 Forbidden
{ "error": "Insufficient permissions" }
```

**404 Not Found**: Resource doesn't exist
```python
GET /api/users/99999
→ 404 Not Found
{ "error": "User not found" }
```

**409 Conflict**: Request conflicts with current state
```python
POST /api/users
{ "email": "existing@example.com" }
→ 409 Conflict
{ "error": "Email already exists" }
```

**429 Too Many Requests**: Rate limit exceeded
```python
# After 100 requests in 1 minute
GET /api/users
→ 429 Too Many Requests
{ "error": "Rate limit exceeded", "retry_after": 60 }
```

#### 5xx Server Errors

**500 Internal Server Error**: Generic server error
```python
GET /api/users
# Database connection failed
→ 500 Internal Server Error
{ "error": "An unexpected error occurred" }
```

**502 Bad Gateway**: Invalid response from upstream server
```
Client → Load Balancer → Application Server (failed)
→ 502 Bad Gateway
```

**503 Service Unavailable**: Server temporarily unavailable
```python
GET /api/users
# Server under maintenance
→ 503 Service Unavailable
Retry-After: 3600
{ "error": "Service temporarily unavailable" }
```

**504 Gateway Timeout**: Upstream server timeout
```
Client → API Gateway → Slow Backend (timeout)
→ 504 Gateway Timeout
```

### Status Code Handling Example

```python
import requests
from requests.exceptions import RequestException

def get_user(user_id):
    """Get user with comprehensive error handling"""
    try:
        response = requests.get(
            f'https://api.example.com/users/{user_id}',
            timeout=5
        )

        if response.status_code == 200:
            return response.json()

        elif response.status_code == 404:
            print(f"User {user_id} not found")
            return None

        elif response.status_code == 401:
            print("Authentication required")
            # Redirect to login
            return None

        elif response.status_code == 403:
            print("Access forbidden")
            return None

        elif response.status_code == 429:
            retry_after = response.headers.get('Retry-After', 60)
            print(f"Rate limited. Retry after {retry_after} seconds")
            return None

        elif 500 <= response.status_code < 600:
            print(f"Server error: {response.status_code}")
            # Implement retry logic
            return None

        else:
            print(f"Unexpected status code: {response.status_code}")
            return None

    except RequestException as e:
        print(f"Request failed: {e}")
        return None
```

## HTTP Headers

Headers provide additional information about the request or response.

### Common Request Headers

#### 1. Host
**Purpose**: Specifies the domain name of the server
```
Host: www.example.com
```

#### 2. User-Agent
**Purpose**: Identifies the client application
```
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/91.0
```

#### 3. Accept
**Purpose**: Media types client can process
```
Accept: application/json, text/html
Accept: */*  (Accept anything)
```

#### 4. Authorization
**Purpose**: Authentication credentials
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

#### 5. Content-Type
**Purpose**: Media type of request body
```
Content-Type: application/json
Content-Type: application/x-www-form-urlencoded
Content-Type: multipart/form-data
```

#### 6. Cookie
**Purpose**: Send cookies to server
```
Cookie: session_id=abc123; user_pref=dark_mode
```

#### 7. If-None-Match (Conditional Request)
**Purpose**: Conditional GET for caching
```
If-None-Match: "abc123"
```

### Common Response Headers

#### 1. Content-Type
**Purpose**: Media type of response body
```
Content-Type: application/json; charset=utf-8
```

#### 2. Content-Length
**Purpose**: Size of response body in bytes
```
Content-Length: 1234
```

#### 3. Cache-Control
**Purpose**: Caching directives
```
Cache-Control: public, max-age=3600
Cache-Control: no-cache, no-store, must-revalidate
```

#### 4. Set-Cookie
**Purpose**: Send cookie to client
```
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Strict
```

#### 5. Location
**Purpose**: Redirect URL
```
Location: https://www.example.com/new-page
```

#### 6. ETag
**Purpose**: Resource version identifier
```
ETag: "abc123"
```

#### 7. Access-Control-Allow-Origin (CORS)
**Purpose**: Allow cross-origin requests
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Origin: https://example.com
```

### Headers Example

```python
import requests

# Request with custom headers
headers = {
    'Authorization': 'Bearer your-token-here',
    'Accept': 'application/json',
    'User-Agent': 'MyApp/1.0',
    'X-Custom-Header': 'custom-value'
}

response = requests.get(
    'https://api.example.com/users',
    headers=headers
)

# Access response headers
print("Content-Type:", response.headers.get('Content-Type'))
print("Cache-Control:", response.headers.get('Cache-Control'))
print("All headers:", dict(response.headers))

# Check for specific header
if 'ETag' in response.headers:
    etag = response.headers['ETag']
    print(f"Resource ETag: {etag}")
```

## Request and Response Structure

### HTTP Request Structure

```
┌─────────────────────────────────────────────────┐
│ Request Line                                    │
│ METHOD PATH HTTP-VERSION                        │
├─────────────────────────────────────────────────┤
│ Headers                                         │
│ Host: example.com                               │
│ User-Agent: Mozilla/5.0                         │
│ Content-Type: application/json                  │
├─────────────────────────────────────────────────┤
│ Blank Line                                      │
├─────────────────────────────────────────────────┤
│ Body (optional)                                 │
│ { "name": "John", "email": "john@example.com" } │
└─────────────────────────────────────────────────┘
```

**Example**:
```
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 52

{"name":"John Doe","email":"john@example.com"}
```

### HTTP Response Structure

```
┌─────────────────────────────────────────────────┐
│ Status Line                                     │
│ HTTP-VERSION STATUS-CODE REASON-PHRASE          │
├─────────────────────────────────────────────────┤
│ Headers                                         │
│ Content-Type: application/json                  │
│ Content-Length: 123                             │
│ Cache-Control: no-cache                         │
├─────────────────────────────────────────────────┤
│ Blank Line                                      │
├─────────────────────────────────────────────────┤
│ Body (optional)                                 │
│ { "id": 123, "name": "John Doe" }               │
└─────────────────────────────────────────────────┘
```

**Example**:
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 45
Cache-Control: no-cache

{"id":123,"name":"John Doe","status":"active"}
```

## HTTP Versions

### HTTP/1.0 (1996)

- One request per TCP connection
- No persistent connections
- No host header (single domain per IP)

### HTTP/1.1 (1997)

**Improvements**:
- **Persistent connections**: Reuse TCP connection for multiple requests
- **Pipelining**: Send multiple requests without waiting for responses
- **Host header**: Virtual hosting support
- **Chunked transfer encoding**: Stream responses

```
Connection: keep-alive
```

### HTTP/2 (2015)

**Improvements**:
- **Binary protocol**: More efficient than text
- **Multiplexing**: Multiple requests over single connection
- **Header compression**: Reduce overhead
- **Server push**: Server sends resources proactively

```
Single TCP Connection
┌──────────────────────────┐
│  Request 1 → Response 1  │
│  Request 2 → Response 2  │  (Parallel)
│  Request 3 → Response 3  │
└──────────────────────────┘
```

### HTTP/3 (2020)

**Improvements**:
- **QUIC protocol**: UDP-based (instead of TCP)
- **Faster connection**: No TCP handshake
- **Better mobile**: Handle network changes
- **No head-of-line blocking**

## HTTPS and Security

### How HTTPS Works

```
1. Client Hello
┌────────┐                         ┌────────┐
│ Client │──Supported ciphers─────▶│ Server │
└────────┘                         └────────┘

2. Server Hello
┌────────┐                         ┌────────┐
│ Client │◀──Certificate + Key────│ Server │
└────────┘                         └────────┘

3. Key Exchange
┌────────┐                         ┌────────┐
│ Client │──Encrypted pre-master──▶│ Server │
└────────┘      secret             └────────┘

4. Encrypted Communication
┌────────┐                         ┌────────┐
│ Client │◀───Encrypted data──────▶│ Server │
└────────┘                         └────────┘
```

### Security Headers

```python
# Flask example
from flask import Flask, make_response

app = Flask(__name__)

@app.route('/api/data')
def get_data():
    response = make_response({'data': 'secure'})

    # Security headers
    response.headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
    response.headers['X-Content-Type-Options'] = 'nosniff'
    response.headers['X-Frame-Options'] = 'DENY'
    response.headers['X-XSS-Protection'] = '1; mode=block'
    response.headers['Content-Security-Policy'] = "default-src 'self'"

    return response
```

## Real-World Examples

### Example 1: RESTful API Client

```python
import requests
from typing import Optional, Dict, List

class UserAPI:
    """Complete REST API client example"""

    def __init__(self, base_url: str, api_key: str):
        self.base_url = base_url.rstrip('/')
        self.session = requests.Session()
        self.session.headers.update({
            'Authorization': f'Bearer {api_key}',
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        })

    def _handle_response(self, response):
        """Centralized response handling"""
        if response.status_code == 200:
            return response.json()
        elif response.status_code == 201:
            return response.json()
        elif response.status_code == 204:
            return None
        elif response.status_code == 400:
            raise ValueError(f"Bad request: {response.json()}")
        elif response.status_code == 401:
            raise PermissionError("Unauthorized")
        elif response.status_code == 404:
            return None
        elif response.status_code == 429:
            raise Exception("Rate limit exceeded")
        else:
            response.raise_for_status()

    def get_users(self, page: int = 1, per_page: int = 10) -> List[Dict]:
        """GET /users"""
        response = self.session.get(
            f'{self.base_url}/users',
            params={'page': page, 'per_page': per_page}
        )
        return self._handle_response(response)

    def get_user(self, user_id: int) -> Optional[Dict]:
        """GET /users/:id"""
        response = self.session.get(f'{self.base_url}/users/{user_id}')
        return self._handle_response(response)

    def create_user(self, user_data: Dict) -> Dict:
        """POST /users"""
        response = self.session.post(
            f'{self.base_url}/users',
            json=user_data
        )
        return self._handle_response(response)

    def update_user(self, user_id: int, user_data: Dict) -> Dict:
        """PUT /users/:id"""
        response = self.session.put(
            f'{self.base_url}/users/{user_id}',
            json=user_data
        )
        return self._handle_response(response)

    def patch_user(self, user_id: int, updates: Dict) -> Dict:
        """PATCH /users/:id"""
        response = self.session.patch(
            f'{self.base_url}/users/{user_id}',
            json=updates
        )
        return self._handle_response(response)

    def delete_user(self, user_id: int) -> bool:
        """DELETE /users/:id"""
        response = self.session.delete(f'{self.base_url}/users/{user_id}')
        return response.status_code == 204

# Usage
api = UserAPI('https://api.example.com', 'your-api-key')

# Create user
new_user = api.create_user({
    'name': 'John Doe',
    'email': 'john@example.com'
})

# Get user
user = api.get_user(new_user['id'])

# Update email only
api.patch_user(user['id'], {'email': 'newemail@example.com'})

# Delete user
api.delete_user(user['id'])
```

## Interview Questions

### Basic Questions

**Q1: What is HTTP?**

**Answer**: HTTP (Hypertext Transfer Protocol) is an application-layer protocol for transmitting hypermedia documents. It's stateless, text-based, and follows a request-response model. HTTP operates over TCP and is the foundation of data communication on the web.

**Q2: What's the difference between GET and POST?**

**Answer**:
- **GET**: Retrieves data, parameters in URL, idempotent, cacheable, safe
- **POST**: Creates resources, parameters in body, not idempotent, not cacheable, not safe

**Q3: What does a 404 status code mean?**

**Answer**: 404 Not Found indicates the requested resource doesn't exist on the server. It's a client error (4xx category) meaning the request was valid but the resource is not available.

### Intermediate Questions

**Q4: Explain the difference between PUT and PATCH.**

**Answer**:
- **PUT**: Complete replacement of resource. Send all fields. Idempotent.
- **PATCH**: Partial update. Send only fields to change. Not necessarily idempotent.

Example:
```python
# PUT - must send all fields
PUT /users/123
{"id": 123, "name": "John", "email": "john@example.com", "role": "admin"}

# PATCH - send only changed fields
PATCH /users/123
{"email": "newemail@example.com"}
```

**Q5: What is the purpose of HTTP headers?**

**Answer**: Headers provide metadata about the request or response. They include:
- **Authentication**: Authorization header
- **Content negotiation**: Accept, Content-Type
- **Caching**: Cache-Control, ETag
- **Cookies**: Cookie, Set-Cookie
- **Security**: CORS headers, security policies

**Q6: What's the difference between 401 and 403?**

**Answer**:
- **401 Unauthorized**: Authentication required. User not logged in.
- **403 Forbidden**: User is authenticated but doesn't have permission. Authorization issue.

### Advanced Questions

**Q7: How does HTTP caching work?**

**Answer**:
```
1. Client requests resource
2. Server responds with Cache-Control and ETag headers
3. Client caches response
4. On next request, client sends If-None-Match with ETag
5. If resource unchanged, server responds 304 Not Modified
6. Client uses cached version

Headers:
Cache-Control: public, max-age=3600
ETag: "abc123"
If-None-Match: "abc123"
```

**Q8: Explain CORS and how it works.**

**Answer**: CORS (Cross-Origin Resource Sharing) allows servers to specify which origins can access their resources.

```
1. Browser makes preflight OPTIONS request
2. Server responds with allowed origins, methods, headers
3. If allowed, browser makes actual request
4. Server includes CORS headers in response

Headers:
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: Content-Type, Authorization
```

**Q9: What's the difference between HTTP/1.1 and HTTP/2?**

**Answer**:
- **HTTP/1.1**: Text-based, one request per connection (with keep-alive), head-of-line blocking
- **HTTP/2**: Binary, multiplexing (multiple requests per connection), header compression, server push

## Key Takeaways

1. **HTTP is stateless**: Each request is independent
2. **Use correct methods**: GET for retrieval, POST for creation, PUT/PATCH for updates, DELETE for removal
3. **Status codes matter**: 2xx success, 4xx client error, 5xx server error
4. **Headers provide context**: Authentication, content type, caching
5. **HTTPS is essential**: Always use encryption in production
6. **Idempotency is important**: GET, PUT, DELETE should be idempotent
7. **Cache when possible**: Reduce server load and improve performance

## Practice Exercises

1. Build a REST API with all HTTP methods
2. Implement proper error handling for all status codes
3. Add authentication using Bearer tokens
4. Implement caching with ETags
5. Handle CORS for cross-origin requests
6. Add rate limiting
7. Implement request/response logging

## Next Steps

- Study RESTful API design principles
- Learn about GraphQL as an alternative to REST
- Understand WebSocket for real-time communication
- Explore API authentication (OAuth 2.0, JWT)
- Practice building and consuming APIs

Remember: HTTP is the backbone of web communication. Master it, and you'll understand how the internet works!
