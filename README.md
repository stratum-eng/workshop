# workshop

Stratum's agent workshop: a reusable GitHub Actions workflow that turns
contracted Stratum issues into merged changes, with coding agents working
through Stratum's own gates. Moved here from stratum-eng/stratum (SI-235), which
calls it every hour from its own `.github/workflows/workshop.yml`, pinned to a
commit of this repository.

- `.github/workflows/workshop.yml`: the workflow (`workflow_call`).
- `scripts/workshop.mjs`: its plain-code steps (gate, merge pass, intake, plan
  check, record). `scripts/workshop-mcp-proxy.mjs`: the relay that holds the
  Stratum token so no agent does.
- `docs/workshop/`: what the agents do and the prompts they run, and the
  runbook, [`docs/workshop/actions.md`](docs/workshop/actions.md), including
  how to call the workflow.
- `tests/`: the scripts, the relay and the workflow's guardrails. `npm ci`,
  then `npm run lint` and `npm test`; CI runs both on every pull request.

A change here reaches a caller only when the caller bumps its pinned commit.
