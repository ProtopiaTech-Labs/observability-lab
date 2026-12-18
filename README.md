# Observability lab — terminal

Everything the course exercises run from a shell, without installing anything on your laptop:
`kubectl`, `helm`, `curl`, `jq`, Claude Code, the HolmesGPT CLI, the GitHub CLI `gh` and Node.js 26
with `npm`/`npx` (Playwright for the SRE agent lab).

## Start

1. **Code → Codespaces → Create codespace on main** (a GitHub account is enough; it runs on your free Codespaces quota).
   Or open this repository in VS Code with Docker: **Dev Containers: Reopen in Container**.
   Prefer your own terminal? With the GitHub CLI: `gh codespace ssh`.
2. In the terminal:

   ```bash
   lab-login
   ```

   Paste your **lab code** and your **Grafana password** from the handout.
3. In the same terminal, check:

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
| Your login on the telemetry of the agents you start here (`OTEL_RESOURCE_ATTRIBUTES=lab.login=<login>`) | `~/.lab/env` |
| Your own key to the lab's model gateway (Claude Sonnet, Haiku and Opus 5.5, with a budget): HolmesGPT and Claude Code use it, no Anthropic account needed | key in `~/.lab/secrets/`, Claude Code in `~/.claude/settings.json` |

**Claude Code in this terminal reports to the lab** (image setting `/etc/claude-code/managed-settings.json`): sessions, tokens, cost, model calls and the tools it ran (built-in tools by name, MCP tools only as `mcp_tool`), as metrics, events and traces to the lab's OTLP endpoint, with your login. Not your prompts, its answers or tool arguments. HolmesGPT sends its own traces the same way. You find both in Grafana: dashboard *Agents in the lab* (folder *AI agents*).

Secrets are never exported to your shell. An AI agent you start from this shell inherits exported variables; only the `holmes` wrapper reads the secrets, for its own process.

**GitHub** (SRE agent lab): `gh auth login` logs `gh` and `git push` in as your own account. Codespaces' own `GITHUB_TOKEN` (limited to this repository) is removed from every shell, otherwise `gh` would use it instead and `gh auth login` would refuse to run. Playwright downloads its browser when the exercise asks (`npx playwright install chromium`); the libraries headless Chromium needs are in the image.

In Codespaces all of this, Claude Code's login, the `gh` login and the exercise folders `~/sre-lab`, `~/kb`, `~/skills-ex`, `~/kb-ex` and `~/agent-tools` live in `/workspaces/.lab-home` (outside the repository) and survive **Rebuild container**. Locally with Docker, run `lab-login` again after a rebuild.

Your Kubernetes token, the Grafana token and the model key expire after the workshop. When the model budget is used up, the gateway answers `Budget has been exceeded`: ask the trainer.

## Where things are

Diagrams (C4, interactive, no account needed): [what the terminal talks to](https://s.icepanel.io/VDVDLXExOoUORQ/ztbH/landscape/diagrams/viewer?diagram=BIqA7EnAPZ&model=pu2qWVQcoO) · [every public address](https://s.icepanel.io/VDVDLXExOoUORQ/ztbH/landscape/diagrams/viewer?diagram=a1Ck2mxaZX&model=FRSkvEJzbw) · [the whole lab](https://s.icepanel.io/VDVDLXExOoUORQ/ztbH/landscape/diagrams/viewer?diagram=4aSifa0kxC&model=7r7bjGy9wa)

| Host (`*.workshop2.indexoutofrange.com`) | What | How you get in |
|---|---|---|
| `grafana.` | Grafana | Your login and password |
| `mcp.` | Grafana MCP server (`/mcp`) for agents | MCP server token and your Grafana service account token; `lab-login` sets them up for `holmes` |
| `llm.` | Model gateway (`/v1`) | Your key from the lab code; `lab-login` sets it up for `holmes` and `claude` |
| `otel.` | The shop (Astronomy Shop) | Open |
| `user<N>-shop.`, `sre-demo-shop.` | Copies of the shop for the SRE agent lab and demo | Open |
| `mailpit.` | Mail catcher: alert notifications and agent reports | Open |
| `kafka-ui.` | Kafka UI for the shop's topic `orders`, read-only: record headers (`traceparent`) and decoded values | Open |
| `otlp.`, `otlp-grpc.` | OTLP endpoint (HTTP, gRPC) of the Alloy gateway | Open |
| `alloy.`, `prometheus.`, `alertmanager.` | Alloy gateway UI, Prometheus, Alertmanager | Open |
| `tempo-mcp.` | Tempo's own MCP server (`/api/mcp`) | Open |
| `gitea.`, `httpbin.`, `webhook.` | Helpers for the Grafana administration course | Open |

The Kubernetes API is not behind these hosts: `kubectl` reaches it with the kubeconfig `lab-login` wrote. "Open" means no login: anyone who knows the address can read from it or send data to it. That is a lab choice, not a pattern for production.

This repository is generated automatically; changes made here are overwritten by the next publication.
