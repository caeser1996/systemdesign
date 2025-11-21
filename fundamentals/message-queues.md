# Message Queues

## What is a Message Queue?

A message queue is an asynchronous communication method where messages are stored in a queue until they are processed and deleted. It decouples producers (senders) from consumers (receivers).

```
Producer → Message Queue → Consumer
(Send)      (Store)        (Process)
```

## Why Use Message Queues?

### 1. Asynchronous Processing
Process tasks without blocking the main application.

**Example**:
```
User uploads photo → Return immediately → Process in background
```

### 2. Decoupling
Producers and consumers don't need to know about each other.

### 3. Load Leveling
Handle traffic spikes by queuing requests.

```
1000 requests/sec → Queue → Process at 100 requests/sec
```

### 4. Reliability
Messages persist until successfully processed.

### 5. Scalability
Add more consumers to process faster.

## Core Concepts

### Producer
Sends messages to the queue.

```python
# Producer
message = {
    "user_id": 123,
    "action": "send_email",
    "email": "john@example.com"
}
queue.send(message)
```

### Consumer
Receives and processes messages from the queue.

```python
# Consumer
while True:
    message = queue.receive()
    process(message)
    queue.delete(message)  # Acknowledge
```

### Message
Data being transferred.

**Structure**:
```json
{
  "id": "msg-123",
  "timestamp": "2024-01-15T10:30:00Z",
  "body": {
    "user_id": 123,
    "action": "send_email"
  },
  "metadata": {
    "priority": "high",
    "retry_count": 0
  }
}
```

### Queue
Storage for messages, FIFO (First-In-First-Out) usually.

### Acknowledgment (ACK)
Consumer confirms message was processed successfully.

## Message Queue Patterns

### 1. Point-to-Point (Queue)

One message → One consumer

```
Producer → Queue → Consumer 1
                ↓
           (or) Consumer 2
```

**Characteristics**:
- Message consumed by only one consumer
- Load balanced across consumers
- Consumer acknowledges receipt

**Use Cases**:
- Task processing
- Background jobs
- Order processing

### 2. Publish-Subscribe (Topic)

One message → Multiple subscribers

```
                 → Subscriber 1
Producer → Topic → Subscriber 2
                 → Subscriber 3
```

**Characteristics**:
- Message sent to all subscribers
- Each subscriber gets a copy
- Subscribers are independent

**Use Cases**:
- Event notifications
- Real-time updates
- Logging and monitoring

## Popular Message Queue Systems

### RabbitMQ

**Type**: Traditional message broker

**Features**:
- AMQP protocol
- Multiple routing patterns
- Persistent and transient messages
- Management UI

**Architecture**:
```
Producer → Exchange → Queue → Consumer

Exchange Types:
- Direct: Route by key
- Fanout: Broadcast to all
- Topic: Pattern matching
- Headers: Based on headers
```

**Example**:
```python
import pika

# Producer
connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

channel.queue_declare(queue='tasks')

channel.basic_publish(
    exchange='',
    routing_key='tasks',
    body='Hello World!'
)

connection.close()

# Consumer
def callback(ch, method, properties, body):
    print(f"Received {body}")
    # Process message
    ch.basic_ack(delivery_tag=method.delivery_tag)

channel = connection.channel()
channel.basic_consume(queue='tasks', on_message_callback=callback)
channel.start_consuming()
```

**Pros**:
- Feature-rich
- Flexible routing
- Good management tools
- Strong consistency

**Cons**:
- Lower throughput than Kafka
- Single point of failure (without clustering)
- More complex setup

### Apache Kafka

**Type**: Distributed streaming platform

**Features**:
- High throughput
- Distributed and fault-tolerant
- Message retention (can replay)
- Stream processing

**Architecture**:
```
Producer → Topic (Partitioned) → Consumer Group
           Partition 0 → Consumer 1
           Partition 1 → Consumer 2
           Partition 2 → Consumer 3
```

**Concepts**:
- **Topic**: Category of messages
- **Partition**: Topic divided for parallelism
- **Offset**: Position in partition
- **Consumer Group**: Load balanced consumers

**Example**:
```python
from kafka import KafkaProducer, KafkaConsumer

# Producer
producer = KafkaProducer(bootstrap_servers='localhost:9092')
producer.send('my-topic', b'Hello World!')
producer.flush()

# Consumer
consumer = KafkaConsumer(
    'my-topic',
    bootstrap_servers='localhost:9092',
    group_id='my-group',
    auto_offset_reset='earliest'
)

for message in consumer:
    print(f"Received: {message.value}")
```

**Pros**:
- Extremely high throughput
- Horizontal scalability
- Message replay capability
- Fault-tolerant

