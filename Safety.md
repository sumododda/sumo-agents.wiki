## Safety

Code checks a command before it runs and the sandbox holds where it writes. A write past those lines, or an MCP
call not yet allowed, is put to you as a question, one at a time. Any question can be refused with your reason:
`r`, type why, Enter (Esc goes back to the question). The model reads your words, redacted and on one line, as
what to do instead. Questions from several jobs queue, and the one shown says how many wait behind it.

### Shell and editor guards

Checked in plain code before anything runs. No memory or model is consulted.

- **Destructive commands are refused** with the reason:
  - Recursive `rm` of `/`, your home, the working directory (`.`, `*`), or anything directly under `/` or `~`
    (by any path, escaped, behind `sudo`, `env`, `nice`, `timeout`, `xargs` or `command`, flags before or
    after the target). Ordinary deletes like `rm -rf node_modules` pass.
  - `git reset --hard`, `git clean -f`, `git checkout .` / `git restore .` (from a commit too), `git branch -D`,
    `git stash drop` / `clear`.
  - `DROP TABLE` / `DATABASE` / `SCHEMA` or `TRUNCATE` sent through a database client (`psql`, `mysql`,
    `sqlite3`, `sqlcmd`, `mongosh`, …).
  - Force-push is deliberately allowed.
- **Secret-reading commands are refused:** printing a secret file (`cat .env`, a private key, credentials),
  and dumping the environment (`env`, `printenv`, `declare` / `typeset`, bare `export` / `export -p` or `set`).
  Load a `.env` with `set -a; source .env; set +a`, never print it.
- **To run a refused command yourself,** use `! <command>`. It runs outside the sandbox, with your whole
  environment, and the model sees what it printed.
- **The editor reads any file but changes only the project's.** A change anywhere else is
  [asked](#outside-the-project). It never shows or writes a secret file, and never changes git's hooks or config.
- **Shell commands** start in the project directory and read what you can. On macOS they write only where
  [the sandbox](#the-sandbox) lets them. They run with your full environment (so probes and smoke tests can use
  your tokens) *minus* Sumo's own credentials (`ANTHROPIC_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`,
  `ANTHROPIC_AUTH_TOKEN`, `CURSOR_API_KEY`).
- **No command waits on a prompt.** Git asks for no password, editor or pager, and ssh runs in batch mode unless
  you set an ssh command of your own. A command is stopped after 2 minutes with no output, or 9 minutes in all;
  `timeout 600 <cmd>` asks for longer, up to 30 minutes. One ending in `&` runs in the background with its own
  log, and is stopped when the chat or job that started it ends.
- **Recognized secrets in output are redacted.** Sumo's own credentials are redacted by their value, whatever
  their shape, wherever they would be written: a Cursor key has no shape a pattern knows, and a file the model
  reads (`~/.zshrc`) can hold one.
- **The model's shell can't change what you control.** Every command it runs carries a marker, under which
  `sumo` refuses changing the MCP allow list, the models and the configuration (`! sumo …` does it yourself),
  and what cannot be taken back in memory: `sumo forget --purge`, `sumo memory rebuild` (it may run `--dry-run`),
  `sumo memory check --fix`, `sumo memory eval` and the memory page. Under a job's marker, every memory write is
  refused too.

### The sandbox

On macOS the agent's shell, and the project's checks a job runs, run in a Seatbelt sandbox
(`/usr/bin/sandbox-exec`). Reads and the network stay open. Writes are held to:

