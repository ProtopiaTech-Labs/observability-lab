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
| Kubernetes access with your token (context `workshop`) to the application cluster only (shop, collectors, HolmesGPT): read everything except Secrets, admin in your namespaces `collectors-<login>` and `holmes-<login>`. The backends (Grafana, Prometheus, Alertmanager, Mimir, Loki, Tempo, Pyroscope) run on a second cluster without `kubectl` access: use Grafana | `~/.kube/config` |
| A read-only Grafana service account `holmes-<login>` for agents | token in `~/.lab/secrets/` |
| HolmesGPT: cluster through Kubernetes, telemetry through Grafana MCP, its own traces to the lab's Tempo (service `holmes-<login>`) | `~/.holmes/config.yaml` |
| `LOGIN`, `ME`, `GRAFANA_URL`, `GRAFANA_MCP_URL` (the names the exercises use) in every new shell | `~/.lab/env` |
| Your login on the telemetry of the agents you start here (`OTEL_RESOURCE_ATTRIBUTES=lab.login=<login>,service.instance.id=<login>`) | `~/.lab/env` |
| Your own key to the lab's model gateway (Claude Sonnet, Haiku and Opus 5.5, with a budget): HolmesGPT and Claude Code use it, no Anthropic account needed | key in `~/.lab/secrets/`, Claude Code in `~/.claude/settings.json` |

**Claude Code in this terminal reports to the lab** (image setting `/etc/claude-code/managed-settings.json`): sessions, tokens, cost, model calls and the tools it ran (built-in tools by name, MCP tools only as `mcp_tool`), as metrics, events and traces to the lab's OTLP endpoint, with your login. Not your prompts, its answers or tool arguments. HolmesGPT sends its own traces the same way. You find both in Grafana: dashboard *Agents in the lab* (folder *AI agents*).

Secrets are never exported to your shell. An AI agent you start from this shell inherits exported variables; only the `holmes` wrapper reads the secrets, for its own process.

**GitHub** (SRE agent lab): `gh auth login` logs `gh` and `git push` in as your own account. Codespaces' own `GITHUB_TOKEN` (limited to this repository) is removed from every shell, otherwise `gh` would use it instead and `gh auth login` would refuse to run. Playwright downloads its browser when the exercise asks (`npx playwright install chromium`); the libraries headless Chromium needs are in the image.

In Codespaces all of this, Claude Code's login, the `gh` login and the exercise folders `~/holmes-ex`, `~/sre-lab`, `~/sre-lab-s0`, `~/sre-lab-s1`, `~/kb`, `~/skills-ex`, `~/kb-ex`, `~/agent-tools`, `~/mcp-ex`, `~/ai-o11y`, `~/grade`, `~/agent-incident` and `~/final` live in `/workspaces/.lab-home` (outside the repository) and survive **Rebuild container**. Locally with Docker, run `lab-login` again after a rebuild.

Your Kubernetes token, the Grafana token and the model key expire after the workshop. When the model budget is used up, the gateway answers `Budget has been exceeded`: ask the trainer.

## Where things are

The lab runs on two clusters:

| Cluster | What runs there | How you reach it |
|---|---|---|
| Application | shop, SRE demo, agents, collectors in `monitoring`, your namespaces | `kubectl`, `helm` (context `workshop`) |
| Observability | Grafana, Prometheus, Alertmanager, Mimir, Loki, Tempo, Pyroscope, ingest | Grafana and the public addresses; `kubectl` has no access |

| Host (`*.workshop2.indexoutofrange.com`) | What | How you get in |
|---|---|---|
| `grafana.` | Grafana | Your login and password |
| `mcp.` | Grafana MCP server (`/mcp`) for agents | MCP server token and your Grafana service account token; `lab-login` sets them up for `holmes` |
| `llm.` | Model gateway (`/v1`) | Your key from the lab code; `lab-login` sets it up for `holmes` and `claude` |
| `otel.` | The shop (Astronomy Shop) | Open |
| `user<N>-shop.`, `sre-demo-shop.` | Copies of the shop for the SRE agent lab and demo | Open |
| `kagent.` | UI of kagent, the second agent of the AI SRE workshop | Your login and the password of your OTLP credential |
| `mailpit.` | Mail catcher: alert notifications and agent reports | Open |
| `kafka-ui.` | Kafka UI for the shop's topic `orders`, read-only: record headers (`traceparent`) and decoded values | Open |
| `otlp.`, `otlp-grpc.` | OTLP endpoint (HTTP, gRPC) of the lab's gateway: Claude Code and `holmes` in this terminal, and the exercises (an SDK on your laptop or in the Codespace: `eval "$(lab-otlp-headers --env)"`, or the two lines from your handout) | Basic Auth with your own credential from the lab code, which `lab-login` stores; the gateway takes your data's owner and login from it |
| `prometheus.`, `alertmanager.` | Prometheus, Alertmanager | Open |
| `otlp-ingest.` | Ingest collector of the observability cluster | Not for you: only the lab's gateway sends here |
| `tempo-mcp.` | Tempo's own MCP server (`/api/mcp`) | Open |
| `gitea.`, `httpbin.`, `webhook.` | Helpers for the Grafana administration course | Open |

The Kubernetes API is not behind these hosts: `kubectl` reaches it with the kubeconfig `lab-login` wrote. "Open" means no login: anyone who knows the address can read from it or send data to it. That is a lab choice, not a pattern for production.

## Troubleshooting

- `kubectl` does not find Grafana, Prometheus, Loki, Tempo or Mimir pods: they run in the observability cluster, which your `workshop` context does not reach. Use Grafana.

This repository is generated automatically; changes made here are overwritten by the next publication.
