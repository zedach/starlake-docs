---
id: distributed-queries
title: Distributed queries
description: "How QoD runs one large SELECT on several DuckDB nodes of a pool at once: which statements qualify, how the manager decides, how a run goes and what happens when it fails."
keywords: ["distributed duckdb", "distributed query", "ducklake", "parallel query", "mpp", "stage graph", "exchange"]
---

A pool normally runs each statement on one node, picked by [routing](./routing.md). With distributed queries turned on for a pool, a large read-only `SELECT` over the pool's DuckLake tables can instead run on several of its idle nodes at once: each node reads its own part of the data, the nodes send each other the rows a join or an aggregate needs, and one node assembles the answer. The client sees nothing different: it sends one statement and receives one result, as it would from a single node.

The manager decides per statement. It runs a statement on one node unless it predicts that several nodes answer at least `QOD_SPLIT_MIN_GAIN` times faster, and whenever anything about the run goes wrong before the answer's first byte. Distributing is an optimization, never a requirement: a statement that runs on one node today keeps running there with the same answer.

Turning it on, the ports it needs and its settings are on the operator page, [Distributed queries](../operating/distributed-queries.md).

## Which statements can distribute

A statement is considered only when all of these hold:

- The pool's `split` setting is on (off by default) and the manager-wide switch `QOD_SPLIT_ENABLED` is not turned off.
- It is a lone `SELECT`: not a write, not DDL, not one of several statements sent together, and not inside a client transaction.
- Its tables are DuckLake tables of the pool's own catalog. A statement that reads a federated catalog (Postgres, MySQL, Iceberg), several catalogs, or files by path runs on one node.
- At least two nodes of the pool that may serve reads (role `readonly` or `dual`) are idle, and every such node can exchange rows with the others. Linux and macOS nodes can; Windows nodes cannot, so a pool with any Windows reader never distributes.
- The caller is not already running another distributed query.
- The data is large enough to be worth it: the largest table it reads is over `QOD_SPLIT_MIN_BYTES` (2 GiB by default), and the predicted single-node time reaches `QOD_SPLIT_MIN_SECONDS` (5 s by default).

It does not matter how the statement arrives: FlightSQL, the native Quack front door, MCP `run_sql` and the REST data edge all go through the same router, and the same decision.

### What the planner covers

The planner works from DuckDB's own optimized plan of the statement, so it handles the shapes analytical SQL is made of:

| In the statement | How it runs distributed |
|---|---|
| Equality joins (inner, left, right, full, semi, anti) | The cheapest of: both sides cut on the join key when their files line up; one side, under `QOD_ENGINE_BROADCAST_MAX_BYTES`, sent whole to every node (never the side whose unmatched rows the join returns, so never for a full join); both sides hashed on the key across the nodes |
| Correlated subqueries | As the joins DuckDB's optimizer turns them into, on the correlation keys. One that DuckDB keeps as a dependent join runs on one node (`delim_join`) |
| `NOT IN (subquery)` | Only with the subquery's side, under `QOD_ENGINE_BROADCAST_MAX_BYTES`, sent whole to every node; otherwise gathered on one node for that step |
| Cross products, joins with no equality, uncorrelated scalar subqueries | A side under `QOD_ENGINE_BROADCAST_MAX_BYTES` sent whole to every node; otherwise gathered on one node for that step |
| Aggregates with `GROUP BY` | A partial aggregate per node, hashed on the group keys, then the final aggregate per partition; an aggregate that cannot be split into partials (only `sum`, `count`, `min`, `max`, `avg`, `any_value`, `bool_and` and `bool_or` can, without `DISTINCT` or `ORDER BY`) hashes the rows themselves |
| Aggregates with no `GROUP BY` | A partial per node, then combined on one node |
| `COUNT(DISTINCT x)` with no `GROUP BY` | Hashed on `x`, the counts summed |
| Windows with `PARTITION BY` | Hashed on the partition keys, when every window of that step has the same keys |
| `ORDER BY ... LIMIT n`, `LIMIT n` | The top rows per node, then again on one node |
| `ORDER BY` without `LIMIT`, windows with no `PARTITION BY` | Gathered on one node for that step |
| `UNION ALL` | Concatenated |
| `UNION`, `INTERSECT`, `EXCEPT`, `DISTINCT` | Hashed on every column |
| A CTE read more than once | Computed once, sent to each reader |

