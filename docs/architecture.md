# OrchestNode — System Architecture

**Status:** Locked at SYNC 1 (2026-07-14).
**Audience:** Anyone reading the repo for the first time, or a reviewer asking "how does it actually work?"

---

## 1. One-glance diagram

```
                    ┌─────────────────────────────────────────────┐
   External events  │            ORACLE ARM VM (free)             │
   (webhooks)       │  ┌──────────┐   ┌───────┐   ┌────────────┐   │
  GitHub Issues ───▶│  │  n8n     │──▶│ Redis │──▶│ n8n workers│   │
  Stripe test   ───▶│  │ webhook  │   │ queue │   │   (x2)     │   │
  Uptime Kuma   ───▶│  │ process  │   └───────┘   └─────┬──────┘   │
  Telegram      ───▶│  └────┬─────┘                     │          │
                    │       │     n8n main (scheduler)  │          │
                    │       └──────────┬────────────────┘          │
                    │                  ▼                           │
                    │            ┌───────────┐   DLQ table         │
                    │            │  policy   │   audit_log         │
                    └────────────┤  engine   ├─────────────────────┘
                                 └─────┬─────┘
                    correlation_id flows through every step
                                       │
        ┌──────────────────────────────┼───────────────────────────┐
        ▼                              ▼                            ▼
  ┌────────────┐            ┌──────────────────────┐         ┌────────────┐
  │  Supabase  │◀── RLS ───▶│  Next.js operator UI │         │  Telegram  │
  │  Postgres  │  tenant_id │  (Vercel, free)      │         │  HITL bot  │
  │  +audit    │            │  tenants·audit·DLQ   │         │  approvals │
  │  +DLQ      │            │  replay·health       │         └────────────┘
  └────────────┘            └──────────────────────┘
        ▲
        │  /metrics endpoint (Prometheus)
        │
   Grafana Cloud (free tier)  ←── Grafana Agent on the VM
```

---

## 2. Process topology (Oracle VM)

| Process | Container | Responsibility |
|---|---|---|
| **n8n main** | `n8n-main` | Scheduler (cron workflows), workflow editor UI, global error workflow. |
| **n8n webhook** | `n8n-webhook` | Receives all external webhooks (Stripe, GitHub, Uptime Kuma, Telegram). Webhook-only, never executes workflows. |
| **n8n workers** | `n8n-worker-1`, `n8n-worker-2` | Pull jobs from Redis, execute workflow runs. Horizontally scalable. |
| **Redis** | `redis` | Job queue. n8n's queue mode backend. |
| **Caddy** | `caddy` | TLS termination + reverse proxy. Single ingress for `https://<N8N_DOMAIN>`. |

`EXECUTIONS_MODE=queue` on every n8n container makes the webhook process push jobs to Redis and the workers pull them — *real* queue semantics, not a single-process n8n.

---

## 3. Data flow

A canonical request (Stripe checkout completed):

1. **Webhook ingress** — `n8n-webhook` receives `POST /webhook/stripe-onboarding`. Generates `correlation_id` and `idempotency_key` (derived from `event.id`).
2. **Idempotency check** — calls `00-backbone-idempotency-check`. If duplicate, returns `{dup:true}` and exits cleanly.
3. **Policy resolution** — calls `00-backbone-resolve-policy` with the new tenant's id. Returns the tenant's JSONB policy (retry rules, approval thresholds, entitlements).
4. **HITL gate** — `00-backbone-telegram-approve` sends a Telegram message with inline *Approve / Reject* buttons, then `Wait`s for the callback.
5. **Provisioning saga** — Service workflow creates tenant row, opens workspace, files onboarding GitHub Issues. Each step writes an audit row via `00-backbone-write-audit`.
6. **Compensation** — If any step fails, the global error workflow (`00-backbone-error-to-dlq`) writes the failed event to `dead_letter_queue` and alerts Telegram. Rollback sub-steps run from the compensation handler.
7. **Operator replay** — From the operator console, an operator clicks *Replay*. The frontend POSTs to `/webhook/dlq-replay` (Contract B), which fetches the DLQ row and re-injects the original payload with the **same** `correlation_id`.

Throughout, every audit row and every DLQ row stores the `correlation_id`, making a single UUID enough to reconstruct the full lifecycle.

---

## 4. Multi-tenant isolation

Postgres Row-Level Security is the *only* gate. Every table that holds tenant-scoped data has:

```sql
ALTER TABLE <table> ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON <table>
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

The frontend uses the **anon** key (RLS-enforced). Only n8n workflow credentials use the service-role key, and only when a particular workflow explicitly bypasses RLS with a documented reason.

This means: even if the frontend is compromised, no operator can read another tenant's rows.

---

## 5. Observability

- **Metrics:** `N8N_METRICS=true` exposes `/metrics` in Prometheus format. Grafana Agent on the VM scrapes it and remote-writes to Grafana Cloud free tier.
- **Audit:** `audit_log` is the source of truth for any operator question ("what happened to tenant X for event Y?"). The audit page is the observability hero feature of the operator UI.
- **DLQ alerting:** Every DLQ insertion fires a Telegram alert to the ops channel with the `correlation_id`, workflow, and error excerpt.
- **Uptime:** Uptime Kuma pings every public endpoint (n8n webhook base, the Next.js UI, key API endpoints) and fires incident webhooks into Service 5.

---

## 6. Why this design

- **Real queue mode, not single-process.** A single n8n process is a portfolio red flag; queue mode demonstrates production-grade reliability awareness.
- **JSONB policy engine.** `tenant_policies.retry_rules` and `approval_thresholds` mean tenant A can require 4 retries and Director approval while tenant B gets 2 retries and Manager-only. *No if-branches in workflow code.*
- **Global error workflow.** Service workflows just "fail normally"; a *separate* workflow owns the DLQ insert + Telegram alert. Single point of truth for failure handling.
- **Idempotency keys from stable source IDs.** Stripe's `event.id` is the key — fire the same webhook twice, only one effect. Random keys would defeat the purpose.
- **Correlation IDs everywhere.** A `correlation_id` column on `audit_log`, `dead_letter_queue`, `dsar_requests`, and as a Grafana label. One UUID = entire trace.

---

## 7. What is *not* built (documented under `docs/production-topology.md`)

- Multi-region failover
- Kubernetes HPA on queue depth
- Cross-AZ redundancy
- Streaming replicas of Postgres

These are *documented* as the natural next step from a free-tier prototype to a paid deployment, but not implemented. Honesty about scale limitations is the point.
