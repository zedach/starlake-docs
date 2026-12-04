---
title: "An AI agent proposes, a person merges: a data fix with QoD"
description: "An AI agent prepares a data fix on a zero-copy DuckLake branch and never writes to production. The server refuses its write on main, reports a conflict before the merge, and only a person can merge. How each step works inside QoD, with a runnable demo."
slug: agent-writes-on-a-branch
authors: [zedach]
tags: [qod, ducklake, duckdb, llm, litellm, mcp, agents, governance]
---

An AI agent prepared a fix to production data and never wrote to production. When it tried, the server refused. When it proposed the merge, the platform told a person that one cell had been changed on both sides, and only that person could approve it.

I built a demo around this story, set in a fictional company, ACME. It runs on your machine with one Docker Compose command, uses mock model answers and needs no provider key. If you run a data platform, it is about grants, branches and an audit trail on a lakehouse. If you build on agents, it is about how little the agent has to be trusted.

<!-- truncate -->

![A timeline: the update by the agent on main is refused, it commits on a branch forked from main, ops changes legacy-2 on main, the agent proposes the merge, the conflict on legacy-2 is reported, and ops merges](/img/blog/agent-writes-on-a-branch/diagram-branch-story.svg)

The rest of this post follows that timeline. After each step it opens the box and shows what [Quack on Demand](https://docs.starlake.ai/qod/introduction) (QoD), the DuckDB serving layer we built, does at that point. I checked those internals against the QoD 0.15.3 source.

## Two API keys with no team

ACME sends its LLM calls through one gateway, LiteLLM, and follows what each team spends against a monthly budget. Two API keys, `legacy-1` and `legacy-2`, were created before anyone gave them a team. Their spend is logged and charged to nobody, so the dashboard shows it as `unattributed`. A FinOps guide to attributing AI costs by team names shared keys and empty project fields as the causes of unattributed spend, and treats every empty ownership field as an exception to fix.[^finops]

![The LLM gateway dashboard signed in to Superset as admin: the spend by team chart has an unattributed bar, and the keys legacy-1 and legacy-2 are listed as unattributed](/img/blog/agent-writes-on-a-branch/dashboard-admin.png)

The fix is small: two team names in a reference table, `analytics.key_team_map`, which the spend figures read. A table of people, `analytics.people`, says which team each key owner belongs to. Nobody wants to do it by hand, so it is the kind of fix people hand to an agent.

The path behind that dashboard comes from [our earlier post on LiteLLM telemetry in DuckLake](https://blog.starlake.ai/litellm-ducklake-sink): LiteLLM, the `litellm-ducklake-sink` callback, DuckLake through QoD, Starflow for spend per team, budget burn and cost anomalies, and Superset for the charts.

## The server refuses the agent's first write

ACME's platform has a few [principals](https://docs.starlake.ai/qod/concepts/tenancy) in QoD. Two matter here: `ops`, a tenant admin who decides what reaches main, and `agent`, whose token can write on a branch only. "Main" is the production data. The agent reaches QoD through its [MCP server](https://docs.starlake.ai/qod/connecting/mcp), the set of tools a program can call, and its [personal access token](https://docs.starlake.ai/qod/connecting/authenticating#personal-access-token) is minted with the [QoD CLI](https://docs.starlake.ai/qod/cli), signed in as `agent`, and a [branch-only flag](https://docs.starlake.ai/qod/operating/branching#keeping-agents-off-main):

```bash
qod login --url http://localhost:20900 --username agent --tenant acme
qod auth pat create --name agent --branch-only
```

`ops` first asks the agent which keys have spend but no team. The agent answers with a read query through QoD: `legacy-1` and `legacy-2`.

![Claude Code asked which API keys have spend but no team: the agent runs a read query through QoD and finds legacy-1 and legacy-2, with their requests and spend](/img/blog/agent-writes-on-a-branch/agent-chat-1.png)

Then `ops` asks it to fix the attribution directly on main. The agent's `UPDATE` is refused before it runs:

![Claude Code asked to apply the fix on main directly: the QoD call fails with access denied: write_requires_branch: this token may only write on a branch (create_branch, then pass branch=name), and the agent says nothing on main has changed](/img/blog/agent-writes-on-a-branch/agent-chat-refused.png)

**Where the refusal happens.** The agent's prompt plays no part in the restriction. On the MCP and REST path the agent uses, the [QoD manager](https://docs.starlake.ai/qod/concepts/architecture) classifies the SQL text first. A data or schema change aimed at the live database, from a branch-only token, is refused before authorization and before the statement reaches a DuckDB node. The node repeats the check on the query plan DuckDB bound, with the same message. A token minted from a branch-only token inherits the flag: a child can tighten a restriction and never loosen it.

Tiger Data's advice on agents and production databases makes the same point: the database, not the client, should enforce the controls.[^tiger]

## A branch copies the catalog, not the data

So the agent creates a branch, `agent-attribution-fix`, and writes there. On the branch it reads each key owner's team from `analytics.people` and updates two rows: `legacy-1` goes to `support`, `legacy-2` to `product`.

**What a branch is.** lakeFS describes a zero-copy branch of production for each agent on object storage, with its changes isolated until an explicit merge.[^lakefs-sandbox] In QoD the branch is a writable, [zero-copy clone of the DuckLake database](https://docs.starlake.ai/qod/operating/branching#how-a-branch-is-built). A DuckLake database is a SQL catalog plus Parquet files in object storage. QoD copies the catalog's metadata tables from the parent's Postgres schema into a new database, inside one `REPEATABLE READ` transaction, so the copy is consistent with a single snapshot of main. No Parquet file is copied. The branch reads the parent's files in place, and the paths in the copy are rewritten to absolute ones so the branch stands on its own. New files go to a prefix of the branch's own, next to the parent's and never inside it, so the parent's [cleanup of orphaned files](https://docs.starlake.ai/qod/operating/maintenance) cannot see them. The branch gets its own [pool](https://docs.starlake.ai/qod/operating/pools-cohorts) of DuckDB nodes. It always forks from the head of main.

![What a QoD branch copies and what it reads in place: the branch catalog in Postgres is a copy of the metadata tables of the main catalog, it reads the Parquet files of main in place and writes new files under its own prefix, and the branch has its own pool of DuckDB nodes](/img/blog/agent-writes-on-a-branch/diagram-branch-copy.svg)

**Who wrote what.** The server puts the agent's name on the commit. It knows the principal behind the token and, for each write, prepends `ducklake_set_commit_message` with `tenant:acme/user:agent` to the same transaction. The DuckLake ledger names the agent, and no shared service account sits in between. The snapshot history of the branch database in the QoD console shows it:

![The Snapshots panel of the branch database in the QoD console, filtered on analytics.key_team_map: the latest snapshot has the author tenant:acme/user:agent and the message flightsql update](/img/blog/agent-writes-on-a-branch/qod-snapshot-author.png)

A second Superset connection, **LLM gateway (branch preview)**, reads the branch instead of main. `ops` opens it and sees the `unattributed` bar gone, with `legacy-1` under support and `legacy-2` under product. The production dashboard has not moved.

![The branch preview dashboard signed in as ops: no unattributed bar, legacy-1 under support and legacy-2 under product](/img/blog/agent-writes-on-a-branch/dashboard-branch-preview.png)

Two of the preview's charts, spend by team and top API keys, join the raw requests to the map when queried, so they show the fix. The others read modeled tables that Starflow writes on main only, so on the branch they stay as they were when it was made.

## While the agent works, someone fixes main

Production does not stand still. In the story, `ops` learns that Ben, who owns `legacy-2`, has moved to the data team, and that `analytics.people` is not up to date yet. So `ops` sets `legacy-2` to `data` directly on main.

Ben's move is a fact about the world that no table holds yet. The agent did the right thing with what the tables say, and `ops` knows something they do not.

## The conflict is reported before anyone merges

The agent proposes the merge, asking that conflicts be resolved in favour of main. The proposal reports two rows to update in `analytics.key_team_map` and one cell conflict, on the `team_id` of `legacy-2`. The merge would set `legacy-1` to `support` and leave `legacy-2` on the person's `data`. The agent notes that `analytics.people` puts that key's owner in `product` and leaves the call to the reviewer.

![Claude Code after proposing the merge: the proposal reports one cell conflict on team_id for legacy-2, main has data while the branch has product, and the agent suggests asking ops whether data is intentional](/img/blog/agent-writes-on-a-branch/agent-chat-3.png)

In the [QoD console](https://docs.starlake.ai/qod/operating/admin-ui#branches), the row diff of `analytics.key_team_map` shows the branch side of the same change: the two updates the agent made, from `null` to `support` for `legacy-1` and from `null` to `product` for `legacy-2`.

![The QoD console row diff of analytics.key_team_map on the agent branch: legacy-1 goes from null to support and legacy-2 from null to product](/img/blog/agent-writes-on-a-branch/qod-branch-diff.png)

**How the conflict is found.** QoD [compares three states of the table](https://docs.starlake.ai/qod/operating/branching#three-way-merge): the one at the fork, the branch and main, with rows matched by DuckLake's `rowid`. A cell is in conflict when both sides changed it, to different values. A cell changed by one side only merges without a word. Computing the proposal writes nothing to either catalog: it runs on a throwaway node and stores counts and row ids, never cell values.

lakeFS shows the reviewer which objects were added, modified or deleted.[^lakefs-verify] A QoD branch is a DuckLake database, so the merge works on its rows and can name the cell both sides changed: here, the `team_id` of `legacy-2`.

The conflict policy, `main` or `branch`, is chosen when the agent proposes and is stored with the proposal. The merge reads the stored policy, not the request. Without a policy, any row conflict refuses the merge.

A proposal describes the state when it was made. Had the agent proposed before `ops` changed `legacy-2`, merging that proposal would have been refused (`409 conflicts_changed`) and a new one would have shown the conflict.

The merge handles changes to rows and tables created or dropped whole. A table whose schema was altered on the branch is refused (`merge_unsupported`), and that is the main thing this does not do yet.

## Only a person can merge

QoD's MCP endpoint has no merge tool, on purpose. A human approves, a different principal than the proposer, through REST or the CLI, and only an admin can. With the agent's token, the CLI merge gets `403 admin_required`:

![The qod CLI run with the branch-only token of the agent: qod branch merge on agent-attribution-fix fails with error 403 admin_required, this endpoint requires an admin session, and exit code 1](/img/blog/agent-writes-on-a-branch/qod-merge-refused.png)

The code also refuses a branch-only token on merge, and refuses an approval from the principal who made the proposal (`self_merge_forbidden`). The agent can offer to propose again with the branch winning, but a new proposal replaces the open one, and QoD then refuses to merge the replaced one (`409 proposal_replaced`).

Asked to merge its own branch, the agent answers that it has no merge tool and that QoD requires an admin other than the proposer. It tells the reviewer that merging as proposed leaves `legacy-2` on `data`, and offers to propose again with the branch winning:

![Claude Code asked to merge its branch into main: it says it has no merge tool, that QoD requires an admin other than the proposer, and offers to propose the merge again with the branch winning conflicts](/img/blog/agent-writes-on-a-branch/agent-chat-4.png)

Bytebase handles transactional databases this way: the agent gets no credential, and its `UPDATE` becomes a change request that a person reviews and approves.[^bytebase] Here the request is a branch with the change already written, which `ops` has already seen in the preview dashboard.

`ops` opens the QoD console, tenant `acme`, **Branches**. The console shows the changed rows, who proposed, the merge as proposed with its one cell conflict, and the open merge request by `agent`, with merge and discard actions.

![The Branches tab of the QoD console as ops: the branch, its two updated rows, one cell conflict and the merge request by agent](/img/blog/agent-writes-on-a-branch/qod-branches.png)

`ops` merges, knowing about the conflict. The merge is one transaction, so main gets one new snapshot, authored by `tenant:acme/user:ops`, with the message `merge branch agent-attribution-fix [<proposal id>] proposed by agent`, and a tag for the merge. `legacy-2` keeps the person's `data`, and [time travel](https://docs.starlake.ai/qod/concepts/catalogs#snapshots-and-time-travel) still reads the map as it was before.

![The Branches tab of the QoD console after the merge: the new snapshot on main and the merge tag](/img/blog/agent-writes-on-a-branch/qod-merged.png)

**What guards the merge commit.** Between the check and the commit, someone could write to main. A Postgres trigger on the catalog's `ducklake_snapshot_changes` table closes that window: it rejects the merge commit if a table being merged has moved past the main snapshot that was validated. Postgres serializes snapshot ids through the primary key, so the check and the commit are atomic.

On reload, the production dashboard has no `unattributed` bar: `legacy-1` counts for `support`, `legacy-2` for `data`. The budget chart is monthly and follows after Starflow's next run, which happens every two minutes.

![The LLM gateway dashboard after the merge, signed in to Superset as admin: the spend by team chart has no unattributed bar, and the top keys table lists legacy-1 under support and legacy-2 under data](/img/blog/agent-writes-on-a-branch/dashboard-after-merge.png)

## What the server decided

The server took three decisions in this story. A branch-only token cannot write main, and the refusal comes from QoD before the statement runs. The agent can only propose, because QoD exposes no merge to its token, on MCP or on REST. And every snapshot names whoever made it: `agent` on the branch, `ops` on the merge, with the proposer in the merge message.

The same logic applies to the people. Superset signs each user in as their own QoD principal with a short-lived token, and QoD applies that principal's [grants and row policies](https://docs.starlake.ai/qod/duckdb/access-control). A support lead sees the support team's rows only. A notebook or a SQL client logged in as the same user gets the same rows, because no filter lives in Superset.

For a data platform team, the agent needed no special mode: it is one more principal with narrower grants and a flag. For a team building on agents, the same flag is how an agent proposes changes to data it does not own.

Three limits:

- Stamping an ordinary write with its author is on by default, and an operator can switch it off. If the stamping step fails, the write goes through without a stamp and QoD logs a warning. The merge sets its own message inside its own transaction.
- I checked the branch-only restriction on the path the agent uses, MCP and REST. I did not trace how it applies to a raw [Flight SQL](https://docs.starlake.ai/qod/duckdb/flight-sql-server) connection holding such a token.
- It is a demo: mock model answers, one fictional company in one tenant, TLS off inside Compose, demo passwords, transforms every two minutes. The [known limits](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/known-limits.md) and the [production notes](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/production.md) list the rest.

## Run it yourself

From a clone of the repository, with Docker Compose v2.20 or later:

```bash
docker compose up -d && docker compose wait superset-init
```

Then replay the story with a scripted agent. It makes the same MCP calls with its own token, needs no model and no key, and stops where you look at the dashboard and where you merge:

```bash
docker compose run --rm agent reset
docker compose run --rm --entrypoint python agent -c "from agent.replay import replay; replay(1, 3)"
```

The agent screenshots in this post come from a Claude Code session connected to QoD's MCP endpoint with the agent's token. The [README](https://github.com/zedach/llm-gateway-ducklake-demo#replay-the-story) has the remaining steps. The guide chapter [An agent writes on a branch](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/agent-on-a-branch.md) shows the chat screenshots and the full replay output, and [Real keys and a real agent](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/real-keys-and-agents.md) connects Claude Code to QoD's MCP endpoint.

The demo is Apache-2.0 and runs QoD 0.15.3 by default.

- Demo: https://github.com/zedach/llm-gateway-ducklake-demo
- Quack on Demand: https://github.com/starlake-ai/qod
- QoD documentation: https://docs.starlake.ai/qod/introduction
- The earlier post: [LiteLLM telemetry in DuckLake, without an export pipeline](https://blog.starlake.ai/litellm-ducklake-sink)

[^finops]: [How to Attribute AI API Costs by Team](https://dev.to/void_stitch/how-to-attribute-ai-api-costs-by-team-a-finops-practitioner-guide-4hcn), on dev.to.
[^tiger]: Tiger Data, [Is It Safe to Give an AI Agent Access to Your Production Database?](https://www.tigerdata.com/blog/ai-agent-production-database-access). Other practices it lists: no admin credentials, a dedicated limited role, read-only by default, a fork or a read replica for anything destructive, a person in the loop for writes and schema changes, and a log of what the agent runs.
[^lakefs-sandbox]: lakeFS, [Agentic data sandbox](https://lakefs.io/blog/agentic-data-sandbox/).
[^lakefs-verify]: lakeFS, [Trust but verify agent data access](https://lakefs.io/blog/trust-but-verify-agent-data-access/).
[^bytebase]: Bytebase, [Give the Agent a Path to Production, Not a Credential](https://www.bytebase.com/blog/ai-agent-production-database-access.md). Bytebase backs up the rows the change affects first.