A table that reads at most `QOD_SPLIT_SMALL_TABLE_BYTES` (1 GiB by default) once its filters have pruned its files may be read whole by every node that needs it instead of being cut, when that is cheaper.

Not covered, so such a statement runs on one node:

- `GROUPING SETS`, `ROLLUP` and `CUBE`; `ASOF` and `POSITIONAL` joins; recursive CTEs; `TABLESAMPLE`.
- Secure views; strings compared under a collation (a `COLLATE` type or `default_collation`); a `LIMIT` or `OFFSET` that is not a constant.
- Time travel in the statement (`AT (VERSION => ...)`, `AT (TIMESTAMP => ...)`).
- Bound parameters (a prepared statement's `?` or `$name`).
- Volatile functions such as `random()`, whose value would differ on each node. Time functions such as `now()` and `current_date` are fine: the run fixes the instant once and every task reads it.
- Functions that read the session: `current_setting()`, `getvariable()`, `current_schema()`, `current_database()` and their kin, and `current_query()` or `duckdb_prepared_statements()`, which on another node would answer that node's own statement.
- A session that changed one of the settings a task cannot reproduce on another node.
- A column of an `ENUM` type that would have to travel between nodes.
- A plan with more than `QOD_ENGINE_MAX_STAGES` stages.

## How the manager decides

The decision runs before any node is claimed, in two steps.

**The gate** is cheap and runs for every lone `SELECT` on a pool that has distributed queries on. It reads the sizes of the statement's tables from the DuckLake catalog's statistics (kept for 10 s) and stops at the first condition that fails. Its catalog read is bounded by `QOD_SPLIT_GATE_TIMEOUT_MS` (50 ms by default).

**The plan** runs only for a statement past the gate. The manager asks one node (the coordinator, the node routing picked) to bind and optimize the statement as the caller, and the node answers with the plan's facts instead of running it. The manager plans the facts into a **stage graph**: stages of work, how many tasks each stage runs, how each leaf task's table is cut into ranges of its files, and the exchanges between stages (hash, broadcast or gather). It prices that graph and the one-node alternative, and distributes only when:

- the predicted one-node time reaches `QOD_SPLIT_MIN_SECONDS`, and
- the predicted distributed time is at least `QOD_SPLIT_MIN_GAIN` (1.5 by default) times faster.

The facts call and the planner together are bounded by `QOD_SPLIT_PLAN_TIMEOUT_MS` (500 ms by default). Past either bound the statement runs on one node.

### Learning

The cost model prices reading at a rate in seconds per GiB and moving rows at a throughput in bytes per second. Both are learned as the pool runs:

- A statement's **shape** (its SQL with the constants taken out) gets a reading rate from its recent successful runs that read at least 64 MiB and could only answer once everything was read (an aggregate, `DISTINCT`, `ORDER BY`, a top-n or a window), so their time measures the read. A shape with no history takes its pool's rate, and a pool with none takes `QOD_SPLIT_DEFAULT_SEC_PER_GIB`. The manager reloads shape rates from statement history when it starts.
- The **exchange throughput** of a pool is learned from the streams its distributed runs send.

Rates are kept in each manager's memory, per pool, so each HA replica learns its own. A restarted manager reloads shape rates from statement history and starts the exchange throughput from its default. `QOD_SPLIT_LEARN=false` turns learning off: every decision then depends only on the configuration and the tables' sizes, which makes decisions reproducible.

A shape whose distributed run failed, or ran out of time, **cools down**: it runs on one node for `QOD_SPLIT_COOLDOWN_MIN` minutes (60 by default) before the manager tries again. So does a shape whose completed run was measured less than `QOD_SPLIT_MIN_GAIN` times faster than one node, or whose one-node time came under `QOD_SPLIT_MIN_SECONDS`. A refusal because of the caller's own rights, a table that changed since the plan (`plan_drift`), a kill and a decision that timed out do not cool the shape.

One known limit: DuckDB cannot estimate how many groups a `GROUP BY` yields over a DuckLake table. When its estimate is no better than a guess, the planner assumes few groups. A `GROUP BY` on a nearly unique key over a large table is then distributed and moves almost every row between nodes, which may be slower than one node.

## How a run goes

1. The manager claims the coordinator and the idle nodes the graph needs. A claimed node takes no other statement until its part of the run is done: the other nodes once the last stage before the final one ends, the coordinator once the answer is closed.
2. The coordinator renders each task's SQL from the stage graph. Each task is an ordinary statement that runs **as the caller**, under a session handle of its own that names the caller.
3. The manager pins the DuckLake snapshot the plan was made at, so every task reads the same version of every table.
4. Leaf tasks read their range of a table's files. Each task sends its rows straight to the nodes of the next stage, node to node over Arrow Flight, on each node's **exchange port**. The manager never relays rows.
5. A stage starts once every task feeding it has finished. The final stage runs on the coordinator and its result goes back to the client exactly as from a single node.
6. Every node's exchange is closed when its part of the run is done, whatever the outcome.

### When something fails

If a run ends before the first byte of its answer reaches the client (a task fails, a stream between nodes breaks, a node restarts, the run takes too long), the manager **reruns the statement on one node** and the client gets that answer. It never sees the failed run, only a longer wait. The statement's history row records the run as `engine_rerun` with the reason.

A run is bounded by `QOD_ENGINE_RUN_TIMEOUT_SEC` (one hour by default). Past it before the answer started, the statement reruns on one node; past it after the answer started, the answer is cut, the statement fails and it does not run again.

Killing the statement (`qod statement kill`, or revoking the token it runs under) cancels every task of the run and closes the exchanges. A killed run is not rerun, and neither is a run one of whose tasks was cancelled on its node.

## Security

Distributing a statement does not widen what its caller may read:

- Every task runs as the caller, and each node decides it with the caller's grants, exactly as for a single-node statement. A task the node refuses ends the run and the statement reruns on one node, where it is refused the same way.
- Only leaf tasks name tables, so the caller's [column and row policies](../operating/rbac-model.md) apply where the rows are read. Later stages only see rows that already passed them. Masked columns are never used to cut a table.
- Streams between nodes carry a credential signed for the receiving node and expire with the run. A node takes rows only for a run the manager opened on it.
- The plan is made from table statistics before row policies apply, so its shape can depend on rows a policy hides. For a principal holding column or row policies the manager therefore withholds the shape: their history shows that a statement ran distributed and its compute time, never its stages, tasks or profile, and the per-run metrics that would describe it are not recorded.
- Neither a task's SQL nor a node's error text for a task is logged or recorded.

## What users see

Nothing changes in the result. In statement history (Audit > Statements for admins, Profile > Recent statements for everyone), a distributed statement carries a pill: `N stages · engine` for a completed run, `reran on one node` when the run fell back, or `distributed` when the shape is withheld. Clicking a statement opens its detail; for a distributed run it shows the stage graph, with each stage's operators, how its tables were cut and the bytes each exchange moved, above a timeline of every task on every node. The same profile is available as JSON from `qod history run <id>` (admins) and `qod profile statement-run <id>` (your own statements).

A distributed run's **compute time**, the sum of its tasks' durations (and of the one-node rerun, if any), is recorded on its history row and reported as `computeMs` in the admin usage rollups (`qod usage`, see [usage accounting](../administration/usage-accounting.md)).
