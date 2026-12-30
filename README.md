# ops-status (public mirror)

Public, sanitized status of Daniel's Ops Chamber. Generated read-only by
`scripts/observability.py --public` from the private chamber repo — counts and
deployment readiness only. No secrets, emails, client names, amounts, receipts,
note bodies, internal project IDs, or internal paths appear here; unavailable
sources report `UNVERIFIED`, never healthy.

- `STATUS.md` — GitHub-readable status (what is happening, what must be done, honest limits).
- `index.html` — the same status as a static page (no JavaScript, no external assets, no network calls).

Refresh policy (Daniel-owned): publishing requires Daniel's explicit approval.
Regenerate with `python3 scripts/observability.py --public --out-dir <this-clone>`
from the private chamber repo, verify the sanitizer passes, then commit and push.
