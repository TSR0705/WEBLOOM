# Contributing to Webloom

Thank you for your interest in contributing to **Webloom**!

## Repository Structure

- `agents/` — Distributed Node.js worker agents (scraping, parsing, change detection, price tracking, notifications)
- `gateway/` — Node.js / Express API gateway orchestrating jobs and RabbitMQ events
- `frontend/` — Next.js 14 (App Router) real-time monitoring dashboard
- `docs/` — Architecture and phase documentation

## Development Workflow

1. **Fork & Clone** the repository:
   ```bash
   git clone https://github.com/<your-username>/WEBLOOM.git
   cd WEBLOOM
   ```
2. **Create a feature or fix branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Run services locally** using Docker Compose (`docker-compose up --build`) or run individual Node.js services in `gateway/`, `agents/`, and `frontend/`.
4. **Keep changes focused**: avoid unrelated formatting edits, keep agent contracts consistent across RabbitMQ queues, and update documentation if behavior changes.
5. **Use clear commit messages** (e.g., `feat(agents): ...`, `fix(frontend): ...`, `docs: ...`).

## Pull Request Checklist

- [ ] Changes target `main` with a clear title and concise summary.
- [ ] New or modified agent/gateway/frontend flows have been tested locally.
- [ ] No secrets, `.env` files, or credentials are committed.
- [ ] Relevant documentation in `README.md` or `docs/` is updated if needed.
