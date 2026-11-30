## How a turn runs

Each session runs in Sumo's own loop: one Anthropic Messages API request per model step, repeated until the
model stops calling tools. The chat's request carries

- **its tools:** a shell and a file editor (Anthropic-defined, so no schema is sent), `delegate`, `ask` (a question
  for you, with two to four options), and the API's web search and fetch, plus any MCP tools, deferred behind tool search (jobs get [their role's tools](https://github.com/sumododda/sumo-agents/wiki/Jobs#jobs-and-delegation));
- **a frozen system prompt** that caches across turns;
- **server-side clearing** of old tool results past 100k tokens, at least 40k at a time, keeping the last five and
  every answer to `ask`. Each clear writes the cache again, so clears are rare and big; the ledger notes each one.
  Within a running conversation, history is append-only; the exceptions are job compaction and `/resume`;
- **fallbacks** on Opus, Sonnet and Fable (`fallbacks: "default"`): a reply the model declines is run again
  server-side on another model, and the ledger prices the model that answered. Haiku has none;
- **its effort** as `output_config.effort`. A new effort on the same model, set with `/model`, is said in the
  conversation instead (a system message carrying only the effort), so the cached history isn't written again; a
  new model writes it again either way. A Claude Code token takes both, as an API key does.

On [Cursor's models](https://github.com/sumododda/sumo-agents/wiki/Jobs#cursors-models) the loop is Cursor's, through
the Cursor SDK: Sumo's prompt and today's date go in the first message, and each call to the shell, the editor, a
job tool or an MCP tool comes back to Sumo, through the same gate and sandbox. Each call and what came back joins
the conversation as a call on Claude would, so a turn back on Claude reads what was done. The brakes below hold
there too.

**Reliability**

- Overloads, rate limits, 5xx errors, timeouts and dropped connections or streams are retried up to six times,
  backing off from ~1s to ~30s with jitter (or the API's `retry-after`, when it is a minute or less). The working
  line counts down to each retry, and each is logged. Requests the API rejects as invalid are not retried.
- How a reply ended is read before what it says. A turn the API pauses on its own continues. A refusal is not
  kept, and the stop names its category when the API gives one. A reply cut off at the output limit, or a
  conversation past the model's context window, stops the turn and says so.
- A job the API calls too long (`prompt is too long`) is summarized once and goes on; refused again, it ends.
- A reply cut off at the output limit inside a tool call is told so and makes the call again, smaller, once; a second
  cut ends the run.
- A job's run ends when the job does: after `finish`, or an `ask` that stops it, nothing more is sent. A run a brake
  stopped with the job still open is given three requests to close it `FAILED` with a report. A worker's baseline is
  taken by Sumo before its first request, not by a turn of its own.
- The same call with the same result three times in a row is flagged to the model; five times stops the turn. So
  is a round of two to four calls repeated with the same answers. A wait is not a repeat: a command that sleeps and
  looks again at a build's log, or any look while something of the conversation's own runs in the background, is told
  to wait longer in one go and stopped only much later. Three MCP calls you turn down with a plain no
  end the conversation.
- A job is also told when it has changed one file more than ten times, when the same error comes back a fourth
  time, and, every 30 requests, when the local model reads its last twelve calls as going round in circles (free,
  20 s at most). Its latest checklist note is put back in front of it every ten requests.
- A run is warned three requests before its limit (150 requests), so a job that hits it still closes properly.

**What happens when**

| When | What runs | Context cost |
|---|---|---|
| Session starts | The memory block: global preferences, workflows, projects, where you left off in the last 14 days, open jobs, things to confirm, and a warning when memory is failing or Claude Code is not being heard. Where room is short, what has gone unused longest is left out first; a search still finds it. | ≤ 800 tokens, once |
| You send a message | Kept whole in the journal (up to 64,000 characters), secrets redacted; if it cannot be written it waits in a spool and is replayed by the next event. The first mention of a project adds its card after the cached prefix, its facts rescanned first if a file they come from changed or the scan is a week old. | 0, or ≤ 200 once per project |
| Your message asks for a fix, feature or review | The matching [guide](https://github.com/sumododda/sumo-agents/wiki/Jobs#coding-guides) is added, once per session. | 0, or ~100–400 once per guide |
| A command matches a guard | A destructive one (`git reset --hard`, wiping a tree, dropping a table) is put to you with why it was held, `Run this command?`, and runs in the sandbox on a yes for that one run; with nobody to ask it is refused with the reason. One that would show a secret is refused whoever is there. | 0 |
| A command prints more than 16k characters | A progress bar is shown as it was left, three or more of the same line as one line and a count, and a line over 2,000 characters by its start; then both ends are shown. The first and last 64K characters (redacted) are saved under `~/.sumo-agents/` (`jobs/<id>/output/`, or `logs/output/` for the chat), and the cut names the file so the model can read a range instead of re-running. Files older than a week are deleted on the next save. | 0 |
| An edit's `old_str` doesn't match exactly | Retried with the file's line endings, then ignoring trailing spaces, then ignoring indentation (replacement re-indented); an `old_str` ending in a newline is found the same way. Still refused unless the match is unique; an ambiguous one names the lines each match starts on. The result says how it matched. An `insert` keeps a CRLF file's line endings and needs `insert_line`; a view past the end of a file says how many lines it has. | 0 |
| The shell's write is blocked by the sandbox | Put to you with the folder it wanted: `y` runs that one command outside the sandbox, `d` opens the folder for the session and runs it again inside, so what follows needs no question (see [Safety](https://github.com/sumododda/sumo-agents/wiki/Safety#the-sandbox)). | 0 |
| A memory the model saved, that is not your whole latest message, is held | Put to you on the screen the moment it is held: `Keep this in memory?`, `y` keeps it as yours, `n` rejects it. | 0 |
| A shell command is gated by a taught workflow (e.g. `--gate 'gh(-axi)? pr create'`) | Held back once per session (unless its steps already came in with your message); the agent gets the workflow's steps, follows them, then runs it. | 0 until it fires |
| The chat ends a turn after editing files, but no declared check ran since | It is told which files and which check, and continued once. Screen: `2 files edited, npm test not run since · the model is asked to run it`. Only edits that landed in the project count, not one refused or not found. `git status` doesn't count as a check; a project with no declared check is cleared by any command. Edits made through the shell aren't seen. | ~50–75 tokens + 1 request |
| The agent asks you something (its `ask` tool, or a turn that ends on a question) | Memory is searched with the question's words. A close match is handed back once and the agent continues; otherwise the question reaches you. | 0 unless memory answers |
| A turn ends | The final answer is kept whole in the journal, beside what you said. No memory pass starts. | 0 |
| A session starts or ends, and a conversation has finished (ended, or silent 30 minutes) | The memory pass runs in the background: it reads each finished conversation once and files what you stated, in your words. A job being created reads the conversation still going on. | 0 |
| A session starts and a week has passed since the last tidy | The pass tidies as well: search terms filled in, rules checked for being said twice, pairs judged and raised for you (see [Projects and memory](https://github.com/sumododda/sumo-agents/wiki/Projects-and-memory#memory)). | 0 |
| Every request to a hosted model (retries, failures and compactions included; Cursor's at its list rates) | One ledger row: tokens in, cached, written, out, cost, the model that answered, the job or session, and why the cache was written again when it was. `sumo cost` sums them, and `sumo memory status` the memory pass's own. | 0 |

## The local model

One local model handles the bookkeeping: sorting every job and every `auto` chat turn for routing, the memory pass (filing
and tidying), and looking every 30 requests at whether a job is going round in circles. It is **Qwen3-4B at Q4_K_M**
(2.5 GB), served by llama.cpp's `llama-server`.

- **Router calls** use no thinking and answer in about a second.
- **Memory pass calls** use thinking capped at 1,024 tokens; a filing call takes 8–15 s.
- Every answer is held to a JSON schema by the server's grammar, then checked by code: a route against the
  models that are on (or, with a [scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard)
  saved, only the job's sorting, from which code picks the route), a memory against what you actually typed.

**The server** starts on first use and stays running, detached, over `~/.sumo-agents/models/` with a 32k context.
It sleeps after 10 idle minutes (< 0.5 GB resident), wakes in under a second, takes up to ~15 s on first load,
and uses ~7 GB while answering. When the memory pass is on the local model,
`sumo memory status` shows the server's pid, port and the model's load state. `sumo setup` stops it
so a new model file or binary takes effect. Logs go to `~/.sumo-agents/logs/llama-server.log`.

On the settings page (`/config` in a chat, `sumo config` at a terminal), **Memory › Local model** takes another GGUF
file's address and downloads it before the setting changes: the model in use keeps working meanwhile, a failed
download changes nothing, and `sumo config` waits for it on Esc and says how it went. **Memory › Filed by** runs the
memory pass on an API model that is on, or turns it `off`.

**Fallback.** If a local call fails (server down, input past 32k, answer cut off or unreadable) and a credential
is set, the filing call is retried once on the cheapest API model that is on (Haiku unless you turned it off) — at
most twice in a pass a session started by itself. `sumo memory status` and the session's block say the fallback was
used, until a pass reads a conversation on the local model again; the status also totals the pass's runs, filing
and tidying. Three failed passes in a row pause filing. The tidy never falls back: one the local model could not
answer is owed still. With no model at all, the journal and `sumo search` keep working.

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

**Caveats:** probe bundles are ~750 tokens, while real filing bundles are 4,800 (median) to 9,400 (p90) tokens
and include assistant replies and related memories, so real accuracy may be lower. Every number is a single run
on a set written by the author; the local models ran at temperature 0, Haiku at the API default.

## Costs

| Item | Cost |
|---|---|
| Memory pass | $0, 8–15 s a filing call in the background, no credential. (Before the switch to the local model, 224 Haiku filing calls cost $1.86 and 18 tidying calls $0.17.) |
| Router | $0, ~1 s per job once loaded |
| Local server | ~7 GB RAM while answering, < 0.5 GB asleep |
| API models | Per token, by model; the price list is in [Install](https://github.com/sumododda/sumo-agents/wiki/Install#configuration) |
| Web search | $0.01 + tokens; a page fetch is tokens only |
| Always-loaded prompt (`AGENTS.md`) | ≤ 650 tokens. A job's `prompts/agent.md` ≤ 250, each guide ≤ 550, `sumo help` ≤ 25 lines. A test holds every limit. |

**Where the money went.** `sumo cost [--days N] [--project S] [--json]` reads the ledger: the total, then each kind and
model (the chat, each job role, the router, and the memory pass's filing and tidying), each split into uncached input, cache reads, cache writes and output (and searches). A project's share is
its jobs and the chat sessions its card came up in. Then the cache rewrites: requests that read under 10k from the
cache and wrote most of their context again, under five minutes after the request before, and what that cost.
Then why: every request that wrote its context again is given its cause when it happens, whatever the gap: the
model changed, the context was compacted or cleared, the system prompt or tools changed, over five minutes had
passed (a 1-hour cache would have kept it), or nothing seen explains it.
