# mkdir-foo

We build and run small web products and the infrastructure behind them. Most of the work is Django applications backed by PostgreSQL, deployed to AWS, with a growing set of internal tooling around observability and CI.

## What we work on

- **Web applications.** A handful of independently run sites and services. They cover job-search tooling, statistical analysis, an automation pipeline for freelance work, and a few content-driven sites. Several of them call LLMs as part of their processing.
- **Infrastructure and operations.** Prometheus-based monitoring, a small Rust metrics daemon, and VM provisioning scripts.
- **CI.** A self-hosted GitHub Actions runner image.

## Technologies

| Area | What we use |
|---|---|
| Language | Python 3.14, Rust, Shell |
| Web | Django 6, Gunicorn, Bootstrap 5 (crispy-forms), SCSS, HTMX, Django Unfold for admin |
| Data | PostgreSQL, TimescaleDB, pandas, Plotly |
| AI | Anthropic Claude API, Pydantic for structured output |
| Payments and auth | Stripe, django-allauth, OAuth |
| Documents | Typst for PDF generation |
| Cloud | AWS (EC2, S3, SES, SSO), AlmaLinux and Ubuntu hosts, nginx |
| Monitoring | Prometheus, blackbox exporter, django-prometheus |
| Deployment | pyinfra, Makefiles, systemd |
| CI/CD | GitHub Actions on self-hosted runners (Actions Runner Controller), Docker, Podman, Renovate |
| Tooling | uv, ruff, ty, Dev Containers, goss |

## How we work

- Dependencies are managed with `uv` and locked in `uv.lock`.
- Projects ship a dev container so the environment is the same on every machine.
- Type checking (`ty`) and linting (`ruff`) are required before code lands.
- Settings come from environment variables and Dynaconf, so the same code runs in development and production.
- We use Claude Code in day-to-day development, and repositories carry `AGENTS.md` / `CLAUDE.md` files that describe conventions for both people and agents.
- Renovate keeps dependencies and base images current.
