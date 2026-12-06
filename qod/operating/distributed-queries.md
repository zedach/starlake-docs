---
id: distributed-queries
title: Running distributed queries
sidebar_label: Distributed queries
description: "Turn on distributed queries for a pool, open the node exchange port on each runtime, tune the decision and watch runs through history and metrics."
keywords: ["distributed duckdb", "distributed query", "exchange port", "split", "pool settings"]
---

This page is the operator's side of [distributed queries](../concepts/distributed-queries.md): how to turn them on for a pool, what the nodes need, the settings that drive the decision, and how to see what happened to a statement.

## Requirements

- **A DuckLake database.** Only tables of the pool's own DuckLake catalog are distributed. Pools of `duckdb-file` and `memory` databases, and statements over federated catalogs, always run on one node.
- **At least two nodes that serve reads.** A run needs two or more idle nodes of role `readonly` or `dual`. Writers (`writeonly`) never take part. A pool whose readers are all busy runs its statements on one node, as before, so distributed queries pay off on pools with spare readers: size the pool, or give it an [autoscale band](./autoscaling.md), with that in mind.
- **Linux or macOS nodes.** The nodes stream rows to each other over Arrow Flight, which the Linux and macOS builds of `qod-node` serve and the Windows build does not. A pool with any reader that cannot exchange runs every statement on one node (reason `no_exchange`).
- **Nodes of the manager's release.** The engine needs the node protocol of the same release: restart every node after upgrading the manager. On a fleet, upgrade `qod fleet join` on every server too.
- **The exchange port open between nodes** (below).

## Turning it on

Distributed queries are off on every pool until a tenant admin or a superuser turns them on:

```bash
qod pool set-split --tenant acme --db sales --pool bi --split      # on
qod pool set-split --tenant acme --db sales --pool bi --no-split   # off
```

The same through REST and MCP:

```bash
curl -X POST "$QOD/api/pool/setSplit" -H "X-API-Key: $QOD_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"tenant":"acme","tenantDb":"sales","pool":"bi","split":true}'
```

MCP admins call the `set_pool_split` tool with `database`, `pool` and `split`. A pool can also be created with it on (`split: true` on `pool/create`), and a [manifest](./manifest.md) carries `split` per pool, so an export and import keep it; a manifest from an earlier release imports with it off.

The change applies from the pool's next statement, on every HA replica, without restarting anything. `pool/list` and `pool/status` show the pool's `split` value. Each change is audited as `pool.setSplit`.

**The kill switch.** `QOD_SPLIT_ENABLED=false` runs every statement of every pool on one node, whatever the pools say. Set it the same on every HA replica.

## Network: the exchange port

During a run the nodes of a pool send each other rows directly, on each node's **exchange port**: its node port plus one, on every runtime. The manager does not relay rows, so the nodes must reach each other on that port. Every stream carries a credential signed for the receiving node, which accepts rows only for a run the manager opened on it.

