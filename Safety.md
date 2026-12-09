## Safety

Code checks a command before it runs and the sandbox holds where it writes. A command the guard holds back, a write
past those lines, a memory the model saved that you never said, or an MCP call not yet allowed, is put to you as a
question, one at a time. Any question can be refused with your reason:
`r`, type why, Enter (Esc goes back to the question). The model reads your words, redacted and on one line, as
what to do instead. Questions from several jobs queue, and the one shown says how many wait behind it.

### Shell and editor guards

Checked in plain code before anything runs. No memory or model is consulted.

- **Destructive commands are held and put to you,** with the reason: `Run this command?`, with why it was held, yes
  or no for that one run (`y` / `n` / `r`, never "always"). A yes runs it as any command runs, in the sandbox; a no
  tells the model not to run it again. With nobody to ask (`sumo job run` in a terminal, a piped chat) it is refused
  with the reason and how you run it yourself. Held:
  - Recursive `rm` of `/`, your home, the working directory (`.`, `*`), or anything directly under `/` or `~`
    (by any path, escaped, behind `sudo`, `env`, `nice`, `timeout`, `xargs` or `command`, flags before or
    after the target). Ordinary deletes like `rm -rf node_modules` pass.
  - `git reset --hard`, `git clean -f`, `git checkout .` / `git restore .` (from a commit too), `git branch -D`,
    `git stash drop` / `clear`.
  - `DROP TABLE` / `DATABASE` / `SCHEMA` or `TRUNCATE` sent through a database client (`psql`, `mysql`,
    `sqlite3`, `sqlcmd`, `mongosh`, …).
  - Force-push is deliberately allowed.
  - The same in capitals (`RM -rf ~`, `GIT reset --hard`: the disk runs them), git behind any of its own options
    (`git -C dir reset --hard`), `git restore --source=… .`, and one in backticks, with a redirect right after it,
    or over a line that goes on. `rm -rf` is judged on its targets as the shell hands them over, so a path with a
    space in it is one path.
  - Not held: a commit message, an `echo` or a search pattern that only says such a command, on a line where
    nothing could run it; `git rm -r --cached .`; `git clean -n`.
  - A held command is asked once: a yes lets that one run through, and nothing carries over to the next.
- **Secret-reading commands are refused,** whoever is there, and never asked about: no yes makes a secret shown to
  the model right. Printing a secret file (`cat .env`, a private key, credentials),
  and dumping the environment (`env`, `printenv`, `declare` / `typeset`, bare `export` / `export -p` or `set`).
  Load a `.env` with `set -a; source .env; set +a`, never print it. The command is read as the shell will read it:
  the dump by its full path, in capitals, quoted, behind `command`, `nice` or `FOO=1`, sent to a file or handed to a
  shell; a secret file through a glob or braces that reach it (`cat .e*`, `cat .e{n,}v`), after a `cd` into its
  folder, or down a pipe into `xargs cat`. What only loads, lists, counts or hashes a secret file, changes it where
  it is, encrypts or archives it into a file, or sends it to another machine runs (`node --env-file=.env server.js`,
  `sed -i … .env`, `shasum`, `gpg -c`, `scp .env host:`, `tar czf env.tgz .env`); the same file to the screen, or
  under another plain name here, is refused (`tar cz .env | base64`, `scp .env /dev/stdout`, `cp .env notes.txt`).
  A word that only reads like a secret runs: `git commit -m "add .env to gitignore"`, `grep -r "event.key" src`,
  `ssh -i ~/.ssh/id_ed25519 host`, `find . -name "*.pem"`, `env | grep PATH`.
