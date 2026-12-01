# How Anyone Can Pass a System Design Interview

> **You do not need to memorize 50 distributed systems papers to pass a system design interview.** Every interview tests the same handful of practical engineering habits: asking calm questions, drawing a simple picture first, estimating rough numbers cleanly, fixing the main bottleneck, and naming one honest trade-off.

---

## 1. The Calm 4-Step Blueprint (Works for Every Question)

Whether the interviewer asks you to design **TinyURL**, **Instagram**, **WhatsApp**, **Uber**, or a **Payment System**, follow these four steps in order:

```mermaid
flowchart LR
    S1["1. Clarify & Pick Numbers<br/>(Min 0–5)"] --> S2["2. Draw the Simple Pipe<br/>(Min 5–15)"]
    S2 --> S3["3. Fix the 1 Big Bottleneck<br/>(Min 15–30)"]
    S3 --> S4["4. Fail Safe & Trade-offs<br/>(Min 30–45)"]
```

### Step 1 · Clarify Scope & Do Easy Mental Math (First 5 Minutes)
Never jump straight into databases. Ask three calm questions:
1. **"What are the 2–3 core features we care about today?"** *(Example: creating short links and redirecting; skip analytics dashboards unless asked.)*
2. **"Roughly how many daily active users, and is this mostly reads or writes?"**
3. **"Does anything break if a user waits 500 ms or sees data that is 5 seconds old?"**

Then use this **two-line mental math shortcut** (no calculator required):
- **Average QPS**: Take daily requests and drop five zeros (`requests_per_day / 100,000`).  
  *1,000,000 requests/day ≈ 10 QPS (actually 11.6). 100,000,000/day ≈ 1,000 QPS (actually 1,157).*
- **Peak QPS**: Multiply Average QPS by **2** (or **3** for bursty apps like notifications/ticket drops).
- **Daily Storage**: Multiply daily new records by **1 KB** (text/metadata) or **1 MB** (photos).

### Step 2 · Draw the Universal 5-Box Architecture (Minutes 5–15)
Start with a clean box-and-arrow picture everyone agrees on before adding fancy tools:

```
[ Browser / Phone ] ──▶ [ CDN / Load Balancer ] ──▶ [ Stateless App Servers ]
                                                               │
                                         ┌─────────────────────┴─────────────────────┐
                                         ▼                                           ▼
                                  [ Redis Cache ]                         [ Primary Database ]
                                  (fast hot reads)                        (durable source of truth)
```

Walk your finger along the line out loud for both **Write Path** (*"User posts → App writes to DB"*) and **Read Path** (*"User refreshes → App checks Cache first, falls back to DB"*).

### Step 3 · Spot & Fix the 1 Biggest Bottleneck (Minutes 15–30)
Use this simple **Pattern Matcher Table** when the interviewer asks *"What happens at 100× scale?"*:

| When you hear this problem... | Add this building block... | Simple reason to say out loud |
| :--- | :--- | :--- |
| **"90%+ reads, same popular items"** | **Redis Cache + CDN** | Keeps slow disk databases from answering the same query repeatedly. |
| **"One database runs out of disk or write speed"** | **Sharding (Consistent Hashing)** | Splits keys across multiple machines so no single disk bottlenecks everything. |
| **"Traffic comes in huge sudden bursts"** | **Message Queue (Kafka / RabbitMQ)** | Absorbs the spike in a buffer and lets background workers drain it steadily. |
| **"Network drops could charge a card twice"** | **Idempotency Key + Unique Ledger** | Safely ignores duplicate retries by checking a saved `request_id`. |
| **"Users worldwide wait 300 ms across oceans"** | **CDN + Read Replicas + Multi-Region** | Puts static files and read copies close to the user; keeps writes fenced safely. |
| **"One celebrity post stalls every fan's feed"** | **Hybrid Push/Pull Fan-out** | Push fast to normal users; fetch celebrity posts only when readers open feeds. |
| **"Millions of concurrent clicks overwhelm DB"** | **Rate Limiter (Token Bucket)** | Rejects abusive/bot traffic at the edge with `429 Too Many Requests`. |

### Step 4 · Handle Failures & Name Honest Trade-offs (Minutes 30–45)
You pass senior-level bars cleanly when you volunteer what happens when things break:
- **What if the cache dies?** Put a cap/queue or fallback capacity in front of the DB so the database isn't crushed by a stampede.
- **What if a web server dies?** Load balancers remove it via health checks, and stateless servers mean no user sessions are lost.
- **What if two databases disagree during a network cut?** State the honest CAP/PACELC choice: either protect correctness by rejecting conflicting writes (**CP**, e.g. payments/bookings) or stay online and merge later (**AP**, e.g. feeds/views).

---

