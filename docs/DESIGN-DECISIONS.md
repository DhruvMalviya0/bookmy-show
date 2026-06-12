# Architectural Design Decisions (DRMs)

This document tracks the technical justifications, alternate options evaluated, and deliberate engineering trade-offs accepted for the core components of the BookMyShow infrastructure.

---

## Decision: Distributed Redis Locking vs Database Pessimistic Locking (`SELECT FOR UPDATE`)

**Context:** The system must process an anticipated burst of 500,000 requests per second (RPS) immediately when tickets go live for high-profile events. The key constraint is preventing double-booking while ensuring the core system does not collapse under extreme database thread contention.

**Options considered:**
1. **PostgreSQL Row-Level Locks (`SELECT FOR UPDATE`):** This forces strict, instantaneous serializability directly at the data tier. However, keeping database connections open while waiting for application execution locks connection pools immediately at scale. At 500K RPS, thread context switching inside Postgres kills throughput.
2. **Redis In-Memory Distributed Locking (Chosen):** Leverages Redis' single-threaded atomic instruction set (`SETNX` with an explicit lease time) to intercept booking attempts in memory at sub-millisecond speeds.

**Why chosen:** Redis handles hundreds of thousands of operations per second per node with minimal overhead. Rejecting invalid seat reservations at the cache layer filters out over 99% of speculative traffic before it ever touches the PostgreSQL primary instance, keeping database connection pools lean.

**Tradeoffs accepted:** It introduces a dual-write distributed state system. If an application node successfully reserves a seat lock in Redis but crashes before persisting it or queuing it to SQS, the seat remains locked for the duration of the TTL (e.g., 10 minutes) even though no active booking exists. We accept this temporary inventory lock as a trade-off for system availability.

**Revision trigger:** If the network latency between the application cluster and the Redis cluster systematically exceeds 15ms due to cross-AZ degradation, or if Cloud Native Postgres solutions evolve to support localized memory-speed locks without exhausting connection limits.

---

## Decision: Hybrid Cache Invalidation (TTL-Only vs Event-Driven Invalidation)

**Context:** Event configuration data, performer metadata, and overall venue seat layouts must be highly available across global regions, yet updates to event times or seat availability must not display stale data for an unacceptable duration.

**Options considered:**
1. **Event-Driven Cache Invalidation via Change Data Capture (CDC) / SNS:** Instantly invalidates or updates Redis rows whenever a change happens in the primary database. While elegant, it introduces infinite feedback loops if not managed perfectly and increases complexity with event brokers.
2. **TTL-Only Invalidation with Adaptive Short Expirations (Chosen):** Assigns precise Time-To-Live parameters (e.g., 60 seconds on hot lists, 5 minutes on static show specifications) directly to cache entries.

**Why chosen:** Predictable, self-healing simplicity. Under heavy load, a 60-second TTL provides deterministic performance profiles. It keeps the infrastructure robust because even if an invalidation message is dropped or delayed, the cache guarantees convergence to the correct database state within a minute.

**Tradeoffs accepted:** Users might see a seat layout that is up to 60 seconds stale on landing pages (e.g., seeing a seat as "available" when it was chosen a few moments ago). This is resolved gracefully when they attempt to click it, as the transaction attempt triggers a fresh, consistent check against the Redis seat lock.

**Revision trigger:** Business requirements mandating absolute global real-time synchronization on event descriptions, or user drop-off metrics proving that 60 seconds of stale metadata directly hurts conversion.

---

## Decision: Sequential BigInt / SERIAL vs Universally Unique Identifiers (UUIDv4) for Booking IDs

**Context:** Choosing the data type for the primary key of our `bookings` table. This affects index size, memory consumption on write operations, B-Tree fragmentation, and security obfuscation.

**Options considered:**
1. **Auto-Incrementing SERIAL / BIGINT:** Highly efficient. Fits perfectly into 8 bytes, keeping B-Tree indexes highly compressed and ensuring insertions are purely sequential (minimizing disk page splits). However, it leaks business volume metrics via predictable IDs (e.g., `bookmyshow.com/booking/1001`) and limits easy multi-region multi-master data merging.
2. **UUIDv4 (Chosen):** Completely random 128-bit identifiers generated directly at the application layer.

**Why chosen:** Absolute security and structural decoupling. Generating IDs on application instances prevents malicious actors from guessing booking URLs or mining booking volumes via ID enumeration attacks. It also allows offline ID generation before writing to the database.

**Tradeoffs accepted:** UUIDv4 introduces complete randomness into the clustered index. This leads to heavy B-Tree page fragmentation and random disk I/O write amplification on high-velocity insert operations. Index sizes also double compared to a standard 8-byte `BIGINT`.

**Revision trigger:** Performance profiling demonstrating that storage I/O constraints or B-Tree index cache misses on the `bookings` table are causing transaction commits to breach our 200ms latency envelope.

---

## Decision: SQS Visibility Timeout Selection (240 Seconds Calibration)

**Context:** The visibility timeout defines the window during which a payment worker must pull a message from SQS, process the third-party credit card gateway charge, update PostgreSQL, and delete the message before it becomes visible to other workers again.

**Options considered:**
1. **Short Timeout (30 Seconds):** Far too tight. If an external payment gateway encounters latency or executes a retry policy, the 30 seconds will expire, causing a duplicate worker to fetch the identical payment task, leading to catastrophic double-charging.
2. **Extended Timeout (240 Seconds / 4 Minutes - Chosen):** Provides a comfortable buffer for processing.

**Why chosen:** Third-party payment gateways can take up to 90–120 seconds to completely time out or settle an API handshake under peak global transaction stress. Setting our visibility timeout to 240 seconds allows our internal application retry scripts and gateway timeouts to safely resolve within an isolated container environment without risk of message leaking.

**Tradeoffs accepted:** If a payment worker container crashes halfway through executing a payment process, that specific booking message will sit dead in the queue for up to 4 minutes before it is recycled and retried, slightly delaying final seat resolution for that user.

**Revision trigger:** Payment processors introducing guaranteed sub-second webhook SLAs, or a business need to dramatically accelerate the turnaround time for failed message reassignment.