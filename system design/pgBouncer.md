# My Notes on PgBouncer and Connection Pooling

## Why I wanted to understand this

The thing I keep coming back to is that database connections are not free. They take time to establish and use resources even when they are mostly idle. With PostgreSQL, a lot of idle connections can still add memory and scheduling overhead, so connection count becomes something I need to think about as an application scales.

Connection pooling helps by keeping a smaller number of database connections open and reusing them across requests. **PgBouncer** is a lightweight pooler for PostgreSQL. I picture it sitting between my application and the database: lots of clients can connect to PgBouncer, and it lends them a database connection when they need one.

From a system-design perspective, I think of PgBouncer as a resource-sharing layer, not just another config setting. It can smooth connection spikes and make scaling more predictable. It also introduces a queue, which means I need to pay attention to how long work waits.

## The connection problem I am trying to solve

Without a pooler, an application commonly opens database connections directly:

```text
Application instances                         PostgreSQL
+----------------------+                 +----------------------+
| API 1: 30 connections|---------------->|                      |
| API 2: 30 connections|---------------->|  Many client sessions|
| Worker: 20 connections|--------------->|  to manage           |
| Admin / jobs / other |---------------->|                      |
+----------------------+                 +----------------------+
```

The first calculation I make is to add up the connection limits across processes and replicas. For example, 20 application replicas with a pool limit of 20 could allow up to 400 direct database connections, before I count background workers, migrations, monitoring, and admin clients.

That does **not** mean all 400 connections are running queries at once. But the database still has to accommodate those sessions. A rollout or autoscaling event can also make many processes connect at once, right when demand is already rising.

My main takeaway: more connections do not automatically mean more throughput. If the database is already saturated on CPU, disk, locks, or another resource, adding concurrent queries can make contention and latency worse.

## How I picture PgBouncer working

PgBouncer accepts client connections and maintains its own pool of server connections to PostgreSQL:

```text
 Many application clients
 +-----------+ +-----------+ +-----------+
 | API pods  | | workers   | | services  |
 +-----+-----+ +-----+-----+ +-----+-----+
       \             |             /
        \            |            /
         +-----------v-----------+
         |       PgBouncer       |
         | client connections   |
         |       queued/shared  |
         +-----------+-----------+
                     |
              fewer server sessions
                     |
         +-----------v-----------+
         |     PostgreSQL        |
         +-----------------------+
```

The application still uses its usual PostgreSQL driver and protocol; PgBouncer sits in the middle and manages the connections on both sides. Depending on the pooling mode, it returns a database connection to the pool after a client session, transaction, or statement.

I find it helpful to keep these two terms separate:

- A client connection is from an application to PgBouncer.
- A server connection is from PgBouncer to PostgreSQL.
- Many clients can share a smaller set of server connections over time.

PgBouncer does not cache results or make a slow query faster. It also does not replace database capacity planning. What it does is manage connections and queue clients when there are more clients than available server connections.

## The three pooling modes

The mode tells PgBouncer when it can hand a server connection to another client. My rule of thumb is to use the most efficient mode the application can safely support:

| Mode | Server connection is returned | Compatibility and typical use |
|---|---|---|
| **Session** | When the client disconnects | Most compatible. The client keeps the same server connection for its whole session, so sharing is limited when clients remain connected but idle. |
| **Transaction** | At the end of each transaction | Common for stateless web APIs. A client can use different server connections across transactions, so state tied to one server session cannot be assumed to persist. |
| **Statement** | After each statement | Most restrictive. Multi-statement transactions are not supported; use only when the application workload and version-specific behavior are known to be compatible. |

For a stateless web service, **transaction pooling** is often the option I would investigate first. The client can stay connected to PgBouncer, while a PostgreSQL connection is needed only during a transaction. It is not a drop-in choice for every application, though.

### The catch: transaction pooling and session state

In transaction mode, one transaction stays on one PostgreSQL connection until it finishes. The next transaction from that client may get a different connection. So I cannot assume session state will still be there from one transaction to the next.

Before choosing this mode, I would check the application and driver for things like:

- Session-level `SET` commands or reliance on session variables. Prefer transaction-local settings where appropriate.
- Temporary tables or other objects that must remain available across transactions.
- Advisory locks whose lifetime or usage assumes a persistent server session.
- Server-side cursors or other features that span transactions.
- Prepared statements. Support and behavior depend on PgBouncer version, configuration, and driver protocol; verify the exact deployed versions and settings.
- Code that starts a transaction on one connection and expects later work to run on that same connection.