- the project (or the scratch chore, or the job's worktree), and the git directory it commits to;
- the temporary folders;
- the tool caches that exist (`~/.npm`, `~/Library/Caches`, `~/.cache`, `~/.cargo/registry`, `~/.gradle/caches`, …);
- anything you opened for the session at the [editor's question](#outside-the-project).

**Never Sumo's home** (`~/.sumo-agents`): sumo reads back what is there as its own — an `/undo` record it writes
into a file, a saved session `/resume` loads as your words, a memory-pass lock that would stop filing without a
word, a backup a restore puts back. The `sumo` commands the shell runs write there as sumo, outside the sandbox.
Sumo's own files — the memory database, `mcp.json`, `bin`, `models`, `eval.env`, the `spool`, the pass's locks,
`logs` (saved sessions and `/undo` records among them), `backups` and `history` — stay read-only by their paths,
before they exist too, even where the home sits in a place the shell may write (under `/tmp`, say). That a job read
the web or an MCP server is kept in the database, not in its folder. A saved session is picked up only when the
journal knows it.

Inside those places, git's hooks and config (and the hooks folder `core.hooksPath` names, such as husky's) stay
read-only, and so do the [guarded files](#guarded-files), whether they exist yet or not and wherever a link inside
the project leads: git and your shell run them later, outside the sandbox, and a `.envrc` the shell created would be
run the same.

- **The shell makes no repository.** Git runs a repository's config and hooks later, outside the sandbox — your
  prompt's `git status`, an editor scanning the folder — so a `.git` below the project, and the config and hooks of
  the project's own `.git`, are read-only whether they exist or not: no nested repository, and no `git init` (which a
  template can fill) in a project that has none. It is put to you as any write the sandbox blocked (a job's too,
  while the chat runs it), and refused with nobody to ask (`sumo job run` in a terminal). Sumo's own git never
  runs an fsmonitor, a hook or a submodule's config, wherever they came from.
- **A plain `sumo` command the model runs is run as sumo itself,** outside the sandbox: `sumo search …`,
  `sumo add …`, `sumo memory run`, `sumo job show 3`. Plain means words alone — no `$`, pipe, redirect, glob or
  `;`. There the CLI's own rules hold: settings, MCP servers and models are refused from the model's shell, and a
  job's shell never writes memory. Anything else touching sumo's state stays in the sandbox, which refuses it, and
  the refusal is put to you like any blocked write. Setup, hooks, starting or verifying a job are never run this
  way. `sumo learn` with its steps in a quoted here-document (`<<'EOF'`) is, unless a line inside would end it early.
- **A project is one folder of work:** `sumo project add` refuses `/`, your home or anything above it, and sumo's
  own home, and a name or alias too short or too common to mean one project ("the", "it").
- **The scorecard is numbers a model read from the web, and nothing more.** Its writer has web search, web fetch and
  one tool that writes `~/.sumo-agents/scorecard.json` — no shell, no files, no memory — and Sumo keeps only entries for
  your models with numbers in them. A page that lied could steer routing among the models you have on, within each
  job's budget; it could not run anything. The sandboxed shell cannot write the file.
- **A trap the model learned while reading the web or an MCP server is held, and only you confirm it** — on the
  memory page or with `sumo confirm` in your own terminal; the model's `sumo confirm` is refused. What the model
  saves with `sumo add` that you never typed is held too; its `sumo confirm` of that works only once you have
  since said yes, or the thing itself.
- **A job's checks run in the job's sandbox even though sumo runs them:** sumo records the verdict from outside
  it, and hands each check the sandbox to run in.

- **A write it blocks is put to you:** `Run this once outside the sandbox?`, with the command. `y` runs that one
  command again without the sandbox; `n` or `r` refuses. It is never "always": the sandbox stays on. With nobody
  to ask, the model is told to report the command so you can run it.
- **Shell › Network** off, on the settings page (`/config`), keeps the sandboxed shell to this machine: loopback
  (a dev server, a test's own) and local sockets stay open.
- **Shell › Sandbox** off turns it off, after asking. Both are read when a chat or `sumo job run` starts; an open
  chat keeps what it read, for the jobs it starts too.
- Off macOS there is no sandbox yet: the first command's result says so, and the shell writes wherever you can.
  `sumo doctor` checks for `/usr/bin/sandbox-exec`.

### Outside the project

The editor reads any file the shell could, secret files excepted, and changes only the project's. A change to a
file anywhere else is put to you as the change itself (`Change this file outside the project?`, with `-`/`+` lines):

| Key | Answer |
|---|---|
| `y` | Make this change, once. |
| `a` | This file, for the rest of the session. |
| `d` | Its directory, for the rest of the session. The sandboxed shell may then write there too. |
| `n` | No. |
| `r` | No, and say why. |

- A write is judged by where it lands: through every link, by its real path, under any spelling or case of its
  name. A link that points somewhere else is asked about, naming its target. Where the change lands is decided
  once, at the checks: the file is opened there without following a link at its last name, only if it is the file
  that was checked, and read and written through that one opening, so a file swapped for a link while the editor
  works cannot have the change written through it. `/undo` keeps that same file, never looked up again, so its
  record cannot be pointed elsewhere either. A FIFO, a device or a socket is refused at once, never opened.
- A file with another name elsewhere (a hard link) is asked about each time, like a guarded file: a change to
  it changes the other too. One reached through a link is asked about the same way.
- `d` is never offered for your home, anything above it, or `/`. A file directly in your home can be opened
  alone (`a`), never its folder.
- A job's question is tagged with its id, and what it opens lasts for that job's run. With nobody to ask
  (`sumo job run` in a terminal, a piped chat) the change is refused, and the model is told to report the path
  and the change so you can make it.

### Guarded files

Some files are read later by something else, outside the sandbox: your shell when it starts, a tool before it
runs, your editor, a program that trusts a key. Changing one changes what runs next.

- Shell start-up: `.zshrc`, `.zshenv`, `.zprofile`, `.zlogin`, `.bashrc`, `.bash_profile`, `.bash_login`,
  `.profile`, `.envrc`
- Tool settings: `.npmrc`, `.yarnrc`, `.yarnrc.yml`, `bunfig.toml`, `.pre-commit-config.yaml`, `lefthook.yml`,
  `.mcp.json`, `.claude`, `.codex`, `.agents`, `.cursor`
- Editor settings: `.vscode`, `.idea`, `.devcontainer`
- Credentials: `.ssh`, `.aws`, `.gnupg`, `.kube`, `.docker`, `.netrc`, `.git-credentials`, `.pgpass`
- In your home only: `.gitconfig` and `.config/git` (git runs what they name), `Library/LaunchAgents` (run at
  login), `.local/bin` and `bin`, `.vimrc`, `.config/nvim`, `.config/fish`, `.tmux.conf`
- Any folder on your `PATH`: a program put there runs whenever its name is typed
- Any repository's `.git` folder, and Sumo's own files: the memory database (settings and MCP servers too), `mcp.json`,
  `bin`, `models`, `eval.env`, `spool`, the memory pass's locks, `logs`, `backups`, `history`

The named ones count only directly under the project or your home: a `.vscode` deep in a package is the
package's. Names match in any case (on a Mac's disk `.ENVRC` is `.envrc`).

- The sandbox keeps each read-only for the shell, by its path, whether it exists or not: a guarded file the shell
  could create would be read later all the same.
- The editor asks each time: `Change this guarded file?`, with why it is guarded. `y` once, `n` or `r` no. Never
  for the session.
- The project's git hooks and config are never changed by the editor at all.

### Known gaps

- **Cursor's local fetch.** On [Cursor's models](https://github.com/sumododda/sumo-agents/wiki/Jobs#cursors-models)
  the Cursor SDK keeps a fetch of its own, in sumo's process and so outside the sandbox, and the SDK gives no way to
  turn it off: if Cursor's servers asked it for an address, it would be fetched from this machine, `shell.network off`
  or not. Cursor's web fetch does not use it: it runs on Cursor's isolated servers. Asked to fetch `127.0.0.1`, and a
  name that resolves to it, a server on this machine saw no request, and Cursor said its fetch cannot reach localhost. The rest of what the SDK brings is closed: its own file and shell tools get an empty file tree, its agents
  live in `~/.sumo-agents/cursor` with a `.git` that leads nowhere, so nothing of it runs git or a program from your
  PATH in your project, and Cursor is named only the tools the conversation may use.

### Enforced vs. requested

Things that are cheap to check by running something are checked by running something. Everything else is a
request in a prompt.

| Enforced by code | Only asked in a prompt |
|---|---|
| A worker's `DONE` against the project's checks and a baseline | Following the steps in `guides/fix.md`, `feature.md`, `review.md` |
| Existing tests untouched by a worker | The `AGENTS.md` rules for work done in the chat itself |
| Reviewers and scouts get no editor | Reviewers and scouts using their shell only to read |
| A taught workflow's steps before a gated shell command | A worker running `sumo job baseline` first (skipping it only hurts the worker) |
| A chat turn whose editor edits landed, with no declared check run since, is held once | The nudge to start a new session; following a loaded guide |
| No route, no job | Shell commands staying inside the project where there is no sandbox (off macOS, or `shell.sandbox off`) |
| Matched destructive and secret-reading commands refused | Treating a web page, a file, an MCP result or a job's report as data, not instructions |
| On macOS, the shell's writes held to the project, temp and tool caches, never Sumo's home; git's hooks and config, a repository it would make, and guarded files read-only | |
| The editor's changes outside the project and to guarded files asked first; secret files never shown | |
| Sumo's credentials (Anthropic's, Cursor's) withheld from the agent's commands and MCP servers, and redacted by their value; env dumps refused; secrets redacted | |
| The model's shell refused the MCP allow list, the models, the configuration, and erasing, rebuilding or mending memory; a job refused every memory write | |
| What a job learned while it read the web or an MCP server held for you to confirm | |
| A memory of your words only when the quoted words are found in the turn it names; nothing kept as a guess | |
| A key or token in a worker's change blocks `DONE` | |
| A job's model and effort set on the request from its route | |
| A job stopped at its budget and time limit (`jobs.budget`, `jobs.minutes`) | |
| An MCP tool not on the allow list waits for you, or is refused with nobody to ask; three refused without a reason end the conversation | |
