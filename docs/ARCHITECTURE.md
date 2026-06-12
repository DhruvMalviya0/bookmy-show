# System Architecture Diagram & Data Flows

This is the complete system architecture for the BookMyShow high-concurrency ticketing platform, including the **post-roast updates**: the per-user seat hold validator (Update 1) and the CloudWatch circuit breaker loop on the SQS payment queue (Update 2). Annotations map back to the Part A technical guardrails and panel feedback.

```
   +-----------------------------------------------------------------------+
   |                           [ User Browser / Mobile App ]                |
   +-----------------------------------------------------------------------+
                                    |       |
  Static Assets / Cached Pages      |       | Dynamic API Calls (POST /bookings, etc.)
  (Cache Hit: 0.5ms latency)        |       | (Cache Miss / Pass-through)
                                    v       v

   +---------------------------------------------------------------------------------------+
   |                                  CLOUDFRONT CDN                                        |
   |  * Serves static layouts & cached event/seat maps (TTL: 60s)                          |
   |  * Pass-through for high-throughput transactional booking endpoints                   |
   +---------------------------------------------------------------------------------------+
                                          |
                                          | HTTPS Forwarded Traffic
                                          v
   +---------------------------------------------------------------------------------------+
   |                             APPLICATION LOAD BALANCER (ALB)                            |
   |  * SSL/TLS Termination at Edge                                                         |
   |  * Health Check Interval: 10s (unhealthy threshold: 2)                                 |
   |  * HTTP/2 Layer-7 Routing & Rate Limiting: Max 100 requests/sec per IP                 |
   +---------------------------------------------------------------------------------------+
                                          |
                                          | [ CIRCUIT BREAKER ]
                                          | If SQS queue depth > 10K, trip breaker
                                          | and divert traffic to a static Waiting Room
                                          v
   +---------------------------------------------------------------------------------------+
   |                           NODE.JS API SERVERS (Auto-Scaling Group)                     |
   |  * Stateless application layer handling validation, auth, and orchestration           |
   |  * Configured with cluster module utilizing all available underlying CPU cores        |
   +---------------------------------------------------------------------------------------+
        |                                  |                                     |
        | Read Event Maps /                | 1. Check User Max Holds Count       | Enqueue Tasks
        | Write Seat Metadata               |    (holds:user:[id]:count <= 8)     | (JSON Payloads)
        |                                  | 2. Acquire Atomic Seat Lock          |
        v                                  v                                     v
   +-------------------------------+ +-------------------------------+ +-------------------------------+
   |         REDIS CLUSTER         | |         REDIS CLUSTER         | |       AWS SQS PAYMENT QUEUE   |
   |         (USE CASE A)          | |         (USE CASE B)          | |  * Standard Queue for high scale|
   |  * Cache Keys with 5m TTL      | |  * Distributed Seat Locks      | |  * Visibility Timeout: 240s    |
   |  * Absorbs 95% of read volume  | |  * SETNX & Lock TTL of 10 mins  | |  * Message format: JSON payload|
   |    on hot event schedules      | |    for fair holds              | |  * Retries: 3 -> Drops to DLQ  |
   |                                 | |  * NEW: Per-user hold counter   | |  * Max depth trigger: 10,000   |
   |                                 | |    (holds:user:[id]:count)      | |    pending messages            |
   +-------------------------------+ +-------------------------------+ +-------------------------------+
   (See SCHEMA.md: Read isolates)    (See CONCURRENCY.md: 500K RPS)        |
                                                                            | METRIC STREAM
                                                                            v
                                                                  +-------------------------------+
                                                                  |     CLOUDWATCH ALARM UNIT     |
                                                                  |  Monitors SQS message depth.   |
                                                                  |  Trips API circuit breaker if  |
                                                                  |  processing pool saturates.    |
                                                                  +-------------------------------+
                                                                            |
                                                                            | Worker Fetch (FIFO-ish Dequeue)
                                                                            v
                                                                  +-------------------------------+
                                                                  |     PAYMENT WORKER (ECS)      |
                                                                  |  1. Read message from SQS      |
                                                                  |  2. Execute Payment Gateway     |
                                                                  |  3. Atomically Update DB        |
                                                                  |  4. Publish Event to SNS        |
                                                                  |  5. Delete SQS Message          |
                                                                  |  (Max cluster scale capped to   |
                                                                  |   safeguard monthly budget)     |
                                                                  +-------------------------------+
                                                                            |
                                  +-----------------------------------------+-----------------------------------------+
                                  |                                                                                     |
                                  | ACID Write Transaction                                                              | Notification Event Trigger
                                  v                                                                                     v
   +---------------------------------------------------------------------------------------+             +-----------------------------------+
   |                                 POSTGRESQL PRIMARY (Write-Only)                        |             |          AMAZON SNS TOPIC          |
   |  * Handles all strict booking state transitions & financial record creations          |             |  * Fan-out orchestration engine     |
   |  * Targets isolation level: READ COMMITTED with application-level pessimistic locks    |             +-----------------------------------+
   +---------------------------------------------------------------------------------------+                               |
                                  |                                                                                     | Fan-out Delivery
                                  | Streaming Asynchronous Replication (Lag < 100ms)                                    v
                                  v                                                                       +-----------------------------------+
   +---------------------------------------------------------------------------------------+             |      SES EMAIL + SMS GATEWAY       |
   |                        POSTGRESQL READ REPLICAS (x2 Distributed)                       |             |  * Asynchronously delivers booking  |
   |  * Services heavy reporting, historic lookups, and post-booking read queries           |             |    receipts and QR codes to users   |
   |  * Ensures read isolation away from contentious transaction tables                     |             +-----------------------------------+
   +---------------------------------------------------------------------------------------+               (Triggered by worker confirmation)
```

