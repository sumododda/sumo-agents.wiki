## Install

**Requirements**

- Node 22.19+ (on the 22.x line) or Node 24.6+
- [llama.cpp](https://github.com/ggml-org/llama.cpp) (`brew install llama.cpp`), for the local model that
  routes jobs and writes memory
- One of `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) in the environment
- Optional: `herdr` (`brew install herdr`), which opens a tab per job so you can watch it work

```sh
npm install -g sumo-agents  # puts `sumo` on your PATH
sumo setup                  # create ~/.sumo-agents and fetch the router model
sumo doctor                 # every line should say ok (warn on optional items like herdr is fine)
sumo chat                   # start talking
```

To work on Sumo itself, run it from a clone instead (see [Development](https://github.com/sumododda/sumo-agents/wiki/Development)).

The first `sumo setup` asks one question: where to download the router model from. Press Enter for the default
(Hugging Face). The 2.5 GB model file goes to `~/.sumo-agents/models/` and is skipped if already there.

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
sumo doctor                 # the first line shows the running version
```

Every release is published from `main` by the repository's own workflow, with provenance. The database
migrates itself on next open. Your memory in `~/.sumo-agents/` is untouched. Start a new `sumo chat` to pick up the new code. Re-run `sumo setup` only if `sumo doctor` asks, for instance after a change of Node version.

## Configuration

Set with `sumo config <key> <value>`; `sumo config` alone lists them.

| Key | Default | What it does |
|---|---|---|
| `chat.model` | `opus` | Model for `sumo chat`. `auto` lets the local router pick model and effort per turn. |
| `chat.effort` | `high` | Effort when `chat.model` is a fixed model. |
| `chat.notify` | `on` | Bell + notification when a long turn ends in a background window. |
| `guides.auto` | `on` | `off` stops guides from loading unasked and stops holding turns with unchecked edits. |
| `jobs.advisor` | `off` | `on` lets a job's model ask the next model up for advice from inside a request; told at the third asking, stopped at the sixth. |
| `projects.home` | `~` | Where new projects are created. |
| `scratch.days` | `14` | Days before a scratch folder nothing was written in is deleted. |
| `prime.budget` | `800` | Token cap on the memory block that starts each session. |
| `scribe.model` | `local` | Who writes memory: `local`, `off` (the chat model saves directly), or any API model that is on. |
| `dream.model` | `local` | Same choices, for the dream pass. |
| `model.source` | `https://huggingface.co` | Where the local model is downloaded from. |
| `model.repo` | `Qwen/Qwen3-4B-GGUF` | GGUF repository on the model source. |
| `model.file` | `Qwen3-4B-Q4_K_M.gguf` | File within it. Run `sumo setup` after changing. |

**API models.** Jobs and the chat can use `haiku`, `sonnet`, `opus` and `fable`. Each has an on/off switch on
this machine.

```sh
sumo models                  # each model: on or off, its API id, and why
sumo models discover         # ask the API again which ones this credential can use
sumo models disable fable    # keep one out of the chat, router and memory passes (`enable` undoes it)
```

`sumo setup` checks once (`GET /v1/models/<id>` per model) and turns off the ones your credential lacks.
`discover` re-checks but leaves models you turned off by hand off. A failed check changes nothing. A model
that is off is hidden from the router, refused by `/model` and `sumo config`, never used for a retry, and
won't run a job that was routed to it earlier. `sumo doctor` fails if no model is on or a configured one is off.

**Environment variables**

- `SUMO_AGENTS_HOME`: use a directory other than `~/.sumo-agents` (e.g. a second profile).
- `SUMO_AGENTS_CHECK_TIMEOUT_MS`: time limit per project check (default 9 minutes).
