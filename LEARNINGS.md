# LEARNINGS

Every real problem you hit goes here. Newest at the top.

## Week 2: Dockerization & Container Optimization

### Summary of Artifacts & Configuration

- **Dockerfiles:**
  - `api/Dockerfile` — two-stage build (`builder` + `runtime` from `python:3.12-slim`), installs `api/requirements.txt` with `--prefix=/install`, copies `/install` to `/usr/local`, creates `appuser`, uses `COPY --chown=appuser:appuser app/ ./app/`, `EXPOSE 8080`, `HEALTHCHECK`, `USER appuser`, `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]`.
  - `worker/Dockerfile` — two-stage build (`builder` + `runtime` from `python:3.12-slim`), installs `worker/requirements.txt` (`redis==5.2.1`) with `--prefix=/install`, creates `appuser`, uses `COPY --chown=appuser:appuser worker.py .`, `USER appuser`, `CMD ["python", "-u", "worker.py"]` (no `EXPOSE`, no HTTP `HEALTHCHECK`, `-u` for unbuffered `docker logs`).
- **`.dockerignore` files:**
  - `api/.dockerignore` (7 entries): `**/__pycache__/`, `*.pyc`, `.venv/`, `.git/`, `.pytest_cache/`, `.env`, `*.log`.
  - `worker/.dockerignore` (6 entries): `__pycache__/`, `*.pyc`, `.venv/`, `.env`, `*.log`, `.git/`.
- **Non-root user (`appuser`):** Created with `useradd --create-home --shell /usr/sbin/nologin appuser` and switched via `USER appuser` before `CMD`. Verified with `docker exec eventhub-api whoami` → `appuser` and `docker exec eventhub-worker-verify whoami` → `appuser`. Using `COPY --chown=appuser:appuser` avoided an extra `RUN chown -R` layer (`32.8kB`).
- **API `HEALTHCHECK`:** `--interval=30s --timeout=5s --start-period=10s --retries=3` running `python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=3)"` (no need to install `curl`). Verified container health status: `running | healthy`.

### Final Image Sizes (`docker images`)

| Image | Content Size (compressed) | Disk Usage (uncompressed) | Notes |
| --- | --- | --- | --- |
| `eventhub-api:week2` | `65.7 MB` | `273 MB` | Initial single-stage image |
| `eventhub-api:week2-multistage` | `65.7 MB` | `273 MB` | Multi-stage, but copied all of `/usr/local` |
| `eventhub-api:week2-slim` | **`62.3 MB`** | **`260 MB`** | `--prefix=/install` + `COPY --chown` (`-5.2%` content / `-4.8%` disk; under 120 MB target) |
| `eventhub-worker:week2` | **`44.1 MB`** | **`181 MB`** | Worker only needs `redis==5.2.1` |

### Docker Layer Caching Experiment

- **Change tested:** Added temporary `# cache test` comment at the end of `api/app/main.py`.
- **Command:** `time docker build -t eventhub-api:week2-slim ./api`
- **Actual duration:** **`real 0m3.056s`** (down from `21s` fresh build; well under the `< 10s` target).
- **Result:** `builder` steps (`WORKDIR /app`, `COPY requirements.txt .`, `RUN pip install --no-cache-dir --prefix=/install -r requirements.txt`) and `runtime` steps (`COPY --from=builder /install /usr/local`, `RUN useradd ...`) were all **`CACHED`**. Only `COPY --chown=appuser:appuser app/ ./app/` rebuilt (`0.1s`). Temporary comment was removed afterward and `git diff -- api/app/main.py` confirmed clean.

### GHCR Publishing & Verified Digests

- **Authentication:** `docker login ghcr.io -u nish1ha-ux --password-stdin` using a GitHub Personal Access Token (classic) with `write:packages` scope (never stored in the repo or printed in logs).
- **Tag & push commands:**
  - `docker tag eventhub-api:week2-slim ghcr.io/nish1ha-ux/eventhub-api:week2`
  - `docker tag eventhub-worker:week2 ghcr.io/nish1ha-ux/eventhub-worker:week2`
  - `docker push ghcr.io/nish1ha-ux/eventhub-api:week2`
  - `docker push ghcr.io/nish1ha-ux/eventhub-worker:week2`
- **Actual image digests (`docker inspect` `RepoDigests`):**
  - `ghcr.io/nish1ha-ux/eventhub-api:week2` → `sha256:ac4b2a6f7eb258fd5b2959a6408604dbaaab2b3e692f87bc396f98c23052a218`
  - `ghcr.io/nish1ha-ux/eventhub-worker:week2` → `sha256:249e13f078e765a9cd4b96eb08e1a1d132809109c789f0e81ee05036f75e2e48`