If I am unsure, I would keep session pooling for that workload, or change the application deliberately and test it through the same PgBouncer mode I plan to use in production.

## Why this matters in system design

### It decouples application scale from database connections

This is the benefit I find easiest to see: I can have many application clients without needing one PostgreSQL session per client all the time. PgBouncer shares a controlled set of backend connections across that larger client population.

That is particularly useful when API requests do a brief bit of database work, but the application keeps its own connections open and reuses them.

### It puts a limit around database concurrency

Pool sizes give me a practical boundary for how many server connections a workload can use. I can leave room for other database workloads instead of treating PostgreSQL's maximum connection setting as my target.

I need to calculate that limit across **all** poolers and workloads. If I run multiple PgBouncer instances, each can have its own pool. A safe-looking per-instance setting can add up to an unsafe total.

### It absorbs connection bursts

PgBouncer can reuse backend connections instead of making every client establish a new PostgreSQL connection. When the pool is full, extra work waits in the pooler rather than opening more database sessions immediately.

I see this as shifting the failure mode: instead of uncontrolled connection growth, I get a queue I can observe and bound. That only helps if I set sensible timeouts and keep the queue from growing without limit.

### It makes capacity constraints visible

With a pooler, I can see how many clients are connected, how many PostgreSQL servers are active or idle, and how many clients are waiting. Those signals help me tell a connection surge apart from database query saturation.

Pooling makes the capacity limit explicit, but it does not remove it. If requests keep arriving faster than the database can handle them, wait time grows until requests time out or fail.

## A back-of-the-envelope capacity example

Here is a simple example I use to reason about the scale. Say I have 20 service replicas, and each application pool can keep up to 20 connections. Connecting directly to PostgreSQL could mean:

```text
20 replicas × 20 connections per replica = 400 client-to-database connections
```

With PgBouncer in transaction mode, I can still have many client connections to PgBouncer, but a smaller number of PostgreSQL server connections for that database and user. A backend pool of 40 might serve these clients over time if transactions are short and the database can sustain that level of concurrency.

I would not treat **40 as a recommendation**; it is just an example. The right size depends on query cost, transaction duration, CPU and I/O capacity, locks, other workloads, and latency goals. Longer transactions mean the same pool serves fewer transactions per second. If clients wait too long, I would first check whether PostgreSQL can actually handle more concurrent work before increasing the pool.

## The queue and its effect on latency

Pooling controls concurrency, but I need to include its queue in the request's latency budget:

```text
Request arrives
     |
     v
Application work
     |
     v
Wait for PgBouncer server connection  <-- queue time
     |
     v
Execute database transaction          <-- query / lock time
     |
     v
Return response
```

For me, the important point is that total request latency includes application time, pool wait, database execution, and network time. A pool can protect PostgreSQL and still make the user experience worse if clients wait too long.

I would set bounded timeouts at the right layers and make sure they fit together. An application request timeout needs to account for pool wait and query execution; a database statement timeout can cap query execution itself. Unrelated timeout values at every layer make failures harder to diagnose.

## Notes on deployment and configuration

I can deploy PgBouncer as a shared service, alongside application instances, or use a managed option. Each choice changes the number of independent pools, the network path, and what happens if a pooler fails.

The settings and design decisions I would pay attention to are:

- **Pool key:** Pools are commonly separated by database and user. Account for the number of distinct database/user combinations, because each combination can create additional backend pools.
- **Pool size:** Set server connection limits based on database capacity and the total number of PgBouncer instances, not just one instance's configuration.
- **Client limit:** `max_client_conn` limits client connections accepted by PgBouncer; it is not the number of PostgreSQL server connections.
- **Per-database and per-user limits:** Settings such as `max_db_connections` and `max_user_connections` can help enforce aggregate constraints, where supported and appropriate.
- **Reserve capacity:** A reserve pool may help clients get a server connection during short bursts, but it should not become an unplanned path to excessive database concurrency.
- **Authentication and TLS:** Configure client and server authentication deliberately. Protect credentials and use transport encryption according to the network's trust boundaries.
- **Health checks and failover:** Decide how applications discover healthy poolers and how PgBouncer reconnects after a database failover. Existing client connections may be interrupted during failures; applications need appropriate retry behavior.
- **Connection lifetime and recycling:** Use supported lifetime and health-check settings where useful, taking care not to create synchronized reconnect storms.
- **Configuration version:** PgBouncer behavior and options evolve. Check the documentation for the exact version deployed rather than copying options from an unrelated example.

Here is a minimal, illustrative fragment to show the shape of the configuration:

```ini
[databases]
appdb = host=postgres.internal port=5432 dbname=appdb

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 40
```

These are example values only, not a production-ready config. I would also configure authentication, network access, timeouts, logging, and deployment-specific limits. In particular, `default_pool_size` is not a universal target and may apply per pool rather than as one global total.

## What I would monitor

I would monitor PgBouncer and PostgreSQL together. A healthy-looking pooler does not guarantee a healthy database, and database metrics alone may not show how long clients wait for a pooled connection.

The PgBouncer administration console has useful views for this:

- `SHOW POOLS` — client/server counts and waiting clients by pool.
- `SHOW STATS` — traffic and transaction/query statistics.
- `SHOW CLIENTS` and `SHOW SERVERS` — individual client and server connection state.

Exact columns and commands vary by version. I would watch trends in waiting clients, pool utilization, transaction rate, and wait duration, then compare them with PostgreSQL CPU, I/O, active sessions, lock waits, slow queries, and application latency.

Some patterns I would investigate:

- **Many waiting clients, backend pool fully active, database saturated:** The database may be at its sustainable concurrency limit. Optimize queries or reduce work before increasing connection limits.
- **Many waiting clients, backend pool fully active, database underutilized:** Investigate long transactions, lock waits, pool limits, or workload distribution.
- **Few waiting clients, but high request latency:** Look beyond PgBouncer to application time, slow queries, network latency, or other dependencies.
- **A sudden increase in connections after deployment:** Check replica counts, application pool settings, pooler instance count, and reconnect behavior.

I would treat pool waiting as a queue with a service-level objective. A sustained rise in waiting and latency is more useful to alert on than a brief, non-zero count.

## Mistakes I would watch for

1. **Increasing connection limits to hide a slow database.** I could end up with more memory use and contention without more throughput.
2. **Forgetting other pooler instances.** PostgreSQL sees the aggregate backend connection count.
3. **Using transaction mode without testing session-dependent behavior.** Subtle bugs may only appear under load or when a client gets a different backend connection.
4. **Leaving transactions open while doing unrelated work.** Long transactions hold server connections and can cause database-level problems, including prolonged locks or old snapshots.
5. **Treating `max_client_conn` as a backend connection cap.** It limits clients accepted by PgBouncer; server-side pool sizing is separate.
6. **Not planning for pooler outages.** PgBouncer is another dependency and failure domain, so I need suitable redundancy, health checks, and client retry policies.
7. **Retrying every failure immediately.** A retry storm can amplify an incident. I would use bounded retries with backoff and jitter, and avoid retrying non-transient errors.
8. **Expecting pooling to fix slow queries.** Query plans, indexes, locks, and database capacity still matter.

## When I would reach for PgBouncer

PgBouncer seems like a good fit to me when:

- There are many application processes or short-lived client connections.
- The database is seeing too many idle sessions or connection spikes.
- The application uses transaction-scoped work that is compatible with transaction pooling.
- There is a need to impose and observe a deliberate cap on database concurrency.

I would expect less benefit if the workload already has a small, stable connection count, depends heavily on long-lived session state, or has a different bottleneck. A pooler also adds operational work and a network hop, so I would want it to address a real or anticipated scaling problem.

## My design checklist

Before I put PgBouncer into production, I would:

- Estimate the maximum client connections from every application replica and background worker.
- Choose a pooling mode after checking drivers, transactions, and session-level features.
- Size aggregate server connections across all PgBouncer instances and all database/user pools.
- Load-test both normal traffic and burst traffic; measure pool wait as well as query time.
- Set bounded connection, query, and request timeouts that work together.
- Monitor pool waiting and PostgreSQL saturation side by side.
- Test database failover, pooler restart, and application retry behavior.
- Verify configuration options against the deployed PgBouncer version.

## My takeaway

I think of PgBouncer as a lightweight way to share PostgreSQL connections across many application clients. The system-design benefits I care about most are decoupling replica count from database session count, limiting backend concurrency, and making demand and waiting visible.

The main trade-off is that a pooler turns excess demand into a queue. That can protect PostgreSQL, but I still need deliberate sizing, sensible timeouts, compatible pooling semantics, and good monitoring so the queue does not become hidden latency. I would use PgBouncer to manage connection pressure, not as a substitute for query optimization or database capacity planning.

## References I would keep handy

- [PgBouncer documentation](https://www.pgbouncer.org/)
- [PgBouncer configuration reference](https://www.pgbouncer.org/config.html)
- [PgBouncer feature compatibility](https://www.pgbouncer.org/features.html)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)