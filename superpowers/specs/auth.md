# Auth

Who may call Hotline, and who a caller is. Every requirement here is *(proposed)*. The server checks
the bearer itself, at every door, with one server token and, beside it, JWTs from one OIDC issuer.

## Use cases

- An operator sets `auth.token`. A job that presents it is the admin, and so is a person's MCP
  client that carries it; a request without it is refused.
- A team signs in through its identity provider. Two people both name their workspace `docs`, and
  each has an inbox of their own.
- One person runs Claude Code and Antigravity in one workspace under the name `docs`. Each client has
  its own inbox, and neither reads the other's tasks.
- A developer runs Hotline over stdio with no auth. Every caller is the one subject.

## Signing in

**AUTH-1.** *(proposed)* Sign-in is `kubed-mcp`'s two components, its token sign-in and its
OIDC sign-in (CFG-17), and Hotline reads who is calling only from the principal they give. A request
whose bearer is `auth.token` is the admin. When `oidc` is set, a bearer that is a JWT signed by a
key from `oidc.jwks_uri`, issued by `oidc.issuer` for `oidc.audience` and holding one of
`oidc.roles`, is admitted as its subject, its `sub` claim, with its `preferred_username` as its user
name, or its `sub` when it has none. Each works alone, and with both either is let in. With neither set there is no auth, and
every caller is the one subject. Stdio has no auth whatever the config says.

**AUTH-2.** *(proposed)* AUTH-1 holds at every door: `/mcp`, the A2A routes and cards, and the
HTTP routes (HTTP-2, HTTP-6). `/health` and `kubed-mcp`'s other health routes stay open. A
refused request is `401` with `WWW-Authenticate: Bearer`, and its text quotes nothing the request
sent. A gateway in front must pass the bearer on to Hotline. Without it, Hotline sees no subject.

## The caller

**AUTH-3.** *(proposed)* A caller is its name (MCP-37), its subject (AUTH-1) and its client
(AUTH-4) together. The three scope its tasks, its conversations and its inbox (MAIL-23). A name that
a notifier covers is the one exception: it is one caller whatever the client (MAIL-26).

**AUTH-4.** *(proposed)* A caller's client is the short name `kubed-mcp` works out for the request
(`claude`, `antigravity`, `codex` and so on), from the MCP client's own name first and the
`User-Agent` after it. A client it doesn't know is `other`. `Hotline-Client` (MCP-1) sets the client
for any MCP connection, as a slug. An A2A caller's client is always `a2a`: A2A reads no Hotline
header but the caller's name (A2A-8). The client is self-asserted, so it keeps one subject's
clients apart and nothing more: what another subject may read is decided by the subject alone.

**AUTH-5.** *(proposed)* A caller of another subject, or another client, under the same name never
reads, cancels or continues the first caller's tasks and conversations, and never reads, takes,
answers or refuses the mail in its inbox. Each is not found to it, as another caller's task is
(MCP-18).

**AUTH-6.** *(proposed)* The admin sends and reads as any caller does, under the name it gives.
It may also refuse any message (MAIL-35).

**AUTH-7.** *(proposed)* The person goes with the call. A task records its sender's subject and
user name (DOM-8), from MCP, from an MCP task's worker (MCP-16) and from A2A, whether or not the
bearer has expired since. A message in an inbox shows its sender's user name beside its address
(MCP-39). No token is stored with a task, logged or sent to a backend.