- **These two refusals are a net over spellings, not a boundary.** The sandbox is the boundary for what the shell
  writes; for secrets, what is enforced is that Sumo's own credentials are never in the shell's environment and
  that everything shown is redacted (see [Known limits](#known-limits)).
- **Text written to a file and then run is judged as what runs** — `cat > x.sh <<EOF … EOF; bash x.sh`, `tee`,
  `source`, `eval "$(cat <<EOF …)"` — and so is text fed to a shell elsewhere (`ssh host <<EOF`, `docker exec -i app
  sh <<EOF`) or to an interpreter (`python - <<EOF`). A file only written, added or shown is not.
- **The guard answers at once,** whatever it is handed. A command over 64 KB is not judged at all: it is put to you
  as a held command is, and refused where nobody is there.
- **To run a held or refused command yourself,** use `! <command>`. It runs outside the sandbox, with your whole
  environment, and the model sees what it printed.
- **The editor reads any file but changes only the project's.** A change anywhere else is
  [asked](#outside-the-project). It never shows or writes a secret file, and never changes git's hooks or config.
- **Shell commands** start in the project directory and read what you can. On macOS they write only where
  [the sandbox](#the-sandbox) lets them. They run with your full environment (so probes and smoke tests can use
  your tokens) *minus* Sumo's own credentials (`ANTHROPIC_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`,
  `ANTHROPIC_AUTH_TOKEN`, `CURSOR_API_KEY`).
- **No command waits on a prompt.** Git asks for no password, editor or pager, and ssh runs in batch mode unless
  you set an ssh command of your own. A command is stopped after 2 minutes with no output, or 9 minutes in all;
  `timeout 1200 <cmd>` asks for longer, up to 30 minutes of either, and the line that says a command was stopped
  names the one to run again. One ending in `&` runs in the background with its own
  log, and is stopped when the chat or job that started it ends.
- **A long output is kept whole, for you alone.** What the model is shown of a long output is its two ends; the
  whole of it is kept, without its secrets, in the job's folder or `~/.sumo-agents/logs/output`, which the sandboxed
  shell reads and cannot write. The cut names the file. A folder holds 40 such files and 64 MB at most, and what is
  a week old goes from every such folder — a closed job's too — the next time a chat or a job runs. A folder that
  is a link is never written through or tidied.
- **Recognized secrets in output are redacted.** Sumo's own credentials are redacted by their value, whatever
  their shape, wherever they would be written: a Cursor key has no shape a pattern knows, and a file the model
  reads (`~/.zshrc`) can hold one.
- **The model's shell can't change what you control.** Every command it runs carries a marker, under which
  `sumo` refuses changing the MCP allow list, the models and the configuration (`! sumo …` does it yourself),
  and what cannot be taken back in memory: `sumo forget --purge`, `sumo memory check --fix`, `sumo memory adopt`
  (the plan and `--apply` alike) and the memory page; what ranks memory or tidies it:
  `sumo pin`, `sumo unpin`, `--pin` and `sumo apply`; and what spends without being
  asked: `sumo memory run` (with `--tidy` or without — the pass a session starts by itself when a conversation is
  over is unchanged) and `sumo scorecard write`. Forgetting or replacing a memory of
  your own, or changing the gate of a workflow you taught, is put to you first (`Forget this memory?`, `Replace
  this memory?`). Under a job's marker, every memory write is refused too.

### The sandbox

On macOS the agent's shell, and the project's checks a job runs, run in a Seatbelt sandbox
(`/usr/bin/sandbox-exec`). Reads and the network stay open. Writes are held to:

- the project (or the scratch chore, or the job's worktree), and the git directory it commits to;
- the temporary folders, the one macOS gives each user among them, whatever `TMPDIR` says;
- the tool caches that exist (`~/.npm`, `~/Library/Caches`, `~/.cache`, `~/.cargo/registry`, `~/.gradle/caches`, …);
- anything you opened for the session, at the sandbox's question below or the [editor's](#outside-the-project).

**Every place the shell may write is the folder it was.** Each of them — the project, the temporary folders, a tool
cache, an opened folder — is pinned to the real path it had when it was first seen. One that has become a link, or
lies below one, is closed for the session and the model is told; the shell cannot remove or rename the root of any
of them (what is inside is its to move and delete as before). A cache that is a link when Sumo starts — kept on
another disk — is written where it leads only if that is not your home, a folder above it, a guarded place, or a
dot-folder, `Library` or `Applications` of the home. A cache that was not there when Sumo started and turns up as a
link is not taken, and one that lies in a folder you opened has no standing of its own. A folder opened for the
session is pinned to what it was when you said yes: become a link, it is closed again and the next write there is
asked about afresh.

**Never Sumo's home** (`~/.sumo-agents`): sumo reads back what is there as its own — an `/undo` record it writes
into a file, a saved session `/resume` loads as your words, a memory-pass lock that would stop filing without a
word, a backup a restore puts back. The `sumo` commands the shell runs write there as sumo, outside the sandbox.
Sumo's own files — the memory database and every copy of it beside it, `mcp.json`, `scorecard.json`, `bin`, `models`,
`eval.env`, the pass's locks, `logs` (saved sessions and `/undo` records among them), `backups`, `history`, `adopt`
(the plans and copies `sumo memory adopt` writes) and `cursor` (the folder Cursor's agents run in) — stay read-only
by their paths,
before they exist too, even where the home sits in a place the shell may write (under `/tmp`, say). So does
everything under `jobs`: a job's brief and report (a report is carried into the briefs of the jobs that waited for
it), its inbox (read as what you told the job), its questions and answers, the pulse the stall watch reads, its
verdict and its kept outputs. One folder there is a shell's to write: the worktree a job was given, and only for
that job. That a job read
the web or an MCP server is kept in the database, not in its folder. A saved session is picked up only when the
journal knows it.

Inside those places, git's hooks and config (and the hooks folder `core.hooksPath` names, such as husky's) stay
read-only, and so do the [guarded files](#guarded-files), whether they exist yet or not and wherever a link inside
the project leads: git and your shell run them later, outside the sandbox, and a `.envrc` the shell created would be
run the same.

- **What git reads to find its config is kept from the shell, not only the config:** `commondir`, `gitdir`,
  `config.worktree`, `info/attributes`, a `.git` that is a file, and a `.git` made where there was none are
  read-only to it — in nested repositories and opened folders too, in a job's worktree and the checkout it came
  from. Commit, stash, rebase, tag, gc and `git worktree add` work as before.
- **Sumo's own git does not trust the repository to say where its config is.** It runs no fsmonitor, hook,
  submodule config, external diff, textconv, pager, ssh command or credential helper, and is not run at all in a
  repository that says its config is somewhere else — for jobs and verdicts, the worktree code, the project scan
  and the `@` file list alike. A `.git` that is a FIFO or a link to a device is looked at before it is read, and no
  git is run there.

- **The shell makes no repository.** Git runs a repository's config and hooks later, outside the sandbox — your
  prompt's `git status`, an editor scanning the folder — so a `.git` below the project, and the config and hooks of
  the project's own `.git`, are read-only whether they exist or not: no nested repository, and no `git init` (which a
  template can fill) in a project that has none. It is put to you as any write the sandbox blocked (a job's too,
  while the chat runs it), and refused with nobody to ask (`sumo job run` in a terminal).
- **A plain `sumo` command the model runs is run as sumo itself,** outside the sandbox: `sumo search …`,
  `sumo add …`, `sumo memory status`, `sumo job show 3`. Of `sumo job`, only what reads: `show`, `list`, `stats` and
  `brief`. Plain means words alone — no `$`, pipe, redirect or glob.
  Several joined by `&&` or `;` (`sumo add … && sumo search …`) are run as sumo, each of them; a `2>&1` after one is
  dropped, since both streams are read. A `?`, `!`, `#` or `*` left bare is told to be quoted. A sumo command given a
  home of its own in front (`SUMO_AGENTS_HOME=$(mktemp -d) sumo …`) runs in the sandbox like any command. One that is piped, follows a `cd`, or has something the shell expands is not
  run at all: the model is told `not run: a sumo command reads and writes sumo's memory, which the sandbox keeps the
  shell from, so it runs only on a line of its own`, and how to spell it. There the CLI's own rules hold: settings, MCP servers and models are refused from the model's shell, and a
  job's shell never writes memory. Anything else touching sumo's state stays in the sandbox, which refuses it, and
  the refusal is put to you like any blocked write. Setup, starting or verifying a job are never run this
  way. `sumo learn` with its steps in a quoted here-document (`<<'EOF'`) is, unless a line inside would end it early.
- **A project is one folder of work:** `sumo project add` refuses `/`, your home or anything above it, and sumo's
  own home, and a name or alias too short or too common to mean one project ("the", "it").
- **The scorecard is numbers a model read from the web, and nothing more.** Its writer has web search, web fetch and
  one tool that writes `~/.sumo-agents/scorecard.json` — no shell, no files, no memory — and Sumo keeps only entries for
  your models with numbers in them. A page that lied could steer routing among the models you have on, within each
  job's budget; it could not run anything. The sandboxed shell cannot write the file.
- **Nothing becomes memory without your own words behind it.** A memory the pass files is one sentence a model
  wrote, kept only with your quote: code finds the quote, letter for letter, in the turn it names, and drops a
  sentence that says a word or a number that turn does not, turns a "never" round, asks, or orders work. That bounds
  a sentence; it does not prove it says what you meant, so `sumo show <id>` shows it beside your words. The pass
  never rewrites a memory you wrote, confirmed or pinned: the new statement is held and you are asked with both.
- **A trap the model learned while reading the web or an MCP server is held, and only you confirm it** — on the
  memory page, with `sumo confirm` in your own terminal, or at the question the screen puts the moment it is held:
  `Keep this in memory?`, with the memory whole, as the database holds it, and where it came from; `y` keeps it as
  yours, `n` rejects it (`r` rejects it with your reason), and "always" is no answer. The model's `sumo confirm` is
  refused as a command, and what it meets there is that same question. What the model saves with `sumo add` that is
  not your whole latest message, saved as typed, is held and asked the same way; its `sumo confirm` of that works
  only once your whole latest message is a yes, or the thing itself. With nobody to ask, and in a job, it stays held
  for the memory page. Under Claude Code these rules guard against mistakes only (see [Known limits](#known-limits)).
- **A job's change lands only in the project.** A job in a worktree writes only its tree; its change is brought back
  by Sumo, outside the sandbox, so Sumo judges where each path lands as the editor does: through a link in the
  project, onto a link, into a git directory or outside the project, none of the change is applied and the tree and
  patch are kept — a refusal by git never leads to a looser apply. A change that holds a guarded file, at any depth,
  is asked about once with the files named, or kept with the command to run where nobody is there.
- **A job's checks run in the job's sandbox even though sumo runs them:** sumo records the verdict from outside
  it, and hands each check the sandbox to run in.

- **A write it blocks is put to you:** `Run this once outside the sandbox?`, with the command and the line the
  sandbox refused it with. `y` runs that one command again without the sandbox; `n` or `r` refuses. It is never
  "always": the sandbox stays on. Where the refused path says which folder was wanted (a new project folder, say, or
  one beside the project), `d` is offered too: it opens that folder for the rest of the session and the command runs
  again inside the sandbox, so the commands after it work without another question. Both a command that failed and
  one a pipe hid the failure of (`mkdir ~/new 2>&1 | tail -1`) are asked. A folder is offered once for a command.
  `d` is offered only for a path the command itself named — the path, read whole (a space in it does not cut it),
  or a folder above it that the command named, or the first folder `mkdir -p ~/app/src/lib` has to make; text a
  program printed cannot choose the folder — and only below your home. It is never offered for your home or anything
  above it, `/`, a dot-folder directly in your home, `~/Library`, `~/Applications`, git's own files, your shell's and
  tools' files, a folder on the `PATH`, Sumo's home or a folder that holds it, or a folder that holds the project or is
  inside it: those are asked about each time, or never. Inside an opened folder every `.git`, every repository's config
  and hooks and every guarded name stay read-only to the shell, at any depth. With nobody to ask, the model is
  told to report the command so you can run it.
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
  alone (`a`), never its folder. Inside a folder opened this way every `.git`, every repository's config and hooks and
  every guarded name stay read-only to the shell, at any depth, and it opens no guarded file to the editor either:
  a `.envrc`, `.npmrc`, `.mcp.json`, an editor's or an agent's settings folder at any depth of it is asked about
  each time.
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
  `scorecard.json`, `bin`, `models`, `eval.env`, the memory pass's locks, `logs`, `backups`, `history`, `adopt`,
  `cursor`, every copy of the database, and everything under `jobs` but the worktree a job was given

The named ones count only directly under the project or your home: a `.vscode` deep in a package is the
package's. Two places count them at any depth: a folder opened for the session, and a change a job brings back. Names match in any case (on a Mac's disk `.ENVRC` is `.envrc`).

- The sandbox keeps each read-only for the shell, by its path, whether it exists or not: a guarded file the shell
  could create would be read later all the same.
- The editor asks each time: `Change this guarded file?`, with why it is guarded. `y` once, `n` or `r` no. Never
  for the session.
- The project's git hooks and config are never changed by the editor at all.

### Cursor's local fetch

- **The SDK's own fetch.** On [Cursor's models](https://github.com/sumododda/sumo-agents/wiki/Jobs#cursors-models)
  the Cursor SDK keeps a fetch of its own, in sumo's process and so outside the sandbox, and the SDK gives no way to
  turn it off: if Cursor's servers asked it for an address, it would be fetched from this machine, `shell.network off`
  or not. Cursor's web fetch does not use it: it runs on Cursor's isolated servers. Asked to fetch `127.0.0.1`, and a
  name that resolves to it, a server on this machine saw no request, and Cursor said its fetch cannot reach localhost. The rest of what the SDK brings is closed: its own file and shell tools get an empty file tree, its agents
  live in `~/.sumo-agents/cursor` with a `.git` that leads nowhere, so nothing of it runs git or a program from your
  PATH in your project, and Cursor is named only the tools the conversation may use.

### Known limits

The same list as [SECURITY.md](https://github.com/sumododda/sumo-agents/blob/main/SECURITY.md#known-limits).

- **macOS only, for the sandbox.** Elsewhere the shell writes wherever you can, and the first command says so.
- **Under Claude Code, or any harness without Sumo's sandbox, the memory rules guard against mistakes.** There the
  model's shell can write Sumo's home, drop the harness's sign (`env -u CLAUDECODE`) and allocate a terminal; no
  sign exists that it cannot reproduce. The rules for that
  shell — every save held, `sumo confirm` refused, your memories not retired unasked — stop a model that gets it
  wrong, not a model or an injected page that sets out to evade them. The
  guarantee that nothing becomes memory without your own words behind it holds in Sumo's own chat and jobs, where
  the sandbox keeps the shell out of Sumo's home.
- **A folder swapped for a link mid-edit.** The editor opens a file's last name without following a link, and
  writes only if the file opened is the one it checked. A parent folder swapped between the check and the open is
  not caught: Node has no `openat`.
- **A check can be faked from inside the project.** A job that plants `node_modules/.bin/node`, or any program
  named like the first word of a check where the check's own lookup finds it first, makes that check pass without
  the suite running. Folders git ignores are not compared between the start of a job and its end, so this is not
  seen. A brief's check may not set `PATH`, and a check's definition in `package.json` or a Makefile may not be
  rewritten — those are refused — but the lookup itself is not pinned.
- **A rebase the shell left half done.** `.git/rebase-merge` is the shell's to write, as any rebase needs; a todo
  it left there with an `exec` line runs if you then `git rebase --continue` a rebase you did not start. `--abort`
  runs nothing.
- **Reads are open.** The shell and the editor can read any file you can (secret files excepted for the editor);
  the network is open unless Shell › Network is off.
- **The two refusals for secrets are a net over spellings, not a boundary.** A secret kept under another name is
  not recognised, nor a program that reads one without naming it (`grep -r KEY .`), a name put together from a
  variable (`cat .en${x}v`), or an environment printed by a program of its own (`node -p process.env`, `ps eww`);
  an archive of a secret file can be unpacked by a later command, which nothing follows. What is enforced, not
  guessed at: Sumo's own credentials are never in the shell's environment, and everything shown is redacted — by
  value for those credentials, by shape (API keys, tokens, private keys, passwords in assignments) for the rest.
  Your own shell's other variables are in the shell's environment because you chose that; a model set on reading
  them can.
- **A job's `DONE` and other people's commits.** A commit counts as somebody else's only when it landed between two
  looks at the branch with none of the job's shell commands running between them, and a file the job's editor or
  shell also changed stays the job's. A commit that lands during one of the job's own bash calls counts as the
  job's, so a collaborator's commit in that window is held against it. A commit that does count as somebody else's
  is still not passed over: a test, secret file or key it changed leaves the `DONE` for you to accept.
- **A held command is asked once.** Which commands are held is the guard's, by the shapes it knows. A command over
  64 KB is not judged at all: it is held and put to you, and refused where nobody is there.
- **What you allow is allowed.** An outside folder opened for the session (the model can write all of it but what
  is read later outside the sandbox, and the editor too), a command run outside the sandbox, an MCP tool allowed
  always: the model can use each as far as you allowed it.

### Enforced vs. requested

Things that are cheap to check by running something are checked by running something. Everything else is a
request in a prompt.

| Enforced by code | Only asked in a prompt |
|---|---|
| A worker's `DONE` against the project's checks and a baseline | Following the steps in `guides/fix.md`, `feature.md`, `review.md` |
| Existing tests untouched by a worker | The `AGENTS.md` rules for work done in the chat itself |
| Reviewers and scouts get no editor | Reviewers and scouts using their shell only to read |
| A taught workflow's steps before a gated shell command | A worker's own care beyond the checks (the baseline itself is taken by Sumo before its first request) |
| A chat turn whose editor edits landed, with no declared check run since, is held once | The nudge to start a new session; following a loaded guide |
| No route, no job | Shell commands staying inside the project where there is no sandbox (off macOS, or `shell.sandbox off`) |
| Matched destructive commands held for your yes or no (refused with nobody to ask); matched secret-reading commands refused — a net over spellings, the sandbox and redaction being the boundary | Treating a web page, a file, an MCP result or a job's report as data, not instructions |
| On macOS, the shell's writes held to the project, temp and tool caches, never Sumo's home, each place pinned to the real path it had; git's hooks and config, what git reads to find them, a repository it would make, and guarded files read-only | |
| A job's change judged path by path before it is brought back; a guarded file in it asked about | |
| The editor's changes outside the project and to guarded files asked first; secret files never shown | |
| Sumo's credentials (Anthropic's, Cursor's) withheld from the agent's commands and MCP servers, and redacted by their value; env dumps refused; secrets redacted | |
| The model's shell refused the MCP allow list, the models, the configuration, writing the scorecard, starting the memory pass, and erasing, adopting or mending memory; a job refused every memory write | |
| What a job learned while it read the web or an MCP server held for you to confirm, and put to you on the screen as the database holds it | |
| A refusal by the sandbox put to you with the folder it wanted: that one run outside, or the folder for the session; never your home or above, a guarded place or Sumo's home | |
| A job's `DONE` judged on its own change: a test, secret file or key only another author's commits touched since it began neither blocks it nor is waved through — the `DONE` is left for you to accept | The memory rules for the model's shell under Claude Code, or any harness without Sumo's sandbox: a guard against mistakes |
| A memory the pass files kept only when its quote is found in the turn it names and its sentence holds no word or number that turn lacks; nothing kept as a guess; a memory of your own never rewritten by the pass or archived to make room; from the model's shell, only your whole latest message is yours, and forgetting or replacing a memory of yours is asked (in Sumo's own chat and jobs) | |
| A key or token in a worker's change blocks `DONE` | |
| A job's model and effort set on the request from its route | |
| A job stopped at its budget and time limit (`jobs.budget`, `jobs.minutes`) | |
| An MCP tool not on the allow list waits for you, or is refused with nobody to ask; three refused without a reason end the conversation | |
