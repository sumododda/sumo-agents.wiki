## Install

**Requirements**

- Node 24.6+
- One of `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) in the environment
- Optional: `CURSOR_API_KEY`, for [Cursor's models](https://github.com/sumododda/sumo-agents/wiki/Jobs#cursors-models)
- `git`, for a job's worktree, its change and the checks that judge it (`sumo doctor` warns without it)
- Optional: `herdr` (`brew install herdr`), which opens a tab per job so you can watch it work

```sh
npm install -g sumo-agents  # puts `sumo` on your PATH
sumo setup                  # create ~/.sumo-agents and ask the API which models your login can use
sumo doctor                 # every line should say ok (warn on optional items like herdr is fine)
sumo chat                   # start talking
```

To work on Sumo itself, run it from a clone instead (see [Development](https://github.com/sumododda/sumo-agents/wiki/Development)).

`sumo setup` asks nothing. It makes the home, the database and the `sumo` command, and asks the API which models
your login can use; run again, it changes nothing that is set. It downloads nothing: Sumo runs no model on your Mac.
It writes no [scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard): that is a model's work,
paid for. The next chat has one written in the background, or `sumo scorecard write` writes it now; until then
routing goes by its rule.

```sh
sumo setup --bin-dir <dir>        # where to link `sumo` (or --no-link to skip linking)
```

**Behind a corporate proxy**

- *Certificates:* Sumo sets `NODE_USE_SYSTEM_CA=1` for itself and its background processes, so
  CAs your IT team installed in the OS store just work. For a separate PEM bundle, set
  `NODE_EXTRA_CA_CERTS` before starting Sumo. Restart running Sumo processes after changing trust.

## Update

```sh
npm update -g sumo-agents   # the newest release
sumo version                # which sumo is running (sumo doctor's first line: the version, or a clone's commit)
```

Every release is published from a commit on `main` by the repository's own workflow, when the maintainer publishes a GitHub Release, with provenance. The database
migrates itself on next open, after copying itself beside it (`memory.db.pre-v<N>.bak`, N the version it was
at; the newest three are kept), so an upgrade that goes wrong can be undone by hand. One that cannot be copied (a
full disk) is not migrated: the command says why, and sumo runs once the copy can be written. A database from a
newer sumo is refused, never opened. Your memory in `~/.sumo-agents/` is untouched. Start a new `sumo chat` to pick up the new code. Re-run `sumo setup` only if `sumo doctor` asks, for instance after a change of Node version.

**Memory from an earlier Sumo.** Memory has two kinds now, rules and facts. The upgrade carries every memory over
by itself and loses none: a preference becomes a rule, a pinned decision too, and every other decision, fact and
gotcha a fact, each with its words and its history. Your memory then works, but it is as large as it was. `sumo
memory adopt` sorts it: it writes a plan you read and edit, and `sumo memory adopt --apply <plan>` does what the plan
says after your yes (see [Projects and memory](https://github.com/sumododda/sumo-agents/wiki/Projects-and-memory#adopting-an-older-memory)).
Until you adopt, nothing is archived for its age and the journal is not pruned; the chat says so as it opens, and
the session's block in one line. A home with only an old journal is adopted by `sumo memory adopt` too: it says what
the prune would take and asks for a typed yes.

**What an earlier Sumo left behind.** Sumo no longer runs a local model or hears Claude Code, and deletes nothing
of either by itself:

- `~/.sumo-agents/models` (the model file, 2.5 GB) and `~/.sumo-agents/spool` are read by nothing now. `sumo doctor`
  names each with the `rm -r` that frees it, and `sumo setup` says the same of `models`. A llama-server left running
  is stopped once.
- If you added `sumo hook` lines to Claude Code's settings, take them out: the `sumo hook …` commands under
  `"hooks"` in `~/.claude/settings.json`, or in a project's `.claude/settings.json`. Left in, they break nothing:
  `sumo hook` exits 0, keeps nothing, and says on stderr that it was removed.
- llama.cpp is used by nothing here: `brew uninstall llama.cpp` if you want.

## Shell completion

```sh
sumo completion zsh > ~/.zfunc/_sumo    # once, with ~/.zfunc on $fpath before compinit runs
source <(sumo completion zsh)           # or this, in ~/.zshrc after compinit
```

`sumo completion zsh` prints a zsh completion for every command, its subcommands and its options, written from the
same tables the commands are read by. It names the version that wrote it (`# Written by sumo 0.10.0`): write it
again after an upgrade, and it knows the new commands.

