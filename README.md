<p align="center">
  <img src="docs/images/homepage.png" alt="Sadhak homepage showing a deterministic blast-radius verdict" width="100%" />
</p>

<h1 align="center">Sadhak</h1>

<p align="center">
  <strong>See the blast radius before you break it.</strong><br />
  Change intelligence for automations, data, APIs, and the agents that operate them.
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#mcp-tools">MCP tools</a> ·
  <a href="#testing">Testing</a>
</p>

---

Sadhak builds a living dependency graph across operational systems, preserves the human reason behind each connection, and evaluates proposed changes before they cause damage. Its verdict path is deterministic: graph traversal and explicit scoring produce an auditable `APPROVE`, `WARN`, or `BLOCK` without putting an LLM in the decision loop.

## Why Sadhak exists

Modern operations rarely live in one codebase. A field in Airtable can feed an n8n workflow, write into Postgres, trigger a report, and quietly support a revenue-critical process. The person changing that field often sees only the field—not the chain behind it.

Sadhak makes that hidden chain visible and actionable:

- **Map:** Cartographer crawls connected systems and reconciles them into one versioned dependency graph.
- **Explain:** Historian investigates Slack, GitHub, and internal documents to recover why dependencies exist. AI-generated rationale remains a draft until a human confirms it.
- **Gate:** Sentinel traverses the graph, scores downstream impact, and returns a reproducible verdict with evidence.
- **Respond:** Reflex detects changes made outside a gate, raises incidents, and supports connector-specific reverts where available.
- **Review:** Reviewer measures drift, concentration, incidents, and verdict quality over time.

## How it works

```text
Connected systems          Dependency intelligence             Enforcement

n8n ───────────┐           ┌──────────────────────┐          GitHub checks
Airtable ──────┤── crawl ─▶│ Cartographer         │          MCP clients
PostgreSQL ────┤           │ normalize + reconcile│              │
GitHub ────────┤           └──────────┬───────────┘              ▼
Slack ─────────┘                      │                  ┌───────────────┐
                                      ▼                  │   Sentinel    │
                           ┌──────────────────────┐       │ APPROVE/WARN/ │
                           │ PostgreSQL graph     │──────▶│ BLOCK + proof │
                           │ nodes, edges, reasons│       └───────┬───────┘
                           └──────────┬───────────┘               │
                                      │                           ▼
                                      └───────────────▶ audit trail / Reflex
```

A proposed change is resolved to a graph node and traversed downstream with a bounded recursive PostgreSQL query. Sadhak keeps the strongest path to each affected node, applies confidence and hop decay, and then evaluates explicit thresholds. The engine records the graph version, impacted nodes, supporting evidence, and compute time for every decision.

The current scoring model is:

```text
impact = criticality × path confidence × 0.6^(hops - 1)
```

Traversal is capped at six hops and prunes paths whose compounded confidence falls below `0.05`. A high-impact node reached through trusted edges can block a change; aggregate impact or a single-owner dependency can warn. Model-inferred edges cannot independently produce a block.

## Architecture

```mermaid
flowchart LR
    subgraph Sources[Connected systems]
      N[n8n]
      A[Airtable]
      P[PostgreSQL]
      G[GitHub]
      S[Slack]
    end

    subgraph Core[Sadhak API]
      C[Cartographer]
      H[Historian]
      D[(PostgreSQL + pgvector)]
      T[Sentinel]
      R[Reflex]
      V[Reviewer]
      M[MCP server]
    end

    W[Next.js web app]
    X[Expo mobile app]
    AI[AI agent / MCP client]

    Sources --> C
    S --> H
    G --> H
    C --> D
    H --> D
    D --> T
    AI --> M --> T
    T --> M
    T --> W
    T --> X
    Sources --> R
    R --> D
    D --> V
```

### Core components

| Component | Responsibility |
| --- | --- |
| **Cartographer** | Normalizes connector data, fuses duplicate relationships, calculates criticality, and reconciles graph versions. |
| **Sentinel** | Performs bounded graph traversal and deterministic blast-radius scoring. |
| **Historian** | Runs evidence-seeking tool loops over Slack, GitHub, and documents; it can explicitly give up instead of inventing an answer. |
| **Reflex** | Detects out-of-band changes, creates incidents, alerts operators, and routes supported reverts. |
| **Reviewer** | Collects operational signals, detects drift and concentration risk, and backtests incident decisions. |
| **MCP server** | Exposes graph, knowledge, and change-proposal tools to compatible AI clients with scoped authorization. |

### Technology

- **Web:** Next.js 15, React 19, TypeScript
- **API:** Hono, Zod, Drizzle ORM, OpenAPI
- **Data:** PostgreSQL, pgvector
- **Mobile:** Expo, React Native
- **Agent interface:** Model Context Protocol (MCP)
- **Observability:** OpenTelemetry, Prometheus, Grafana, Loki, Tempo, Alertmanager, and Sentry
- **Quality:** Vitest, Playwright, fast-check, Stryker, Biome

