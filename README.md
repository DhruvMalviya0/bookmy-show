# ShowTime Infrastructure Architecture Documentation (Part A)

This repository contains the core foundational infrastructure architecture for ShowTime, a high-throughput ticketing platform capable of handling extreme flash-sale events without data corruption.

## 🎯 Analyzing the Constraints Under Extreme Load

### Constraint 1: 5 Lakh Concurrent Users at 12:00:00 Noon
* **Peak RPS Analysis:** Assuming 500,000 users click the "Book Now" button within a highly condensed 10-second window right at noon, the system must sustain a peak incoming traffic velocity of **50,000 Requests Per Second (RPS)**.
* **Component Point of Failure:** In a standard architecture, the database connection pool is the first component to fail. Each open transaction holds a database socket connection slot hostage; at 50k RPS, the database pool is exhausted in milliseconds, leading to catastrophic connection timeouts and system-wide downtime.

### Constraint 2: Zero Acceptable Double-Bookings
* **Technical Definition:** A double-booking is a business logic or state mutation failure where two distinct rows exist in the `booking_seats` table mapping different `booking_id` records to the exact same `seat_id`, or when a single `seat_id` row transitions status from `available` to `held`/`booked` for two different `user_id` values simultaneously.
* **Prevention Mechanism:** We utilize a dual-layer isolation approach: high-speed distributed locking at the memory layer via Redis `SETNX` to intercept and throttle competing traffic, backed up by version-based Optimistic Concurrency Control (OCC) at the PostgreSQL database layer.

### Constraint 3: $2,000/Month AWS Budget
* **Infrastructure Capacity:** A $2,000 monthly run-rate restricts provisioning to cost-effective vertical limits. This budget allows for approximately 6 mid-tier compute nodes, a single heavily tuned PostgreSQL primary instance, 2 read replicas to handle search queries, and a small ElastiCache Redis cluster.
* **Budget Tradeoff ($500/month Variant):** If the budget were slashed to $500/month, we would have to abandon the Redis distributed locking cluster completely, merge API and processing worker layers onto shared EC2 hosts, and rely solely on PostgreSQL row-level locking (`SELECT FOR UPDATE`) routed through aggressive PgBouncer connection queuing. This change would lower our maximum sustainable traffic limits.