## Safety

### Shell and editor guards

Checked in plain code before anything runs. No memory or model is consulted.

- **Destructive commands are refused** with the reason:
  - Recursive `rm` of `/`, your home, the working directory (`.`, `*`), or anything directly under `/` or `~`
    (by any path, escaped, behind `sudo`, `env`, `nice`, `timeout`, `xargs` or `command`, flags before or
    after the target). Ordinary deletes like `rm -rf node_modules` pass.
  - `git reset --hard`, `git clean -f`, `git checkout .` / `git restore .`, `git branch -D`,
    `git stash drop` / `clear`.
  - `DROP TABLE` / `DATABASE` / `SCHEMA` or `TRUNCATE` sent through a database client (`psql`, `mysql`,
    `sqlite3`, …).
  - Force-push is deliberately allowed.
- **Secret-reading commands are refused:** printing a secret file (`cat .env`, a private key, credentials),
  and dumping the environment (`env`, `printenv`, `declare` / `typeset`, bare `export` / `export -p` or `set`).
  Load a `.env` with `set -a; source .env; set +a`, never print it.
- **To run a refused command yourself,** use `! <command>`.
- **The editor is jailed to the project** (symlinks followed) and can't touch secret files. A job may also
  read its own job folder.
- **Shell commands** start in the project directory but can reach other paths. They run with your full
  environment (so probes and smoke tests can use your tokens) *minus* the Anthropic credentials
  (`ANTHROPIC_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_AUTH_TOKEN`).
- **Recognized secrets in output are redacted.**

### Enforced vs. requested

Things that are cheap to check by running something are checked by running something. Everything else is a
request in a prompt.

| Enforced by code | Only asked in a prompt |
|---|---|
| A worker's `DONE` against the project's checks and a baseline | Following the steps in `guides/fix.md`, `feature.md`, `review.md` |
| Existing tests untouched by a worker | The `AGENTS.md` rules for work done in the chat itself |
| Reviewers and scouts get no editor | Reviewers and scouts using their shell only to read |
| A taught workflow's steps before a gated shell command | A worker running `sumo job baseline` first (skipping it only hurts the worker) |
| A chat turn that edited files through the editor without running a declared check is held once (while `guides.auto` is on) | The nudge to start a new session; following a loaded guide |
| No route, no job | Shell commands staying inside the project |
| Matched destructive and secret-reading commands refused; editor jailed | |
| Anthropic credentials withheld from the agent's commands; env dumps refused; secrets redacted | |
| A key or token in a worker's change blocks `DONE` | |
| A job's model and effort set on the request from its route | |
| An MCP tool not on the allow list waits for you, or is refused with nobody to ask | |