## Integrations

The connector registry currently includes:

| Connector | What Sadhak uses it for |
| --- | --- |
| n8n | Workflow and step discovery, change detection, and supported reverts |
| Airtable | Base, table, and field discovery plus webhook-driven change detection |
| PostgreSQL | Schema and relationship discovery |
| GitHub | Repository evidence, activity, checks, and enforcement hooks |
| Slack | Knowledge retrieval, rationale discovery, alerts, and interaction workflows |

Connector credentials are encrypted with AES-256-GCM before storage. Vendor connectors use fixed upstream domains, while network egress is guarded to reduce SSRF and credential-exfiltration risk.

## MCP tools

Sadhak can act as a context and safety layer for MCP-compatible agents. Its tool catalog includes:

- `propose_change` — records a proposal and returns a deterministic verdict; it never executes the change.
- `query_blast_radius` — explores downstream dependencies without recording a decision.
- `get_node` — returns one graph node, its direct edges, and confirmed rationale.
- `ask_docs` — answers from the organization's indexed documents with citations.
- `ask_slack` — investigates connected Slack conversations and threads.
- `github_activity` — reads deployments, pull requests, commits, checks, and CI failures.
- `ingest_document` — adds a transcript, handover, or decision record to the searchable corpus.

Permission to ask for a verdict is intentionally separate from permission to manage connectors. A `BLOCK` is evidence-backed policy, not a suggestion to find another mutation path.

## Repository layout

```text
apps/
  api/       Hono API, graph engine, connectors, workers, MCP, and enforcement
  web/       Next.js product site and application
  mobile/    Expo mobile application
packages/
  shared/    Shared schemas, contracts, and types
db/          Database initialization and migrations
ops/         Deployment and observability configuration
tests/       Load, smoke, integration, and end-to-end coverage
docs/        Generated API specification and project assets
```

## Quick start

### Prerequisites

- Node.js 22 or newer
- pnpm 9.15
- Docker with Compose
- OpenSSL for generating the local credential-encryption key

### 1. Install dependencies

```bash
pnpm install
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Set `CREDENTIAL_MASTER_KEY` in `.env` to a generated `v1:` key:

```bash
echo "v1:$(openssl rand -base64 32)"
```

The checked-in `DATABASE_URL` example already targets the local Compose database. Optional connector and model credentials can remain empty; unavailable features fail at their call site rather than weakening the deterministic gate.

### 3. Start local infrastructure

```bash
docker compose up -d db n8n
pnpm db:migrate
```

### 4. Run the applications

```bash
pnpm dev
```

| Service | Local URL |
| --- | --- |
| Web | <http://localhost:3000> |
| API | <http://localhost:3001> |
| n8n | <http://localhost:5678> |

To run only the website:

```bash
pnpm --filter @sadhak/web dev
```

## Development commands

| Command | Purpose |
| --- | --- |
| `pnpm typecheck` | Type-check every workspace package |
| `pnpm lint` | Run Biome checks |
| `pnpm test` | Run the unit test suite |
| `pnpm test:int` | Run integration tests |
| `pnpm test:e2e` | Run Playwright end-to-end tests |
| `pnpm test:goldens` | Verify Sentinel decisions against golden cases |
| `pnpm test:mutation` | Mutation-test critical decision logic |
| `pnpm check:env` | Check `.env.example` against the configuration schema |
| `pnpm check:claims` | Validate documented product claims against evidence |
| `pnpm check:openapi` | Verify the generated OpenAPI document is current |

## Testing

The safety boundary is tested at several levels:

- Example and property tests exercise scoring thresholds and invariants.
- Golden tests pin expected verdicts for boundary cases.
- Integration tests verify database traversal, tenant isolation, and MCP behavior.
- Mutation tests check whether the suite catches meaningful changes to decision logic.
- End-to-end and accessibility tests cover user-facing workflows.
- Load tests exercise the gate path separately from background jobs.

The deterministic verdict module is mechanically kept independent from model-calling code. LLM assistance is used for explanation and knowledge recovery, not as the authority that blocks production work.

## Observability

The API emits structured logs, Prometheus metrics, and OpenTelemetry traces. The local observability stack includes Grafana, Loki, Tempo, Prometheus, Alertmanager, and Alloy.

```bash
pnpm obs:up
pnpm obs:logs
pnpm obs:down
```

The homepage's `~40ms` figure refers specifically to measured graph traversal and scoring—not browser latency or an end-to-end connector operation. That compute interval is recorded as a Prometheus histogram and shown in Grafana.

## Project status

Sadhak is an engineering prototype. It contains real connectors, deterministic enforcement, audit trails, tests, and deployment infrastructure, but it should be security-reviewed and validated against an organization's own graph before being trusted as a production change-control boundary.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