---

## Architectural Design Annotations (Mapping back to Part A)

* **Annotation 1 (Redis Cache Use Case A):** `(see SCHEMA.md: seat availability reads separate from write transactions)`. By offloading static configurations, event schedules, and basic seating maps to Redis with a 5-minute Time-To-Live, we prevent our database read pools from drying up when millions of users hit event landing pages simultaneously.

* **Annotation 2 (Redis Distributed Locking Use Case B):** `(see CONCURRENCY.md: 500K RPS demand)`. Utilizing an in-memory Redis cluster with atomic primitives (`SETNX` / `PEXPIRE`) enables the architecture to process high-velocity booking attempts concurrently at extreme throughput, rejecting requests for already-occupied slots before they hit PostgreSQL.

* **Annotation 3 (SQS Payment Queue):** `(see QUEUE.md: sync payment at 5L users = pool exhaustion at 394 RPS)`. Moving our heaviest, slowest external IO process (the payment gateway handshake) to an asynchronous decoupled queue protects application instances from blocking execution loops and maxing out thread capacity.

* **Annotation 4 (PostgreSQL Read Replicas):** `(see SCHEMA.md: Read isolates)`. Distributing structural queries away from the Primary database instance guarantees that heavy analytic operations do not stall row-level locking operations executing on the active primary write node.

* **Annotation 5 (Per-User Hold Counter, post-roast):** `(see DESIGN-UPDATES.md: Update 1)`. The new `holds:user:[userId]:count` key, checked before any seat lock is acquired, caps a single user identity to 8 concurrent seat holds, closing the inventory-starvation gap raised in the live panel review.

* **Annotation 6 (CloudWatch Circuit Breaker, post-roast):** `(see DESIGN-UPDATES.md: Update 2)`. A CloudWatch alarm watches `ApproximateNumberOfMessagesVisible` on the SQS payment queue. If it exceeds 10,000 pending messages, the API layer trips a circuit breaker and routes new bookings to a Waiting Room page instead of letting the queue (and the auto-scaling bill) grow unbounded.