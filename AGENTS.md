# gitclub

GitClub is a self-hosted Git collaboration server written in Go. It serves repository browsing, pull requests with commit-bound reviews, protected merges, Kaneo task links, Git over HTTP and SSH, and an MCP endpoint for Codex and Claude. PostgreSQL 18 holds metadata, and bare Git repositories live on disk. Production runs on Railway with a disaster recovery standby on a separate host. `README.md` covers running, backup, restore, and verification. `DECISION.md` records the technology, deployment, and recovery design.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only.

## Commands

	./scripts/gitclub up                                           # Docker Compose install on http://localhost:7701, SSH on port 2221
	./scripts/gitclub down                                         # stop Compose services, keep volumes
	./scripts/gitclub run                                          # build and run natively; needs DATABASE_URL
	(cd implementations/go && go test -race ./... && go vet ./...) # Go tests; database tests skip without GITCLUB_TEST_DATABASE_URL
	python3 shared/test_adapters.py                                # hook and SSH adapter tests
	python3 tests/test_kaneo_sync.py                               # Kaneo sync worker, offline
	python3 deploy/i9/test_mirror_sweep.py                         # mirror sweep recovery properties; needs git
	node tests/theme.mjs                                           # browser theme behavior
	python3 tests/acceptance.py --url http://localhost:7701        # black-box contract suite against a running server

`scripts/gitclub` also has `backup` and `restore`. `tests/` holds more suites that need a running server: `ssh_acceptance.py`, `mcp_client.py` (run with `uv run --isolated`), `readback.py`, `recovery.py`, `http_git_limits.py`, `network_limits.py`, and `benchmark.py`. Each file's docstring gives its usage.

## Layout

- `implementations/go/`: the server. `main.go` (routing, auth, MCP dispatch), `repositories.go` (roles, namespaces, repositories, groups), `collaboration.go` (pull requests, reviews, merges), `git.go` (Git subprocesses, HTTP transport, hook and SSH routes), `db.go` (pgx pool, migrations, repository locks), `kaneo.go` (Kaneo URL checks and the merges feed).
- `shared/CONTRACT.md`: the behavior specification for every endpoint, limit, and error code. `tests/acceptance.py` checks it.
- `shared/migrations/*.sql`: schema, applied in name order at startup and recorded in `schema_migrations`.
- `shared/mcp-tools.json`: MCP tool declarations and their HTTP mapping. `tools/list` serves this file.
- `shared/git-hook.py`, `shared/ssh.py`, `shared/ssh-entrypoint.py`, `shared/Dockerfile.ssh`: Git hook and OpenSSH adapters.
- `web/`: the browser client. Plain HTML, CSS, and JavaScript with no build step.
- `deploy/railway/` and `.railway/railway.ts`: production image and Railway infrastructure as code.
- `deploy/i9/`: disaster recovery standby, mirror sweep, and recovery tools. `deploy/kaneo/`: the Kaneo status sync worker.
- `DESIGN.md`, `PRODUCT.md`, `.impeccable/`: interface and product notes.

## Rules

- Change `shared/CONTRACT.md` in the same commit as any change to an endpoint, limit, or error code.
- Add schema changes as a new `shared/migrations/NNN_name.sql` file. Do not edit a migration that has shipped, because `schema_migrations` records it by file name and production never applies it again.
- When you add or remove an MCP tool in `shared/mcp-tools.json`, update the tool count in `README.md`.
- A new column that stores a Git object ID must also go into the query in `deploy/i9/gitclub-verify-recovery`. Recovery checks that every stored commit exists in the mirrors.
- Never enable pruning on the disaster recovery mirrors. Metadata can reference objects behind a force-pushed or deleted ref.
- Ask the user before you run `railway config apply`, deploy, or change the i9 stack. `deploy/RUNBOOK.md` has the procedures. On i9, never run `docker compose down -v`, because it deletes the standby and the mirrors.
- Run acceptance suites and benchmarks only against an isolated installation. They create accounts and repositories.
- The service runs as one replica. `shared/git-hook.py` calls the server on `127.0.0.1`, and the Git store is a local volume.
- Do not commit `.data/`, backup archives, or files under `artifacts/`. `.data/compose.env` holds the Compose database password and SSH secret. Backups contain account and token records.

## Code style

- Go has one direct dependency, `pgx` v5. Builds use `CGO_ENABLED=0`. Ask before you add a module.
- Python scripts use the standard library only. `tests/mcp_client.py` is the exception and declares its dependency inline.
- The server sends a CSP with `script-src 'self'`, so `web/` cannot use inline scripts or inline event handlers.
