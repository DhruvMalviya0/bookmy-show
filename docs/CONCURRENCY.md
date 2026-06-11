# Concurrency Strategy and Capacity Analysis (`CONCURRENCY.md`)

This document provides a deep-dive technical evaluation of the concurrency strategies analyzed for ShowTime, culminating in the selection of our production-grade Hybrid Isolation Model designed to handle 50,000 peak Requests Per Second (RPS) within a strict $2,000/month AWS budget.

---

## 1. Deep-Dive Option Analysis

### Option A: PostgreSQL Row-Level Locking (`SELECT FOR UPDATE`)
This approach runs explicit relational database write transactions to lock specific seat rows natively at the ACID data layer until a booking is finalized.

* **The Math Behind Connection Pool Exhaustion:**
  To evaluate the architectural stability of this approach under high traffic, we apply the standard system connection sizing formula:
  
  $$\text{Connections Held} = (\text{Non-Payment RPS} \times \text{Avg Query Time}) + (\text{Payment RPS} \times \text{Payment Hold Time})$$
  
  Assume our database connection pool proxy (PgBouncer) is tuned to its absolute vertical stability limit of `max_connections = 500`. Under flash-sale conditions with an incoming load from 500,000 active users distributed over a 10-second window (**50,000 total incoming RPS**), where 20% of requests are executing payment checkouts (averaging an 800ms external gateway round-trip) and 80% are processing initial seat selection page queries (averaging 20ms):
  
  $$500 = (\text{RPS} \times 0.8 \times 0.02) + (\text{RPS} \times 0.2 \times 0.8)$$
  
  $$500 = (\text{RPS} \times 0.016) + (\text{RPS} \times 0.16)$$
  
  $$500 = \text{RPS} \times 0.176$$
  
  $$\text{Max Sustainable Capacity Threshold} = \frac{500}{0.176} \approx 2,840\text{ RPS}$$
  
  **Conclusion:** At our target peak load of 50,000 RPS, Option A fails completely. The database connection pool would exhaust in less than 60 milliseconds. This causes the application instances to block waiting for database sockets, resulting in widespread `504 Gateway Timeout` errors and dropping 94% of user requests.

* **Deadlock Vulnerability:** If User A tries to lock seats `[12, 13]` and User B tries to lock `[13, 12]` at the exact same microsecond, the database engine enters a cyclic lock dependency (deadlock). To mitigate this risk, the application layer must strictly sort all requested seat IDs numerically (e.g., running a native array sort or `ORDER BY seat_id ASC`) before triggering any database transactions.

---

### Option B: Redis Distributed Lock (`SETNX`)
This approach intercepts incoming booking attempts right at the in-memory cache layer before they ever reach our relational database.

* **Key Design Strategy:** Keys are constructed using explicit token parameters: `lock:seat:{event_id}:{section}:{row}:{seat_number}`.
* **Atomic Acquisition Mechanics:** We attempt to acquire a lock using atomic command arguments: `SET lock:seat:101:A:12:12 user_uuid NX EX 30`. If the key exists, the acquisition fails instantly, allowing the system to reject the request at the memory boundary with zero DB overhead. 
* **Atomic Release Mechanics:** Releases are managed securely via an atomic Lua script to guarantee that an application worker node only deletes its own lock, preventing cross-request lock truncation:
  ```lua
  if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
  else
    return 0
  end