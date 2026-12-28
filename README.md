## Muhammad Haris Javed

Backend and applied-AI engineer. I build the software around language models: the
services, the data, the checks and the controls that make a model safe to put in
front of real users.

### Selected work

**[GitHub Steward](https://github.com/mharisjaved/github-steward)** · Python, PostgreSQL, SQLAlchemy, Alembic
Reads a pull request and answers `ready`, `not ready` or `cannot tell`, with every reason.
- Reads GitHub twice and compares the snapshots; if they differ it retries once, then
  refuses to guess.
- Deterministic rules: the same facts, rules and time always give the same answer.
- Facts are stored append-only in PostgreSQL; an older reading can never replace a newer one.
- Ports-and-adapters layout enforced in CI by `import-linter`, with `mypy` and `ruff`;
  over 2,000 tests in the recorded run.

**[Approval-Gated Agent Harness](https://github.com/mharisjaved/approval-gated-agent-harness)** · Python, FastAPI, LangGraph, SQLite
Eight projects built on one rule: the model proposes, deterministic code decides.
- Identity comes from the server, never from the model; role and scope policy before any tool runs.
- Human approval is bound to a hash of the exact validated arguments, so an approval
  cannot be reused for a different action.
- A durable side-effect ledger makes actions idempotent across restarts, with a remote
  duplicate check before a real GitHub write.
- About 3,000 tests across six of the projects.

**[OAuth 2.0 / OpenID Connect server](https://github.com/mharisjaved/oauth-oidc-reference-server)** · Python, FastAPI, Authlete
A database-less authorization server: FastAPI endpoints that delegate protocol decisions,
tokens and keys to the Authlete API.
- Endpoints for authorization code, token, introspection (RFC 7662), revocation (RFC 7009),
  pushed authorization requests (RFC 9126), dynamic client registration (RFC 7591),
  grant management, discovery and JWKS.
- OpenID Federation and OID4VCI credential-issuer endpoints.
- Behaviour tests with pytest and httpx, checked against Authlete's Java reference server.
- Upstream: an open pull request to Authlete's Python SDK.

**Real-time voice agent** (internship, code private)
Led development of a voice agent that answers phone calls: Asterisk and VICIdial
telephony bridged to the OpenAI Realtime API over WebSockets. Audio conversion between
8 kHz telephone audio and the 24 kHz model stream, a state machine that keeps the call
on script, transfer to a human, and clean recovery from interruptions, silence and
dropped sessions.

**Research** · Temporal retrieval over clinical notes: whether the time intent of a
question (current, past or trend) improves retrieval beyond semantic similarity.
First-listed of six authors; manuscript under peer review.

### How I work

Specification first, tests as the gate, small reviewed changes. I use AI coding agents
for much of the typing and own the design, the specifications and the review; each
repository says how it was built.

### Stack

**Languages** Python · TypeScript · SQL
**Backend** FastAPI · NestJS · SQLAlchemy · TypeORM · REST · WebSockets
**Data** PostgreSQL · Redis · SQLite
**AI** OpenAI and Realtime APIs · LangGraph · retrieval and evaluation
**Telephony** Asterisk · VICIdial · AMI
**Tooling** Git and GitHub Actions · Docker · pytest · mypy · ruff · uv

[LinkedIn](https://linkedin.com/in/harisjaved-cs)