### Week 2: Multi-stage build did not shrink the API image when copying `/usr/local`

- **Error:** `eventhub-api:week2-multistage` stayed at `65.7 MB` content / `273 MB` disk (`0%` reduction vs. `eventhub-api:week2`).
- **Commands I ran:** `docker images` and `docker history eventhub-api:week2-multistage`.
- **Root cause:** `COPY --from=builder /usr/local /usr/local` created a `73.4 MB` layer because it copied Python's own runtime and `pip` from `builder` back on top of `runtime`'s `/usr/local`.
- **Fix:** Switched `builder` to `pip install --no-cache-dir --prefix=/install -r requirements.txt` and `runtime` to `COPY --from=builder /install /usr/local`. That layer dropped from `73.4 MB` to `63.7 MB` (`-9.7 MB` / `-13.2%`), lowering the image to `62.3 MB` content / `260 MB` disk.
- **AI used?** Yes, to read `docker history` and guide the `--prefix=/install` optimization.

### Week 2: Break-and-fix — wrong `CMD` and Uvicorn `127.0.0.1` binding

- **Error:**
  1. An incorrect Python `CMD` caused the container to exit immediately on startup.
  2. Binding Uvicorn to `127.0.0.1` inside the container prevented host connections through `-p 8080:8080`.
- **Commands I ran:** Rebuilt/ran test containers (including `fixed-binding` on `8081:8080`), checked `docker ps -a`, `docker logs`, and `curl` against the health endpoint.
- **Root cause:**
  1. A container exits as soon as its main process (`PID 1`) terminates or fails to start.
  2. Inside a container, `127.0.0.1` only accepts loopback traffic from inside that same container — port forwarding from the host cannot reach it.
- **Fix:** Used the valid Uvicorn exec-form `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]` and verified `fixed-binding` reached `healthy` status.
- **AI used?** Yes, to review results and document root causes.

### Week 2: Worker container logged `Connection refused` for `localhost:6379`

- **Error:** Running `eventhub-worker:week2` standalone logged `cannot reach redis: Error 111 connecting to localhost:6379. Connection refused., retrying in 3s`.
- **Commands I ran:** `docker run -d --rm --name eventhub-worker-verify eventhub-worker:week2`, `docker exec eventhub-worker-verify whoami`, `docker logs eventhub-worker-verify`.
- **Root cause:** `worker/worker.py` defaults `REDIS_HOST` to `localhost`. Inside a container, `localhost` refers to the worker container itself, not Redis running on the host or in another container. (The worker handled this gracefully by retrying every 3s.)
- **Fix:** Confirmed image startup and non-root execution (`appuser`) in isolation; `REDIS_HOST` will be set via container networking (e.g. Docker Compose) in the next phase.
- **AI used?** Yes, to verify the worker container runtime behavior.

### Week 1: `source .env` silently truncated `DB_PASSWORD` containing `$`

- **Error:** `GET /ready` returned HTTP `503` (`{"detail":{"database":"down","redis":"ok"}}`) and `api.log` showed `FATAL: password authentication failed for user "eventhub"`, even though connecting directly from Python worked.
- **Commands I ran:**
  - Compared `len(DB_PASSWORD)` read directly by Python from `.env` (`10`) against `/proc/<uvicorn_pid>/environ` (`8`).
  - Checked special characters in `.env` safely (without printing the value) and confirmed `dollar True`.
- **Root cause:** `DB_PASSWORD` contained an unquoted `$` character. Loading `.env` with bash `source .env` expanded `$x` as an undefined shell variable (empty string), silently dropping 2 characters from the password. Also, `api/app/config.py` and `worker/worker.py` use `os.getenv()` directly and do not auto-load `.env`.
- **Fix:** Launched `uvicorn` and `worker.py` by loading `.env` literally (without bash variable expansion), and documented using `.venv/bin/dotenv -f .env run -- ...` (or single-quoting `DB_PASSWORD` in `.env`) in `RUNBOOK.md` and `setup.sh`.
- **AI used?** Yes, to investigate why `/ready` returned `503` while direct Python DB access succeeded.

### Week 1: `/health` returned `200 OK` even when PostgreSQL authentication failed

