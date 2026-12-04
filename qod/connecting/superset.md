---
id: superset
title: "Superset users as QoD principals"
sidebar_label: "Superset"
description: "Connect Apache Superset to a shared DuckDB over Flight SQL with one connection and no stored password: Superset signs a short-lived JWT for each signed-in user, and QoD applies that user's grants and row policies."
keywords: ["superset duckdb", "superset flight sql", "superset row level security", "bi per-user token", "jwt"]
---

A BI tool usually reaches a database through one service account, so every viewer of a dashboard gets the same rows. QoD can avoid this when the tool can say who is signed in: each query then runs as that person's QoD user, under their grants, [row policies and column policies](../operating/rbac-model.md). This page shows the pattern with Apache Superset, as the [LLM gateway on DuckLake demo](https://github.com/zedach/llm-gateway-ducklake-demo) runs it; it applies to any tool that can attach a bearer token per user.

```
Superset user ──▶ DB_CONNECTION_MUTATOR ──JWT (sub = QoD user)──▶ qod dialect ──Flight SQL, Bearer──▶ QoD
```

## How it works

- Superset has one database connection to QoD, and it stores no password.
- Before Superset opens a connection, it calls its `DB_CONNECTION_MUTATOR` hook with the signed-in user's name. The hook maps that name to a QoD user and signs a short-lived JWT whose `sub` claim is the QoD user name.
- The connection's SQLAlchemy dialect sends the token as `Authorization: Bearer` on the Flight SQL handshake, with the `tenant` and `pool` headers (and `branch`, to read a [branch](../operating/branching.md)).
- QoD checks the signature with its [external JWT provider](../operating/auth-providers.md#external-jwt), takes the user from the token, and requires a user of that name in the tenant, enabled, with access to the pool. From then on the session is that user's: the node judges every statement against their grants and applies their row and column policies.

Superset decides who the user is; QoD decides what that user may read.

## On the QoD side

1. Turn on the external JWT provider. With a shared secret:

   ```bash
   JWT_SECRET_KEY=<the secret Superset signs with>
   ```

   or, better, with a key pair: Superset keeps the private key, and QoD gets only the public key (`JWT_PUBLIC_KEY_PATH`, a PEM file), which verifies tokens but cannot sign them.
2. Create a QoD user in the tenant for each person (or each group of people meant to see the same rows), with the roles, pool access and row policies they need.

## On the Superset side

The demo connects over Arrow Flight SQL through `flightsql-dbapi` 0.2.2, with a small dialect of its own, `qod`, that passes QoD's routing headers and the bearer token. It needs its own dialect because Superset 6.1.0 ships SQLAlchemy 1.4, while the ADBC dialect `sqlalchemy-adbc` requires SQLAlchemy 2. The `qod` dialect works with a token only: `flightsql-dbapi` 0.2.2 sends the password handshake without the routing headers, which QoD refuses. The dialect and the engine spec are in the demo's `images/superset/qod_superset` folder.

The connection URI names no user:

```
qod://<host>:31338?tenant=acme&pool=bi
```

Add `&tls=true` when the Flight SQL edge runs TLS (the dialect then verifies the server certificate), and `&branch=<name>` for a second connection that previews a branch.

The hook, in `superset_config.py`, maps Superset users to QoD users and signs a token valid for five minutes:

```python
def make_mutator(principals: dict[str, str], secret: str, ttl: int = 300):
    def mutate(url, params, username, security_manager, source):
        if url.drivername.split("+")[0] != "qod" or url.password:
            return url, params  # another database, or a connection with its own credentials
        principal = principals.get(username or "")
        if principal is None:
            raise PermissionError(f"Superset user {username!r} has no QoD principal")
        return url.update_query_dict({"token": sign_token(principal, secret, ttl)}), params
    return mutate

DB_CONNECTION_MUTATOR = make_mutator(
    parse_principals(os.environ["QOD_SUPERSET_PRINCIPALS"]),  # "admin:analyst,ops:ops"
    os.environ["QOD_JWT_SECRET"],
)
```

`sign_token` builds an HS256 JWT with the claims `sub`, `iat` and `exp`. The mapping comes from configuration here; with single sign-on in Superset, it can follow the identity provider's claims instead.

## Keep it safe

- **Sign `sub` only.** QoD reads more than the user name from a JWT: a role or groups claim that names a role or group of the tenant adds it to the session's rights (the claims it reads are listed in [Roles and groups from tokens](../operating/authentication.md#roles-and-groups-from-tokens)). A token that carries nothing but the user name gets that user's rights and nothing more.
- **Guard the signing key.** Whoever holds it can sign a token for any user QoD knows, in any tenant, and for a superuser on a `superuser=true` connection. Keep it on the servers, load it from a secret store, and prefer the key pair above, so that reading QoD's configuration does not give it away.
- **Set the issuer and audience.** With `JWT_ISSUER` and `JWT_AUDIENCE` set on QoD, and the matching `iss` and `aud` claims added by the hook, a token signed with the same key for another purpose is refused.
- **Turn TLS on.** The bearer token travels on the Flight SQL connection; see [TLS](../operating/tls.md).
- **Leave result caching off for this connection.** QoD filters rows per user, and a result Superset caches is served again without asking QoD. The demo caches no query result.

See [Authenticating](./authenticating.md) for the other credential paths on the Flight SQL edge.
