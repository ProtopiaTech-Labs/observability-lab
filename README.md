# Observability lab — terminal

Everything the course exercises run from a shell, without installing anything on your laptop:
`kubectl`, `helm`, `curl`, `jq`, Claude Code and the HolmesGPT CLI.

## Start

1. **Code → Codespaces → Create codespace on main** (a GitHub account is enough; it runs on your free Codespaces quota).
   Or open this repository in VS Code with Docker: **Dev Containers: Reopen in Container**.
   Prefer your own terminal? With the GitHub CLI: `gh codespace ssh`.
2. In the terminal:

   ```bash
   lab-login
   ```

   Paste your **lab code** and your **Grafana password** from the handout.
3. Open a new terminal. Check:

   ```bash
   kubectl get pods -n otel
   holmes ask "Which pods in namespace otel restarted today and why?"
   ```

## What `lab-login` sets up

| What | Where |
|---|---|
| Kubernetes access with your token (context `workshop`): read the whole cluster except Secrets, admin in your namespaces `collectors-<login>` and `holmes-<login>` | `~/.kube/config` |
| A read-only Grafana service account `holmes-<login>` for agents | token in `~/.lab/secrets/` |
| HolmesGPT: cluster through Kubernetes, telemetry through Grafana MCP, its own traces to the lab's Tempo (service `holmes-<login>`) | `~/.holmes/config.yaml` |
| `LOGIN`, `ME`, `GRAFANA_URL`, `GRAFANA_MCP_URL` (the names the exercises use) in every new shell | `~/.lab/env` |
| Your own key to the lab's model gateway (Claude Sonnet, Haiku and Opus 5.5, with a budget): HolmesGPT and Claude Code use it, no Anthropic account needed | key in `~/.lab/secrets/`, Claude Code in `~/.claude/settings.json` |

Secrets are never exported to your shell. An AI agent you start from this shell inherits exported variables; only the `holmes` wrapper reads the secrets, for its own process.

In Codespaces all of this, and Claude Code's login, lives in `/workspaces/.lab-home` (outside the repository) and survives **Rebuild container**. Locally with Docker, run `lab-login` again after a rebuild.

Your Kubernetes token, the Grafana token and the model key expire after the workshop. When the model budget is used up, the gateway answers `Budget has been exceeded`: ask the trainer.

This repository is generated automatically; changes made here are overwritten by the next publication.
