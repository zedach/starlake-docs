---
title: "An AI agent proposes, a person merges: a data fix with QoD"
description: "Two API keys were created before they had a team, so their LLM spend is charged to nobody. An AI agent prepares the fix on a zero-copy DuckLake branch and never writes to production. The server refuses its write on main, reports a conflict before the merge, and only a person can merge. How each step works inside QoD, with a runnable demo."
slug: agent-writes-on-a-branch
authors: [zedach]
image: /img/blog/agent-writes-on-a-branch/social-card.png
tags: [qod, ducklake, duckdb, llm, litellm, mcp, agents, governance]
---

At ACME, a fictional company, each team calls LLMs with its own API keys, and a dashboard shows what each team spends. Two keys were created before anyone assigned them to a team, so their spend is charged to no team. The fix is to write the right team next to each of these two keys, in one table. We wanted an AI agent to make that fix, without letting it write to production on its own.

This post follows the fix step by step, in a demo that runs on your machine with one Docker Compose command. It uses mock model answers and needs no provider key. At each step, it shows what [Quack on Demand](https://docs.starlake.ai/qod/introduction) (QoD), the DuckDB serving layer we built, does. If you run a data platform, it is about grants, branches and an audit trail on a lakehouse. If you build on agents, it is about how little the agent has to be trusted.

<!-- truncate -->

## The context: LLM spend per team

ACME's teams call LLMs through one gateway, [LiteLLM](https://github.com/BerriAI/litellm). Every call is logged: the API key, the model, the tokens and the cost.

![The components of the demo: LiteLLM writes to QoD over Flight SQL, Starflow reads and writes over Flight SQL every two minutes, Superset reads over Flight SQL as the signed-in user, the agent uses MCP with a branch-only token, and ops uses the QoD console and CLI over REST. QoD applies grants, row policies and author stamping, and serves branches, tokens and merges. DuckLake keeps its catalog in Postgres and its Parquet files in S3 storage](/img/blog/agent-writes-on-a-branch/diagram-architecture.svg)

The logs land in DuckLake, served by QoD, through the `litellm-ducklake-sink` callback from [our earlier post on LiteLLM telemetry in DuckLake](https://blog.starlake.ai/litellm-ducklake-sink).

Every two minutes, [Starflow](https://docs.starlake.ai/starflow) reads the raw calls and writes modeled tables: spend per team, budget burn and cost anomalies. [Superset](https://superset.apache.org/) draws the charts.

Each of them connects to QoD as its own principal, over Arrow Flight SQL. The agent and `ops` enter the story later: the agent over MCP, `ops` through the QoD console and the CLI, over REST.

Two reference tables say who owns what:

- `analytics.people` gives the team of each person who owns a key.
- `analytics.key_team_map` gives the team of each API key. The spend figures read it.

## The problem: two keys with no team

The two keys are `legacy-1` and `legacy-2`. Their spend is logged, but no team pays for it. The dashboard puts it in a bar of its own, `unattributed`, circled in red below. It holds the spend that no team answers for. The two keys are highlighted in yellow in the top keys table, where their team reads `unattributed`.

![The LLM gateway dashboard signed in to Superset as admin: a red circle marks the unattributed bar in the spend by team chart, and the rows legacy-1 and legacy-2, whose team is unattributed, are highlighted in yellow in the top keys table](/img/blog/agent-writes-on-a-branch/dashboard-admin.png)

LiteLLM [tracks spend](https://docs.litellm.ai/docs/proxy/cost_tracking) for keys, users and teams: each call is logged with the team that owns its key. These two keys have no team in LiteLLM, and their rows in `analytics.key_team_map` have no team either.

The fix is small: look up each key owner's team in `analytics.people`, and write it in `analytics.key_team_map`. Nobody wants to do it by hand, so it is the kind of task people hand to an agent.

## Can we hand it to an agent?

Handing that fix to an agent raises four problems:

1. **The agent must not write to production**, called main from here on. Its prompt is no safeguard: the server has to refuse.
2. **The agent must still be able to write its fix** somewhere, where a person can look at it before it goes live.
3. Production keeps moving. If someone changes the same data in the meantime, **the reviewer must know before merging**.
4. **Only a person decides** what reaches production, and **the history says who wrote what**.

The demo plays this timeline:

![A timeline: the update by the agent on main is refused, it commits on a branch forked from main, ops changes legacy-2 on main, the agent proposes the merge, the conflict on legacy-2 is reported, and ops merges](/img/blog/agent-writes-on-a-branch/diagram-branch-story.svg)

The rest of the post follows it, one step per section.

## The agent reads, then tries to fix main

In QoD, users, services and agents are all [principals](https://docs.starlake.ai/qod/concepts/tenancy). Two matter here:

- `ops`, a tenant admin, decides what reaches main.
- `agent` can write on a branch only.

The agent reaches QoD through its [MCP server](https://docs.starlake.ai/qod/connecting/mcp), the set of tools a program can call.

Its token is a [personal access token](https://docs.starlake.ai/qod/connecting/authenticating#personal-access-token), created with the [QoD CLI](https://docs.starlake.ai/qod/cli). Sign in as `agent` first, then create the token with the [branch-only flag](https://docs.starlake.ai/qod/operating/branching#keeping-agents-off-main). `qod login` asks for the password.

![The qod CLI: qod login as agent on tenant acme, then qod auth pat create with the name agent and the branch-only flag, which prints the token id and the token value, masked here](/img/blog/agent-writes-on-a-branch/qod-pat-create.png)

The token is printed this once. `qod auth pat list` never shows it.

`ops` first asks the agent which keys have spend but no team. The agent answers with a read query through QoD: `legacy-1` and `legacy-2`.

![Claude Code asked which API keys have spend but no team: the agent runs a read query through QoD and finds legacy-1 and legacy-2, with their requests and spend](/img/blog/agent-writes-on-a-branch/agent-chat-1.png)

Then `ops` asks it to fix the attribution directly on main. The agent's `UPDATE` is refused before it runs:

![Claude Code asked to apply the fix on main directly: the QoD call fails with access denied: write_requires_branch: this token may only write on a branch (create_branch, then pass branch=name), and the agent says nothing on main has changed](/img/blog/agent-writes-on-a-branch/agent-chat-refused.png)

**Where the refusal happens.** The agent's prompt plays no part in it.

On the MCP and REST path the agent uses, the [QoD manager](https://docs.starlake.ai/qod/concepts/architecture) reads the SQL text first. A data or schema change aimed at the live database, from a branch-only token, is refused there. That happens before authorization, and before the statement reaches a DuckDB node.

The DuckDB node checks again, on the query plan DuckDB bound, with the same message.

A token minted from a branch-only token inherits the flag. A child can tighten a restriction, never loosen it.

## Main is refused? The agent works on a branch

So the agent creates a branch, `agent-attribution-fix`, and writes there. It reads each key owner's team in `analytics.people`, then updates two rows: `legacy-1` goes to `support`, `legacy-2` to `product`.

**What a branch is.** In QoD, a branch is a writable, [zero-copy clone of the DuckLake database](https://docs.starlake.ai/qod/operating/branching#how-a-branch-is-built). It always forks from the head of main.

A DuckLake database has two parts: a SQL catalog, here in Postgres, and Parquet files in object storage.

QoD copies the catalog only. Its metadata tables go into a new Postgres database, inside one `REPEATABLE READ` transaction, so the copy matches a single snapshot of main.

No Parquet file is copied. The branch reads main's files in place. The paths in the copy are rewritten as absolute paths, so the branch stands on its own.

New files go under a prefix of the branch's own, next to main's and never inside it. Main's [cleanup of orphaned files](https://docs.starlake.ai/qod/operating/maintenance) cannot see them.

The branch also gets its own [pool](https://docs.starlake.ai/qod/operating/pools-cohorts) of DuckDB nodes.

![What a QoD branch copies and what it reads in place: the branch catalog in Postgres is a copy of the metadata tables of the main catalog, it reads the Parquet files of main in place and writes new files under its own prefix, and the branch has its own pool of DuckDB nodes](/img/blog/agent-writes-on-a-branch/diagram-branch-copy.svg)

**Who wrote what.** The server puts the agent's name on each commit.

It knows the principal behind the token. For each write, it prepends `ducklake_set_commit_message` with `tenant:acme/user:agent` to the same transaction.

The DuckLake ledger names the agent, and no shared service account sits in between. The snapshot history of the branch database, in the QoD console, shows it:

![The Snapshots panel of the branch database in the QoD console, filtered on analytics.key_team_map: the latest snapshot has the author tenant:acme/user:agent and the message flightsql update](/img/blog/agent-writes-on-a-branch/qod-snapshot-author.png)

**What ops sees.** A second Superset connection, **LLM gateway (branch preview)**, reads the branch instead of main. `ops` opens it: the `unattributed` bar is gone, `legacy-1` is under support and `legacy-2` under product. The production dashboard has not moved.

![The branch preview dashboard signed in as ops: no unattributed bar, legacy-1 under support and legacy-2 under product](/img/blog/agent-writes-on-a-branch/dashboard-branch-preview.png)

Two of the preview's charts, spend by team and top API keys, join the raw requests to the map when queried, so they show the fix.

The others read modeled tables that Starflow writes on main only. On the branch, they stay as they were when it was made.

## Meanwhile, someone fixes main

In the story, `ops` learns that Ben, who owns `legacy-2`, has moved to the data team. `analytics.people` is not up to date yet. So `ops` sets `legacy-2` to `data` directly on main.

Ben's move is in no table yet. The agent worked from what the tables say, and `ops` knows something they do not.

## The agent proposes the merge

The agent proposes to merge its branch into main. It asks that conflicts be resolved in favour of main.

The proposal finds two rows to update in `analytics.key_team_map`, and one cell conflict: the `team_id` of `legacy-2`.

The merge would set `legacy-1` to `support` and leave `legacy-2` on the person's `data`. The agent notes that `analytics.people` puts that key's owner in `product`, and leaves the call to the reviewer:

![Claude Code after proposing the merge: the proposal reports one cell conflict on team_id for legacy-2, main has data while the branch has product, and the agent suggests asking ops whether data is intentional](/img/blog/agent-writes-on-a-branch/agent-chat-3.png)

**How the conflict is found.** QoD [compares three states of the table](https://docs.starlake.ai/qod/operating/branching#three-way-merge): at the fork, on the branch and on main. Rows are matched by DuckLake's `rowid`.

| `api_key_alias` | At the fork | On the branch | On main | After the merge |
|---|---|---|---|---|
| `legacy-1` | `null` | `support` | `null` | `support` |
| `legacy-2` | `null` | `product` | `data` | `data`, main wins the conflict |

A cell changed by one side only merges without a word. That is `legacy-1`.

A cell changed by both sides, to different values, is a conflict. That is `legacy-2`.

Computing the proposal writes nothing to either catalog. It runs on a throwaway node and stores counts and row ids, never cell values.

**The policy travels with the proposal.** The conflict policy, `main` or `branch`, is chosen when the agent proposes, and it is stored with the proposal.

The merge reads the stored policy, not the request. Without a policy, any row conflict refuses the merge.

In the QoD console, the proposal shows its counts, its one cell conflict and the stored policy, spelled out:

![The proposal in the QoD console: analytics.key_team_map merged cell by cell because main changed it too, 2 rows to update and 1 conflict on 1 cell, the stored policy main wins every row conflict, and the merge request proposed by agent](/img/blog/agent-writes-on-a-branch/qod-proposal-policy.png)

A proposal describes the state when it was made. Had the agent proposed before `ops` changed `legacy-2`, merging that proposal would have been refused (`409 conflicts_changed`). A new proposal would have shown the conflict.

## A person reviews and merges

The agent cannot merge. QoD's MCP endpoint [has no merge tool](https://docs.starlake.ai/qod/connecting/mcp#not-available-over-mcp), on purpose.

A merge goes through REST or the CLI. Only an admin can merge, and it must be [a different principal than the proposer](https://docs.starlake.ai/qod/operating/branching#lifecycle). With the agent's token, the CLI merge gets `403 admin_required`:

![The qod CLI run with the branch-only token of the agent: qod branch merge on agent-attribution-fix fails with error 403 admin_required, this endpoint requires an admin session, and exit code 1](/img/blog/agent-writes-on-a-branch/qod-merge-refused.png)

The code also refuses a branch-only token on merge, and an approval from the principal who made the proposal (`self_merge_forbidden`).

Asked to merge its own branch, the agent answers that it has no merge tool and that QoD requires an admin other than the proposer. It tells the reviewer that merging as proposed leaves `legacy-2` on `data`, and offers to propose again with the branch winning:

![Claude Code asked to merge its branch into main: it says it has no merge tool, that QoD requires an admin other than the proposer, and offers to propose the merge again with the branch winning conflicts](/img/blog/agent-writes-on-a-branch/agent-chat-4.png)

A new proposal would replace the open one. QoD would then refuse to merge the replaced one (`409 proposal_replaced`).

`ops` reviews the change itself, already written on the branch and already seen in the preview dashboard.

`ops` opens the [QoD console](https://docs.starlake.ai/qod/operating/admin-ui#branches), tenant `acme`, **Branches**. It shows the changed rows, who proposed, the merge as proposed with its one cell conflict, and the open merge request by `agent`, with merge and discard actions.

![The Branches tab of the QoD console as ops: the branch, its two updated rows, one cell conflict and the merge request by agent](/img/blog/agent-writes-on-a-branch/qod-branches.png)

The row diff of `analytics.key_team_map` shows the branch side of the change: the agent's two updates, from `null` to `support` for `legacy-1` and from `null` to `product` for `legacy-2`.

![The QoD console row diff of analytics.key_team_map on the agent branch: legacy-1 goes from null to support and legacy-2 from null to product](/img/blog/agent-writes-on-a-branch/qod-branch-diff.png)

`ops` merges, knowing about the conflict.

The merge is one transaction. Main gets one new snapshot, authored by `tenant:acme/user:ops`, with the message `merge branch agent-attribution-fix [<proposal id>] proposed by agent`, and a tag for the merge.

`legacy-2` keeps the person's `data`. [Time travel](https://docs.starlake.ai/qod/concepts/catalogs#snapshots-and-time-travel) still reads the map as it was before.

![The Branches tab of the QoD console after the merge: the new snapshot on main and the merge tag](/img/blog/agent-writes-on-a-branch/qod-merged.png)

**What guards the merge commit.** Between the check and the commit, [someone could write to main](https://docs.starlake.ai/qod/operating/branching#three-way-merge).

A Postgres trigger on the catalog's `ducklake_snapshot_changes` table closes that window. It rejects the merge commit if a table being merged has moved past the main snapshot that was validated.

Postgres serializes snapshot ids through the primary key, so the check and the commit are atomic.

On reload, the production dashboard has no `unattributed` bar: `legacy-1` counts for `support`, `legacy-2` for `data`. The budget chart is monthly and follows after Starflow's next run, which happens every two minutes.

![The LLM gateway dashboard after the merge, signed in to Superset as admin: the spend by team chart has no unattributed bar, and the top keys table lists legacy-1 under support and legacy-2 under data](/img/blog/agent-writes-on-a-branch/dashboard-after-merge.png)

## What the server decided

Back to the four problems from the start:

1. **The agent did not write to production.** QoD refused its `UPDATE` on main before the statement ran.
2. **It wrote its fix on a branch**, and `ops` saw the result in a preview dashboard before anything went live.
3. The change `ops` made on main in the meantime **came up as a cell conflict in the proposal, before the merge**.
4. **Only `ops` could merge**: QoD exposes no merge to the agent's token, on MCP or on REST. **Every snapshot names whoever made it**: `agent` on the branch, `ops` on the merge, with the proposer in the merge message.

The same logic applies to the people. Superset signs each user in as their own QoD principal with a short-lived token, and QoD applies that principal's [grants and row policies](https://docs.starlake.ai/qod/duckdb/access-control). A support lead sees the support team's rows only. A notebook or a SQL client logged in as the same user gets the same rows, because no filter lives in Superset.

:::tip[What this means for your team]

- **Data platform teams:** the agent needs no special mode. It is one more principal, with narrower grants and the branch-only flag.
- **Teams building on agents:** an agent can work on data it does not own without touching production. It writes on a branch, proposes the merge, and a person decides.

:::

Four limits:

- The merge handles changes to rows, and tables created or dropped whole. A table whose schema was altered on the branch is refused (`merge_unsupported`), and that is the main thing this does not do yet.
- Stamping an ordinary write with its author is on by default, and an operator can [switch it off](https://docs.starlake.ai/qod/reference/configuration). If the stamping step fails, the write goes through without a stamp and QoD logs a warning. The merge sets its own message inside its own transaction.
- The branch-only flag belongs to the token, so never give the agent a password. In QoD 0.15.3, which the demo runs, a token works on MCP and REST only. [Since QoD 0.16](https://docs.starlake.ai/qod/upgrading/to-0-16#personal-access-tokens-on-flightsql), it also connects on [Flight SQL](https://docs.starlake.ai/qod/duckdb/flight-sql-server), with its branch-only rule.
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
