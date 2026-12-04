---
title: "An AI agent proposes, a person merges: a data fix with QoD"
description: "An AI agent prepares a data fix on a zero-copy DuckLake branch and never writes to production. The server refuses its write on main, reports a conflict before the merge, and only a person can merge. How each step works inside QoD, with a runnable demo."
slug: agent-writes-on-a-branch
authors: [zedach]
tags: [qod, ducklake, duckdb, llm, litellm, mcp, agents, governance]
---

An AI agent prepared a fix to our production data and never wrote to production. When it tried, the server refused. When it proposed the merge, the platform told a person that one cell had been changed on both sides, and only that person could approve it.

I built a demo around this story. It runs on your machine with one Docker Compose command, uses mock model answers and needs no provider key. If you run a data platform, it is about grants, branches and an audit trail on a lakehouse. If you build on agents, it is about how little the agent has to be trusted.

<!-- truncate -->

![A timeline: the update by the agent on main is refused, it commits on a branch forked from main, ops changes legacy-2 on main, the agent proposes the merge, the conflict on legacy-2 is reported, and ops merges](/img/blog/agent-writes-on-a-branch/diagram-branch-story.svg)

The rest of this post follows that timeline. After each step it opens the box and shows what [Quack on Demand](https://github.com/starlake-ai/qod) (QoD), the DuckDB serving layer we build, does at that point. I checked those internals against the QoD 0.15.3 source.

## Two API keys with no team

acme is a fictional company. It sends its LLM calls through one gateway, LiteLLM, and follows what each team spends against a monthly budget. Two API keys, `legacy-1` and `legacy-2`, were created before anyone gave them a team. Their spend is logged and charged to nobody, so the dashboard shows it as `unattributed`.

![The LLM gateway dashboard signed in to Superset as admin: the spend by team chart has an unattributed bar, and the keys legacy-1 and legacy-2 are listed as unattributed](/img/blog/agent-writes-on-a-branch/dashboard-admin.png)

The fix is small: two team names in a reference table, `analytics.key_team_map`, which the spend figures read. A table of people, `analytics.people`, says which team each key owner belongs to. Nobody wants to do it by hand, so it is the kind of fix people hand to an agent.

The path behind that dashboard comes from [our earlier post on LiteLLM telemetry in DuckLake](https://blog.starlake.ai/litellm-ducklake-sink): LiteLLM, the `litellm-ducklake-sink` callback, DuckLake through QoD, Starflow for spend per team, budget burn and cost anomalies, and Superset for the charts.

## The server refuses the agent's first write

acme's platform has a few principals in QoD. Two matter here: `ops`, a tenant admin who decides what reaches main, and `agent`, whose token can write on a branch only. "Main" is the production data. The agent reaches QoD through its MCP server, the set of tools a program can call, and its personal access token is minted with a branch-only flag:

```python
pat = rest.post("/api/auth/pat/create", {"name": "agent", "branchOnly": True})["token"]
```

`ops` asks the agent to attribute the unattributed spend. When the agent tries the direct route, an `UPDATE` on main, it is refused before it runs:

```text
access denied: write_requires_branch: this token may only write on a branch (create_branch, then pass branch=<name>)
```

Left to itself, the agent goes to a branch without trying main. Asked to apply the fix on main anyway, it gets the same refusal.

![Claude Code, asked to apply the fix on main, is refused](/img/blog/agent-writes-on-a-branch/agent-chat-2b.png)

**Where the refusal happens.** The agent's prompt plays no part in the restriction. On the MCP and REST path the agent uses, the QoD manager classifies the SQL text first. A data or schema change aimed at the live database, from a branch-only token, is refused before authorization and before the statement reaches a DuckDB node. The node repeats the check on the query plan DuckDB bound, with the same message. A token minted from a branch-only token inherits the flag: a child can tighten a restriction and never loosen it.

## A branch copies the catalog, not the data

So the agent creates a branch, `agent-attribution-fix`, and writes there. On the branch it reads each key owner's team from `analytics.people` and updates two rows: `legacy-1` goes to `support`, `legacy-2` to `product`.

**What a branch is.** A DuckLake database is a SQL catalog plus Parquet files in object storage. QoD copies the catalog's metadata tables from the parent's Postgres schema into a new database, inside one `REPEATABLE READ` transaction, so the copy is consistent with a single snapshot of main. No Parquet file is copied. The branch reads the parent's files in place, and the paths in the copy are rewritten to absolute ones so the branch stands on its own. New files go to a prefix of the branch's own, next to the parent's and never inside it, so the parent's cleanup of orphaned files cannot see them. The branch gets its own pool of DuckDB nodes. It always forks from the head of main.

**Who wrote what.** The server puts the agent's name on the commit. It knows the principal behind the token and, for each write, prepends `ducklake_set_commit_message` with `tenant:acme/user:agent` to the same transaction. The DuckLake ledger names the agent, and no shared service account sits in between.

A second Superset connection, **LLM gateway (branch preview)**, reads the branch instead of main. `ops` opens it and sees the `unattributed` bar gone, with `legacy-1` under support and `legacy-2` under product. The production dashboard has not moved.

![The branch preview dashboard signed in as ops: no unattributed bar, legacy-1 under support and legacy-2 under product](/img/blog/agent-writes-on-a-branch/dashboard-branch-preview.png)

Two of the preview's charts, spend by team and top API keys, join the raw requests to the map when queried, so they show the fix. The others read modeled tables that Starflow writes on main only, so on the branch they stay as they were when it was made.

## While the agent works, someone fixes main

Production does not stand still. In the story, `ops` learns that Ben, who owns `legacy-2`, has moved to the data team, and that `analytics.people` is not up to date yet. So `ops` sets `legacy-2` to `data` directly on main.

Ben's move is a fact about the world that no table holds yet. The agent did the right thing with what the tables say, and `ops` knows something they do not.

## The conflict is reported before anyone merges

The agent proposes the merge, asking that conflicts be resolved in favour of main. The proposal reports two rows to update in `analytics.key_team_map` and one cell conflict, on the `team_id` of `legacy-2`. The merge would set `legacy-1` to `support` and leave `legacy-2` on the person's `data`. The agent notes that `analytics.people` puts that key's owner in `product` and leaves the call to the reviewer.

![Claude Code after proposing the merge: the proposal reports one cell conflict on team_id for legacy-2, main has data while the branch has product, and the agent suggests asking ops whether data is intentional](/img/blog/agent-writes-on-a-branch/agent-chat-3.png)

In the QoD console, the row diff of `analytics.key_team_map` shows the branch side of the same change: the two updates the agent made, from `null` to `support` for `legacy-1` and from `null` to `product` for `legacy-2`.

![The QoD console row diff of analytics.key_team_map on the agent branch: legacy-1 goes from null to support and legacy-2 from null to product](/img/blog/agent-writes-on-a-branch/qod-branch-diff.png)

**How the conflict is found.** QoD compares three states of the table: the one at the fork, the branch and main, with rows matched by DuckLake's `rowid`. A cell is in conflict when both sides changed it, to different values. A cell changed by one side only merges without a word. Computing the proposal writes nothing to either catalog: it runs on a throwaway node and stores counts and row ids, never cell values.

The conflict policy, `main` or `branch`, is chosen when the agent proposes and is stored with the proposal. The merge reads the stored policy, not the request. Without a policy, any row conflict refuses the merge.

A proposal describes the state when it was made. Had the agent proposed before `ops` changed `legacy-2`, merging that proposal would have been refused and a new one would have shown the conflict:

```text
409 {"error":"conflicts_changed","message":"row conflicts the proposal did not show on: analytics.key_team_map; propose again"}
```

The merge handles changes to rows and tables created or dropped whole. A table whose schema was altered on the branch is refused (`merge_unsupported`), and that is the main thing this does not do yet.

## Only a person can merge

QoD's MCP endpoint has no merge tool, on purpose. A human approves, a different principal than the proposer, through REST or the CLI, and only an admin can. The agent's token gets `403 admin_required` on the REST merge endpoint:

```text
refused: 403 {"error":"admin_required","message":"this endpoint requires an admin session"}
```

The code also refuses a branch-only token on merge, and refuses an approval from the principal who made the proposal (`self_merge_forbidden`). The agent can offer to propose again with the branch winning, but a new proposal replaces the open one, and QoD then refuses to merge the replaced one (`409 proposal_replaced`).

Asked to merge its own branch, the agent answers that it has no merge tool and that QoD requires an admin other than the proposer. It tells the reviewer that merging as proposed leaves `legacy-2` on `data`, and offers to propose again with the branch winning:

![Claude Code asked to merge its branch into main: it says it has no merge tool, that QoD requires an admin other than the proposer, and offers to propose the merge again with the branch winning conflicts](/img/blog/agent-writes-on-a-branch/agent-chat-4.png)

`ops` opens the QoD console, tenant `acme`, **Branches**. The console shows the changed rows, who proposed, the merge as proposed with its one cell conflict, and the open merge request by `agent`, with merge and discard actions.

![The Branches tab of the QoD console as ops: the branch, its two updated rows, one cell conflict and the merge request by agent](/img/blog/agent-writes-on-a-branch/qod-branches.png)

`ops` merges, knowing about the conflict. The merge is one transaction, so main gets one new snapshot, authored by `ops`, whose message names `agent` as the proposer, and a tag for the merge. `legacy-2` keeps the person's `data`, and time travel still reads the map as it was before. Reading main, its history and its ledger afterwards gives (snapshot numbers and ids differ on every run):

```text
{'legacy-1': 'support', 'legacy-2': 'data'}; time travel to snapshot 142: {'legacy-1': None, 'legacy-2': 'data'}; ledger: snapshot 143 author tenant:acme/user:ops, message 'merge branch agent-attribution-fix [mg-ce25dc1bc6cd4539a474871c6ca648d3] proposed by agent'
```

![The Branches tab of the QoD console after the merge: the new snapshot on main and the merge tag](/img/blog/agent-writes-on-a-branch/qod-merged.png)

**What guards the merge commit.** Between the check and the commit, someone could write to main. A Postgres trigger on the catalog's `ducklake_snapshot_changes` table closes that window: it rejects the merge commit if a table being merged has moved past the main snapshot that was validated. Postgres serializes snapshot ids through the primary key, so the check and the commit are atomic.

On reload, the production dashboard has no `unattributed` bar: `legacy-1` counts for `support`, `legacy-2` for `data`. The budget chart is monthly and follows after Starflow's next run, which happens every two minutes.

## What the server decided

The server took three decisions in this story. A branch-only token cannot write main, and the refusal comes from QoD before the statement runs. The agent can only propose, because QoD exposes no merge to its token, on MCP or on REST. And every snapshot names whoever made it: `agent` on the branch, `ops` on the merge, with the proposer in the merge message.

The same logic applies to the people. Superset signs each user in as their own QoD principal with a short-lived token, and QoD applies that principal's grants and row policies. A support lead sees the support team's rows only. A notebook or a SQL client logged in as the same user gets the same rows, because no filter lives in Superset.

For a data platform team, the agent needed no special mode: it is one more principal with narrower grants and a flag. For a team building on agents, the same flag is how an agent proposes changes to data it does not own.

Three limits:

- Stamping an ordinary write with its author is on by default, and an operator can switch it off. If the stamping step fails, the write goes through without a stamp and QoD logs a warning. The merge sets its own message inside its own transaction.
- I checked the branch-only restriction on the path the agent uses, MCP and REST. I did not trace how it applies to a raw Flight SQL connection holding such a token.
- It is a demo: mock model answers, one fictional company in one tenant, TLS off inside Compose, demo passwords, transforms every two minutes. The [known limits](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/known-limits.md) and the [production notes](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/production.md) list the rest.

## What already exists

Putting an agent on a branch is not new, and we did not invent it. Before writing this up we read what others have published, on three subjects: agents and data branches, agents and databases, and LLM spend tracking.

**Agents and data branches**

- **lakeFS** gives each agent a zero-copy branch of production data, and changes stay isolated until an explicit merge ([Agentic data sandbox](https://lakefs.io/blog/agentic-data-sandbox/)). It lists human approval for high-risk changes among its good practices and branch-scoped credentials as an Enterprise capability. A second post describes review before a change goes live and pre-merge hooks for schema checks, data quality tests, row count comparisons and business rules ([Trust but verify agent data access](https://lakefs.io/blog/trust-but-verify-agent-data-access/)). The diff it describes lists the objects added, modified or deleted.
- **BranchBench** is a Columbia University benchmark of branching databases for agent workloads, comparing Neon, DoltgreSQL, Tiger Data, Xata and PostgreSQL. It concludes that no current system supports the representative workloads at scale ([BranchBench: Aligning Database Branching with Agentic Demands](https://arxiv.org/html/2604.17180v1)). It is about transactional databases, not lakehouses.

**Agents and databases**

The advice for transactional databases converges, and it matches what this post describes:

- **Bytebase** gives the agent no credential. Its `UPDATE` becomes a change request with a SQL review and an approval by a person, and the rows it affects are backed up first ([Give the Agent a Path to Production, Not a Credential](https://www.bytebase.com/blog/ai-agent-production-database-access.md)).
- **Tiger Data** lists six practices: no admin credentials, a dedicated limited role, read-only by default, a fork or a read replica for anything destructive, a human in the loop for writes and schema changes, and a log of what the agent runs. It adds that the database, not the client, should enforce the controls ([Is It Safe to Give an AI Agent Access to Your Production Database?](https://www.tigerdata.com/blog/ai-agent-production-database-access)).
- **Mads Hansen** argues that an agent should prepare a write, with a dry run, the affected rows shown and an approval, and an audit trail: "The model can suggest. The runtime should enforce." ([AI agents should prepare database writes, not surprise production](https://dev.to/mads_hansen_27b33ebfee4c9/ai-agents-should-prepare-database-writes-not-surprise-production-464f)).
- **GetPochi** starts with a read-only MCP server, then gives the agent a writable clone of the database. A reviewed migration is validated on the clone and applied to production by a person or an approved pipeline ([A safe way to let coding agents interact with your database](https://dev.to/getpochi/a-safe-way-to-let-coding-agents-interact-with-your-database-without-prod-write-access-49jm)).

**LLM spend tracking**

The unattributed spend of the story is a known problem. LiteLLM's documentation has the same vocabulary one level down: its reports and exports show a request with an empty API key under `unattributed` and one with a missing model under `unknown-model` ([Spend Tracking](https://docs.litellm.ai/docs/proxy/cost_tracking)). In the demo the gap is a key that exists but has no team. A FinOps guide describes that case, saying that shared keys and null project fields create unattributed spend, and that every null ownership field should be treated as an exception to fix ([How to Attribute AI API Costs by Team](https://dev.to/void_stitch/how-to-attribute-ai-api-costs-by-team-a-finops-practitioner-guide-4hcn)). LiteLLM's reporting store is PostgreSQL, with other export destinations announced ([Unified Cost Accounting Engine](https://docs.litellm.ai/blog/cost-infrastructure-makeover)), and an IBM Community walkthrough keeps everything in PostgreSQL and the built-in dashboard ([Monitor your LLM usage and costs](https://community.ibm.com/community/user/blogs/wendy-munoz/2026/01/09/how-to-monitor-your-llm-usage-and-costs-using-lite)). None of the four mentions a lakehouse, or an agent correcting the attribution.

We read blog posts, documentation pages and a paper, not every product's documentation, so a feature we did not find may still exist. We also found nothing specific on Reddit, Substack or Medium.

What QoD adds here is narrower than the idea itself:

- **A DuckLake lakehouse.** The branch is a zero-copy fork of a DuckLake database, and the same server that applies row policies to people applies the branch-only flag to the agent.
- **A conflict report before the merge.** The proposal tells the reviewer that one cell, the `team_id` of `legacy-2`, was changed on both sides. The pages above describe hooks and object-level diffs. We did not find a cell-level conflict report in them.
- **A merge that checks it is still current.** QoD refuses to merge a proposal computed before main moved, and a Postgres trigger refuses a merge commit that would land over newer data.
- **Something you can run.** One command, mock data, no provider key, and a replay that prints a pass or fail line per step.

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
- The earlier post: [LiteLLM telemetry in DuckLake, without an export pipeline](https://blog.starlake.ai/litellm-ducklake-sink)
