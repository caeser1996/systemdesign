# Database Basics

## Introduction to Databases

A database is an organized collection of structured data stored electronically. Databases are fundamental to most applications, storing everything from user profiles to transactions.

## Why Use Databases?

**Instead of files**:
- **Structured queries**: Find data efficiently
- **Concurrent access**: Multiple users simultaneously
- **Data integrity**: Enforce rules and constraints
- **Transactions**: Ensure data consistency
- **Scalability**: Handle growing data

## Relational Databases (SQL)

### Tables

Data organized in tables (like spreadsheets):

```
Users Table:
+----+----------+-------------------+------------+
| id | name     | email             | created_at |
+----+----------+-------------------+------------+
| 1  | John Doe | john@example.com  | 2024-01-01 |
| 2  | Jane Doe | jane@example.com  | 2024-01-02 |
+----+----------+-------------------+------------+
```

### Columns (Fields)

Define what data can be stored:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Data Types**:
- `INT`: Integer numbers (1, 42, 1000)
- `VARCHAR(n)`: Variable-length string (up to n characters)
- `TEXT`: Long text
- `DATE`: Date (2024-01-15)
- `TIMESTAMP`: Date and time
- `BOOLEAN`: True/False
- `DECIMAL(10,2)`: Decimal numbers (for money)

### Rows (Records)

Individual entries in a table:

```sql
INSERT INTO users (name, email) VALUES ('John Doe', 'john@example.com');
INSERT INTO users (name, email) VALUES ('Jane Doe', 'jane@example.com');
```

### Primary Key

Uniquely identifies each row:

```sql
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,  -- Auto-incrementing ID
    name VARCHAR(100),
    price DECIMAL(10,2)
);
```

**Characteristics**:
- Must be unique
- Cannot be NULL
- One per table (usually)
- Often auto-incrementing integer

### Foreign Key

Links tables together:

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    total DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Example**:
```
Users:
+----+----------+
| id | name     |
+----+----------+
| 1  | John Doe |
| 2  | Jane Doe |
+----+----------+

Orders:
+----+---------+-------+
| id | user_id | total |
+----+---------+-------+
| 1  | 1       | 99.99 |  -- John's order
| 2  | 1       | 49.99 |  -- John's order
| 3  | 2       | 149.99|  -- Jane's order
+----+---------+-------+
```

## Basic SQL Operations (CRUD)

### Create (INSERT)

```sql
-- Insert single row
INSERT INTO users (name, email)
VALUES ('John Doe', 'john@example.com');

-- Insert multiple rows
INSERT INTO users (name, email) VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com');
```

### Read (SELECT)

```sql
-- Select all columns
SELECT * FROM users;

-- Select specific columns
SELECT name, email FROM users;

-- With condition (WHERE)
SELECT * FROM users WHERE id = 1;

-- Multiple conditions
SELECT * FROM users WHERE name = 'John Doe' AND email = 'john@example.com';

-- Pattern matching
SELECT * FROM users WHERE email LIKE '%@gmail.com';

-- Ordering
SELECT * FROM users ORDER BY created_at DESC;

-- Limit results
SELECT * FROM users LIMIT 10;

-- Pagination
SELECT * FROM users LIMIT 10 OFFSET 20;  -- Skip 20, get next 10
```

### Update (UPDATE)

```sql
-- Update single row
UPDATE users SET email = 'newemail@example.com' WHERE id = 1;

-- Update multiple rows
UPDATE users SET email = LOWER(email) WHERE id > 100;

-- Update multiple columns
UPDATE users
SET name = 'John Smith', email = 'john.smith@example.com'
WHERE id = 1;
```

### Delete (DELETE)

```sql
-- Delete specific row
DELETE FROM users WHERE id = 1;

-- Delete with condition
DELETE FROM users WHERE created_at < '2023-01-01';

-- Delete all rows (careful!)
DELETE FROM users;  -- Removes all data!
```

## Relationships

### One-to-Many

One user can have many orders:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    total DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Query: Get user with their orders
SELECT u.name, o.id as order_id, o.total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.id = 1;
```

### Many-to-Many

Students can enroll in many courses, courses have many students:

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE courses (
    id INT PRIMARY KEY,
    title VARCHAR(100)
);

-- Junction table
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrolled_at TIMESTAMP,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);

-- Query: Get student's courses
SELECT s.name, c.title
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id
WHERE s.id = 1;
```

### One-to-One

User has one profile:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255)
);

