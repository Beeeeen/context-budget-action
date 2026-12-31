# Context Budget

> **Moved.** Use `Beeeeen/mcp-wtf/actions/budget@v0.4.0`, from [mcp-wtf](https://github.com/Beeeeen/mcp-wtf). This repository is archived. `@v0` keeps working and now runs mcp-wtf, with the same inputs, outputs and file names.
>
> **Security:** up to v0.1.1, the saved `context-xray-report.json` contained the `env` and `headers` values from your MCP config. From v0.1.2 on, and with `@v0`, they are masked. If you cached or uploaded an earlier report, rotate those credentials. If you pinned `@v0.1.0`, `@v0.1.1` or a commit, move to `@v0`.

**Fail the build when your agent's context bill grows past what you budgeted.**

[![CI](https://github.com/Beeeeen/context-budget-action/actions/workflows/ci.yml/badge.svg)](https://github.com/Beeeeen/context-budget-action/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/Beeeeen/context-budget-action.svg)](./LICENSE)

Every MCP server in your repo's config injects its full tool catalog — every description, every JSON schema — into **every request** your agent makes, and your CLAUDE.md / rules files ride along too. That number only ever goes up, one harmless-looking PR at a time, and nothing in your pipeline watches it.

This action puts a number on it and holds the line:

```yaml
- uses: Beeeeen/context-budget-action@v0
  with:
    budget: 8000   # max context-window tokens per request
```

Under the hood it runs [`mcp-wtf cost`](https://github.com/Beeeeen/mcp-wtf) (zero dependencies) against the workspace: it discovers MCP configs (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, …), starts each server and performs the MCP handshake, weighs every tool definition, adds the instruction files agents load on their own (CLAUDE.md, AGENTS.md, `.cursor/rules`, skills), and **fails the job when the total crosses your budget**. The full report lands in the job summary.

## Show what changed, not just that it broke

Diff against a baseline saved from your main branch, so the failing PR shows exactly which server or tool got heavier:

```yaml
- uses: actions/cache/restore@v4
  with: { path: context-xray-baseline.json, key: context-baseline-${{ github.base_ref }} }

- uses: Beeeeen/context-budget-action@v0
  id: budget
  with:
    budget: 8000
    baseline: context-xray-baseline.json
```

On main, save the fresh report back as the next baseline:

```yaml
- run: cp context-xray-report.json context-xray-baseline.json
- uses: actions/cache/save@v4
  if: github.ref == 'refs/heads/main'
  with: { path: context-xray-baseline.json, key: context-baseline-main-${{ github.run_id }} }
```

## Inputs

| input | | default |
|---|---|---|
| `budget` | max context tokens per request; the job fails above this | *(required)* |
| `config` | weigh one specific MCP config file instead of discovering | discover |
| `baseline` | saved JSON report to diff against | — |
| `precise` | exact counts via the free Anthropic `count_tokens` API (needs `ANTHROPIC_API_KEY`) | `false` |
| `version` | mcp-wtf version to run, 0.4.0 or later | `latest` |

## Outputs

| output | |
|---|---|
| `total` | measured context tokens per request (MCP + agent files) |
| `report` | path of the saved JSON report (`context-xray-report.json`) — cache it as the next baseline |

## Picking a budget

Run `npx mcp-wtf cost --project` locally, look at the grand total, add ~20% headroom. As a reference point: 8,000 tokens is 4% of a 200k context window spent before anyone types a word — on tool definitions your agent may never call that session.

Exit behavior: over budget fails the job (exit 3). Servers that fail to start also fail the job (exit 1) — a server that cannot start in CI is a finding, not noise; the report prints the reason and its stderr.

## Newsletter

**[Agent Receipts](https://receipts.yangjiawei.com)** — weekly, first-hand numbers from building and shipping tools like this one: what I measured, what broke, and what I got wrong. [Subscribe](https://receipts.yangjiawei.com/subscribe).

## License

MIT
