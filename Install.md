## Install

**Requirements**

- Node 22.19+ (on the 22.x line) or Node 24.6+
- [llama.cpp](https://github.com/ggml-org/llama.cpp) (`brew install llama.cpp`), for the local model that
  routes jobs and writes memory
- One of `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) in the environment
- `git`, for a job's worktree, its change and the checks that judge it (`sumo doctor` warns without it)
- Optional: `herdr` (`brew install herdr`), which opens a tab per job so you can watch it work

```sh
npm install -g sumo-agents  # puts `sumo` on your PATH
sumo setup                  # create ~/.sumo-agents and fetch the local model
sumo doctor                 # every line should say ok (warn on optional items like herdr is fine)
sumo chat                   # start talking
```

To work on Sumo itself, run it from a clone instead (see [Development](https://github.com/sumododda/sumo-agents/wiki/Development)).

The first `sumo setup` asks one question: where to download the local model from. Press Enter for the default
(Hugging Face), or give another source's base URL, or the whole address of a `.gguf` file; it is kept as
`model.url`. The 2.5 GB model file goes to `~/.sumo-agents/models/` and is skipped if already there.

```sh
sumo setup --model-source <url>   # non-interactive
sumo setup --no-model             # skip the download
sumo setup --bin-dir <dir>        # where to link `sumo` (or --no-link to skip linking)
```

**Behind a corporate proxy**

- *Model download:* use the base URL of an Artifactory Hugging Face remote,
  `https://<host>/artifactory/api/huggingfaceml/<repo-key>`. The usual `<repo>/resolve/main/<file>` path is
  fetched under it.
- *Certificates:* Sumo sets `NODE_USE_SYSTEM_CA=1` for itself, its hooks and its background processes, so
  CAs your IT team installed in the OS store just work. For a separate PEM bundle, set
  `NODE_EXTRA_CA_CERTS` before starting Sumo. Restart running Sumo processes after changing trust.

## Update

```sh
npm update -g sumo-agents   # the newest release
sumo --version              # which sumo is running (sumo doctor's first line: the version, or a clone's commit)
```

Every release is published from `main` by the repository's own workflow, with provenance. The database
migrates itself on next open, after copying itself beside it (`memory.db.pre-v<N>.bak`, N the version it was
at; the newest three are kept), so an upgrade that goes wrong can be undone by hand. A database from a newer
sumo is refused, never opened. Your memory in `~/.sumo-agents/` is untouched. Start a new `sumo chat` to pick up the new code. Re-run `sumo setup` only if `sumo doctor` asks, for instance after a change of Node version.

## When something goes wrong

```sh
sumo doctor            # every check: ok, warn or FAIL, each with what to run
sumo doctor --fix      # make the home's files private again (0600, folders 0700)
sumo doctor --report   # what a bug report needs, redacted, printed here
sumo backup restore    # put the newest copy of the database back, keeping the damaged one aside
```

- **`sumo doctor`** checks Node, the database and its schema version, which models are on, that the home's
  files are yours alone, the shell sandbox (`/usr/bin/sandbox-exec`), git, that `mcp.json` reads, the launcher,
  the local model and llama-server. One line says how memory is doing: when you were last heard, the last
  memory pass and whether it failed, guesses waiting, and project scans over a week old (a warning past a month,
  or when the last pass failed). With a credential it also counts each role's fixed prompt. A crash in the last
  week is shown with its file.
- **`--report`** prints the version and runtime, doctor's lines, the settings, the MCP servers by name only,
  the last crash and the last 50 lines of each log — except the memory pass's and the hooks' logs, which hold
  what you said: of those it gives only counts and the last failure. All of it is redacted and nothing is sent
  anywhere: read it before you share it.
- **A crash** is written to `~/.sumo-agents/logs/crash-<time>.log`: the version, the runtime, the command
  (never the words after it) and the stack. Redacted, readable by you alone, the newest ten kept.
- **Logs** in `~/.sumo-agents/logs/` are readable by you alone (one from before that is made so when next
  written), and are moved aside to `<name>.1` once past 1 MB, so each takes at most 2 MB.
- **A database that will not open** ("file is not a database") is said, by any command and by doctor, with the
  newest copy on hand: the weekly backups in `~/.sumo-agents/backups/` and the copies made before an upgrade
  (`memory.db.pre-v<N>.bak`). `sumo backup restore` checks that copy, moves the damaged database aside as
  `memory.db.damaged-<time>` (nothing is deleted), and puts the copy in its place; `sumo backup restore <file>`
  takes the one you name. Only you can: the model's shell is refused. Over a database that is fine, the restore
  says how many memories each side holds and asks first — the one in place is kept as `memory.db.replaced-<time>`;
  with no terminal it needs `--yes`.

## Uninstall

```sh
sumo uninstall              # shows what it will remove and asks; --yes in a script
npm uninstall -g sumo-agents
```

`sumo uninstall` looks first, then asks you to type `uninstall`. It copies your memory out beside the home
(`sumo-memory-<time>.db`; after a reinstall `sumo backup restore <that file> --yes` puts it back, and
`--discard-memory` skips the copy), stops every llama-server serving this home's models, removes the `sumo` links on
your PATH that run this home's launcher, and removes what `sumo setup` made in the home — anything else there (an
`eval.env` of yours) is left and named. A home that is your home folder, or above it, is refused; so is the model's
shell. By hand, the same is:

```sh
pkill -f "$HOME/.sumo-agents/models"   # the local model's server, if one is running
for d in $(echo "$PATH" | tr ':' ' '); do [ "$(readlink "$d/sumo" 2>/dev/null)" = "$HOME/.sumo-agents/bin/sumo" ] && rm "$d/sumo"; done
npm uninstall -g sumo-agents
rm -rf ~/.sumo-agents
```