CREATE TABLE profiles (
    user_id INT PRIMARY KEY,
    bio TEXT,
    avatar_url VARCHAR(255),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## Indexes

### What are Indexes?

Indexes make queries faster by creating a lookup structure (like a book index).

**Without Index**:
```sql
SELECT * FROM users WHERE email = 'john@example.com';
-- Scans ALL rows (slow for large tables)
```

**With Index**:
```sql
CREATE INDEX idx_users_email ON users(email);

SELECT * FROM users WHERE email = 'john@example.com';
-- Uses index (fast lookup)
```

### How Indexes Work

Like a phone book:
- **Without index**: Read every page to find "John"
- **With index**: Jump directly to "J" section

**B-Tree Index** (most common):
```
         [M]
       /     \
    [A-L]   [N-Z]
   /    \   /    \
 [A-E] [F-L] [N-S] [T-Z]
```

### When to Use Indexes

**Create indexes on**:
- Primary keys (automatic)
- Foreign keys
- Columns in WHERE clauses
- Columns in JOIN conditions
- Columns in ORDER BY

**Example**:
```sql
-- Frequently queried by email
CREATE INDEX idx_users_email ON users(email);

-- Frequently filtered by status
CREATE INDEX idx_orders_status ON orders(status);

-- Composite index for multiple columns
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
```

### Index Trade-offs

**Pros**:
- Much faster reads
- Efficient sorting
- Better query performance

**Cons**:
- Slower writes (index must be updated)
- Takes disk space
- Too many indexes hurt performance

**Rule**: Index columns you query, not columns you write.

## Constraints

Enforce data integrity rules:

### NOT NULL
```sql
CREATE TABLE users (
    email VARCHAR(255) NOT NULL  -- Email required
);
```

### UNIQUE
```sql
CREATE TABLE users (
    email VARCHAR(255) UNIQUE  -- No duplicate emails
);
```

### CHECK
```sql
CREATE TABLE products (
    price DECIMAL(10,2) CHECK (price > 0)  -- Price must be positive
);
```

### DEFAULT
```sql
CREATE TABLE users (
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### FOREIGN KEY
```sql
CREATE TABLE orders (
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE  -- Delete orders when user deleted
        ON UPDATE CASCADE  -- Update orders when user id changes
);
```

## Transactions

### ACID Properties

**Atomicity**: All or nothing
```sql
BEGIN TRANSACTION;
    UPDATE accounts SET balance = balance - 100 WHERE id = 1;
    UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- Both succeed or both fail
```

**Consistency**: Data integrity maintained
```sql
-- Balance can't be negative (constraint ensures consistency)
ALTER TABLE accounts ADD CHECK (balance >= 0);
```

**Isolation**: Transactions don't interfere
```sql
-- Transaction 1 and Transaction 2 run independently
```

**Durability**: Committed data persists
```sql
COMMIT;  -- Data saved to disk, survives crashes
```

### Transaction Example

**Bank transfer**:
```sql
START TRANSACTION;

-- Withdraw from account 1
UPDATE accounts SET balance = balance - 100 WHERE id = 1;

-- Deposit to account 2
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- Check if account 1 has sufficient balance
-- If not, rollback
IF (SELECT balance FROM accounts WHERE id = 1) < 0 THEN
    ROLLBACK;
ELSE
    COMMIT;
END IF;
```

**In application code**:
```python
def transfer_money(from_account, to_account, amount):
    try:
        db.begin_transaction()

        # Withdraw
        db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?",
                   amount, from_account)

        # Deposit
        db.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?",
                   amount, to_account)

        db.commit()
        return True
    except Exception as e:
        db.rollback()
        return False
```

## Common Query Patterns

### Counting
```sql
-- Total users
SELECT COUNT(*) FROM users;

-- Users per status
SELECT status, COUNT(*)
FROM users
GROUP BY status;
```

### Aggregation
```sql
-- Total revenue
SELECT SUM(total) FROM orders;

-- Average order value
SELECT AVG(total) FROM orders;

-- Min/Max
SELECT MIN(price), MAX(price) FROM products;
```

### Grouping
```sql
-- Orders per user
SELECT user_id, COUNT(*) as order_count
FROM orders
GROUP BY user_id;

-- Total revenue per user
SELECT user_id, SUM(total) as total_spent
FROM orders
GROUP BY user_id
HAVING total_spent > 1000;  -- Filter groups
```

### Joins

**INNER JOIN**: Only matching rows
```sql
SELECT u.name, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
-- Returns only users who have orders
```

**LEFT JOIN**: All from left table
```sql
SELECT u.name, o.total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
-- Returns all users, NULL for users without orders
```

**Example**:
```
Users:              Orders:
+----+------+       +----+---------+-------+
| id | name |       | id | user_id | total |
+----+------+       +----+---------+-------+
| 1  | John |       | 1  | 1       | 99.99 |
| 2  | Jane |       | 2  | 3       | 49.99 |
| 3  | Bob  |       +----+---------+-------+
+----+------+

INNER JOIN:             LEFT JOIN:
+------+-------+        +------+-------+
| name | total |        | name | total |
+------+-------+        +------+-------+
| John | 99.99 |        | John | 99.99 |
| Bob  | 49.99 |        | Jane | NULL  |
+------+-------+        | Bob  | 49.99 |
                        +------+-------+
