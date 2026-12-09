## How a turn runs

Each session runs in Sumo's own loop: one Anthropic Messages API request per model step, repeated until the
model stops calling tools. The chat's request carries

- **its tools:** a shell and a file editor (Anthropic-defined, so no schema is sent), `delegate`, `job` (to
  [direct the jobs it handed off](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-chats-model-directs-its-jobs)), `ask` (a question
  for you, with two to four options), and the API's web search and fetch, plus any MCP tools, deferred behind tool search (jobs get [their role's tools](https://github.com/sumododda/sumo-agents/wiki/Jobs#jobs-and-delegation));
- **a frozen system prompt** that caches across turns. It comes in two weights: a model in the upper third of the
  [scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard) — or, with no scorecard, of the price
  ladder — is given it without four lines that hold a weaker model's hand (how to read code, when to plan, to stop
  after two failed attempts at one fix, a worker's plan as a checklist). Every line on safety, on what the tools
  refuse, the report and the DONE checklist is in both. The weight goes by the model alone, never the effort, so a
  route's prompt is the same on every request;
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
- A reply that began and then sends nothing at all for 90 seconds, not even the API's keep-alive, is dropped and
  asked for again, counted and said as any retry is, for the chat and for jobs. The wait before a reply's first
  byte is not counted: a long prompt being read sends nothing. Every byte counts as life, the API's keep-alives
  too, and the bound rests on the API sending those while a model thinks or a search runs on its side. Measured
  live on Dec 9 2026, the longest gap was 2.5 s, over a short answer, a reply with 95.7 s of long thinking, a long
  prompt and a web search on the API's side (`node probes/stream-idle.mjs` prints the longest gap a real one leaves).
  A run on Cursor that shows nothing for five minutes while no tool of Sumo's is at work for it — while the agent
  is made and the message sent, too — is ended with a line that says so; a tool that hangs there is not taken for a
  sign of life, and nothing of a run's count is left ticking after it.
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
  time, and, every 30 requests, when the sorting model reads its last twelve calls as going round in circles (one
  request, 20 s at most, never sent again). Its latest checklist note is put back in front of it every ten requests.
- A job is told its limits in its brief — requests, dollars, minutes — and every ten requests a line after the tool
  results says where it stands: `req 20/150 · $0.41/$10.00 · 7/60 min · ctx 48k`.
- A run is warned three requests before its limit (150 requests), so a job that hits it still closes properly.

**What happens when**

| When | What runs | Context cost |
|---|---|---|
| Session starts | The memory block: every rule in force — those that hold everywhere and the session's project's — each whole; then workflows, projects, where you left off in the last 14 days, open jobs, things to confirm, and a warning when memory is failing. Facts are not in it: they are looked up when a question would otherwise be asked. A rule is never cut or left out; where room is short for the rest, whole lines are left out and counted. | The rules, plus ≤ 600 tokens, once |
| You send a message | Kept whole in the journal (up to 64,000 characters), secrets redacted, for 30 days. The first mention of a project adds its card after the cached prefix — the project's rules, whole, then what was read off its files, rescanned first if a file they come from changed or the scan is a week old. | 0, or the project's rules plus ≤ 200 once per project |
| Your message asks for a fix, feature or review | The matching [guide](https://github.com/sumododda/sumo-agents/wiki/Jobs#coding-guides) is added, once per session. | 0, or ~100–400 once per guide |
| A command matches a guard | A destructive one (`git reset --hard`, wiping a tree, dropping a table) is put to you with why it was held, `Run this command?`, and runs in the sandbox on a yes for that one run; with nobody to ask it is refused with the reason. One that would show a secret is refused whoever is there. | 0 |
| A command prints more than 16k characters | A progress bar is shown as it was left, three or more of the same line as one line and a count, and a line over 2,000 characters by its start; then both ends are shown. The whole output is kept, without its secrets, under `~/.sumo-agents/` (`jobs/<id>/output/`, or `logs/output/` for the chat) — up to 8 MB, and past that its start and its end with the gap counted — and the cut names the file and how many lines it has, so the model greps it or reads a range instead of re-running. The same for what an MCP server sends back, a job's baseline and verify, and what your own `!` command printed. A folder holds 40 such files and 64 MB at most, the oldest going first; what is a week old goes from every such folder, a closed job's too, the next time a chat or a job runs. An output kept in a file has its secrets taken out a bounded piece at a time, each piece ending where a line ends, so a long one never holds the chat. | 0 |
| A command runs past 9 minutes, or prints nothing for 2 | It is stopped, and the line that says so names the command to run again with a longer limit (`timeout 1200 npm test`), or the background way with its log. `timeout N` in front gives one command N seconds to run and to stay silent, 1800 at most. | 0 |
| An edit's `old_str` doesn't match exactly | Retried with the file's line endings, then ignoring trailing spaces, then ignoring indentation (replacement re-indented); an `old_str` ending in a newline is found the same way. Still refused unless the match is unique; an ambiguous one names the lines each match starts on. The result says how it matched. An `insert` keeps a CRLF file's line endings and needs `insert_line`; a view past the end of a file says how many lines it has. | 0 |
| The shell's write is blocked by the sandbox | Put to you with the folder it wanted: `y` runs that one command outside the sandbox, `d` opens the folder for the session and runs it again inside, so what follows needs no question (see [Safety](https://github.com/sumododda/sumo-agents/wiki/Safety#the-sandbox)). | 0 |
| A memory the model saved, that is not your whole latest message, is held | Put to you on the screen the moment it is held: `Keep this in memory?`, `y` keeps it as yours, `n` rejects it. | 0 |
| A shell command is gated by a taught workflow (e.g. `--gate 'gh(-axi)? pr create'`) | Held back once per session (unless its steps already came in with your message); the agent gets the workflow's steps, follows them, then runs it. | 0 until it fires |
| The chat ends a turn after editing files, but no declared check ran since | It is told which files and which check, and continued once. Screen: `2 files edited, npm test not run since · the model is asked to run it`. Only edits that landed in the project count, not one refused or not found. `git status` doesn't count as a check; a project with no declared check is cleared by any command. Edits made through the shell aren't seen. | ~50–75 tokens + 1 request |
| The agent asks you something (its `ask` tool, or a turn that ends on a question) | Memory is searched with the question's words. A close match is handed back once and the agent continues; otherwise the question reaches you. | 0 unless memory answers |
| A turn ends | The final answer is kept whole in the journal, beside what you said. No memory pass starts. | 0 |
| A session starts or ends, and a conversation has finished (ended, or silent 30 minutes) | The memory pass runs in the background: it reads each finished conversation once and files what you plainly stated to last — one sentence each, kept with your exact words and the turn they were typed in. A job being created reads the conversation still going on. | 0 |
| A session starts and a week has passed since the last tidy | The pass tidies as well: facts the pass derived that nobody was shown in 60 days are archived, the journal is pruned to its 30 days, topics and search terms are filled in (see [Projects and memory](https://github.com/sumododda/sumo-agents/wiki/Projects-and-memory#memory)). | 0 |
| A chat starts and there is no scorecard to read | One is written in the background, by a sumo of its own, and the chat says so, then once how it ended and what it cost (see [the scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard)). | 0 |
| Every request to a model (retries, failures and compactions included, the sorter's and the memory pass's too; Cursor's at its list rates) | One ledger row: tokens in, cached, written, out, cost, the model that answered, the job or session, and why the cache was written again when it was. `sumo cost` sums them, and `sumo memory status` the memory pass's own. | 0 |

## The models behind it

Sumo runs no model on your Mac. Besides the model a chat or a job runs on, two small pieces of work are calls to a
model of yours, each picked on the settings page (`/config` in a chat, `sumo config` at a terminal) from the models
that are on, and each the cheapest that is on until you pick one:

- **Routing › Sorted by** (`route.model`) sorts every job and every `auto` chat turn for routing: its kind, its
  size, whether it is risky. It is also asked, every 30 requests, whether a job is going round in circles.
- **Memory › Filed by** (`memory.model`) runs the memory pass: filing what you plainly state to last, and the weekly
  tidy. `off` turns the pass off.

Every answer is held to a JSON schema, then checked by code: a route against the models that are on (or, with a
[scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard) saved, only the job's sorting, from
which code picks the route), a memory against what you actually typed. So only a model known to hold an answer to a
schema is offered. One of Cursor's is shown and cannot be picked; a Claude model not known to is shown `(no schema)`
and passed over.

These calls cost money, a fraction of a cent each, and `sumo cost` shows them under their own names: `router`,
`circling check`, `memory pass`. `sumo doctor` and `sumo memory status` say which model each runs on (`memory.model
runs on …, the cheapest that is on`).

**A sorter that is down stops nothing.** Sorting is an API call, so it can be overloaded, rate-limited, slow, or
have no model on to ask. It is asked once and waited on for fifteen seconds at most; then the work is routed all the
same — taken as routine, in a few files — with a reason that says it was not sorted and why. A job routed so is
marked risky, so that it is reviewed. A chat on auto that already has a route stays on it (`kept: not sorted`). Only
an answer the schema does not allow still refuses.

**When the memory pass fails.** Three failed passes in a row pause filing, and the session's block says so. A tidy
that fails is not tried again by itself for six hours. With `memory.model` off, or no model on, nothing is filed by
itself: what you said stays in the journal for 30 days, and `sumo search --turns` finds it.

## Costs

| Item | Cost |
|---|---|
| Memory pass | A fraction of a cent a call, in the background, on the model **Memory › Filed by** names |
| Router | A fraction of a cent a job or an `auto` turn, on the model **Routing › Sorted by** names |
| Scorecard | Up to $5 a writing; one is written in the background when there is none to read, unless **Routing › Scorecard** is off |
| API models | Per token, by model; the price list is in [Install](https://github.com/sumododda/sumo-agents/wiki/Install#configuration) |
| Web search | $0.01 + tokens; a page fetch is tokens only |
| Always-loaded prompt (`AGENTS.md`) | ≤ 650 tokens. A job's `prompts/agent.md` ≤ 250, each guide ≤ 550, `sumo help` ≤ 25 lines. A test holds every limit. |

**Where the money went.** `sumo cost [--days N] [--project S] [--json]` reads the ledger: the total, then each kind and
model (the chat, each job role, the router, the circling check, and the memory pass's filing and tidying), each split into uncached input, cache reads, cache writes and output (and searches). A project's share is
its jobs, the sorting of its jobs and turns, and the chat sessions its card came up in. Then the cache rewrites: requests that read under 10k from the
cache and wrote most of their context again, under five minutes after the request before, and what that cost.
Then why: every request that wrote its context again is given its cause when it happens, whatever the gap: the
model changed, the context was compacted or cleared, the system prompt or tools changed, over five minutes had
passed (a 1-hour cache would have kept it), or nothing seen explains it.
