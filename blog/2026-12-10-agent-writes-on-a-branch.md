---
title: "The agent proposes, a person merges: a data fix on a DuckLake branch"
description: "A demo where an AI agent prepares a data correction on a zero-copy branch without ever writing to production, and a person merges it. QoD decides on the server who reads and writes what, whether the client is Superset, a notebook or an agent."
slug: agent-writes-on-a-branch
authors: [zedach]
tags: [qod, ducklake, duckdb, llm, litellm, mcp, agents, governance]
---

Give an AI agent access to your data and sooner or later it will be asked to fix something. The question is where its write lands.

We built a small demo around that question. An agent prepares a correction to a reference table, on a branch, and never touches production. A person merges. Between the two, someone corrects one of the same cells by hand on production, and the platform reports the disagreement before anything is merged.

<!-- truncate -->

The demo is [public and runs on your machine](https://github.com/zedach/llm-gateway-ducklake-demo) with one Docker Compose command. It uses mock model answers and needs no provider key. This post walks through its story and shows which part of the platform does the work at each step. Nothing in it is specific to LLM telemetry: any table an agent may need to correct raises the same question.

## The gap on the dashboard

acme is a fictional company. It sends its LLM calls through one gateway, LiteLLM, and follows what each team spends against a monthly budget. Two API keys, `legacy-1` and `legacy-2`, were created before anyone gave them a team. Their spend is logged and charged to nobody, so the dashboard shows it as `unattributed`.

![The LLM gateway dashboard signed in to Superset as admin: the spend by team chart has an unattributed bar, and the keys legacy-1 and legacy-2 are listed as unattributed](/img/blog/agent-writes-on-a-branch/dashboard-admin.png)

The fix is small: two team names in a reference table, `analytics.key_team_map`, which the spend figures read. A table of people, `analytics.people`, says which team each key owner belongs to. It is the kind of fix that nobody wants to do by hand and everybody would hand to an agent.

The path behind that dashboard is the one from [our earlier post on LiteLLM telemetry in DuckLake](/blog/litellm-ducklake-sink): LiteLLM, the `litellm-ducklake-sink` callback, DuckLake through [Quack on Demand](https://github.com/starlake-ai/qod) (QoD), Starflow for spend per team, budget burn and cost anomalies, and Superset for the charts. The demo is built on it.

## Who may do what

The demo creates a handful of principals in QoD. The two that matter here:

| Who | Job | What QoD allows |
|---|---|---|
| `ops` | decides what reaches main | tenant admin |
| `agent` | prepares the data fix | its token writes on a branch only, and cannot merge |

"Main" is the production data. The agent reaches QoD through its MCP server, the set of tools a program can call. Its personal access token is minted with a branch-only flag:

```python
pat = rest.post("/api/auth/pat/create", {"name": "agent", "branchOnly": True})["token"]
```

The restriction does not live in the agent's prompt or in a wrapper around it. QoD enforces it on the server, so it holds whatever the agent is told or decides to do.

## The agent works on a branch

`ops` asks the agent to attribute the unattributed spend. The scripted agent first tries the direct route, an `UPDATE` on main. It is refused before it runs:

```text
access denied: write_requires_branch: this token may only write on a branch (create_branch, then pass branch=<name>)
```

So the agent creates a branch, `agent-attribution-fix`. A branch is a zero-copy fork of the database: nothing is duplicated, and writes stay isolated until someone merges them. On the branch, the agent reads each key owner's team from `analytics.people` and updates two rows: `legacy-1` goes to `support`, `legacy-2` to `product`. The DuckLake ledger stamps the commit with the agent's own identity, `tenant:acme/user:agent`. No shared service account sits in between.

In the demo's screenshots, a real Claude Code session goes to a branch without trying main first. Asked to apply the fix on main anyway, it gets the same refusal.

![Claude Code, asked to apply the fix on main, is refused](/img/blog/agent-writes-on-a-branch/agent-chat-2b.png)

A second Superset connection, **LLM gateway (branch preview)**, reads the branch instead of main. `ops` opens it and sees the `unattributed` bar gone, with `legacy-1` under support and `legacy-2` under product. The production dashboard has not moved.

![The branch preview dashboard signed in as ops: no unattributed bar, legacy-1 under support and legacy-2 under product](/img/blog/agent-writes-on-a-branch/dashboard-branch-preview.png)

Two of the preview's charts, spend by team and top API keys, join the raw requests to the map when queried, so they show the fix. The others read modeled tables that Starflow writes on main only, so on the branch they stay as they were when it was made.

## Meanwhile, on main

Production does not stand still while the agent works. In the story, `ops` learns that Ben, who owns `legacy-2`, has moved to the data team, and that `analytics.people` is not up to date yet. So `ops` sets `legacy-2` to `data` directly on main.

The demo narrates this step. Nothing in it detects Ben's move. The agent did the right thing with what the tables said, and a person now knows something the tables do not.

The agent proposes the merge, asking that conflicts be resolved in favour of main. The proposal reports two rows to update in `analytics.key_team_map` and one cell conflict, on the `team_id` of `legacy-2`. The merge would set `legacy-1` to `support` and leave `legacy-2` on the person's `data`. The agent notes that `analytics.people` puts that key's owner in `product` and leaves the call to the reviewer.

A proposal is computed when it is made. Had the agent proposed before `ops` changed `legacy-2`, merging that proposal would have been refused and a new one would have shown the conflict:

```text
409 {"error":"conflicts_changed","message":"row conflicts the proposal did not show on: analytics.key_team_map; propose again"}
```

## The agent cannot merge

QoD's MCP endpoint has no merge tool. The agent's token also gets `403 admin_required` on the REST merge endpoint:

```text
refused: 403 {"error":"admin_required","message":"this endpoint requires an admin session"}
```

The agent can read what its role grants, write the reference table on a branch, and propose a merge. It can offer to propose again with the branch winning, but a new proposal replaces the open one and QoD then refuses to merge the replaced one (`409 proposal_replaced`). Someone else has to decide.

## A person merges, knowing the conflict

`ops` opens the QoD console, tenant `acme`, **Branches**. The console shows the changed rows, who proposed, the merge as proposed and its one cell conflict, and the open merge request by `agent`, with merge and discard actions.

![The QoD console's Branches tab as ops: the branch, its two updated rows, one cell conflict and the merge request by agent](/img/blog/agent-writes-on-a-branch/qod-branches.png)

`ops` merges. The result is one snapshot on main, authored by `ops`, whose message names `agent` as the proposer, and a tag for the merge. `legacy-2` keeps the person's `data`. Time travel still reads the map as it was before the merge. The replay prints the check:

```text
{'legacy-1': 'support', 'legacy-2': 'data'}; time travel to snapshot 142: {'legacy-1': None, 'legacy-2': 'data'}; ledger: snapshot 143 author tenant:acme/user:ops, message 'merge branch agent-attribution-fix [mg-ce25dc1bc6cd4539a474871c6ca648d3] proposed by agent'
```

![The QoD console's Branches tab after the merge: main's new snapshot and the merge tag](/img/blog/agent-writes-on-a-branch/qod-merged.png)

On reload, the production dashboard has no `unattributed` bar: `legacy-1` counts for `support`, `legacy-2` for `data`. The budget chart is monthly and follows after Starflow's next run, which happens every two minutes.

## What decided who could do what

Three decisions in this story were taken by the server, not by the client:

- **Where the agent writes.** A branch-only token cannot write main. The refusal comes from QoD before the statement runs.
- **What the agent can do with the result.** It proposes. QoD exposes no merge to its token, on MCP or on REST.
- **Who is on record.** Every snapshot carries the identity of whoever made it: `agent` on the branch, `ops` on the merge, with the proposer named in the merge message.

The same server-side logic applies to the people. Superset signs in each user as their own QoD principal with a short-lived token, and QoD applies that principal's grants and row policies. A support lead who opens the dashboard sees the support team's rows only. A notebook or a SQL client logged in as the same user gets the same rows, because no filter lives in Superset. The clients are Superset, a notebook over Arrow Flight SQL or Quack through ADBC, Starflow over JDBC and the agent over MCP. They all go through the same governed endpoint.

If you run data or a data platform, the part to take away is that the agent needed no special mode. It is one more principal with narrower grants and a branch-only flag. If you build applications on agents, the same flag is how you let an agent propose changes to data it does not own.

## What already exists

Putting an agent on a branch is not new, and we did not invent it. Before writing this up we read what others have published, on three subjects: agents and data branches, agents and databases, and LLM spend tracking.

**Agents and data branches**

- **lakeFS** gives each agent a zero-copy branch of production data, and changes stay isolated until an explicit merge ([Agentic data sandbox](https://lakefs.io/blog/agentic-data-sandbox/)). It lists human approval for high-risk changes among its good practices and branch-scoped credentials as an Enterprise capability. A second post describes review before a change goes live and pre-merge hooks for schema checks, data quality tests, row count comparisons and business rules ([Trust but verify agent data access](https://lakefs.io/blog/trust-but-verify-agent-data-access/)). The diff it describes lists the objects added, modified or deleted.
- **BranchBench** is a Columbia University benchmark of branching databases for agent workloads, comparing Neon, DoltgreSQL, Tiger Data, Xata and PostgreSQL. It concludes that no current system supports the representative workloads at scale ([BranchBench: Aligning Database Branching with Agentic Demands](https://arxiv.org/html/2604.17180v1)). It is about transactional databases, not lakehouses.

**Agents and databases**

The advice for transactional databases converges, and it matches what the demo does:

- **Bytebase** gives the agent no credential. Its `UPDATE` becomes a change request with a SQL review and an approval by a person, and the rows it affects are backed up first ([Give the Agent a Path to Production, Not a Credential](https://www.bytebase.com/blog/ai-agent-production-database-access.md)).
- **Tiger Data** lists six practices: no admin credentials, a dedicated limited role, read-only by default, a fork or a read replica for anything destructive, a human in the loop for writes and schema changes, and a log of what the agent runs. It adds that the database, not the client, should enforce the controls ([Is It Safe to Give an AI Agent Access to Your Production Database?](https://www.tigerdata.com/blog/ai-agent-production-database-access)).
- **Mads Hansen** argues that an agent should prepare a write, with a dry run, the affected rows shown and an approval, and an audit trail: "The model can suggest. The runtime should enforce." ([AI agents should prepare database writes, not surprise production](https://dev.to/mads_hansen_27b33ebfee4c9/ai-agents-should-prepare-database-writes-not-surprise-production-464f)).
- **GetPochi** starts with a read-only MCP server, then gives the agent a writable clone of the database. A reviewed migration is validated on the clone and applied to production by a person or an approved pipeline ([A safe way to let coding agents interact with your database](https://dev.to/getpochi/a-safe-way-to-let-coding-agents-interact-with-your-database-without-prod-write-access-49jm)).

**LLM spend tracking**

The unattributed spend of the story is a known problem, not a quirk of the demo. LiteLLM's documentation has the same vocabulary one level down: its reports and exports show a request with an empty API key under `unattributed` and one with a missing model under `unknown-model` ([Spend Tracking](https://docs.litellm.ai/docs/proxy/cost_tracking)). In the demo the gap is a key that exists but has no team. A FinOps guide describes that case, saying that shared keys and null project fields create unattributed spend, and that every null ownership field should be treated as an exception to fix ([How to Attribute AI API Costs by Team](https://dev.to/void_stitch/how-to-attribute-ai-api-costs-by-team-a-finops-practitioner-guide-4hcn)). LiteLLM's reporting store is PostgreSQL, with other export destinations announced ([Unified Cost Accounting Engine](https://docs.litellm.ai/blog/cost-infrastructure-makeover)), and an IBM Community walkthrough keeps everything in PostgreSQL and the built-in dashboard ([Monitor your LLM usage and costs](https://community.ibm.com/community/user/blogs/wendy-munoz/2026/01/09/how-to-monitor-your-llm-usage-and-costs-using-lite)). None of the four mentions a lakehouse, or an agent correcting the attribution.

We read blog posts, documentation pages and a paper, not every product's documentation, so a feature we did not find may still exist. We also found nothing specific on Reddit, Substack or Medium.

What this demo adds is narrower than the idea itself:

- **A DuckLake lakehouse.** The branch is a zero-copy fork of a DuckLake database, and the same server that applies row policies to people applies the branch-only flag to the agent.
- **A conflict report before the merge.** The proposal tells the reviewer that one cell, the `team_id` of `legacy-2`, was changed on both sides. The pages above describe hooks and object-level diffs. We did not find a cell-level conflict report in them.
- **A merge that checks it is still current.** QoD refuses to merge a proposal computed before main moved, and asks for a new one.
- **Something you can run.** One command, mock data, no provider key, and a replay that prints a pass or fail line per step.

## Try it and read the limits

From a clone of the repository, with Docker Compose v2.20 or later:

```bash
docker compose up -d && docker compose wait superset-init
```

Then replay the story with a scripted agent. It makes the same MCP calls with its own token, needs no model and no key, and stops where you look at the dashboard and where you merge:

```bash
docker compose run --rm agent reset
docker compose run --rm --entrypoint python agent -c "from agent.replay import replay; replay(1, 3)"
```

The [README](https://github.com/zedach/llm-gateway-ducklake-demo#replay-the-story) has the remaining steps. The guide chapter [An agent writes on a branch](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/agent-on-a-branch.md) shows the chat screenshots and the full replay output, and [Real keys and a real agent](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/real-keys-and-agents.md) connects Claude Code to QoD's MCP endpoint.

It is a demo. LiteLLM answers with mock responses by default, one fictional company lives in one QoD tenant, TLS is off inside Compose, every password is a demo default and the transforms run in a loop every two minutes. The [known limits](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/known-limits.md) and the [production notes](https://github.com/zedach/llm-gateway-ducklake-demo/blob/main/docs/guide/production.md) list the rest.

The demo is Apache-2.0 and runs QoD 0.15.3 by default.

- Demo: https://github.com/zedach/llm-gateway-ducklake-demo
- Quack on Demand: https://github.com/starlake-ai/qod
- The earlier post: [LiteLLM telemetry in DuckLake, without an export pipeline](/blog/litellm-ducklake-sink)