- **Error:** `curl http://localhost:8080/health` returned `{"status":"ok"}` (`200`), while `GET /api/events` crashed with HTTP `500`.
- **Commands I ran:** `curl -w "\nHTTP %{http_code}\n" http://localhost:8080/health` and `http://localhost:8080/ready`.
- **Root cause:** `/health` is a liveness check only — it never connects to PostgreSQL or Redis. `/ready` is the readiness check that runs `SELECT 1` and `PING`.
- **Fix:** Always verify `GET /ready` (not just `/health`) when confirming the backend works after startup.
- **AI used?** Yes, noticed during live verification after starting `uvicorn`.

### Week 1: Nginx `www-data` cannot read `/home/nishtha/eventhub/frontend`

- **Error:** Potential `403 Forbidden` when serving static files directly from `/home/nishtha/eventhub/frontend`.
- **Commands I ran:** `ls -la /home /home/nishtha /home/nishtha/eventhub/frontend`.
- **Root cause:** `/home/nishtha` has permissions `drwxr-x---` (`750`), so the `www-data` user running Nginx worker processes has no execute (`x`) permission to traverse into the directory.
- **Fix:** Copy `frontend/*` to `/var/www/eventhub/` (`root:www-data`, `755` dir, `644` files) via `nginx/eventhub.conf` and `setup.sh` instead of opening permissions on `/home/nishtha`.
- **AI used?** Yes, caught during the Phase 1 permission audit.

### Week 1: Nginx `proxy_pass` trailing slash would strip `/api/`

- **Error:** Default Nginx config returned `404` for `http://localhost/api/health`, and adding a trailing slash to `proxy_pass http://127.0.0.1:8080/;` would strip `/api/` and break `/api/events`.
- **Commands I ran:** Inspected `api/app/main.py`, `frontend/app.js`, and `/etc/nginx/sites-enabled/default`.
- **Root cause:** FastAPI defines routes with the `/api` prefix (`/api/health`, `/api/events`, `/api/events/{event_id}/register`).
- **Fix:** Configured `nginx/eventhub.conf` with `proxy_pass http://127.0.0.1:8080;` (no trailing slash) so `/api/...` reaches FastAPI unchanged.
- **AI used?** Yes, explained why trailing slashes matter in Nginx reverse proxies.

### Week 1: `uv`-managed `.venv` has no `pip`, and `uv` was not on non-interactive `PATH`

- **Error:** `.venv/bin/python -m pip list` failed with `No module named pip`, and `which uv` returned nothing in non-interactive shells.
- **Commands I ran:** `ls -la .venv/bin/` and `ls -la /home/nishtha/.local/bin`.
- **Root cause:** `uv` creates lightweight virtual environments without `pip` and installs itself to `~/.local/bin/uv`.
- **Fix:** Installed `api/requirements-dev.txt` using `/home/nishtha/.local/bin/uv pip install --python .venv/bin/python -r api/requirements-dev.txt`, and documented this in `RUNBOOK.md` and `setup.sh`.
- **AI used?** Yes, diagnosed during test dependency installation.

### Week 1: `sudo` requires interactive authentication for non-interactive shells

- **Error:** `sudo -n true` exited with `sudo: interactive authentication is required`, so automated commands cannot write to `/etc/nginx/` or `/var/www/eventhub/` directly.
- **Commands I ran:** `sudo -n true`.
- **Root cause:** Standard Ubuntu sudo configuration requires typing the user password interactively.
- **Fix:** Committed `nginx/eventhub.conf` and added `./setup.sh --nginx-only` so deploying static assets and reloading Nginx is a single reproducible command to run in the Ubuntu terminal.
- **AI used?** Yes, used to avoid guessing or bypassing sudo permissions.

### Week 1: Bare `wsl` command did not resolve Ubuntu path

- **Error:** Running `wsl -e bash -c ...` from Windows returned `wsl: Failed to translate '\\wsl.localhost\Ubuntu\home\nishtha\eventhub'`.
- **Commands I ran:** Re-ran with `wsl -d Ubuntu --cd /home/nishtha/eventhub -- ...`.
- **Root cause:** Default WSL distro was not set to `Ubuntu`.
- **Fix:** Explicitly targeted Ubuntu with `wsl -d Ubuntu --cd /home/nishtha/eventhub -- ...`.
- **AI used?** Yes, diagnosed while running the initial environment audit.

## Template

### Week N: short title of the problem

- **Error:** paste the exact error or symptom
- **Commands I ran:** what you ran to investigate
- **Root cause:** what was actually wrong
- **Fix:** what you changed
- **AI used?** what you asked, and anything it got wrong
