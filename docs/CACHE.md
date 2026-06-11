# Cache Layer Design and Invalidation Topography (`CACHE.md`)

This document details the production-grade caching architecture engineered for ShowTime. To protect our relational database cluster from the massive read traffic generated during high-demand flash sales, we use a proactive caching layer that ensures sub-millisecond read performance for static resources while protecting the system from data corruption.

---

## 1. Managed Cache Key Specifications

### Entry A: Event Core Metadata

- **Redis Key Format:** `event:metadata:{event_id}`
- **TTL Sizing Selection:** `3600` seconds (1 Hour)
- **Invalidation Action Trigger:** Event-driven invalidation. Handled via an administrative code hook that deletes the key whenever event details are updated via the organizer dashboard.
- **Architecture Rationale:** This data (artist names, venue text, showtimes, performance rules) is completely static once the event goes on sale. Read operations hit the cache on every request, ensuring the primary database is never queried for this metadata during the ticket sale rush.

### Entry B: Static Venue Seat Map Layout

- **Redis Key Format:** `seatmap:layout:{event_id}`
- **TTL Sizing Selection:** `86400` seconds (24 Hours)
- **Invalidation Action Trigger:** Absolute event-driven invalidation. Erased only upon total event cancellation or catastrophic layout refactoring.
- **Architecture Rationale:** The visual structure of the venue (the arrangement of sections, names of rows, and number of seats per row) is fixed once ticketing begins. This key stores a large JSON payload representing the geometry of the arena, keeping this immutable footprint entirely out of relational memory.

### Entry C: Aggregated Category Seat Counters

- **Redis Key Format:** `availability:count:{event_id}:{category}`
- **TTL Sizing Selection:** `30` seconds
- **Invalidation Action Trigger:** Dual mechanism — passive expiration via standard TTL, combined with proactive application-level eviction events whenever any seat changes status inside that event and category.
- **Architecture Rationale:** This is the highest-read item in the entire system when the sale goes live. To optimize database resources, the landing and browsing pages display these aggregated numbers. It does not need to be perfectly live; a brief 30-second window of slightly stale numbers (e.g., displaying "42 seats remaining" instead of "38 seats remaining") is an acceptable user experience tradeoff that prevents millions of direct database lookups.

---

## 🚨 Crucial Architecture Rule: Never Cache Individual Seat Statuses

We explicitly avoid caching individual seat statuses (e.g., `seat:status:14022` or a bitmap of individual seat states) inside a traditional cache-aside pattern. Doing so introduces dangerous replication lag risks. If two clients query a cached seat status while the database is mid-write, both could see a stale `"available"` status string and proceed to checkout simultaneously. This causes high failure rates and unnecessary system stress. Individual seat availability checks must always be processed directly by our concurrency layer (Redis SETNX distributed lock states) or the relational database engine.

---

## 2. Cache Invalidation Flow Implementation

We use an **Event-Driven Cache-Aside Invalidation** pattern. When seat states change, we explicitly evict the aggregated cache keys rather than attempting to update them in place, avoiding write-contention race conditions inside Redis.

```
+--------------------------+
| Seat State Mutates in DB |
+--------------------------+
            |
            v
+-------------------------------------------------------------+
| Emit Async Eviction Event: availability:count:1042:PREMIUM  |
+-------------------------------------------------------------+
            |
            v
+-----------------------+
|  Redis Key Obliterated |
+-----------------------+
            |
            v
+------------------------------------+
| Next Client Request Encounters Miss |
+------------------------------------+
            |
            v
+-----------------------------------------+
| Query Read Replica & Repopulate Cache   |
+-----------------------------------------+
```

### Code-Level Cache Eviction Implementation Blueprint

```javascript
async function executeSeatHoldTransaction(userId, eventId, category, seatIds) {
    // Phase 1: Secure in-memory distributed locks across all requested seats
    const locksAcquired = await acquireRedisDistributedLocks(userId, seatIds);
    if (!locksAcquired) {
        throw new Error("ERR_CONCURRENCY_LOCK_CONFLICT");
    }

    try {
        // Phase 2: Execute database state changes using our optimistic version check
        const isTransactionSuccess = await database.transaction(async (tx) => {
            const activeSeats = await tx.query(
                "SELECT id, version FROM seats WHERE id = ANY($1) AND status = 'available'",
                [seatIds]
            );

            if (activeSeats.rows.length !== seatIds.length) {
                throw new Error("ERR_SEATS_ALREADY_RESERVED");
            }

            for (const seat of activeSeats.rows) {
                const updateResult = await tx.query(
                    "UPDATE seats SET status = 'held', held_by = $1, held_until = NOW() + INTERVAL '10 minutes', version = version + 1 WHERE id = $2 AND version = $3",
                    [userId, seat.id, seat.version]
                );

                if (updateResult.rowCount === 0) {
                    throw new Error("ERR_OPTIMISTIC_LOCK_FAIL");
                }
            }
            return true;
        });

        // Phase 3: Asynchronous Cache Invalidation
        if (isTransactionSuccess) {
            const availabilityCacheKey = `availability:count:${eventId}:${category}`;
            // Evict immediately; the next read request will fetch fresh counts from a read replica
            await redis.del(availabilityCacheKey);
        }

    } catch (error) {
        // Clean up locks immediately if any database operations fail
        await releaseRedisDistributedLocks(userId, seatIds);
        throw error;
    }
}
```

---

### Step-by-Step Repository Commit Instructions

To add this cache architecture design document to your repository, run these commands in your local terminal:

```bash
# Verify you are in your project folder
cd bookmy-show

# Stage, commit, and push upstream to your working branch
git add docs/CACHE.md
git commit -m "cache: complete cache topography design with key specifications and application eviction blueprint"
git push origin bookmy-show
```