**Cons**:
- Complex to operate
- Overkill for simple use cases
- Resource intensive

### AWS SQS (Simple Queue Service)

**Type**: Managed message queue

**Features**:
- Fully managed
- Unlimited throughput
- At-least-once delivery
- Standard and FIFO queues

**Standard Queue**:
- Unlimited throughput
- Best-effort ordering
- At-least-once delivery

**FIFO Queue**:
- Up to 3,000 messages/sec
- Exactly-once processing
- Strict ordering

**Example**:
```python
import boto3

# Producer
sqs = boto3.client('sqs')
queue_url = 'https://sqs.us-east-1.amazonaws.com/123/my-queue'

sqs.send_message(
    QueueUrl=queue_url,
    MessageBody='Hello World!'
)

# Consumer
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20  # Long polling
)

for message in response.get('Messages', []):
    print(message['Body'])

    # Delete after processing
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message['ReceiptHandle']
    )
```

**Pros**:
- No infrastructure management
- Highly available
- Scales automatically
- Pay per use

**Cons**:
- AWS vendor lock-in
- Potentially higher cost at scale
- Limited message size (256KB)

### Redis (as Message Queue)

**Type**: In-memory data structure store

**Features**:
- Extremely fast
- Simple pub/sub
- Lists for queues
- Streams for log-like data

**List-based Queue**:
```python
import redis

r = redis.Redis()

# Producer
r.lpush('tasks', 'task1')
r.lpush('tasks', 'task2')

# Consumer
task = r.brpop('tasks', timeout=5)  # Blocking pop
```

**Pub/Sub**:
```python
# Publisher
r.publish('notifications', 'Hello!')

# Subscriber
pubsub = r.pubsub()
pubsub.subscribe('notifications')

for message in pubsub.listen():
    print(message)
```

**Streams** (better for queue):
```python
# Producer
r.xadd('mystream', {'user': 'john', 'action': 'login'})

# Consumer
messages = r.xread({'mystream': '0'}, block=1000)
```

**Pros**:
- Very fast
- Simple
- Multi-purpose (cache + queue)

**Cons**:
- No persistence guarantee
- Limited by memory
- Not designed for heavy queuing

## Message Delivery Guarantees

### 1. At-Most-Once

Message delivered **0 or 1** times. May be lost.

**Implementation**:
```python
message = queue.receive()
process(message)  # If fails, message lost
# No acknowledgment
```

**Use Case**: Metrics, logs (where loss is acceptable)

### 2. At-Least-Once

Message delivered **1 or more** times. Guaranteed delivery, possible duplicates.

**Implementation**:
```python
message = queue.receive()
process(message)  # If fails, message redelivered
queue.ack(message)  # Acknowledge after success
```

**Use Case**: Most common, emails, notifications

**Handle duplicates**:
```python
# Use idempotency key
def process(message):
    if not is_processed(message.id):
        do_work(message)
        mark_processed(message.id)
```

### 3. Exactly-Once

Message delivered **exactly 1** time. No loss, no duplicates.

**Implementation**:
- Transactional systems
- Distributed transactions
- Kafka with idempotent producers

**Challenges**:
- Difficult to implement
- Performance overhead
- Requires coordination

**Use Case**: Financial transactions, critical operations

## Advanced Patterns

### 1. Dead Letter Queue (DLQ)

Messages that fail processing go to a separate queue.

```
Main Queue → Process → Success ✓
           ↓
         Fail (after retries)
           ↓
       Dead Letter Queue → Manual review
```

**Configuration**:
```python
# SQS example
sqs.create_queue(
    QueueName='main-queue',
    Attributes={
        'RedrivePolicy': json.dumps({
            'deadLetterTargetArn': dlq_arn,
            'maxReceiveCount': '3'  # Retries before DLQ
        })
    }
)
```

### 2. Priority Queue

Messages with higher priority processed first.

```python
# Using Redis sorted set
r.zadd('tasks', {
    'task1': 1,  # Low priority
    'task2': 10  # High priority
})

# Consumer gets highest priority
task = r.zpopmax('tasks')
```

### 3. Delayed Messages

Process message after a delay.

```python
# SQS delay
sqs.send_message(
    QueueUrl=queue_url,
    MessageBody='Reminder email',
    DelaySeconds=300  # 5 minutes delay
)

# RabbitMQ delay with plugin
channel.basic_publish(
    exchange='delayed',
    routing_key='tasks',
    body='message',
    properties=pika.BasicProperties(
        headers={'x-delay': 5000}  # 5 seconds
    )
)
```

### 4. Message Batching

Send/receive multiple messages at once.

