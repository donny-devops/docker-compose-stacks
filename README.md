# Docker Compose Stacks

Self-hosted infrastructure as isolated Docker Compose stacks, plus a Claude
Code / Cursor plugin that turns Granola meeting notes into engineering
artifacts.

[![CI](https://github.com/donny-devops/docker-compose-stacks/actions/workflows/ci.yml/badge.svg)](https://github.com/donny-devops/docker-compose-stacks/actions/workflows/ci.yml)
[![Validate granola-engineer plugin](https://github.com/donny-devops/docker-compose-stacks/actions/workflows/plugin-validate.yml/badge.svg)](https://github.com/donny-devops/docker-compose-stacks/actions/workflows/plugin-validate.yml)
[![Security Hygiene](https://github.com/donny-devops/docker-compose-stacks/actions/workflows/security-hygiene.yml/badge.svg)](https://github.com/donny-devops/docker-compose-stacks/actions/workflows/security-hygiene.yml)

## Repository layout

```text
docker-compose-stacks/
├── homelab-dashboard/      # Traefik, Homepage, Portainer, Heimdall, Uptime Kuma, Watchtower
├── monitoring-analytics/   # Prometheus, Grafana, Alertmanager, Loki, Promtail, Jaeger, exporters
├── granola-engineer/       # Claude Code / Cursor plugin: Granola MCP + engineering skills & commands
└── .github/workflows/      # CI: YAML lint, compose validation, Trivy scan, plugin validation, secret hygiene
```

Each stack is self-contained: its own `docker-compose.yml`, an `.env.example`
to copy from, and named volumes for persistent data.

## Prerequisites

- Docker Engine 28.0 or later with Docker Compose v2. On older engines, hosts
  on the same local network segment can reach ports published to
  `127.0.0.1`, so the stacks' loopback bindings need a host firewall there.
- For the plugin: Claude Code or Cursor, and a Granola account

## Stacks

### homelab-dashboard

Reverse-proxied dashboard and management tooling on a shared `homelab-proxy`
network.

| Service      | Purpose                          | Ports            |
| ------------ | -------------------------------- | ---------------- |
| Traefik      | Reverse proxy + TLS termination  | 80, 443, 8080¹   |
| Homepage     | Start-page dashboard             | 3000             |
| Portainer    | Container management UI          | 9000, 9443       |
| Heimdall     | Application launcher             | 7080             |
| Uptime Kuma  | Service uptime monitoring        | 3001             |
| Watchtower   | Automatic image updates (04:00)  | —                |

¹ Only 80/443 listen on all interfaces. The Traefik dashboard (8080) and the
apps' direct ports bind to `BIND_ADDRESS` (default `127.0.0.1`); reach the
apps through Traefik hostnames (Portainer at `https://portainer.$DOMAIN`), or
set `BIND_ADDRESS=0.0.0.0` in `.env` for direct LAN access. The dashboard has
no Traefik route by default; add an auth middleware before enabling one.

```bash
cd homelab-dashboard
cp .env.example .env   # set DOMAIN, TZ, PUID/PGID
docker compose config --quiet   # validate before starting
docker compose up -d
```

Let's Encrypt TLS is pre-wired but commented out in the compose file; set
`ACME_EMAIL` and uncomment the `certificatesresolvers` lines to enable it.
Watchtower Slack notifications are optional via `SLACK_WEBHOOK_URL`.

### monitoring-analytics

Metrics, logs, and tracing with provisioned Grafana dashboards. Prometheus,
Alertmanager, Loki, and Promtail are configured from `./config/` (alert rules,
Grafana provisioning and dashboards, Loki and Promtail configs).

| Service        | Purpose                        | Ports                  |
| -------------- | ------------------------------ | ---------------------- |
| Prometheus     | Metrics collection & storage   | 9090                   |
| Grafana        | Dashboards & visualisation     | 3000                   |
| Alertmanager   | Alert routing & silencing      | 9093                   |
| Node Exporter  | Host hardware/OS metrics       | 9100                   |
| cAdvisor       | Container resource metrics     | 9101                   |
| Loki           | Log aggregation                | 3100                   |
| Promtail       | Log shipper → Loki             | —                      |
| Jaeger         | Distributed tracing (OTLP)     | 16686, 4317, 4318      |

```bash
cd monitoring-analytics
cp .env.example .env   # GRAFANA_PASSWORD is required
docker compose up -d
```

`GRAFANA_PASSWORD` has no default — Compose refuses to start without it.
All published ports bind to `BIND_ADDRESS` (default `127.0.0.1`) because
Prometheus, Alertmanager, Loki, cAdvisor and Jaeger are unauthenticated. Set
`BIND_ADDRESS=0.0.0.0` to expose them (for example to accept OTLP from other
hosts), preferably behind a firewall or reverse proxy.
Retention is tunable via `PROMETHEUS_RETENTION` (default `15d`).

## granola-engineer plugin

A Claude Code / Cursor plugin that connects the Granola MCP server to a set of
engineering skills and slash commands: standups, action-item extraction,
meeting-to-spec conversion, and ADR-style decision logs.

- Cursor reads `granola-engineer/.cursor-plugin/` and `.cursor-mcp.json`
- Claude Code reads `granola-engineer/.claude-plugin/` and `.mcp.json`

See [granola-engineer/README.md](granola-engineer/README.md) for installation,
available skills and commands, and usage examples.

## CI

- **`ci.yml`** — yamllint over all YAML, `docker compose config` validation for
  each stack (seeded from its `.env.example`), and a Trivy misconfiguration
  scan (reports HIGH/CRITICAL without failing the build).
- **`plugin-validate.yml`** — validates the granola-engineer plugin manifests,
  MCP configs, and skill/command frontmatter.
- **`security-hygiene.yml`** — runner hardening audit and a secret-pattern
  scan over the repository.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), and
[SUPPORT.md](SUPPORT.md). Notable changes are tracked in
[CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).