**For a script.** `--json` is taken by `sumo search`, `show`, `export`, `config`, `project list`, `job list`, and
from 0.9.0 by `sumo history <id>` (`{ "history": [...] }`), `sumo mcp [list]` (`{ "servers": [...] }`, the names of
what a server is given, never values), `sumo cost` (`{ "cost": ... }`) and `sumo job stats` (`{ "routes": [...] }`).
`sumo help <command>` names every option the command takes.

## When something goes wrong

```sh
sumo doctor            # every check: ok, warn or FAIL, each with what to run
sumo doctor --fix      # make the home's files private again (0600, folders 0700)
sumo doctor --report   # what a bug report needs, redacted, printed here
sumo backup restore    # put the newest copy of the database back, keeping the damaged one aside
```

- **`sumo doctor`** checks Node, the database and its schema version, which models are on, that the home's
  files are yours alone, the shell sandbox (`/usr/bin/sandbox-exec`), git, that an old `mcp.json` moved into the database, the launcher,
  and which model sorts work for routing and which files memory (`route.model runs on …, the cheapest that is on`).
  One line says how memory is doing: when you were last heard,
  when it last filed, whether filing is paused, and project scans over a week old (a warning past a month). It
  fails when finished conversations have waited two days unread. Then the checks of `sumo memory
  check`: the search indexes, the newest turn found by search, the backup, passes left unfinished. With a credential it also counts each role's fixed prompt. A crash in the last
  week is shown with its file.
- **`--report`** prints the version and runtime, doctor's lines, the settings, the MCP servers by name only,
  the last crash and the last 50 lines of each log — except the memory pass's and the session events' logs, which hold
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
`--discard-memory` skips the copy), stops a llama-server an earlier Sumo left running for this home, removes the `sumo` links on
your PATH that run this home's launcher, and removes what sumo made in the home — the scorecard a chat writes by
itself, the memory passes' locks and the folder Cursor's agents run in among it, so no folder is left behind for
those. Anything else there (an `eval.env` of yours) is left and named. A home that is your home folder, or above it, is refused; so is the model's
shell. By hand, the same is:

```sh
for d in $(echo "$PATH" | tr ':' ' '); do [ "$(readlink "$d/sumo" 2>/dev/null)" = "$HOME/.sumo-agents/bin/sumo" ] && rm "$d/sumo"; done
npm uninstall -g sumo-agents
rm -rf ~/.sumo-agents
```

Sumo writes nothing else: no shell profile, no other tool's settings. What an earlier Sumo had you add yourself —
`sumo hook` lines in Claude Code's settings, llama.cpp — is listed under [Update](#update).

## Configuration

Every setting is on one page: `/config` in a chat, or `sumo config` at a terminal. ↑↓ move, ←→ change a choice or
step a number, Enter types a value, ⌫ puts the default back, Esc closes the page and says what changed. Each change is
saved as it is made, through the same checks as always; a value they refuse is shown in red and not stored. Opened
in a chat, Chat › Model and Chat › Effort change that chat too, each only its own part: a new effort keeps the model
the chat is on, and a chat on auto goes on picking its effort. Turning the sandbox off asks first. There is no config file: the settings live in Sumo's database. Piped, with a key
(`sumo config jobs.review`) or with `--json`, `sumo config` prints them. The page needs a person at a terminal,
so the agent's own shell can read the settings but never change them.