| Runtime | What to do |
|---|---|
| Local (`qod start`, `qod serve`, the single container) | Nothing: the nodes run on one host. The manager takes node ports in pairs from `QOD_MIN_PORT`..`QOD_MAX_PORT` (21900 to 22500), so the range holds half as many nodes as before. |
| [Fleet](./deploy-fleet.md) | Open each server's node port and the port above it between the servers (21900 and 21901 by default). A worker container publishes both with the same numbers: `-p 21900:21900 -p 21901:21901`. Several workers on one host take ports two apart (21900, 21902, ...). `qod fleet join` refuses a `qod-node` that cannot exchange. |
| [Kubernetes](./deploy-kubernetes.md) | Each node pod and its Service get a second port named `exchange`, the quack port plus one (8081 with the chart's defaults). With `networkPolicy.enabled`, the chart's policies let node pods of the release namespace reach each other on it; a NetworkPolicy of your own must do the same. |

A port nothing listens on, or a firewall in the way, fails the run's streams; the statement then reruns on one node (reason `exchange_send_failed`) and its shape [cools down](#cooldown), so a blocked port shows as slow statements and a rising `qod_split_fallback_total{reason="exchange_send_failed"}`, not as errors.

## Settings

Every setting is manager-wide and takes a `QOD_*` environment variable; see the [configuration reference](../reference/configuration.md). The defaults suit most pools: the ones worth knowing first are the size threshold, the time threshold and the gain.

### The decision (`quack-on-demand.split`)

| Env var | Default | What it does |
|---|---|---|
| `QOD_SPLIT_ENABLED` | `true` | Kill switch: `false` runs every statement on one node. |
| `QOD_SPLIT_MIN_BYTES` | 2 GiB | A statement whose largest table is not larger stays on one node. |
| `QOD_SPLIT_MIN_SECONDS` | `5.0` | A statement predicted to take less on one node stays there. |
| `QOD_SPLIT_MIN_GAIN` | `1.5` | How many times faster the distributed run must be predicted to be. |
| `QOD_SPLIT_DEFAULT_SEC_PER_GIB` | `2.5` | Reading rate assumed for a pool before it has measured any. |
| `QOD_SPLIT_SMALL_TABLE_BYTES` | 1 GiB | A table that reads up to this size once its filters have pruned its files may be read whole by every node that needs it instead of cut. |
| `QOD_SPLIT_MAX_OVERLAP` | `1.5` | How many times the files one node would open the tasks may open together when a table is cut. |
| `QOD_SPLIT_COOLDOWN_MIN` | `60` | Minutes a statement shape stays on one node after a failed or unprofitable run. `0` turns cooldowns off. |
| `QOD_SPLIT_GATE_TIMEOUT_MS` | `50` | Bound on the gate's read of table sizes. Every lone `SELECT` of a split pool may wait it, so keep it small. |
| `QOD_SPLIT_PLAN_TIMEOUT_MS` | `500` | Bound on the planning call and the planner together, for statements past the gate. |
| `QOD_SPLIT_LEARN` | `true` | `false` stops learning rates from runs and history, so decisions depend only on these settings and the tables' sizes. |

Both timeouts accept 1 to 60000 ms; the manager refuses to start outside that range. Past either, the statement runs on one node (reason `timeout`) and is decided again next time. Set `QOD_SPLIT_PLAN_TIMEOUT_MS` from what decisions take on your pools, read from `qod_split_decide_duration_ms` (below).

### The engine (`quack-on-demand.engine`)

| Env var | Default | What it does |
|---|---|---|
| `QOD_ENGINE_MAX_STAGES` | `32` | A plan needing more stages runs on one node. |
| `QOD_ENGINE_MAX_WORKERS` | `256` | Most nodes one run uses, 2 to 256. |
| `QOD_ENGINE_BROADCAST_MAX_BYTES` | 1 GiB | Largest estimated input the planner sends whole to every task of a stage instead of hashing both sides. |
| `QOD_ENGINE_TARGET_PARTITION_BYTES` | 512 MiB | Bytes a hash exchange aims to put in each partition. Partitions per exchange stay between the run's node count and four times it. |
| `QOD_ENGINE_RUN_TIMEOUT_SEC` | `3600` | Longest a run may take, 1 to 86400 s. Past it before the answer starts, the statement reruns on one node; after, it fails. Every credential a run signs expires then, so node clocks must agree with the manager's. |

### Cooldown

A shape (a statement with its constants taken out) whose run failed, whose plan the coordinator refused to render, or whose run hit `QOD_ENGINE_RUN_TIMEOUT_SEC` runs on one node for `QOD_SPLIT_COOLDOWN_MIN` minutes. So does a shape whose completed run did not pay off: measured less than `QOD_SPLIT_MIN_GAIN` times faster than one node, or with a one-node time under `QOD_SPLIT_MIN_SECONDS`. A refusal of the caller's rights (`task_refused`), a decision or setup call that timed out (`timeout`), tables that changed under the plan (`plan_drift`) and a kill do not cool it. Cooldowns and learned rates live in each manager's memory, so each HA replica keeps its own. A restart clears them, except the shape rates, which a starting manager reloads from statement history.

### Authorization budget

Each task of a run is a statement under a session handle of its own, as the caller. One run counts as `2 + T` statements, T being its tasks (the final stage included), against the replica's handle budget of about `QOD_AUTHZ_HANDLE_CONTEXTS_MAX / 360` tenant statements per second (see [Observability](./observability.md)). A run with two producer stages of three tasks each and its final stage counts as 9.

## Seeing what happened

**Statement history.** Each statement's row records how it ran: `runMode` is `one_node`, `engine` (distributed, answered or killed) or `engine_rerun` (fell back to one node after the run started); `splitReason` says why a statement did not distribute or why its run fell back; `fragments` is the stage count, `tasks` lists each task's node, mode (`stage` or `final`), duration and outcome, and `computeMs` sums every task's time and the rerun's. In the console the Statements list marks distributed runs with a pill, and a row's detail shows the run's stage graph and node timeline.

```bash
qod --json history statements --tenant acme --pool bi   # runMode, splitReason, tasks per row
qod history run <statement id>                          # the run's profile (admins)
qod profile statement-run <statement id>                # your own statement's profile
```

The profile (`GET /api/history/statements/{id}/run`, `GET /api/profile/statements/{id}/run`) lists each stage's operators with DuckDB's estimates, how its tables were cut, each exchange's kind, keys and bytes, and every task's node, start, duration, rows, bytes sent and outcome. It holds no SQL and no row value except the bounds of a cut. For a principal holding column or row policies the shape is withheld: their rows carry the run mode and compute time only, and their run has no profile.

**Metrics** (tenant and pool labels on every series; see the [metrics reference](../reference/metrics.md#distributed-query-metrics)):

- `qod_split_decisions_total{decision, basis}` and `qod_split_fallback_total{reason}`: how statements were decided, and why each one that ran on one node did.
- `qod_split_decide_duration_ms{outcome}`: time spent planning statements past the gate.
- `qod_split_gain`: the measured speedup of completed runs: their shape's predicted one-node time (for a shape with no rate of its own, the sum of the run's task durations) over the run's time.
- `qod_engine_runs_total{outcome}` (`completed`, `rerun`, `failed`), `qod_engine_tasks_total{outcome}`, `qod_engine_stages`, `qod_engine_exchange_bytes` and `qod_engine_stream_bytes_per_sec`: what runs did and how fast rows moved between nodes.
- `qod_engine_writer_refusals_total{code}`: plans the coordinator refused to render.
- `qod_node_exchange_runs` and `qod_node_exchange_partitions` per node: what each node's exchange holds. Both return to 0 once every run is closed; a node that keeps a non-zero value with no run in progress is worth a look.

## Why a statement ran on one node

`splitReason` in history and the `reason` label of `qod_split_fallback_total` use these values. Most are the decision working as intended.

| Reason | Meaning |
|---|---|
| `not_a_lone_select` | A write, DDL, several statements together, or a statement inside a transaction. |
| `unknown_size` | The statement reads something other than DuckLake tables of the pool's catalog (a federated catalog, a file, a table function), the database is not DuckLake, or the tables' sizes could not be read. |
| `not_worth_it` | Too small (`QOD_SPLIT_MIN_BYTES`, `QOD_SPLIT_MIN_SECONDS`) or not enough faster (`QOD_SPLIT_MIN_GAIN`). |
| `one_node_cheaper` | The best distributed plan is predicted to be no faster than one node (for example when a filter keeps only a few files). |
| `nodes_busy` | Fewer than two idle readers at decision time, or when the run claimed them. |
| `caller_busy` | The caller already has a distributed query running. |
| `no_exchange` | A reader of the pool cannot exchange (a Windows node). |
| `cooling_down` | A recent run of the same shape failed or did not pay off ([Cooldown](#cooldown)). |
| `timeout` | A decision bound, or a call during the run's setup, was exceeded. |
| `planner_busy` | The pool's catalog reader was busy. |
| A planner refusal | A shape the engine does not cover: `grouping_sets`, `caller_time_travel`, `parameters`, `volatile_function`, `session_dependent_function`, `statement_text_function`, `session_setting`, `secure_view`, `collated_column`, `delim_join`, `exchange_type`, `too_many_stages`, `multi_catalog` and others. |
| `task_refused` | A node refused one of the caller's tasks; the one-node rerun is refused the same way. |
| `task_failed`, `exchange_send_failed`, `exchange_incomplete`, `exchange_open_failed` | The run broke (a task error, a stream that could not be sent or was cut, a node that would not open its exchange). Check the exchange port between nodes. |
| `plan_drift` | The tables changed between planning and the run. |
| `plan_refused`, `plan_failed` | The coordinator refused the planning call (the caller's statement or the pool's `USE`) or to render the plan, or the plan could not be made (a failed call or catalog read). |
| `run_timeout` | The run passed `QOD_ENGINE_RUN_TIMEOUT_SEC`. |

A run that ends with one of these reasons cools the shape down for `QOD_SPLIT_COOLDOWN_MIN`: `task_failed`, `exchange_send_failed`, `exchange_incomplete`, `exchange_open_failed`, `exchange_type`, `plan_refused` (the coordinator refused to render the plan), `plan_failed` (the run's setup failed) and `run_timeout`. The same reasons given by the decision, before the manager claimed any node, do not.
