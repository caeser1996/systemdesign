# Basic System Design Components

## Introduction

System design is the process of defining the architecture, components, modules, interfaces, and data for a system to satisfy specified requirements. For junior engineers, understanding the fundamental building blocks is crucial before diving into complex distributed systems. This guide covers the essential components that form the foundation of any software system.

## Table of Contents

1. [Clients](#clients)
2. [Servers](#servers)
3. [Databases](#databases)
4. [Basic Architecture Patterns](#basic-architecture-patterns)
5. [Communication Protocols](#communication-protocols)
6. [Load Balancers](#load-balancers)
7. [Interview Tips](#interview-tips)

## Clients

### What is a Client?

A client is any device or application that requests services or resources from a server. Clients initiate communication in a client-server architecture.

### Types of Clients

#### 1. Web Browsers
- **Examples**: Chrome, Firefox, Safari, Edge
- **Characteristics**: Render HTML, execute JavaScript, manage cookies
- **Use Case**: Accessing websites, web applications

```
User → Browser (Client) → Makes HTTP Request → Server
```

#### 2. Mobile Applications
- **Examples**: iOS apps, Android apps
- **Characteristics**: Native code, direct API calls, offline capabilities
- **Use Case**: Mobile-first applications, games, utilities

#### 3. Desktop Applications
- **Examples**: Slack, VS Code, Spotify desktop
- **Characteristics**: Rich UI, system integration, background processes
- **Use Case**: Development tools, productivity apps

#### 4. CLI Tools
- **Examples**: curl, wget, API clients
- **Characteristics**: Command-line interface, scripting support
- **Use Case**: Automation, testing, administration

### Client Responsibilities

1. **Presentation Layer**: Display data to users in a user-friendly format
2. **Input Validation**: Basic validation before sending data to server
3. **State Management**: Maintain application state (sessions, auth tokens)
4. **Error Handling**: Display errors gracefully to users
5. **Caching**: Store frequently accessed data locally

### Example: Simple HTTP Client in Python

```python
import requests

class APIClient:
    def __init__(self, base_url):
        self.base_url = base_url
        self.session = requests.Session()

    def get_user(self, user_id):
        """Fetch user data from API"""
        try:
            response = self.session.get(
                f"{self.base_url}/users/{user_id}",
                timeout=5
            )
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            print(f"Error fetching user: {e}")
            return None

    def create_user(self, user_data):
        """Create a new user"""
        try:
            response = self.session.post(
                f"{self.base_url}/users",
                json=user_data,
                timeout=5
            )
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            print(f"Error creating user: {e}")
            return None

# Usage
client = APIClient("https://api.example.com")
user = client.get_user(123)
```

## Servers

### What is a Server?

A server is a computer program or device that provides functionality or resources to clients. Servers listen for requests, process them, and send responses back to clients.

### Types of Servers

#### 1. Web Servers
- **Examples**: Apache, Nginx, IIS
- **Purpose**: Serve static content (HTML, CSS, JavaScript, images)
- **Characteristics**: Fast, optimized for file serving, reverse proxy capabilities

```
                    ┌─────────────┐
                    │  Web Server │
                    │   (Nginx)   │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   Static Files    Application Server    Cache Layer
```

#### 2. Application Servers
- **Examples**: Node.js, Django, Flask, Spring Boot
- **Purpose**: Execute business logic, process dynamic requests
- **Characteristics**: Framework-based, database connections, API endpoints

#### 3. Database Servers
- **Examples**: PostgreSQL, MySQL, MongoDB
- **Purpose**: Store and retrieve data
- **Characteristics**: ACID compliance, query optimization, indexing

#### 4. Cache Servers
- **Examples**: Redis, Memcached
- **Purpose**: Store frequently accessed data in memory
- **Characteristics**: Fast read/write, TTL support, eviction policies

### Server Responsibilities

1. **Request Processing**: Receive and parse client requests
2. **Business Logic**: Execute application-specific operations
3. **Data Management**: Read/write data from databases
4. **Authentication**: Verify user identity
5. **Authorization**: Check user permissions
6. **Response Generation**: Format and send responses to clients
7. **Logging**: Record events and errors
8. **Monitoring**: Track performance metrics

### Example: Simple HTTP Server in Python

```python
from flask import Flask, jsonify, request
from datetime import datetime

app = Flask(__name__)

# In-memory storage (for demo purposes)
users = {}
next_id = 1

@app.route('/health', methods=['GET'])
def health_check():
    """Health check endpoint"""
    return jsonify({
        'status': 'healthy',
        'timestamp': datetime.utcnow().isoformat()
    }), 200

@app.route('/users', methods=['POST'])
def create_user():
    """Create a new user"""
    global next_id

    data = request.get_json()

    # Validation
    if not data or 'name' not in data or 'email' not in data:
        return jsonify({'error': 'Name and email are required'}), 400

    # Create user
    user_id = next_id
    users[user_id] = {
        'id': user_id,
        'name': data['name'],
        'email': data['email'],
        'created_at': datetime.utcnow().isoformat()
    }
    next_id += 1

    return jsonify(users[user_id]), 201

@app.route('/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    """Get user by ID"""
    user = users.get(user_id)

    if not user:
        return jsonify({'error': 'User not found'}), 404

    return jsonify(user), 200

@app.route('/users', methods=['GET'])
def list_users():
    """List all users"""
    return jsonify(list(users.values())), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

## Databases

### What is a Database?

A database is an organized collection of structured data stored electronically. Databases provide efficient storage, retrieval, and management of data.

### Types of Databases

#### 1. Relational Databases (SQL)
- **Examples**: PostgreSQL, MySQL, Oracle, SQL Server
- **Structure**: Tables with rows and columns
- **Relationships**: Foreign keys, joins
- **Use Cases**: Transactional systems, complex queries, data integrity

**Characteristics**:
- ACID compliance (Atomicity, Consistency, Isolation, Durability)
- Schema enforcement
- SQL query language
- Normalization

```
Users Table                Orders Table
┌────┬──────┬────────┐     ┌────┬─────────┬────────┐
│ ID │ Name │ Email  │     │ ID │ User_ID │ Amount │
├────┼──────┼────────┤     ├────┼─────────┼────────┤
│ 1  │ John │ j@e.com│◄────┤ 1  │    1    │ 99.99  │
│ 2  │ Jane │ ja@e.com│    │ 2  │    1    │ 49.99  │
└────┴──────┴────────┘     │ 3  │    2    │ 29.99  │
                            └────┴─────────┴────────┘
```

#### 2. NoSQL Databases

**Document Stores** (MongoDB, Couchbase):
- Store data as documents (JSON-like)
- Flexible schema
- Use Case: Content management, user profiles

**Key-Value Stores** (Redis, DynamoDB):
- Simple key-value pairs
- Extremely fast
- Use Case: Caching, session storage

**Column-Family Stores** (Cassandra, HBase):
- Wide-column storage
- Distributed, scalable
- Use Case: Time-series data, analytics

**Graph Databases** (Neo4j, Amazon Neptune):
- Nodes and relationships
- Use Case: Social networks, recommendation engines

### Database Selection Criteria

| Criteria | Relational DB | NoSQL DB |
|----------|---------------|----------|
| Data Structure | Structured, predefined schema | Flexible, dynamic schema |
| Scalability | Vertical (scale-up) | Horizontal (scale-out) |
| Transactions | Full ACID support | Eventual consistency (usually) |
| Complexity | Complex joins, aggregations | Simple lookups |
| Use Case | Financial systems, ERP | Big data, real-time apps |

### Example: Database Operations

```python
import sqlite3
from contextlib import contextmanager

class UserDatabase:
    def __init__(self, db_path):
        self.db_path = db_path
        self.init_db()

    @contextmanager
    def get_connection(self):
        """Context manager for database connections"""
        conn = sqlite3.connect(self.db_path)
        conn.row_factory = sqlite3.Row  # Return dict-like rows
        try:
            yield conn
            conn.commit()
        except Exception as e:
            conn.rollback()
            raise e
        finally:
            conn.close()

    def init_db(self):
        """Initialize database schema"""
        with self.get_connection() as conn:
            conn.execute('''
                CREATE TABLE IF NOT EXISTS users (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    name TEXT NOT NULL,
                    email TEXT UNIQUE NOT NULL,
                    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                )
            ''')

            # Create index on email for faster lookups
            conn.execute('''
                CREATE INDEX IF NOT EXISTS idx_users_email
                ON users(email)
            ''')

    def create_user(self, name, email):
        """Insert a new user"""
        with self.get_connection() as conn:
            cursor = conn.execute(
                'INSERT INTO users (name, email) VALUES (?, ?)',
                (name, email)
            )
            return cursor.lastrowid

    def get_user(self, user_id):
        """Get user by ID"""
        with self.get_connection() as conn:
            cursor = conn.execute(
                'SELECT * FROM users WHERE id = ?',
                (user_id,)
            )
            row = cursor.fetchone()
            return dict(row) if row else None

    def get_user_by_email(self, email):
        """Get user by email (uses index)"""
        with self.get_connection() as conn:
            cursor = conn.execute(
                'SELECT * FROM users WHERE email = ?',
                (email,)
            )
            row = cursor.fetchone()
            return dict(row) if row else None

    def update_user(self, user_id, name=None, email=None):
        """Update user fields"""
        updates = []
        params = []

        if name:
            updates.append('name = ?')
            params.append(name)
        if email:
            updates.append('email = ?')
            params.append(email)

        if not updates:
            return False

        params.append(user_id)
        query = f'UPDATE users SET {", ".join(updates)} WHERE id = ?'

        with self.get_connection() as conn:
            cursor = conn.execute(query, params)
            return cursor.rowcount > 0

    def delete_user(self, user_id):
        """Delete a user"""
        with self.get_connection() as conn:
            cursor = conn.execute(
                'DELETE FROM users WHERE id = ?',
                (user_id,)
            )
            return cursor.rowcount > 0

# Usage
db = UserDatabase('users.db')
user_id = db.create_user('John Doe', 'john@example.com')
user = db.get_user(user_id)
print(f"Created user: {user}")
```

## Basic Architecture Patterns

### 1. Monolithic Architecture

All components in a single codebase and deployment unit.

```
┌─────────────────────────────────┐
│      Monolithic Application      │
│                                   │
│  ┌───────────────────────────┐  │
│  │   Presentation Layer       │  │
│  └───────────────────────────┘  │
│  ┌───────────────────────────┐  │
│  │   Business Logic Layer     │  │
│  └───────────────────────────┘  │
│  ┌───────────────────────────┐  │
│  │   Data Access Layer        │  │
│  └───────────────────────────┘  │
│                                   │
└───────────────┬───────────────────┘
                │
                ▼
          ┌──────────┐
          │ Database │
          └──────────┘
```

**Pros**:
- Simple to develop and deploy
- Easy to test
- Less operational complexity

**Cons**:
- Tight coupling
- Difficult to scale specific components
- Longer deployment times

### 2. Three-Tier Architecture

Separation of presentation, application, and data layers.

```
┌─────────────────┐
│  Presentation   │  (Web/Mobile Client)
│      Tier       │
└────────┬────────┘
         │ HTTP/HTTPS
         ▼
┌─────────────────┐
│   Application   │  (Business Logic)
│      Tier       │  (API Server)
└────────┬────────┘
         │ SQL/TCP
         ▼
┌─────────────────┐
│      Data       │  (Database)
│      Tier       │
└─────────────────┘
```

**Benefits**:
- Clear separation of concerns
- Independent scaling of each tier
- Security through layer isolation
- Easier maintenance

### 3. Microservices Architecture (Introduction)

Breaking application into small, independent services.

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  User    │     │  Order   │     │ Payment  │
│ Service  │────▶│ Service  │────▶│ Service  │
└─────┬────┘     └─────┬────┘     └─────┬────┘
      │                │                │
      ▼                ▼                ▼
   ┌──────┐        ┌──────┐        ┌──────┐
   │User  │        │Order │        │Pay   │
   │  DB  │        │  DB  │        │  DB  │
   └──────┘        └──────┘        └──────┘
```

**When to Consider**:
- Large teams
- Need for independent deployment
- Different scaling requirements per service

## Communication Protocols

### 1. HTTP/HTTPS

The foundation of data communication on the web.

- **Stateless**: Each request is independent
- **Methods**: GET, POST, PUT, DELETE, PATCH
- **Status Codes**: 2xx (success), 4xx (client error), 5xx (server error)

### 2. TCP/IP

Reliable, connection-oriented protocol.

- **Use Case**: Database connections, file transfers
- **Characteristics**: Guaranteed delivery, ordered packets

### 3. WebSockets

Full-duplex communication over a single TCP connection.

- **Use Case**: Real-time applications (chat, live updates)
- **Characteristics**: Persistent connection, low latency

## Load Balancers

### What is a Load Balancer?

A load balancer distributes incoming network traffic across multiple servers to ensure no single server bears too much load.

```
                   ┌──────────────┐
     Clients ─────▶│Load Balancer │
                   └──────┬───────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   ┌────────┐        ┌────────┐        ┌────────┐
   │Server 1│        │Server 2│        │Server 3│
   └────────┘        └────────┘        └────────┘
```

### Load Balancing Algorithms

1. **Round Robin**: Distribute requests sequentially
2. **Least Connections**: Send to server with fewest active connections
3. **IP Hash**: Route based on client IP address
4. **Weighted Round Robin**: Assign weights based on server capacity

### Benefits

- **High Availability**: If one server fails, traffic routes to healthy servers
- **Scalability**: Add more servers to handle increased load
- **Flexibility**: Perform maintenance without downtime

## Interview Tips

### Common Questions for Junior Engineers

1. **"What is the difference between a client and a server?"**
   - Focus on roles: client requests, server responds
   - Mention examples: browser (client), web server (server)
   - Note that a service can be both (microservices)

2. **"When would you use SQL vs NoSQL?"**
   - SQL: Structured data, complex queries, transactions (banking)
   - NoSQL: Flexible schema, high scalability, simple queries (social media)
   - Mention trade-offs: consistency vs availability

3. **"What is a load balancer and why is it important?"**
   - Distributes traffic across multiple servers
   - Benefits: scalability, reliability, performance
   - Mention common algorithms: round robin, least connections

4. **"Explain the three-tier architecture"**
   - Presentation, Application, Data layers
   - Benefits: separation of concerns, scalability
   - Give real-world example (web app: React, Node.js, PostgreSQL)

### How to Approach System Design Questions

1. **Clarify Requirements**
   - Ask about scale (users, requests per second)
   - Understand functional requirements
   - Identify non-functional requirements (latency, availability)

2. **Start Simple**
   - Begin with basic client-server architecture
   - Add components incrementally
   - Justify each addition

3. **Draw Diagrams**
   - Use boxes for components
   - Show data flow with arrows
   - Label connections (HTTP, TCP, etc.)

4. **Discuss Trade-offs**
   - There's no perfect solution
   - Explain pros and cons of choices
   - Show awareness of alternatives

5. **Consider Scale**
   - What happens with 100 users? 1 million users?
   - Where are bottlenecks?
   - How to handle failures?

### Key Concepts to Master

- [ ] Client-server model
- [ ] HTTP protocol basics
- [ ] Database types (SQL vs NoSQL)
- [ ] Basic caching
- [ ] Load balancing
- [ ] Vertical vs horizontal scaling
- [ ] Stateless vs stateful services
- [ ] API design (REST basics)
- [ ] Data replication fundamentals
- [ ] Common architectural patterns

## Practice Exercises

### Exercise 1: Design a Simple Blog System

**Requirements**:
- Users can read posts
- Authors can create/edit posts
- Comments on posts

**Components Needed**:
- Web server for static content
- Application server for API
- Database for posts and comments
- Consider: caching frequently viewed posts

### Exercise 2: Design a Task Management API

**Requirements**:
- Create, read, update, delete tasks
- Assign tasks to users
- Filter tasks by status

**Consider**:
- Database schema
- API endpoints (REST)
- Authentication
- Data validation

## Summary

Understanding basic system design components is the foundation for building scalable applications. As a junior engineer, focus on:

1. **Master the fundamentals**: Understand how clients, servers, and databases interact
2. **Practice with simple systems**: Start with monolithic designs before microservices
3. **Learn by doing**: Build small projects using these components
4. **Ask questions**: In interviews, clarify requirements before designing
5. **Think about trade-offs**: Every design decision has pros and cons

Remember: System design is about making informed trade-offs based on requirements. There's rarely one "correct" answer, but there are well-reasoned approaches that consider scale, reliability, and maintainability.

## Additional Resources

- **Books**: "Designing Data-Intensive Applications" by Martin Kleppmann
- **Practice**: Build a simple REST API with database integration
- **Learn**: Study open-source projects to see real-world architectures
- **Watch**: System design interview videos on YouTube

## Next Steps

After mastering these basics, explore:
- Client-Server Model (detailed)
- HTTP Protocol (in-depth)
- Database Design (normalization, indexing)
- Caching Strategies
- Basic system design problems (URL shortener, pastebin)

Good luck with your system design journey!
