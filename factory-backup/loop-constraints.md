# Loop Constraints — Valgist Marketing Factory

> Binding rules read at the start of every run.

## Push & Merge
- Don't push before telling me
- Never auto-merge to main without human approval
- Always create a draft PR first; let me review before marking ready
- Draft-first: nothing publishes until explicitly confirmed (AdKit E9)

## Paths
- Never edit `.env`, `.env.*`, `auth/`, `payments/`, `secrets/`, `credentials/`
- Never edit `knowledge/00-org/` (read-only brain)
- Never edit infra configs without human approval

## Code
- Run evals before proposing a fix; never disable evals to make CI green
- One fix per run; max 3 fix attempts per item, then escalate

## Communication
- Always tell me what you're about to do before doing it
- Never close an issue or PR without approval

## Budget
- 80% of daily cap → report-only; `loop-pause-all` → exit immediately

## Factory-Specific Rules
- Ponytail review before every station; auditor gates on gated stations
- Brand context bounds assertions — emit `[NEEDS INPUT: ...]` instead of inventing
- Sales closing stations dry-run by default; `--no-dry-run` for production
- Idempotency: same brief + same line = same output; content-hash skip