```python
# Producer
messages = [
    {'id': 1, 'body': 'msg1'},
    {'id': 2, 'body': 'msg2'},
]
sqs.send_message_batch(QueueUrl=queue_url, Entries=messages)

# Consumer
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10  # Up to 10 at once
)
```

### 5. Fan-out Pattern

One message triggers multiple workers.

```
Publisher → Topic → Queue 1 → Email Worker
                  → Queue 2 → SMS Worker
                  → Queue 3 → Push Notification Worker
```

**RabbitMQ**:
```python
# Create fanout exchange
channel.exchange_declare(exchange='notifications', exchange_type='fanout')

# Bind queues
channel.queue_bind(exchange='notifications', queue='email-queue')
channel.queue_bind(exchange='notifications', queue='sms-queue')

# Publish once
channel.basic_publish(exchange='notifications', routing_key='', body='Alert!')
```

## Monitoring and Operations

### Key Metrics

**1. Queue Depth**:
- Number of messages waiting
- Alert if too high (backlog)

**2. Processing Time**:
- Time to process each message
- Identify slow consumers

**3. Error Rate**:
- Failed messages percentage
- DLQ message count

**4. Throughput**:
- Messages per second
- Producer vs consumer rate

**5. Consumer Lag**:
- How far behind consumers are
- Important for Kafka

### Best Practices

**1. Set Visibility Timeout Appropriately**:
```python
# SQS: Prevent other consumers from seeing message during processing
sqs.receive_message(
    QueueUrl=queue_url,
    VisibilityTimeout=300  # 5 minutes to process
)
```

**2. Implement Idempotency**:
```python
def process_message(message):
    # Check if already processed
    if redis.exists(f"processed:{message.id}"):
        return  # Skip duplicate

    # Process
    do_work(message)

    # Mark as processed
    redis.setex(f"processed:{message.id}", 86400, "1")
```

**3. Use Message Ordering Carefully**:
- Most queues don't guarantee order
- Use FIFO queues when needed
- Or add sequence numbers

**4. Handle Poison Messages**:
```python
def process_with_retry(message):
    max_retries = 3
    retry_count = message.metadata.get('retry_count', 0)

    try:
        do_work(message)
        queue.ack(message)
    except Exception as e:
        if retry_count < max_retries:
            message.metadata['retry_count'] = retry_count + 1
            queue.requeue(message)
        else:
            # Move to DLQ
            dlq.send(message)
            queue.ack(message)  # Remove from main queue
```

**5. Monitor Queue Depth**:
```python
# Alert if backlog
queue_depth = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=['ApproximateNumberOfMessages']
)

if queue_depth > THRESHOLD:
    send_alert("Queue backlog detected")
    # Auto-scale consumers
    scale_consumers()
```

## Real-World Use Cases

### 1. E-commerce Order Processing

```
User places order → Order Queue → [
    Payment Processor → Payment Success/Fail
    Inventory Service → Reserve Items
    Email Service → Send Confirmation
    Analytics Service → Track Order
]
```

### 2. Image Processing

```
User uploads image → Upload Queue → [
    Resize Worker → Generate thumbnails
    ML Worker → Image recognition
    CDN Worker → Upload to CDN
    Notification → User notified
]
```

### 3. Log Aggregation

```
App Servers → Kafka → [
    Elasticsearch → Search logs
    S3 → Archive logs
    Metrics Service → Extract metrics
    Alert Service → Check for errors
]
```

### 4. Event-Driven Microservices

```
User Service: User Created Event → Event Bus → [
    Email Service → Welcome email
    Analytics → Track signup
    CRM → Create record
    Recommendation → Initialize preferences
]
```

## Comparison Table

| Feature | RabbitMQ | Kafka | SQS | Redis |
|---------|----------|-------|-----|-------|
| Throughput | Medium | Very High | High | Very High |
| Latency | Low | Medium | Medium | Very Low |
| Persistence | Yes | Yes | Yes | Optional |
| Ordering | Yes | Yes (partition) | FIFO queue | No |
| Message Replay | No | Yes | No | No |
| Management | Self-hosted | Self-hosted | Managed | Self-hosted |
| Best For | Routing | Streaming | Simple queues | Speed |
| Complexity | Medium | High | Low | Low |

## Choosing a Message Queue

**Use RabbitMQ when**:
- Need complex routing
- Priority queues
- Traditional message queue patterns
- Moderate throughput

**Use Kafka when**:
- Very high throughput needed
- Message replay required
- Event sourcing / stream processing
- Multiple consumers need same data

**Use SQS when**:
- On AWS already
- Don't want to manage infrastructure
- Simple queue needs
- Cost-effective at moderate scale

**Use Redis when**:
- Need extreme speed
- Already using Redis for caching
- Simple pub/sub
- Low message volume