```

### Subqueries
```sql
-- Users who placed orders
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders);

-- Users with above-average order total
SELECT name FROM users WHERE id IN (
    SELECT user_id FROM orders
    WHERE total > (SELECT AVG(total) FROM orders)
);
```

## Best Practices for Beginners

### 1. Always Use WHERE with UPDATE/DELETE
```sql
-- DANGEROUS
DELETE FROM users;  -- Deletes everything!

-- SAFE
DELETE FROM users WHERE id = 1;
```

### 2. Use LIMIT for Testing
```sql
-- Test query on small subset
SELECT * FROM users LIMIT 10;
```

### 3. Avoid SELECT *
```sql
-- Bad (retrieves unnecessary data)
SELECT * FROM users;

-- Good (only what you need)
SELECT id, name, email FROM users;
```

### 4. Use Transactions for Related Operations
```sql
-- Atomic operations
BEGIN TRANSACTION;
    -- Multiple related queries
COMMIT;
```

### 5. Create Indexes for Frequent Queries
```sql
-- If you often query by email
CREATE INDEX idx_users_email ON users(email);
```

### 6. Use Meaningful Names
```sql
-- Bad
CREATE TABLE t1 (c1 INT, c2 VARCHAR(50));

-- Good
CREATE TABLE users (id INT, name VARCHAR(50));
```

### 7. Normalize Data (Avoid Duplication)
```sql
-- Bad (duplicates user info)
CREATE TABLE orders (
    id INT,
    user_name VARCHAR(100),
    user_email VARCHAR(255),
    total DECIMAL(10,2)
);

-- Good (reference users table)
CREATE TABLE orders (
    id INT,
    user_id INT,
    total DECIMAL(10,2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## Common Mistakes

### 1. Missing WHERE Clause
```sql
-- Accidentally updates ALL rows
UPDATE users SET status = 'inactive';

-- Should be
UPDATE users SET status = 'inactive' WHERE last_login < '2023-01-01';
```

### 2. N+1 Query Problem
```python
# Bad (N+1 queries)
users = db.query("SELECT * FROM users LIMIT 10")
for user in users:
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user.id)

# Good (1 query with join)
results = db.query("""
    SELECT u.*, o.*
    FROM users u
    LEFT JOIN orders o ON u.id = o.user_id
    LIMIT 10
""")
```

### 3. Not Using Prepared Statements (SQL Injection)
```python
# VULNERABLE to SQL injection
user_input = request.get('email')
query = f"SELECT * FROM users WHERE email = '{user_input}'"
# If user_input = "' OR '1'='1", returns all users!

# SAFE (prepared statement)
query = "SELECT * FROM users WHERE email = ?"
db.execute(query, user_input)
```

### 4. Forgetting Indexes
```sql
-- Slow (no index on email)
SELECT * FROM users WHERE email = 'john@example.com';

-- Fast (with index)
CREATE INDEX idx_users_email ON users(email);
SELECT * FROM users WHERE email = 'john@example.com';
```

## Practical Example: Blog Database

```sql
-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_username (username)
);

-- Posts table
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    published_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_published_at (published_at)
);

-- Comments table
CREATE TABLE comments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_post_id (post_id)
);

-- Sample data
INSERT INTO users (username, email, password_hash) VALUES
    ('john_doe', 'john@example.com', 'hashed_password_1'),
    ('jane_smith', 'jane@example.com', 'hashed_password_2');

INSERT INTO posts (user_id, title, content) VALUES
    (1, 'My First Post', 'This is my first blog post!'),
    (2, 'Hello World', 'Welcome to my blog.');

INSERT INTO comments (post_id, user_id, content) VALUES
    (1, 2, 'Great post!'),
    (1, 1, 'Thanks!');

-- Queries
-- Get user's posts
SELECT p.title, p.published_at
FROM posts p
WHERE p.user_id = 1
ORDER BY p.published_at DESC;

-- Get post with comments
SELECT p.title, c.content, u.username
FROM posts p
LEFT JOIN comments c ON p.id = c.post_id
LEFT JOIN users u ON c.user_id = u.id
WHERE p.id = 1;

-- Get popular users (most posts)
SELECT u.username, COUNT(p.id) as post_count
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id
ORDER BY post_count DESC
LIMIT 10;
```

## Interview Tips

1. **Understand CRUD operations**: Be able to write basic SQL
2. **Know indexes**: When and why to use them
3. **Explain transactions**: ACID properties
4. **Database vs Files**: Articulate benefits
5. **Practice joins**: Most common interview question
6. **SQL injection**: How to prevent it
7. **Normalization**: Avoid data duplication

## Next Steps

- Learn about database normalization (1NF, 2NF, 3NF)
- Study query optimization with EXPLAIN
- Understand database connection pooling
- Explore NoSQL databases (MongoDB, Redis)
- Practice writing complex queries
- Learn about database replication and sharding
