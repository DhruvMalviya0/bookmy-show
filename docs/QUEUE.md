# Async Order Processing Queue Architecture (`QUEUE.md`)

This document outlines the asynchronous architecture designed for ShowTime. By decoupling the transaction checkout pathway from the request-response lifecycle using AWS SQS, the system remains resilient under a peak load of 50,000 Requests Per Second (RPS) while protecting our database connections from exhaustion.

---

## 1. The Catastrophic Cost of Synchronous Workflows

In a traditional synchronous billing system, an application server keeps its client network connection open while making synchronous API calls to external payment gateways (such as Razorpay, PayU, or Stripe). These external integrations typically take anywhere from 200ms to 2,000ms (averaging ~1,000ms) to settle.

Using our capacity sizing formula, holding onto database connections for an average of **1,000ms** per payment request completely limits system throughput:

$$\text{Connections Held} = 10,000\text{ RPS (Payment Requests)} \times 1.0\text{s} = 10,000\text{ database connections locked permanently}$$

Our database cluster proxy is strictly limited to 500 connections to maintain performance stability. If we run a synchronous setup, the entire system freezes up as soon as it hits **500 payment requests per second**.

To avoid this bottleneck, we use an **Asynchronous Queue Pattern** powered by **AWS SQS**. This shifts the long-running payment processing task out of the critical request-response path. The API server quickly flags the seats as `held` in the database, pushes a message to our SQS payment queue, and instantly returns a `202 Accepted` status code back to the client in about 15ms. This keeps our API nodes responsive and ensures our database connections are freed up immediately.

---

## 2. SQS Message Payload Schema Design

Messages pushed to SQS use a strict, flat JSON structure containing all the contextual data a background worker needs to process the transaction. This completely eliminates the need for workers to make extra database reads before calling the payment gateway:

```json
{
  "messageSchemaVersion": "1.0.0",
  "bookingId": "c4a7b21e-912d-4b83-a128-49f3152591a2",
  "userId": "d8b8c32f-023e-5c94-b239-50f42636a2b3",
  "eventId": 1042,
  "seatIds": [14022, 14023],
  "totalAmount": 15000.00,
  "paymentToken": "tok_visa_live_7a8b9c",
  "idempotencyKey": "idem_coldplay_1042_c4a7b21e_1200"
}
```

### Fields Breakdown

- **`messageSchemaVersion`:** Enables zero-downtime schema migrations if payload requirements change.
- **`bookingId` / `userId` / `eventId`:** Core relational identifiers used to log the transaction and update records.
- **`seatIds`:** Included so the worker can quickly release specific rows if a payment fails, without needing to perform an initial database lookup.
- **`totalAmount`:** Passed explicitly so the worker can verify the value against the payment gateway transaction.
- **`paymentToken`:** The secure verification token passed directly from the client application's payment gateway SDK interface.
- **`idempotencyKey`:** A unique SHA-256 hash combination composed of the booking details and timestamps. This acts as a safeguard against network retries, ensuring we never charge a user twice for the same transaction.

---

## 3. Worker Processing Logic & Failure Pathways

Our background processing workers run on AWS ECS Fargate and scale independently based on the size of the incoming queue.

1. **Poll Queue & Deduplicate:** Workers pull batches of messages from SQS. They check the `idempotencyKey` against Redis (`EX 86400`). If the key already exists, the message is ignored and immediately deleted from the queue.
2. **Execute Gateway Payment Call:** The worker hits the external payment gateway's API using the `paymentToken`. This call is wrapped in a circuit breaker configuration with a strict **5-second timeout**.

### Path A: Payment Settled Successfully

- Open an explicit, fast database transaction block.
- `UPDATE bookings SET status = 'confirmed', payment_reference = :ref WHERE id = :bookingId;`
- `UPDATE seats SET status = 'booked' WHERE id = ANY(:seatIds);`
- Push an asynchronous notification event to our messaging queue to send out tickets via Email/WhatsApp.
- Acknowledge completion by deleting the message from the SQS queue (`DeleteMessage`).

### Path B: Payment Declined / Insufficient Funds

- Open an explicit database transaction block.
- `UPDATE bookings SET status = 'failed' WHERE id = :bookingId;`
- `UPDATE seats SET status = 'available', held_until = NULL, held_by = NULL WHERE id = ANY(:seatIds);`
- Trigger an asynchronous cache eviction for the seat availability counter (`availability:count:{eventId}:{category}`) to update the frontend display.
- Delete the failed message from the active SQS instance.

---

## 4. Resiliency & Edge Case Management

### Edge Case A: API Server Crashes Right After SQS Publishing but Before Replying to the Client

**The Problem:** The transaction message is safely stored in SQS and will be processed by our workers, but the user's mobile app encounters a sudden network error or disconnection because the API node died.

**The Fix:** When the user refreshes or re-opens the app, the frontend hits the `/bookings/history` endpoint. Since the API server successfully generated the `bookingId` and saved it to the database with a `pending` status before pushing it to SQS, the frontend will see the booking is currently being processed. The app then shows a "Processing your transaction..." loading screen and polls the status, ensuring a smooth user experience despite the server crash.

### Edge Case B: Payment Gateway Times Out Completely (No Response)

**The Problem:** The worker submits a payment request, but the gateway freezes. We don't know if the user was charged or not.

**The Fix:** The worker **must not** guess or mark the transaction as failed, as this risks charging a user without issuing a ticket. Instead, it stops processing and exits the execution thread. Because the message isn't explicitly deleted, it will reappear back in the SQS queue once the **Visibility Timeout** expires. When a new worker picks up the message, it uses the `idempotencyKey` to safely check the status with the gateway via a verification API call. If the gateway confirms the payment went through, we complete the booking; if it has no record of the transaction, the worker safely resubmits the payment request.

---

## 5. SQS Dead-Letter Queue (DLQ) Configuration

- **`VisibilityTimeout` Sizing:** Set strictly to **30 seconds** (6x our external payment gateway's maximum timeout limit). This gives workers plenty of time to process transactions, handle minor network hitches, and run internal retry steps without letting other workers pick up the same message.
- **`maxReceiveCount` Sizing:** Configured to exactly **3**. If a message fails to process 3 times in a row, SQS automatically routes it to our Dead-Letter Queue (DLQ) (`bookmyshow-payment-dlq`).
- **DLQ Monitoring:** Messages landing in the DLQ trigger an immediate high-priority CloudWatch alarm, alerting our on-call engineering team via PagerDuty. This ensures a human engineer can step in to manually resolve any stuck transactions, while preventing failed messages from looping infinitely and slowing down the main queue.

---

### Step-by-Step Repository Commit Instructions

To add this queue architecture design document to your repository, run these commands in your local terminal:

```bash
# Verify you are in your project folder
cd bookmy-show

# Stage, commit, and push upstream to your working branch
git add docs/QUEUE.md
git commit -m "queue: complete async queue topography design with payload schema and failure pathways"
git push origin bookmy-show
```