## 2. Plain-English Glossary of the Only 15 Buzzwords You Need

| Term | Plain-English Meaning | What to say in an interview |
| :--- | :--- | :--- |
| **DNS** | The internet's phonebook translating names to IPs. | *"Cached DNS lowers lookup latency, though old answers stick until TTL expires."* |
| **Load Balancer** | Traffic cop splitting requests across healthy servers. | *"Health checks pull failing nodes out, and stateless servers let us add capacity easily."* |
| **Reverse Proxy / API Gateway** | Front reception desk checking auth, SSL, and rate limits. | *"Offloads TLS, JWT validation, and routing so core services stay focused."* |
| **Cache-Aside** | Check fast memory first; if absent, fetch DB and save in memory. | *"Cuts read latency from ~15 ms on disk to <1 ms in RAM for hot 80/20 keys."* |
| **TTL & Jitter** | Cache expiration clock plus random ±seconds so items don't all expire at once. | *"Random jitter avoids synchronized thundering-herd cache misses."* |
| **CDN** | Local mini-warehouses caching videos and images near users' cities. | *"Serves static assets from nearby edge PoPs in <20 ms instead of crossing oceans."* |
| **Sharding / Partitioning** | Slicing a giant database alphabetically or by key across many servers. | *"Pick a partition key like `user_id` or `tenant_id` that spreads writes evenly without hot spots."* |
| **Consistent Hashing** | Placing servers on a clock-face ring so adding a machine moves minimal keys. | *"Only ~`1/(N+1)` keys relocate on resize instead of ~90% with `hash % N`."* |
| **Replication (Sync vs Async)** | Copying writes to standby machines (`Sync` waits; `Async` replies immediately). | *"Async keeps writes fast; Sync protects zero data loss across zone failures."* |
| **Quorum (`W + R > N`)** | Requiring write votes + read votes to overlap at least one updated server. | *"Ensures reads intersect the newest committed replica without locking every node."* |
| **Message Queue** | A waiting room separating fast user clicks from slower background work. | *"Decouples spikes from workers and provides a retry buffer via dead-letter queues."* |
| **Idempotency Key** | A receipt ID proving *"run this payment once even if sent three times."* | *"Clients attach a UUID key so network retries safely replay the saved response."* |
| **Rate Limiter** | Nightclub bouncer capping requests per user/IP per second. | *"Token bucket lets brief legitimate bursts through while capping sustained abuse."* |
| **Circuit Breaker** | Trip-switch cutting off calls to a broken downstream dependency immediately. | *"Fails fast in <1 ms instead of letting hanging threads freeze the whole app."* |
| **RTO & RPO** | **RTO** = max downtime allowed; **RPO** = max minutes of lost data allowed. | *"Sets explicit business recovery targets before designing failover."* |

---

## 3. Ready-to-Use Mental Scripts for Top Interview Questions

1. **URL Shortener** → 7 Base62 characters (`62^7 ≈ 3.5T` URLs), Cache-Aside in Redis for hot 20% links, `301` (browser-cached, lower load) vs `302` (hits your server for click analytics).
2. **Rate Limiter** → Edge API gateway using Redis atomic Lua **Token Bucket** / **Sliding Window Counter**; fail-open vs fail-closed decision stated explicitly.
3. **Notification System** → Split **High-Priority** (OTPs, receipts) from **Bulk Marketing** into separate queues; check user opt-out preferences before sending; exponential backoff + Dead-Letter Queue.
4. **News Feed** → **Hybrid Fan-out**: Push pre-built Redis timelines for normal authors (`<10k` followers) and Pull-merge celebrity posts (`>1M` followers) at read time.
5. **Payment / Wallet System** → Client **Idempotency-Key**, immutable **double-entry ledger** (`Credits == Debits`), async webhooks, and nightly reconciliation files.
6. **Real-Time Chat** → Persistent **WebSockets** to stateful chat gateways; **Snowflake 64-bit time-ordered IDs**; async push delivery for offline phones.
7. **Hotel / Ticket Reservation** → Short-TTL **temporary holds** (10–15 min) + **optimistic version column (`WHERE version = v`)** or pessimistic row lock so two buyers never claim the last item.
8. **Nearby Places / Uber** → Map `(lat, lng)` to grid cells (**GeoHash** / **Uber H3 hexagons** / **QuadTree**), keep live locations in RAM, always query center + 8 neighbor cells for boundaries.

---

**Next step:** Open the interactive [Capstone Interview Scenarios](./docs/learn/capstone.html), browse the [Guided Study Plan](./docs/guides/study-guide.html), practice the [Top 12 Must-Know Flashcards](./docs/flashcards.html), or keep exact math formulas handy in the [Cheat Sheet](./CHEATSHEET.md).
