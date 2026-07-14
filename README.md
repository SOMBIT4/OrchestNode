# OrchestNode

> A self-hosted, multi-tenant customer-operations control plane built on **n8n in queue mode**. It ingests lifecycle events from CRM, billing, support, identity, and incident systems, resolves each tenant's policy, orchestrates downstream APIs with idempotency and compensating actions, supports human-in-the-loop approvals, and gives operators full audit trails plus one-click DLQ replay — all running at zero infrastructure cost.

**Repository:** `orchestnode`
**Portfolio target:** Automation Expert role.
**Time budget:** 2 days · **Cost:** $0 (only Oracle needs a card, never charged).

The name **OrchestNode** blends *Orchestration* (multi-service coordination) and *Node* (n8n's node-based architecture) — enterprise-grade, memorable, and accurate.

---

## 🚀 What it is

OrchestNode is a portfolio-grade, zero-cost automation control plane that demonstrates the patterns an enterprise automation platform charges real money for — built instead with free, open-source primitives.

It is the open-source analogue of *OpsFabric 360*: the same 11 services, the same architectural primitives (queue mode, idempotency, DLQ + replay, HITL approvals, RLS, correlation IDs, observability), but every enterprise/paid dependency swapped for a free, self-hosted equivalent.

The 11 services:

| # | Service | Free trigger | Free downstream |
|---|---|---|---|
| 1 | Onboarding & provisioning | Stripe test `checkout.session.completed` | Tenant row, workspace, GitHub onboarding issues, Telegram CSM ping |
| 2 | Identity lifecycle | Cron + webhook | Mock SCIM sync, seat reconciliation, exception issues |
| 3 | Billing & dunning | Stripe test `invoice.payment_failed` | Per-tenant retry policy, health update, Telegram finance/CSM alert |
| 4 | Support SLA escalation | GitHub Issues cron scan | Telegram escalation thread, owner ping |
| 5 | Incident communications | Uptime Kuma webhook | Tenant segmentation, status channel post, outreach issues, postmortem |
| 6 | Health & churn risk | Cron over SQL views | Health delta detection, CSM playbook routing |
| 7 | Renewal & expansion | Cron (contract window + health) | Renewal package build, outreach scheduling |
| 8 | DSAR / privacy | Trust-center intake webhook | PII locate, JSON export, deletion/suppression, evidence row |
| 9 | Replay & auto-remediation | n8n global error workflow + DLQ | Classification, safe retry, operator Replay button |
| 10 | Revenue reconciliation | Daily cron batch | CRM vs billing vs entitlement diff |
| 11 | Compliance reporting | UI + scheduled export | Audit dashboard, correlation-ID traces, retention enforcement |

---

## 💸 The paid → free mapping (headline artifact)

| OpsFabric (paid / enterprise) | Free equivalent used by OrchestNode | Why it's valid |
|---|---|---|
| Kubernetes queue mode (main/webhook/worker pods) | n8n queue mode via docker-compose on Oracle ARM VM (main + webhook + N workers + Redis) | Same architecture & reliability semantics — Compose instead of K8s |
| AWS EventBridge / SQS + DLQ | Redis (n8n's queue) + Postgres `dead_letter_queue` table | Real durable queue + real DLQ isolation |
| Stripe (billing) | Stripe test mode (free forever) | Test mode has full API + webhooks, no cost |
| Okta / Entra ID (IdP + SCIM) | Mock SCIM workflow | Demonstrates real SCIM semantics at zero cost |
| Zendesk / Intercom (support) | GitHub Issues as ticket system (free API) | Tickets, priorities, ages, webhooks — SLA-breach source |
| PagerDuty (incidents) | Uptime Kuma (OSS monitoring) webhook | Fires real incident webhooks |
| Snowflake / warehouse | Supabase Postgres + SQL views for health signals | Real warehouse-style queries |
| Slack (notify + approvals) | Telegram Bot with inline buttons | Full HITL: wait states, reminders, escalation |
| Jira (work management) | GitHub Issues / Projects (free API) | Task creation, assignment |
| AWS Secrets Manager + KMS | n8n credentials + encrypted `.env` | External secret-store pattern |
| Prometheus / Grafana / Loki / Tempo | n8n Prometheus metrics + Grafana Cloud free | Real metrics, logs, dashboards |
| Aurora Global + RLS | Supabase Postgres + Row-Level Security | *Identical* tenant-isolation mechanism |
| GitHub Actions + Argo CD | GitHub Actions (free) | Real CI/CD |
| Custom control-plane UI | Next.js on Vercel (free) | Custom operator console |

No card is charged except Oracle (never billed). Stripe test mode and Grafana Cloud free need an email only.

---

## 🧱 Locked-in stack

| Concern | Decision |
|---|---|
| n8n host | Oracle Cloud Always Free ARM VM (4 cores / 24 GB) |
| Automation backbone | n8n in **queue mode** (main + webhook + workers + Redis) |
| Notifications + HITL | Telegram Bot with inline approve/reject buttons |
| Frontend | Next.js 14 (App Router) + TypeScript on Vercel (free) |
| Database | Supabase Postgres (free 500 MB) with Row-Level Security |
| DLQ | Postgres `dead_letter_queue` + n8n global error workflow |
| Observability | n8n Prometheus metrics → Grafana Cloud free tier |
| CI/CD | GitHub Actions (free) |
| HTTPS | Caddy (auto free SSL via Let's Encrypt) |

---

## 📂 Repository structure

```
orchestnode/
├── README.md              ← you are here
├── docker-compose.yml     ← n8n queue mode + Redis + Caddy
├── .env.example           ← all env vars (no values)
├── .gitignore
├── CODEOWNERS
├── docs/
│   └── architecture.md    ← component diagram + data flow
├── infra/
│   └── oracle-setup.md    ← VM provisioning notes
├── db/
│   ├── schema.sql         ← tenants, policies, audit, DLQ, idempotency
│   ├── rls-policies.sql   ← Row-Level Security
│   └── seed.sql           ← 10 sample tenants + realistic data
├── workflows/             ← n8n backbone + 11 service workflows
└── frontend/              ← Next.js operator console (deployed to Vercel)
```

---

## 🏃 Quick start (local dev)

```bash
# 1. Clone & enter
git clone https://github.com/<your-handle>/orchestnode.git
cd orchestnode

# 2. Copy environment template
cp .env.example .env
# ...fill in Supabase, Stripe test, Telegram bot token, GitHub token

# 3. Bring up the automation plane
docker compose up -d

# 4. Open the operator console
cd frontend
pnpm install
pnpm dev
# http://localhost:3000
```

> Full deployment guide lives in [`docs/runbook.md`](./docs/runbook.md).

---

## 🎯 Portfolio talking points

1. **Queue-mode excellence** — real `EXECUTIONS_MODE=queue` with separate main, webhook, and worker processes.
2. **Idempotency by design** — `INSERT ... ON CONFLICT DO NOTHING` on `idempotency_keys`, keys derived from stable source event IDs.
3. **DLQ + operator Replay** — global n8n error workflow writes failures to Postgres, UI exposes a Replay button that re-injects with the same `correlation_id`.
4. **HITL orchestration** — Telegram inline buttons, `Wait` nodes, reminder cron, second-approver escalation on SLA breach.
5. **Multi-tenant isolation** — Postgres Row-Level Security on every `tenant_id` column, anon-key reads only the tenant's data.
6. **Correlation-ID tracing** — single `correlation_id` flows webhook → n8n execution → audit row → Grafana label.
7. **Policy engine** — `tenant_policies.retry_rules` and `approval_thresholds` are JSONB-driven, not hardcoded `if`s.
8. **Compensating actions** — saga pattern rolls back partial provisioning steps on mid-flight failure.
9. **Zero infrastructure cost** — every paid tool swapped for a free equivalent; only Oracle (never charged) requires a card.
10. **Clean commit history** — 32 atomic commits across 7 phases tell the story of methodical engineering.

---

## 📚 Further reading

- [`docs/architecture.md`](./docs/architecture.md) — component diagram and data flow
- [`docs/runbook.md`](./docs/runbook.md) — deployment, ops, incident response
- [`docs/production-topology.md`](./docs/production-topology.md) — multi-region / K8s scaling (documented, not built)

---

## 🙏 Acknowledgments

Inspired by OpsFabric 360. Built with: **n8n**, **Supabase**, **Oracle Cloud Always Free**, **Telegram Bots**, **GitHub Issues**, **Uptime Kuma**, **Grafana Cloud**, **Vercel**, **Next.js**, **Tailwind**, **shadcn/ui**, **Caddy**, **Redis**.

No paid services are required to run this project.
