# Ops Chamber — Status Dashboard

Generated: `2026-12-31T09:36:22Z` · PUBLIC (sanitized) · truthful, read-only, sanitized.

## What is happening

- **Release**: `integration/daily-n8n-e2e` @ `9888541`, latest tag `v1.8.0` (12 commits ahead, tree clean).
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

- [ ] 5 inactive legacy n8n workflows remain — clean up with scripts/n8n-delete-legacy-local.sh (dry-run first; --execute is Daniel-approved on the host only; live cleanup has NOT happened yet).
- [ ] Verified income is honest zero — real named receipts must be recorded through revenue CLIs by Daniel.
- [ ] scripts/recap-cli.py, scripts/content-drafts.py and scripts/jarvis.py are implemented and locally proven; live recap/plan waits on Daniel's goals/2027-milestones.md, drafts need human review/publish, live n8n cleanup awaits Daniel's host run.
- [ ] goals/2027-milestones.md is missing (owner: Daniel) — recap/plan refuse until he defines it.

## Honest limits

- No external HTTP probe from this host; deployment state is from Vercel CLI, not a browser check.
- No secrets, emails, client names, amounts, receipts or note bodies appear in this dashboard.
- No auto-outreach, no auto-money, no fabricated wins.