Sumo writes nothing else: no shell profile, no other tool's settings. If you added `sumo hook` to a harness's
hook configuration yourself, remove those lines there. llama.cpp stays: `brew uninstall llama.cpp` if you want.

## Configuration

Set with `sumo config <key> <value>`; `sumo config <key>` shows one, `sumo config` alone lists them. The
agent's own shell can read them but not change them.

| Key | Default | What it does |
|---|---|---|
| `chat.budget` | `5` | Dollars a chat session costs before the screen says so, once; `0` never. |
| `chat.effort` | `medium` | Effort when `chat.model` is a fixed model. |
| `chat.model` | `opus` | Model for `sumo chat`. `auto` lets the local router pick model and effort per turn. |
| `chat.notify` | `on` | Bell + notification when a long turn ends in a background window. |
| `chat.screen` | `full` | `still` keeps the working line still: no spinner turning on it. `plain` draws the chat for a screen reader: words, not pictures (no logo), ASCII marks (`x` a failure, `*` at work, `>` your prompt), no rule over the box or bar beside a question, and nothing that moves or ticks. |
| `jobs.advisor` | `off` | `on` lets a job's model ask the next model up for advice from inside a request; told at the third asking, stopped at the sixth. |
| `jobs.budget` | `10` | Dollars one job may spend before it is stopped, warned at 80%; `0` for no cap. |
| `jobs.floor` | `haiku` | The smallest model a job may run on; the router is offered only the models from there up. `sonnet` keeps every job off Haiku. |
| `jobs.minutes` | `60` | Minutes one job may run before it is stopped, warned at 80%; `0` for no limit. |
| `jobs.review` | `risky` | Which verified work gets a reviewer without asking: `risky` (what the router called risky), `all` or `off`. |
| `memory.model` | `local` | What the memory pass runs on: `local`, `off` (the chat model saves directly), or any API model that is on. The tidy's pairs and search terms run only on `local`. An upgrade carries `scribe.model` over; a `dream.model` set alone is not taken, so filing stays local. |
| `model.url` | `https://huggingface.co/Qwen/Qwen3-4B-GGUF/resolve/main/Qwen3-4B-Q4_K_M.gguf` | The local model's download address: a `.gguf` file over https (plain http only on this machine). A token in it (`https://user:token@host/…`) is sent as a header and never shown. The file keeps its name under `models/`. Run `sumo setup` after changing it; `sumo setup --model-source <base>` puts a mirror in front of the same file. |
| `projects.home` | `~` | Where new projects are created. |
| `shell.network` | `on` | `off` keeps the sandboxed shell to this machine: loopback and local sockets only. |
| `shell.sandbox` | `on` | The agent's shell in the macOS sandbox ([Safety](https://github.com/sumododda/sumo-agents/wiki/Safety)). Read when a chat or job starts. |

**Settings that went away** carry over on upgrade, and `sumo config <old name>` says what each became:
`chat.motion off` is `chat.screen still`, `chat.plain on` is `chat.screen plain`, and `model.source`, `model.repo`
and `model.file` make `model.url`. Four are fixed now: the memory block holds 800 tokens (`prime.budget`), a
scratch folder idle 14 days is deleted (`scratch.days`), a worker's failed first attempt is always retried one step
up (`jobs.escalate`), and a message asking for a fix, feature or review always loads its guide (`guides.auto`).

**API models.** Jobs and the chat can use `haiku`, `sonnet`, `opus` and `fable`. Each has an on/off switch on
this machine. In US dollars per million tokens, as the ledger prices them:

| Name | API id | Input | Output | Cache read |
|---|---|---|---|---|
| `haiku` | `claude-haiku-5-5` | $0.10 | $0.50 | $0.01 |
| `sonnet` | `claude-sonnet-5-5` | $2 | $10 | $0.10 |
| `opus` | `claude-opus-5-5` | $4 | $20 | $0.20 |
| `fable` | `claude-fable-5-1` | $10 | $50 | $0.25 |

Haiku has a second rate card for a prompt over 100K tokens, cache reads included: $0.50 in, $2.50 out, $0.05
a cache read. Writing the cache costs 1.25× input on every model. A reply Opus, Sonnet or Fable declines may
be answered by the API on another model (`fallbacks`, on an API key and a Claude Code token alike); the ledger prices the
model that answered.

```sh
sumo models                  # each model: on or off, its API id, and why
sumo models discover         # ask the API again which ones this credential can use
sumo models disable fable    # keep one out of the chat, router and memory pass (`enable` undoes it)
```

`sumo setup` checks once (`GET /v1/models/<id>` per model) and turns off the ones your credential lacks.
`discover` re-checks but leaves models you turned off by hand off. A failed check changes nothing. A model
that is off is hidden from the router, refused by `/model` and `sumo config`, never used for a retry, and
won't run a job that was routed to it earlier. `sumo doctor` fails if no model is on or a configured one is off.

**Environment variables**

- `SUMO_AGENTS_HOME`: use a directory other than `~/.sumo-agents` (e.g. a second profile).
- `SUMO_AGENTS_CHECK_TIMEOUT_MS`: time limit per project check (default 9 minutes).
- `NO_COLOR`: set to anything but empty, turns colour off everywhere, the chat screen included. A
  `FORCE_COLOR` you set wins.
- `ANTHROPIC_AUTH_TOKEN`: a bearer token, used when neither `ANTHROPIC_API_KEY` nor `CLAUDE_CODE_OAUTH_TOKEN`
  is set; with `ANTHROPIC_BASE_URL`, for a gateway in front of the API. Like the other two, it never reaches
  the agent's shell.
