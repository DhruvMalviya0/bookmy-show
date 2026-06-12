# Post-Roast Architecture Updates

This document formalizes the substantive structural and operational changes introduced to the BookMyShow system design to directly mitigate the vulnerabilities exposed during the live panel review.

---

## Update 1: Distributed Per-User Seat Hold Rate Limiter

**Triggered by:** Panel Question 3 - Edge Cases regarding malicious actors or automated scripts locking up hundreds of seats simultaneously, causing inventory starvation.

**What changed:**
We have introduced a centralized checking mechanism within the reservation workflow utilizing a dedicated Redis tracking counter.
* **New Key Structure:** `holds:user:[userId]:count` (Data type: String acting as an atomic counter).
* **Enforcement Rule:** Every time a user attempts to lock a seat via `SETNX`, the application layer issues an atomic `INCR` on the user's tracking key. If the returned value exceeds a strict cap of **8 concurrent holds**, the system immediately blocks the lock request, short-circuiting the request before it secures the seat lock.
* **TTL Synchronisation:** The user tracking key is initialized with an identical TTL matching the seat hold expiration (e.g., 10 minutes).

**Why this is necessary:**
The previous design looked at seats on an isolated basis. It had no concept of identity context at the caching tier, allowing an individual user to lock an entire row of a stadium or cinema. This change guarantees fair distribution of ticket inventory during peak sales.

**What it costs:**
Adds an extra Redis command lookup (`INCR` / `DECR`) for every reservation request, which increases overall latency by a fraction of a millisecond and slightly increases memory consumption within our Redis cluster to store active user sessions.

**What it still doesn't solve:**
It does not completely eliminate distributed Sybil attacks, where a malicious actor uses automated scripts to spin up thousands of distinct, verified user accounts via distinct IP addresses or virtual SIM lines.

---

## Update 2: CloudWatch Metrics & Active Circuit Breaker for SQS Pipeline

**Triggered by:** Panel Question 2 & Question 4 - Addressing DB write saturation limits and runaway horizontal resource scaling costs under unmitigated system stress.

**What changed:**
We have integrated an automated operational fallback pattern governed by real-time queue sizing metrics:
1. **CloudWatch Alarm Integration:** Tracks the `ApproximateNumberOfMessagesVisible` metric on our primary SQS Payment Queue. If this value crosses **10,000 pending messages** (indicating our payment processing or DB persistence layer is throttling), an alarm state triggers.
2. **Circuit Breaker Activation:** Once triggered, the Node.js API servers trip an internal circuit breaker. Incoming booking requests are diverted away from the standard async queue and immediately rejected or routed to a "Waiting Room / High Demand Queuing page" with a clean user notification.
3. **Auto-Scaling Cap:** Hard limits are enforced on the ECS compute cluster to prevent it from spinning up infinite worker instances past a fixed budget cap ($1,500 infrastructure run-rate maximum).

```
[ Incoming Bookings ] ---> ( Node.js API Server )
                                    |
                          Is Circuit Breaker Open?
                          /                       \
                       Yes                          No
                        /                            \
        [ Route to Waiting Room /  ]        [ Push to SQS Queue ]
        [ Low Throughput Page      ]                  |
                                                       v
                                          CloudWatch Alarm Monitor
                                       ( Triggers if Queue Depth > 10K )
```

**Why this is necessary:**
If the database or an external payment gateway slowed down in our old architecture, messages would pile up in SQS. The auto-scaling groups would continuously provision new compute instances to handle the load, driving up costs without processing transactions any faster due to the database bottleneck. This change adds a circuit breaker to protect both our database and our wallet.

**What it costs:**
Under extreme, persistent load spikes, some users will see error messages or be redirected to a waiting room page rather than completing their checkout journey immediately.

**What it still doesn't solve:**
It does not speed up third-party credit card gateway response times or increase the physical write limits of our underlying PostgreSQL instance; it simply sheds load gracefully to prevent system-wide outages.