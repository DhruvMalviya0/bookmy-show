# Live Panel Roast - Questions, Answers, and Reflections

This document records the interactions, structural defenses, and internal gaps identified during the live technical panel review for the BookMyShow scale architecture.

---

### Panel Question 1: Failure Scenarios
> **"What happens if Redis crashes mid-lock? Walk me through the exact state of the system."**

* **My Answer:** I acknowledged that a Redis crash mid-lock leaves a split-brain state hazard between application state and database persistence. In our design, if Redis drops a seat lock after `SETNX` confirms it but before the application records the intent to SQS, the user's state is dropped. The client UI will receive an error block or timeout, forcing a refresh.
* **Assessment:** Complete, but highlighted a resiliency gap. If Redis fails completely, we have no secondary fallback to gracefully handle lock requests without overwhelming the primary database.

---

### Panel Question 2: Scaling Limits
> **"At what exact concurrent user volume does your PostgreSQL database become the absolute bottleneck?"**

* **My Answer:** The primary database bottleneck is bound by physical connection pool capacity and write I/O limits. Given our application offloads 95% of reads via Redis and processes writes asynchronously through SQS, the primary DB only processes verified, structured booking completions. Assuming standard configurations, our write pool saturates when active database write transactions reach roughly 5,000 continuous commits/sec, which equates to roughly 250,000–300,000 active concurrent browsing users processing purchases simultaneously.
* **Assessment:** Technically sound, though it highlighted that we need explicit application-side protection features to prevent sudden spikes from degrading the primary database.

---

### Panel Question 3: Edge Cases
> **"What stops a malicious user or a script from spinning up multiple sessions and holding 200 distinct seats indefinitely, starving real customers?"**

* **My Answer:** Our initial Part A architecture relied entirely on generic, anonymous seat-level key hashes. It did not enforce a structured tracking layer per individual identity at the cache level. A script could indeed iterate across hundreds of seats and lock them down for 10 minutes at a time.
* **Assessment:** Significant Gap. The panel correctly pointed out a vulnerability to inventory starvation attacks. We need an application-level constraint linked to validated user IDs.

---

### Panel Question 4: Budget
> **"Your auto-scaling spikes your infrastructure bill to $3,200 this single month due to aggressive compute triggers—what is your mitigation plan?"**

* **My Answer:** I acknowledged that unconstrained container or node auto-scaling can quickly deplete budgets during traffic spikes. The immediate fix is setting hard maximum caps on our ECS/ALB Auto-Scaling Groups, establishing step-scaling policies based on target tracking metrics (e.g., keeping CPU utilization at 70% instead of aggressively scaling up at 40%), and adding automated CloudWatch billing alarms.
* **Assessment:** Complete. The emphasis was placed heavily on operational control over infinite horizontal resource expansion.

---

### Panel Question 5: Tradeoffs
> **"Why not skip the Redis complexity entirely and use PostgreSQL row locking? Defend your choice with data."**

* **My Answer:** I defended the choice by explaining that at 500,000 incoming requests per second, row-level locking (`SELECT FOR UPDATE`) causes severe lock contention and connection pool exhaustion. PostgreSQL queues these lock requests in memory; as the queue grows, transaction times lengthen, holding onto connection slots and eventually causing the application layer to drop requests due to connection timeouts. Redis handles this comfortably in-memory by acting as a high-speed filter.
* **Assessment:** Highly complete. The panel accepted the performance math and structural isolation arguments.