# Ops Chamber — Status Dashboard

Generated: `2026-12-30T16:03:21Z` · PUBLIC (sanitized) · truthful, read-only, sanitized.

## What is happening

- **Release**: `integration/daily-n8n-e2e` @ `155782b`, latest tag `v1.8.0` (7 commits ahead, tree clean).
- **Gates**: `./scripts/verify-all.sh` = **GREEN** (chamber gates + diff check).
- **Runtime**: n8n health `ok`, container `running`, email bridge `running`, Tailscale serve `tailnet-only`.
- **Active n8n schedules**:
  - 2 active schedule(s): cron 0 0 7 * * *
- **Pipeline (counts only)**: {'named': 0, 'contacted': 0, 'conversation': 0, 'demo': 0, 'pilot': 0, 'paid': 0, 'closed': 0, 'outreach_events': 0} · DUE: {'today': 0, 'overdue': 0, 'stale': 0, 'upcoming': 0} · Income: `none yet (honest zero)`.
- **Latest daily log**: `2026-12-26.md`.
- **Vercel projects**:
  - 18 projects via CLI (0 paused); readiness: 18 NOT_INSPECTED
  - Note: External HTTP probe from this host is blocked; deployment state comes from Vercel CLI, not a live browser check.

## What must be done

- [ ] 5 inactive legacy n8n workflows remain — delete by explicit ID in the n8n UI (CLI 1.109.2 has no delete:workflow).
- [ ] Verified income is honest zero — real named receipts must be recorded through revenue CLIs by Daniel.
- [ ] W7.5 real operating loop, content pipeline and Jarvis v0 are planned, not started (see sprints/).

## Honest limits

- No external HTTP probe from this host; deployment state is from Vercel CLI, not a browser check.
- No secrets, emails, client names, amounts, receipts or note bodies appear in this dashboard.
- No auto-outreach, no auto-money, no fabricated wins.
