## How a turn runs

Each session runs in Sumo's own loop: one Anthropic Messages API request per model step, repeated until the
model stops calling tools. The chat's request carries

- **its tools:** a shell and a file editor (Anthropic-defined, so no schema is sent), `delegate`, and the API's
  web search and fetch, plus any MCP tools, deferred behind tool search (jobs get [their role's tools](https://github.com/sumododda/sumo-agents/wiki/Jobs#jobs-and-delegation));
- **a frozen system prompt** that caches across turns;
- **server-side clearing** of old tool results past 60k tokens. Within a running conversation, history is
  append-only; the exceptions are job compaction and `/resume`.

**Reliability**

- Overloads, rate limits, 5xx errors, timeouts and dropped connections or streams are retried up to six times,
  backing off from ~1s to ~30s with jitter (or the API's `retry-after`, when it is under a minute). Each retry
  is shown on screen and logged. Requests the API rejects as invalid are not retried.
- A turn the API pauses on its own continues.
- The same call with the same result three times in a row is flagged to the model; five times stops the turn.
- The second-to-last request of a run carries a warning, so a job that hits the limit (150) still closes properly.

**What happens when**

| When | What runs | Context cost |
|---|---|---|
| Session starts | The memory block: global preferences, workflows, projects, where you left off, open jobs, things to confirm. Overflow is reachable by search. | ≤ 800 tokens (`prime.budget`), once |
| You send a message | Stored (up to 4,000 characters), secrets redacted. The first mention of a project adds its card after the cached prefix. | 0, or ≤ 200 once per project |
| Your message asks for a fix, feature or review | The matching [guide](https://github.com/sumododda/sumo-agents/wiki/Jobs#coding-guides) is added, once per session. | 0, or ~100–380 once per guide |
| A command matches a guard | Refused before it runs, with the reason. | 0 |
| A command prints more than 16k characters | Both ends are shown. The first and last 64K characters (redacted) are saved under `~/.sumo-agents/` (`jobs/<id>/output/`, or `logs/output/` for the chat), and the cut names the file so the model can read a range instead of re-running. Files older than a week are deleted on the next save. | 0 |
| An edit's `old_str` doesn't match exactly | Retried with the file's line endings, then ignoring trailing spaces, then ignoring indentation (replacement re-indented). Still refused unless the match is unique. The result says how it matched. | 0 |
| A shell command is gated by a taught workflow (e.g. `--gate 'gh(-axi)? pr create'`) | Held back once per session (unless its steps already came in with your message); the agent gets the workflow's steps, follows them, then runs it. | 0 until it fires |
| The chat ends a turn after editing files, but no declared check ran since | It is told which files and which check, and continued once. Screen: `held: 2 files edited, npm test not run`. `git status` doesn't count; a project with no declared check is cleared by any command. Edits made through the shell aren't seen; `guides.auto off` turns this off. | ~50–75 tokens + 1 request |
| The agent ends a turn on a question | Memory is searched with the question's words. A close match is handed back once and the agent continues; otherwise the question reaches you. | 0 unless memory answers |
| A turn ends | The scribe runs if a pending message reads like a standing rule, three turns are waiting, or it last ran 5+ minutes ago (or never). Session start and end also sweep pending turns. | 0 |
| A session starts and three finished sessions are waiting | The dream pass starts in the background. | 0 |
| Every API request (retries, failures and compactions included) | One ledger row: tokens in, cached, written, out, cost, the model that answered, and the job or session. `sumo scribe stats` sums them by kind. | 0 |

## The local model

One local model handles the bookkeeping: routing every job and every `auto` chat turn, and writing memory
(scribe and dream). It is **Qwen3-4B at Q4_K_M** (2.5 GB), served by llama.cpp's `llama-server`.

- **Router calls** use no thinking and answer in about a second.
- **Memory passes** use thinking capped at 1,024 tokens and take 8–15 s.
- Every answer is held to a JSON schema by the server's grammar, then checked by code: a route against the
  models that are on, a memory against what you actually typed.

**The server** starts on first use and stays running, detached, over `~/.sumo-agents/models/` with a 32k context.
It sleeps after 10 idle minutes (< 0.5 GB resident), wakes in under a second, takes up to ~15 s on first load,
and uses ~7 GB while answering. When the scribe is on the local model,
`sumo scribe status` shows the server's pid, port and the model's load state. `sumo setup` stops it
so a new model file or binary takes effect. Logs go to `~/.sumo-agents/logs/llama-server.log`.

```sh
sumo config model.repo <org>/<repo>   # another GGUF repository
sumo config model.file <name>.gguf    # file within it, then run: sumo setup
sumo config scribe.model haiku        # write memory with an API model that is on (or `off`); same for dream.model
```

**Fallback.** If a local call fails (server down, input past 32k, answer cut off or unreadable) and a credential
is set, the pass retries once on the cheapest API model that is on (Haiku unless you turned it off). Both calls
are logged, the failed one noting the retry, in `~/.sumo-agents/logs/scribe.log`; `sumo scribe stats` totals
runs per kind.

### How it was chosen

Measured on an M5 Pro (48 GB) on 2026-10-04 with the repo's scope probe: 30 labelled turns over six
conversations, 16 worth remembering and 14 throwaway. It checks whether the writer keeps the right things,
scopes each to the right project, quotes what was typed as proof, and files no noise.

| Writer | Remembered | Right scope | Quoted | Noise filed | Per call | Resident |
|---|---|---|---|---|---|---|
| **Qwen3-4B, thinking capped at 1,024 (default)** | 16/16 | 16/16 | 16/16 | 0 | 8–15 s | ~7 GB awake |
| Haiku 4.5, via API | 16/16 | 16/16 | 16/16 | 0 | 8–22 s, $0.088 for six | — |
| Qwen3.5-4B, thinking capped | 16/16 | 15/16 | 16/16 | 0 | 8–13 s | 3.7 GB |
| Qwen3.5-9B, thinking capped | 15/16 | 14/15 | 15/15 | 0 | 26–29 s | 6.4 GB |
| Qwen3.5-9B, thinking uncapped | hit the token limit on every call | | | | 137 s | |
| Qwen3-4B, no thinking | 14/16 | 12/14 | 14/14 | 4 | 1–5 s | |
| Qwen3.5-4B, no thinking | 14/16 | 11/14 | 14/14 | 2 | 1–4 s | |
| Qwen3.5-9B, no thinking | 14/16 | 10/14 | 14/14 | 0 | 2–7 s | |
| Gemma 4 E4B, no thinking | 14/16 | 13/14 | 14/14 | 0 | 2–5 s | 5.3 GB |

- **Thinking closes the gap to Haiku; the cap makes it safe.** Uncapped, the 9B thought until the token limit
  every time, and the 4B did once on a trivial prompt.
- **Qwen3-4B also routes best.** On the router's grading set at the time (12 tasks, three histories) it got
  11/12 on each; Qwen3.5-4B got 9, 9 and 11.
- **Bigger models don't fit.** Qwen3.6-35B-A3B and Nemotron 3 Nano 30B are 22–25 GB, too much to keep
  resident on a working laptop.

**Caveats:** probe bundles are ~750 tokens, while real scribe bundles are 4,800 (median) to 9,400 (p90) tokens
and include assistant replies and related memories, so real accuracy may be lower. Every number is a single run
on a set written by the author; the local models ran at temperature 0, Haiku at the API default.

## Costs

| Item | Cost |
|---|---|
| Scribe or dream pass | $0, 8–15 s in the background, no credential. (Before the switch, 224 Haiku scribe calls cost $1.86 and 18 dream calls $0.17.) |
| Router | $0, ~1 s per job once loaded |
| Local server | ~7 GB RAM while answering, < 0.5 GB asleep |
| Web search | $0.01 + tokens; a page fetch is tokens only |
| Always-loaded prompt (`AGENTS.md`) | ~650 tokens, held there by a test |