| Setting | Default | What it does |
|---|---|---|
| Chat › Spend notice (`chat.budget`) | `5` | Dollars a chat session costs before the screen says so, once; `0` never. |
| Chat › Effort (`chat.effort`) | `medium` | Effort when `chat.model` is a fixed model. |
| Chat › Model (`chat.model`) | `opus` | Model for `sumo chat`. `auto` picks model and effort per turn, over Claude's and Cursor's models. `composer` and `grok` need `CURSOR_API_KEY`. |
| Chat › Notify (`chat.notify`) | `on` | Bell + notification when a long turn ends in a background window. |
| Chat › Screen (`chat.screen`) | `full` | `still` keeps the working line still: no colours flowing through it. `plain` draws the chat for a screen reader: words, not pictures (no logo, no name in blocks), ASCII marks (`*` a call, `x` a failure), no frame around the box or a question, and nothing that moves or ticks. |
| Jobs › Advisor (`jobs.advisor`) | `off` | `on` lets a job's model ask the next model up for advice from inside a request; told at the third asking, stopped at the sixth. |
| Jobs › Budget (`jobs.budget`) | `10` | Dollars one job may spend before it is stopped, warned at 80%; `0` for no cap. |
| Jobs › Smallest model (`jobs.floor`) | `haiku` | The smallest model a job may run on, up the ladder `haiku`, `composer`, `grok`, `sonnet`, `opus`, `fable`; routing picks only from there up. `sonnet` keeps every job off Haiku and Cursor's models. |
| Jobs › Time limit (`jobs.minutes`) | `60` | Minutes one job may run before it is stopped, warned at 80%; `0` for no limit. |
| Jobs › Review (`jobs.review`) | `risky` | Which verified work gets a reviewer without asking: `risky` (what the router called risky), `all` or `off`. |
| Memory › Filed by (`memory.model`) | `cheapest` | What the memory pass runs on, filing and tidying: one of Claude's models that is on, `cheapest` (the cheapest of them, whichever that is), or `off` (the chat model saves what you plainly state to last itself; what is said stays in the journal for 30 days, found by `sumo search --turns`). Every pass is a paid call, a fraction of a cent. |
| Projects › New ones go in (`projects.home`) | `~` | Where new projects are created. |
| Routing › Sorted by (`route.model`) | `cheapest` | The model that sorts a job or a turn on auto before a route is picked — its kind, its size, whether it is risky — and looks at whether a job is going round in circles: one of Claude's models that is on, or `cheapest`. Cursor's are shown and cannot be picked: they hold an answer to no schema. A Claude model not known to hold one is shown `(no schema)` and passed over. |
| Routing › Scorecard (`route.scorecard`) | `on` | With no scorecard to read, a chat has one written in the background and says what it cost. `off`: only when you ask (`/scorecard`, `sumo scorecard write`). |
| Shell › Network (`shell.network`) | `on` | `off` keeps the sandboxed shell to this machine: loopback and local sockets only. |
| Shell › Sandbox (`shell.sandbox`) | `on` | The agent's shell in the macOS sandbox ([Safety](https://github.com/sumododda/sumo-agents/wiki/Safety)). Read when a chat or job starts. |

**Settings that went away** carry over on upgrade, and `sumo config <old name>` says what each became:
`chat.motion off` is `chat.screen still` and `chat.plain on` is `chat.screen plain`. `model.url`, `model.source`,
`model.repo` and `model.file` are gone with the local model, and each says so when named. A `memory.model` an
earlier Sumo stored as `local`, or a pick that has been switched off since, reads as `cheapest`. Four are fixed now:
the memory block holds every rule, and 600 tokens of everything else (`prime.budget`), a
scratch folder idle 14 days is deleted (`scratch.days`), a worker's failed first attempt is always retried one step
up (`jobs.escalate`), and a message asking for a fix, feature or review always loads its guide (`guides.auto`).

**API models.** Jobs and the chat can use every model Discover finds: Claude's `haiku`, `sonnet`, `opus` and `fable`,
every other model the API lists for your login by its id (`claude-opus-4-8`), and with `CURSOR_API_KEY` every model
Cursor runs for the key — `composer` and `grok`, and the rest as `cursor/` and Cursor's id (`cursor/grok-4.6`) — through
the Cursor SDK at their standard variants, never Fast and never Max mode. The sorter and the memory pass run on a Claude
model that is on and known to hold an answer to a schema; the advisor, compaction and hand-offs stay on Claude's four. Each model has an on/off switch on this machine. A model that does not take an effort
is asked at the nearest it takes below it (Claude Opus 4.6 has no `xhigh`: it is asked at `high`). In US dollars per
million tokens, Sumo's own price list:

| Name | API id | Input | Output | Cache read |
|---|---|---|---|---|
| `haiku` | `claude-haiku-5-5` | $0.10 | $0.50 | $0.01 |
| `sonnet` | `claude-sonnet-5-5` | $2 | $10 | $0.10 |
| `opus` | `claude-opus-5-5` | $4 | $20 | $0.20 |
| `fable` | `claude-fable-5-1` | $10 | $50 | $0.25 |
| `composer` | `composer-2.5` | $0.50 | $2.50 | $0.20 |
| `grok` | `grok-4.7` | $2 | $6 | $0.50 |

Every other model is priced at the list price modelgrep publishes, fetched by Discover; a cache read it
lists no price for costs as much as input. A model with neither shows `no price known` in `sumo models`: it runs only
when picked by name, is never routed to, and a job's budget cannot hold it.

Haiku has a second rate card for a prompt over 100K tokens, cache reads included: $0.50 in, $2.50 out, $0.05
a cache read. Writing the cache costs 1.25× input on every model. Cursor's paid plans draw its models from a pool
first; the ledger prices them at list rates all the same, so a job is never priced below what it could cost. A reply Opus, Sonnet or Fable declines may
be answered by the API on another model (`fallbacks`, on an API key and a Claude Code token alike); the ledger prices the
model that answered.

On the settings page, **API models** has a switch for each, cheapest first, and **Discover** asks the API again for
every model this credential can see (`GET /v1/models`, every page), and with `CURSOR_API_KEY` exported asks Cursor too.
Neither list says what you may run — a Claude Code login is refused models that need a newer Claude Code, and a Cursor
plan leaves most models out — so each listed model is tried once with a one-word question, the request a chat starts
with (eight at a time; a few seconds, a few cents). One that answers is switched on, unless you turned it off by hand;
one refused stays off with the reason; one the connection failed for is left as it was. A Claude model older than Opus
4.6 is listed and off: Sumo's requests need adaptive thinking and an effort, which it lacks. Cursor's models are off
until Discover runs. Then it fetches modelgrep's list prices for the models just listed; the
[scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard) is not Discover's to write. The key
is kept from the model's shell and from MCP servers, and redacted by its value, as Sumo's own credentials are; a
shell without it is offered none of Cursor's models. A model something uses (the chat's model, the jobs' smallest, the sorter's, the memory pass's) is not turned
off under it: the page says which to change first. `sumo models` lists each model: on or off, its API id, and why,
then the scorecard.

`sumo setup` checks Anthropic's models once, the same way, and turns off the ones your credential lacks.
`discover` re-checks but leaves models you turned off by hand off. A failed check changes nothing. A model
that is off is hidden from the router, refused by `/model` and the settings page, never used for a retry, and
won't run a job that was routed to it earlier. `sumo doctor` fails if no model is on or a configured one is off.

**Environment variables**

- `SUMO_AGENTS_HOME`: use a directory other than `~/.sumo-agents` (e.g. a second profile).
- `SUMO_AGENTS_CHECK_TIMEOUT_MS`: time limit per project check (default 9 minutes).
- `NO_COLOR`: set to anything but empty, turns colour off everywhere, the chat screen and the settings page
  included; a cursor stays in reverse video, which is not colour. A `FORCE_COLOR` you set wins.
- `ANTHROPIC_AUTH_TOKEN`: a bearer token, used when neither `ANTHROPIC_API_KEY` nor `CLAUDE_CODE_OAUTH_TOKEN`
  is set; with `ANTHROPIC_BASE_URL`, for a gateway in front of the API. Like the other two, it never reaches
  the agent's shell.
- `CURSOR_API_KEY`: Cursor's models, for chats and jobs, once Discover has found them. It never reaches the agent's
  shell either.
