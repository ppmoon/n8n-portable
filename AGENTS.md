# AGENTS.md

## Cursor Cloud specific instructions

This repo (`n8n-portable`) is a set of shell/Node.js launcher scripts that download a
self-contained Node.js runtime into `bin/`, install upstream **n8n** into `lib/`, and run
it. The "application" being developed/run is n8n itself; this repo has no source app code,
tests, lint, or build steps of its own (no root `package.json`).

### Layout / what runs where
- `scripts/*.sh` (Linux/macOS) and `scripts/*.cmd|*.bat` (Windows) are thin launchers.
- `scripts/js/` holds the actual logic (`install-n8n.js`, `start.js`, `stop.js`, `upgrade-n8n.js`, `load-env.js`, `utils/`).
- `bin/` (portable Node), `lib/` (n8n + deps), `data/`, `temp/` are all git-ignored and
  are created at runtime. They persist in the VM snapshot once created.
- Config lives in `config/.env` (host/port `localhost:5678`, sqlite DB under `data/`).

### Running n8n (dev)
- Start: `bash scripts/start.sh` — serves the editor at http://localhost:5678.
  Run it in a long-lived session (e.g. tmux); it is a foreground, long-running process.
- Stop: `bash scripts/stop.sh`.
- Non-obvious: `scripts/start.js` calls `console.clear()` and, on first run with no
  runtime/n8n present, will auto-run the Node download + n8n install before starting, so
  the very first start can take a couple of minutes. With `bin/` and `lib/` already
  present it starts quickly.
- Non-obvious: `N8N_LOG_OUTPUT=file` in `config/.env` means n8n logs go to `data/logs/`,
  NOT to the start.sh console. To debug n8n itself, tail files under `data/logs/`.
- First launch shows an owner-account setup screen in the browser before the editor is usable.

### Dependency versions / mirrors (non-obvious)
- `scripts/download-nodejs.sh` pins Node **22.16.0** and downloads from the Tsinghua
  (tuna) mirror; `scripts/start.sh` sets `NPM_CONFIG_REGISTRY=https://registry.npmmirror.com`.
  These Chinese mirrors are reachable from the cloud VM but the Node mirror can be slow.
- Installing n8n directly with `bin/node scripts/js/install-n8n.js` (no version arg)
  installs the **latest** n8n from the default npm registry (currently 2.22.x), not the
  v1.111.1 shown in the README badge.
- Both `download-nodejs.sh` and `install-n8n.js` are idempotent: they no-op when the
  runtime / n8n are already present.
