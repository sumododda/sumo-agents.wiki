## Jobs and delegation

The chat does small things itself. For big, parallel or reading-heavy work it calls its `delegate` tool: a
written brief becomes a **job**, routed to a model by the [router](https://github.com/sumododda/sumo-agents/wiki/Jobs#routing-which-model-a-job-gets).

| Role | Tools | For |
|---|---|---|
| `scout` | shell, web search and fetch, job tools | finding, tracing, auditing, summarizing |
| `worker` | shell, editor, `baseline` / `verify`, job tools | building and fixing |
| `reviewer` | shell, job tools | judging a change it didn't write |

Job tools are `note`, `ask`, `search_memory` and `finish`. A job gets its brief, a short system prompt carrying
the Coding rules from `AGENTS.md`, and the tools for its role. The brief carries every rule of yours that holds
everywhere, whole, and the project card with the project's rules. A job has nobody to ask, so code looks memory up
on its behalf: the brief also carries the project's facts that its task's own words call up — a line each, in a
small budget — and says how many more `search_memory` finds. `search_memory` answers with facts, a line each.
Every role also gets the MCP tools, and with `jobs.advisor on` an `advisor` that asks the next model up. The
brief says where the project stands (branch, uncommitted files, toolchain) and which model and effort the job runs
on, so a job asked which model it is answers truly; a scout's also points at what earlier scouts answered to much the
same question.

**Naming the model.** "Have haiku list the yaml files" makes a job on Haiku: the `delegate` tool takes a `model` and an
`effort` when you named one, the job runs on exactly that route, and nothing re-routes it (no policy). The router is still asked one thing, whether
the work is risky, so risky work is reviewed whatever it ran on; if the router cannot answer, the work counts as risky. Left
out, the router picks. `auto` is not a model a job can run on.

**In the chat, jobs run in the background.** The `delegate` call returns at once and you keep working.
Several `delegate` calls in one reply run in parallel, four jobs at most at once.

- Each running job has a row under the box, saying [what it is waiting on and since when](#what-a-job-is-doing-now),
  then its meter: `⏺ j43 scout — Map the parser · 2m 10s · model: request 12 (48s) · req 12/150 · $0.41/$10.00 · 7/60 min · ctx 48k`.
  Above them is a row for the chat itself (`⏺ main · working`). Under the `Delegate(…)` call that started it,
  a job is told in place: who took it, on what route, and where to follow it (`sumo job watch <id>`, or its
  Herdr tab).
- Inside Herdr, each job also gets a tab of its own, named after it, where `sumo job watch` shows its work and
  tells Herdr it is working. The tab closes when the job's run ends, however it ended: done, failed, stopped, or
  the chat closed. If the chat crashes, the tab closes itself a few seconds later. A tab whose watcher never
  started is closed and the chat says so; one whose watcher ends before its run does (a job this home does not know,
  one nobody started) is closed too, and a close Herdr did not take is asked again. What the tab showed stays in the job's record (Enter on the job, or
  `sumo job watch <id>`).
- **Down** steps onto a job, **Enter** opens its live record (each call, the top of its output, what it
  said). Then `@ message` talks to it, Ctrl-O shows the full record, and Esc closes it.
- `@ …` messages the one running job; `@j<id> …` a specific one. The job reads it with its next request.
- When a job reports, it is drawn as `Report(j43 …)`: how it ended (✓ done, ✗ failed, ■ stopped by you), its
  time, turns, calls, cost and route, then the top of what it said. The chat model picks the work back up on
  its own: every report is put to it when it comes, however many came before. The report is marked
  as an automated event, never as your words, and a long one is cut to about 1,500 tokens for the model
  (the rest is `sumo job show <id>`).
- Esc stops the chat's turn, not the jobs. `/stop` (or `/stop j43`) stops a job, and says what was queued behind it.
- A job's question (an MCP tool not allowed yet, a command the sandbox blocked, a change to a file outside
  the project or a guarded one) is put to you on the same screen, tagged with its id, with that kind's keys
  (see [Safety](https://github.com/sumododda/sumo-agents/wiki/Safety)). Esc refuses just that call; the job
  goes on. Questions from several jobs queue. A job's own `ask` stops it as needing input, and its question
  reaches the chat's model whole: the model [answers it or asks you](#the-chats-model-directs-its-jobs). From a
  terminal, answer with `sumo job answer` and run it again.
- `/new` and `/resume <id>` are refused while a job is running: wait for its report, or `/stop` it. Leaving
  the chat stops running jobs; they can be resumed later. Queued jobs are left open, to be picked up again.

### The chat's model directs its jobs

Beside `delegate`, the chat's model has a `job` tool for the jobs it handed off:

| Action | What it does |
|---|---|
| `status` | Where every open job stands: at work (on a request, a command, a check, or waiting on you), stalled, waiting on a question, queued, stopped — with since when, and its meter. |
| `stop` | Ends a job at work in the background where it is. It can be picked up again from its notes. One still queued is closed as not started. |
| `tell` | A line a job reads with its next request, marked as the model's word, never yours. Not for a job still queued, or one waiting on a question. |
| `answer` | Answers a job's waiting question and resumes it. |
| `accept` | Closes as DONE a worker whose DONE could not be verified, in [two cases only](#verifying-a-workers-done). |
| `abandon` | Closes for good an open job that is not at work, as `sumo job abandon` does: its notes and report are kept, and what was queued behind it is closed as not started. |

- **A job's question is answered, not left waiting.** The model answers itself only when memory or the code
  settles it, and says what it looked at. What is yours to decide it puts to you first with `ask`, and passes your
  answer on, recorded as yours. An answer marked as yours is refused when you have said nothing since the question
  was shown in this chat; a question from an earlier session is shown first, and nothing you said before that
  counts. Neither answer is ever kept as a turn you typed.
- **An answered question is not asked twice.** A job run again on an answer reads its brief from the top, a task
  that says "ask first" included. So where the brief ends it is told that its question was answered, by whom —
  you, or the chat's model from memory and the code — and to go on from there. A job that asks the very same
  question again after its answer is not answered a second time by the model: that question comes to you, said as
  one that came back, and `sumo job show` and the job tool's `status` say "the same one again, after its answer".
- **A report is never left unread.** After three turns in a row started by reports, not by you, what stops is new
  work, and a second go at old work: a new `delegate` is refused, a retry too, and so is running or answering
  again, on the model's own word, a job already run or answered since you last spoke — each with a line telling the
  model to say where things stand and wait for you. A job not touched since you spoke can be continued or answered
  once; what was queued before may still start; status, stop, tell and passing your own answer on always work. A
  turn started only by a [stall](#what-a-job-is-doing-now) does not count toward the three. Four jobs at work at
  once stays the limit.
- **A failed job is tried again with `delegate`.** Given only the `job` of one that has closed, `delegate` retries
  it as `sumo job retry` does. A retry keeps what the first attempt was given: the jobs it waited for have closed,
  so it starts at once with their reports in its brief, and what the attempt read from the web or an MCP server
  marks the retry as having read it too. No message tells the model to run a command its shell refuses.
- **A project with no check says so when work is handed to it,** in the delegate call's answer, so the brief can
  name one under `## Check`.

### A job can wait for another

`delegate` takes `after`: job numbers, or the short `key` an earlier call gave, in the same reply or before.

- The job is made at once and listed as `queued after j12`. Code starts it when every job it names has closed DONE,
  with their reports in its brief. Where it begins — a worker's starting tree, the change a reviewer judges — is
  taken then, after their work.
- If one of them fails, is abandoned or is stopped, the job is closed as not started, saying which, and the model
  decides what to do.
- Two workers in one project can run one after the other this way, in the project itself.
- A job waits for four others at most. Twelve may be queued in a chat; they do not count toward the four at work.
  `after` does not go with several attempts.
- A chat that closes leaves its queued jobs open. `sumo job list` and `show` say what a job waits for (`after: j12
  (running)`), `sumo job run` starts a queued job only once the jobs it waits for have closed DONE, and `sumo job
  abandon` closes what was queued behind a job too. A job closed DONE from a terminal starts what waited for it the
  next time the chat looks, and a start cut off part-way is made again, never left open with no brief.
- The reports a job carries are quoted line by line, as data. A job that waited for one that read the web or an MCP
  server is held as having read it too: what it says it learned waits for you.

### What a job is doing now

A job at work always says what it is waiting on, and since when. Its row in the chat, `sumo job list`, `show` and
`watch`, and the status the chat's model reads say one of:

| State | Meaning |
|---|---|
| `model: request 12 (48s)` | Waiting on the model's reply — or on the wait before a try again. |
| `bash: npm test (3m12s, printed 4s ago)` | Running a command, and when it last printed. |
| `checks: make check (3m12s)` | Running one of the project's checks. |
| `waiting on you: …` | An approval is on your screen. |
| `queued after j12` | Waiting for another job to close DONE. |
| `waiting on a question` | Stopped on its own `ask`. |
| `stalled 12m05s — …` | No sign of life for ten minutes, with what it was doing. |

Beside it stands the job's meter: `req 12/150 · $0.41/$10.00 · 7/60 min · ctx 48k` — requests, dollars and minutes
against its limits, and its context. A row keeps to the window: narrower, what is least needed is left off whole,
and at 40 columns a stall is still said (`j43 scout · stalled 12m05s`). A job run with `sumo job run` writes the
record `sumo job watch` follows, so a watcher in another terminal sees it too; while the job prints nothing, the
watcher says every minute what it waits on and its meter.

**A stalled job is seen, and the model is told.** A job with no sign of life for ten minutes — no byte of a reply,
no call begun or ended, nothing printed by a running command, no check begun — is marked `stalled` on its row and
in every status, and written to the ledger. It is put once to the chat's model as an automated event that says what
the job was doing and since when, and what it can do: stop it, tell it something, or leave it. A command that keeps
printing, a nine-minute check, a question waiting on you and a command inside the limit it asked for with `timeout
N` are not stalls, and time your Mac spent asleep is not counted. The mark goes when the job shows life again; a
second stall is said again.

In a piped chat, a `delegate` call blocks and returns the report. `sumo job run` runs one job in the foreground.

**Jobs persist.** Briefs, notes, answers, reports and check results live in `~/.sumo-agents/jobs/<id>/`. Resume
one with `delegate` and its id, or `sumo job run <id>`.

**Two workers never share a working tree.** In a git project with a commit, a second worker gets a git
worktree of its own in its job folder, with the project's installed dependencies (`node_modules`, `.venv`)
linked in read-only. Done, its change is brought back to the project, but not while another worker is at
work there: then it is kept as a patch, with the command that applies it. A link in the project is copied into the
worktree as the link it is.

- **Where the change lands is judged path by path.** Before anything is applied, every path of the change is looked
  at in the real project: through a link, onto a link, into a git directory or out of the project, none of it is
  applied, the tree and the patch are kept, and the note says which path and which link. A refusal by git never
  leads to a looser apply.
- **Guarded files in the change are asked about.** A `.envrc`, `.npmrc`, `.mcp.json`, an editor's or an agent's
  settings folder, at any depth, is not landed unasked: in the chat you are asked once, with the files named (`y`
  applies the whole change, `n` keeps the tree and the patch); from a terminal the tree and the patch are kept and
  the command that applies them is said. The verdict flags them too.
- **A job starts though a file was saved with nothing changed in it:** an editor that saves on focus, or a `touch`,
  no longer stops the worktree being made.

 Done or failed, a branch made in the tree is never deleted: the branches new since the tree was made are named to you, with the command that removes them
(a branch that was there before is never touched). Failed, the tree goes and its change
is kept in the job folder: `changes.diff` to read, and `change.patch` whole, binary files included, for
`git apply`. If either can't be written, the tree stays. A linked dependency that loads the project's own source
(a workspace package, an editable Python install) would test the project's code, not the worker's: baseline and
verify name it and judge nothing until it is installed in the worktree; a link that leads nowhere, or an editable
install pointing outside the project, is not one. Outside git, the chat runs one worker per project at a time and
`sumo job new` warns when another is running there.

**Several attempts.** `--attempts 2|3` (the `attempts` field of `delegate`) runs a worker task two or three
times on one route, each in a worktree of its own (git projects only). Once all have closed, the attempt
verified DONE is brought back; of several, Sonnet picks the one that does all the task asks with the least
that wasn't asked (the smallest change if no pick comes back). It costs that many runs.

**Limits.** A job's run stops at `jobs.budget` dollars ($10) or `jobs.minutes` minutes (60); `0` means none.
The time limit cuts off a request still in flight, and no tool starts after it.
At 80% it is told once to close with `finish`. A run has 150 requests at most and is told three before the end.
The job is shown its meter from the start: its brief says its limits — requests, dollars, minutes — and every ten
requests a line after the tool results says where it stands (`req 20/150 · $0.41/$10.00 · 7/60 min · ctx 48k`).
A command of its shell gets nine minutes, two of them silent; `timeout N` in front asks for longer, 1800 seconds at
most, and the line that says a command was stopped names the one to run again. An output too long to show is kept
whole in the job's folder, and the cut names the file.

**A run ends when its job does.** Once a job has closed itself with `finish`, or stopped on a question with `ask`,
nothing more is sent: a request more bought only a goodbye, and after `ask` the model had gone on working while you
were being asked. A run a brake stopped (a repeated call, an output cut off twice) with the job still open is given
three requests to close it, told why, and closes `FAILED` with a report, instead of standing `running` until someone
closes it by hand; one that does not close in them is left open, and says so. Waiting on a build is not a loop: a
command that sleeps and looks again at a log is told to wait longer in one go, and stopped only much later. A reply
cut off at the output limit inside a tool call is told so and makes the call again, smaller, once; a second cut ends
the run. A reviewer's findings are counted however it marked them (bullets, bold numbers, `1)`), and findings no line
of which is marked are sent back.

**Nothing runs after a job closes.** A call that follows `finish` or `ask` in the same reply is answered "not run":
no edit lands after the checks have passed, and no file is made on a guess while you are being asked.

**Job tools run as separate `sumo` processes**, so a worker's checks never stall the chat or other jobs. A job
that stops without calling `finish` is told once to close itself. A worker's checks run in the
[sandbox](https://github.com/sumododda/sumo-agents/wiki/Safety#the-sandbox) its shell is in. The Anthropic credential never enters a
shell: `sumo job run` and `sumo job new` typed into the chat's shell are refused with a pointer to `delegate`.

```sh
sumo job new --project S --title T [--agent scout|worker|reviewer]   # brief on stdin
             [--guide fix|feature|review|none] [--reviews <id>] [--tests-may-change] [--attempts 2|3]
sumo job run <id>          # run it, then what follows unasked (a retry, a review); append & to background it
sumo job list [--all] [--json] · show <id> · watch <id> · brief <id> · changes <id>
sumo job tell <id> · answer <id>    # text on stdin
sumo job abandon <id>
sumo job retry <id>        # failed, or reviewed with 3+ Important: same task, previous notes, report and review findings attached, routed afresh
sumo job stats [--project S] [--json]
```

Text on stdin is read to its end, in pieces, so a long brief piped to `sumo job new` is never lost; `--from-file
<path>` gives the text from a file wherever it is read from stdin.

## Routing: which model a job gets

The chat model never decides this. When a job is created or retried, a sorting model reads the role, title, task
and the project's stack, and sorts the job: its kind (mechanical, routine, hard, novel), how much code it touches,
whether it is risky, and a one-sentence reason. Each word is told to it as a test:

- **Kind** is the reasoning the work asks for, never how much the product matters, and most jobs are routine.
  Mechanical work has no decisions in it. Routine work has a brief that says what to build or fix and a known way
  to do it — a feature, a screen, a fix whose cause is known, a list of review findings — however many files. Hard
  work is where the way must be found: design, a bug whose cause is unknown, a review of risky code. Novel is rare.
  A review is the kind of the change it judges.
- **Surface** is what the job itself changes, never the size of the repository: one spot, a few files, or many
  interacting parts that must agree.
- **Risky** is work where a mistake would be costly and hard to notice or undo, because the job itself changes or
  judges authentication or access control, how credentials or secrets are handled, how real money is moved or
  recorded, a migration or deletion of stored data, or concurrent writers of shared data. Work that is only near
  such code — a screen, a read-only view, a page's state, a call to an API already signed in to, documents — is not.

With a scorecard the sorter only sorts: it gives the kind and the surface the work has without its risk, and code
alone adds [what risky calls for](#the-scorecard), once. Code then
picks the route from the [scorecard](#the-scorecard): the cheapest model and effort, Claude's or Cursor's, that
scores high enough for the job, among the models that are on, from `jobs.floor` up. The sorter is the model
**Routing › Sorted by** names on the settings page (`route.model`): one of Claude's models that is on, the cheapest
of them until you pick. Each sorting is a paid call, a fraction of a cent, shown by `sumo cost` as `router`.

```
created j8 [worker·shop-api·not started] Cart total wrong with a coupon
route: opus/medium — router: a bug whose cause is unknown; scorecard: hard, a few files needs 0.61, what opus/low scores a step smaller; opus/medium scores 0.76 at $2.91 a task on the benchmarks, the cheapest of 3 that do
run it: sumo job run j8   (append & to carry on without waiting for it) — inside the chat: delegate with job j8
```

Without a scorecard — none written yet, or one written before the catalog moved a model on — the router names the
route itself by a fixed rule over Claude's models alone, and says so: a route's reason carries `no scorecard: by the
rule` (or `scorecard set aside (it scores another version of opus): by the rule`), and `sumo models` says the same
above its table. The rule is Haiku for mechanical, Sonnet for routine, Opus for hard,
Fable for novel, effort by how much code it touches, one step more when risky. The rule it is told names only models
it may pick: one switched off, or below the jobs' smallest, gives its kinds to the nearest one up that is on (with
Fable off it reads "opus for hard and novel"), and its answer is held to them. It is then shown the project's
history and the models it may pick.

An open job is said as it is: `not started` until a run takes it, `running` while one holds it, `stopped` when a
stop (its budget, its time, Esc) left it open, `needs_input` while it waits on a question, `queued after j12` while
it waits for another job.

- **Code holds the answer to a few rules,** and says so after the router's reason (`policy: …`). There are
  no override flags or per-project rules.
  - `jobs.floor` (default `haiku`): no job starts below it while a model at or above it is on.
  - A first attempt runs at `high` effort at most, and a worker's starts on Opus, not Fable, while Opus is on —
    unless `jobs.floor` is `fable`: then it stays on Fable, not moved to Opus under the floor.
  - A scout's first attempt runs on `sonnet/low`, not Haiku, while Sonnet is on.
  - A retry of a job that failed or drew 3+ Important findings never runs on a route the job already failed on
    while one not yet tried may take it. With a scorecard it takes a route that scores clearly more; when nothing
    does, it runs on another route that scores as much as the one that failed, else on the best of the others, and
    the reason says which. It is never stepped up the price ladder, and never sent back to the model that failed.
    Without a scorecard it runs on the next model up that is on, or on the top model at the next effort that model
    takes. When every route has failed, or nothing is above the one that did, the reason says that.
  - A reviewer created with `--reviews` runs at `medium` effort or more, and that effort is part of the pick. With a
    scorecard it needs at least what the judged job's route scores, and is not moved to a dearer model that scores
    less; where the judged job's model is off or unscored, the scorecard's pick stands. Without one it runs on at
    least the judged job's model.
  - A route a policy moves keeps an effort its new model takes: what is stored with the job is what the model is
    asked at. Where the scorecard picked, a policy's note says "the scorecard said".
- **A sorter that is down stops nothing.** Sorting is an API call, so it can be overloaded, rate-limited, slow, or
  have no model on to ask. It is asked once and waited on for fifteen seconds at most; then the job is routed all
  the same — taken as routine, in a few files, by the scorecard or the rule as usual — and marked risky, so that it
  is reviewed. Its reason says it was not sorted, and why:

  ```
  route: sonnet/medium — router: not sorted — no Anthropic credential — export ANTHROPIC_API_KEY or CLAUDE_CODE_OAUTH_TOKEN in the shell that runs sumo: taken as routine, in a few files, and marked risky so that it is reviewed; no scorecard: by the rule
  ```

  Only an answer the schema does not allow still refuses, and then **no job is created**.
- **A job on a Cursor model is not checked for circling at its first call:** Cursor counts a request when it ends.
- **Scouts are judged as reading.** Finding and describing are routine; only judging (an audit, a review, a
  bug hunt) is hard. Without this, audits and summaries were read as "novel changes" and sent to the most
  expensive model. A scout's work is risky only when what it must judge is one of the things above, whatever
  topics its reading passes.
- **History is evidence against a route only:** a model/effort that failed in this project, or that a
  review found Important issues in. Clean runs are left out, since a router shown one keeps choosing it. With
  a scorecard, code passes over a route when half or more of its last five jobs here, as that agent (a scout's
  failure says nothing of a worker on the same route), failed or its reviews averaged 3+ Important findings. It
  does so only while another route clears the bar: when none does, one the record is against that does is taken
  before any that does not, and the reason says so.
- **A retry** is sorted like a new job, and code takes a route that scores clearly more than the attempt retried —
  0.05 more, or any more at the same effort — never that one again: a route two hundredths up is the same attempt
  again. Without a scorecard the router is also told what the previous attempt ran on and how it ended.
- **Effort is real.** It is sent as `output_config.effort`, and the ledger records which model actually
  answered each request.
- Models: every one [switched on](https://github.com/sumododda/sumo-agents/wiki/Install#configuration) that has
  a price — Claude's four, the other Claude models Discover found, and [Cursor's](#cursors-models) — cheapest first, the
  ladder `jobs.floor` cuts. Effort: `low`, `medium`, `high`, `xhigh`, `max`; a model that stops below the effort
  the work asks for (one of Cursor's that takes nothing above high) is routed at its top effort, and stays in the
  pool.
- **`sumo route explain <kind> <surface> [--risky]`** prints the route code would pick for work sorted so — a
  worker's first attempt and a turn on auto — and why, without asking the router or making a job; no project's
  record is weighed. Kind: `mechanical`, `routine`, `hard`, `novel`; surface: `one spot`, `a few files`, `many
  interacting parts`. Without a scorecard it says so:

  ```
  $ sumo route explain hard "a few files"
  no scorecard: by the rule — the router chooses, among Claude's models; sumo scorecard write, or /scorecard in a chat, writes one
  ```

### The scorecard

`/scorecard` in the chat, or `sumo scorecard write` at a terminal, writes it; a chat that starts with none has it
[written in the background](#written-when-there-is-none). `sumo scorecard` shows it outside a chat. The strongest Claude model you have on, at its highest effort, is given web search,
web fetch and one tool of Sumo's, `write_scorecard`, and nothing else: no shell, no files, no memory. It reads the
benchmarks below first, others only for models they leave out, and writes each source's own numbers for your models —
the six of the ruler and every model switched on — to `~/.sumo-agents/scorecard.json`, with the name each source used
for the row. Which of a vendor's names means which of your models is the model's to judge, so no maker's or benchmark's
spelling is written in Sumo's code. Sumo checks every entry: a name that isn't one of yours, an effort it has no word for,
a score that isn't a number. A call with any of them is refused with every problem listed and writes nothing, so the
model fixes it and calls again; one that passes replaces the file whole. One writing may spend $5 and run 20 minutes,
and Esc stops it; stopped, or ended without writing, the file saved before is kept. Nothing else writes it — not
Discover, not `sumo setup` — and the sandboxed shell can't; `sumo scorecard write` is refused from the model's shell. You can open it, and edit it: what Sumo can't use is passed over.

#### Written when there is none

Without a scorecard every job goes by the router's rule over Claude's models. So a chat that starts with no
scorecard to read has one written in the background — by a sumo of its own, so it finishes even if you close the
chat — and says so, then says once how it ended and what it cost.

- One is written at a time.
- A writing that fails is not tried again for six hours; the chat says why and when.
- After two such failures in a row Sumo starts no more by itself and says so once. `sumo scorecard write` or
  `/scorecard` tries again, and a writing that succeeds clears it.
- A scorecard over 30 days old is said, never rewritten unasked.
- One that is there and cannot be read — a hand's edit with a slip in it — is never written over unasked: the chat
  says how to mend or rewrite it.
- **Routing › Scorecard** (`route.scorecard`) off turns this off: then one is written only when you ask.

| Source | What it scores | Per |
|---|---|---|
| [CursorBench](https://cursor.com/cursorbench), as [Epoch AI](https://epoch.ai/benchmarks) collects it (CC-BY) | coding-agent tasks passed, and what one costs | model and effort |
| [LMArena's agent board](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) (CC-BY-4.0) | people's votes in agent sessions | model and effort |
| [Artificial Analysis](https://artificialanalysis.ai)'s Intelligence Index, via [modelgrep](https://modelgrep.com/api) | general intelligence | model |

Each scores on its own scale, so a score is never averaged as it is. Within each source it becomes a place on
one ruler, the six models Sumo names — `haiku`, `sonnet`, `opus`, `fable`, `composer`, `grok` — 0 the lowest of them
and 1 the highest; any other model is placed where its score falls between theirs, so the dozens Discover adds never
move a place, and the bars below stay where they were set. A route's score is the mean over the sources that list
the model. A model switched off is left off the scorecard — `sumo models` and `/scorecard` don't show it, routing
doesn't weigh it — and is back, from what was written, when switched on. An effort a source skips borrows its nearest, so a source that ranks only some efforts never lifts
the ones it leaves out. A source that scores fewer than two of the six places nothing.

Code then takes the cheapest route whose score clears the bar for the kind: mechanical 0, routine 0.3, hard 0.55,
novel 0.75. It looks only at the effort the job's size asks for or above (low for one spot, medium for a few files,
high for many interacting parts), one step more when the work is risky, which also makes routine work hard (a
scout's stays routine). The
sizes are taken in turn from the smallest, each needing what the pick one size smaller scored, so larger or risky
work never gets a lower-scoring route than smaller work of the same kind. An effort the benchmarks give no cost for
costs at most what the nearest effort above it on the same model does; a route still without a price ranks after every
one with a price. On equal prices the lower rung wins: the model lower on the ladder, then the lower effort. When nothing clears the bar, the best-scored route is taken. The
rules above still hold after it.

```
route: sonnet/medium — router: an ordinary feature with a clear spec; scorecard: routine, a few files needs 0.4, what sonnet/low scores a step smaller; sonnet/medium scores 0.43 at $0.52 a task on the benchmarks, the cheapest of 6 that do
```

A route is priced by what the benchmarks say a task on it costs, scaled to what your own finished jobs cost. The
benchmarks ran every route on the same tasks, so a dearer model or effort stays dearer; a route's own finished jobs
are whatever work happened to be sent there. Your ledger says how big your jobs are, never which route is cheaper.

- The scale is how the routes the ledger has priced compare with what the benchmarks say of them. With no job done
  in the ledger yet, every route is priced at what a benchmark task costs.
- An effort the benchmarks do not price takes its price from the efforts of the same model they do: at most what a
  higher one costs, at least what a lower one costs. So more thought never costs less, and a route's own handful of
  jobs never makes the higher effort the cheaper one.
- Only a model the benchmarks price nowhere is priced by its own jobs: what its finished jobs of the same role spent
  over the ones it got done, else your typical job's tokens at the model's list prices. A job that failed is spend
  with nothing done, so it makes its route dearer, never cheaper. A scout's reading never prices a worker's route.
- The benchmark costs of one pick come from one source (the one that prices the most of the routes the job may
  take, the first by key among equals), never the first that has one for each route, so the order a scorecard was
  written in changes no pick.
- A price that is only a bound ranks after the same price measured, so a model scored only at high effort is not
  run at low on that score.

`sumo models` prints the scores under the models, at the efforts each model takes, with how long ago the scorecard was
written. It says what is so: when routing goes by the rule for want of a scorecard; a scorecard set aside for jobs alone (it scores no model at or above `jobs.floor`)
as still routing auto; a scorecard file that cannot be read as unreadable, not "none written"; one of Cursor's
models left on in a shell with no `CURSOR_API_KEY` as not run; and with no model that can run here — none on, or
Cursor's on without the key — that, and what to do. `/scorecard` refuses an effort a model does not take, so the
writer fixes the row; `/scorecard` shows each search, page and write as it happens, then what
the model said and the table. `node probes/scorecard.mjs` writes one live in a copy of your home, leaving yours alone
(`--keep` copies it over). On the Nov 18 2026 scores, the bars give the old rule's
routes back for mechanical, routine and hard work, and send novel work to Opus, which scores above the
catalog's Fable 5.1. Claude's models win every kind of work on score and price: Composer scores lowest of all and Grok
below Sonnet, so they clear only the mechanical bar, where Haiku costs less. Cursor's are picked once your own jobs
show them cheaper. With every model one login and key ran on Nov 18 2026 switched on — 12 of Claude's, 6 of Cursor's
— every kind and size of work, for jobs and the chat, gets the same route as with the six alone.

### Cursor's models

With `CURSOR_API_KEY` exported and Discover run, every model Cursor runs for the key joins the ladder a job is routed
on, by its price: Composer 2.5 and Grok 4.7 as `composer` and `grok`, the others as `cursor/` and Cursor's id. Discover
tries each model Cursor lists, since the list does not say what your plan covers; on one key on Nov 18 2026 Cursor
listed 50 and ran 6 — Auto, Composer 2 and 2.5, Grok 4.5, 4.6 and 4.7 — and refused the rest as "not included in your
weekly usage", at no cost. The scorecard weighs them with Claude's; without one, the rule names Claude's alone. A job
on one runs through the Cursor SDK, at the model's standard variant, never Fast or Max mode, with Sumo's effort in the
setting the model names for it: Cursor runs the loop, and Sumo's tools answer it — the shell, the
editor, the job's tools, the MCP servers — through the same gate, guard and sandbox, one call at a time. Of Cursor's
own tools the agent keeps only web search and fetch, and only where Claude has them: a scout does, a worker or a
reviewer does not. Sumo never sees what they return, so a scout on Cursor is taken to have read the web. It has no
advisor. Its agents live in a folder of Sumo's own, `~/.sumo-agents/cursor`, so nothing of the SDK runs git or a
program from your PATH in your project; one Cursor no longer has is replaced by a new one told the whole
conversation. Sumo's instructions and today's date go in its first message. Each request is priced at list rates
for the standard variant (Composer $0.50/$2.50, Grok $2/$6 per million tokens in/out; the others at modelgrep's, and
one with no price known not at all), and the budget, the time limit and the request limit are held after each. It is
warned near them, stopped for a repeated call, a loop or declined calls, and reads what you tell it, as a job on
Claude is; a run that shows nothing for five minutes while no tool of Sumo's is at work for it — making the agent
and sending it the message included — is ended with a line that says so; when its run ends, a call still at work is cut off and answered, so nothing it started outlives it.
`sumo job run` of a job routed to Cursor needs `CURSOR_API_KEY` in that shell, and no Anthropic credential.
`node probes/cursor-job.mjs [composer|grok|cursor/<id>]` runs one small job live, in a throwaway home.

**Retried and reviewed without asking.** Once a worker closes, `sumo job run` and the chat go on:

- A failed first attempt is retried once, on a route [above it](#routing-which-model-a-job-gets), never the
  one that failed. A retry is not
  retried this way, nor one of several attempts, nor a job Sumo told to close near its budget, time or
  request limit, nor one whose DONE could not be verified here; `sumo job retry` still does those.
- Work verified DONE in git is reviewed by a reviewer job when the router called it
  [risky](#routing-which-model-a-job-gets), or could not sort it. `jobs.review` is `risky` (default), `all` or `off`. Work taken
  with `--accept` is not reviewed: a review adds to the checks, it doesn't stand in for them.

The retry or review runs under the same call and is reported with the job it follows.

**Routes are graded by reviews, not by green checks.** A worker's `DONE` only proves the checks passed; on this
machine, Sonnet workers that passed their checks still had Important issues found in the Opus reviews that
followed. So when a reviewer created with `--reviews <id>` finishes, the number of items under its report's
Findings heading is stored on the job it judged as its Important count. That is what the router's history and
`sumo job stats` report (per role and route: jobs, done, failed, reviewed, average Important, requests, time, cost;
a dash for a cost the ledger does not hold; `--json` prints `{ "routes": [...] }`).

**Testing the router.** `test/router-probes.mjs` runs the real router in a throwaway home over 18 labelled
tasks, each with the cheapest and dearest acceptable route, and reports how many were routed too high or too
low. It asks the model that sorts (`route.model` in the real home, else the cheapest that is on there), so it
needs a credential and every probe is a paid call: cents for the whole run. Run it after
changing the router's prompt, history or model:

```sh
node --disable-warning=ExperimentalWarning test/router-probes.mjs
```

`node probes/route-replay.mjs` puts the last 40 jobs of your own home to the router again, as it is now, and prints
the routes that were stored beside the routes it gives today; `--stored` only counts what was stored, with no call,
and `--card` routes with your scorecard. Your home is only read. On the owner's last 40 jobs with a scorecard (Dec 9
2026), 28 took the top route while the sorter was also told what risky adds and read "touches security" as "is near
it"; told what each word tests, the same 40 give 17–18.

Six of the 18 are scout tasks labelled from this machine's ledger: Haiku scouts took 39–77 requests and
$0.15–$0.50 per job (on Haiku 4.5), while one on `sonnet/low` did a similar audit in 6 requests for $0.07. For
anything beyond a single lookup, Haiku was not the cheap option, so a scout now starts on Sonnet. Measured
2026-10-10, on the router as it was then: 15, 15 and 16 of 18 right across three histories (14, 14 and 15 before
scouts had their own prompt). Not measured again since the sorter became a model you pick.

## Coding guides

Three kinds of work have a written procedure in `guides/`. Each loads on its own when your message asks for
that kind of work.

| Command | Guide | Steps |
|---|---|---|
| `/fix <what is wrong>` | `guides/fix.md` | What changed recently → reproduce on demand → find *where* it breaks before *why* → one cause at a time, with evidence → fix at the source → the same reproduction passes |
| `/feature <what to build>` | `guides/feature.md` | Size it (experiment, change, new subsystem) → agree what done means → write tests first and see them fail → build without touching them → name a wrong implementation that would still pass, and rule it out |
| `/review <what to judge>` | `guides/review.md` | A reviewer that didn't write the code reads only the change: first "does it do what was asked" (missing, extra, misunderstood; a verdict on each numbered item of the task), then "can it be trusted". Every finding has a file:line and a concrete failure. |

**Auto-matching.** Each guide starts with a `when:` line of trigger words (`fix, bug, broken, failing, crash, …`).
Your message is matched against them by word stem — no model, no delay. Rules:

- At most one guide per message, and each guide once per session. (`/fix`, `/feature` and `/review` load their
  guide every time, even if it was already shown or a taught workflow matched.)
- Priority: review, then fix, then feature ("review my fix" is a review; "fix the broken add button" is a fix).
- A taught workflow that matches the same message wins.
- In the chat, `review` becomes "delegate this to a reviewer", since code written in a session is never judged in it.
- The screen shows `guide: fix` when one loads.
- `test/guides.test.mjs` holds 49 realistic messages with the guide each should load; 7 are known misses the
  test accepts.

**For jobs:** `sumo job new --guide fix` pastes the guide into the brief. Without `--guide`, a worker gets `fix` or
`feature` if its title and goal ask for one (`--guide none` for none), a reviewer
always gets `review.md`, and a scout gets none.

## Verifying a worker's DONE

A worker doesn't grade its own work. Its `DONE` rests on the task, read back to it as a checklist, and on the
project's checks, run by `sumo`.

```
sumo job new            snapshot the starting tree, uncommitted edits included, so they never count as the job's
sumo job baseline <id>  taken by sumo before the job's first request (it shows as the call it is), so no turn is spent
                       on it: the checks run before any edit and what already fails is recorded and put in the brief
   … the worker works …
sumo job verify <id>    run the same checks and give a verdict, without closing anything
sumo job finish <id> --status DONE
                       the first: answered with the task as a numbered checklist; nothing is run
                       the next: run the checks again — a refused DONE is never answered from the last
                       verdict — but not a check that passed on this same tree; refuse DONE while anything blocks
```

**The first DONE** is answered, not taken: the task, what changed since the job began, and a numbered list to
answer one by one with what in the change or a tool result shows it. Each line of the task's Goal, Must not
change, Non-goals and Check is an item, then: debug output and scratch files removed; tests changed only if
the task allows it; every claim backed by a tool result from this run; the input most likely to break the
change named, and run; no change the job didn't make reverted or overwritten. The worker fixes what is not
so and calls `finish` again, which goes on to the checks. It is asked once per job. A reviewer of the job is
given the same list to judge.

**The checks** are the project's `check` script or Makefile target if it has one, otherwise its `test`, `lint`
and `typecheck` commands (the ones on the project card). A project that declares no test of its own is checked by its
toolchain's, by the file that marks one, and only where the command is the toolchain's own and certain: `swift test`
(`Package.swift`), `mix test`, `./gradlew test` (with its wrapper), `./mvnw test` or `mvn test`, `dotnet test` (a
`.sln`, `.csproj` or `.fsproj`), `bundle exec rspec` (rspec in the `Gemfile`), `zig build test` (where `build.zig`
has a test step), and, as before, `go test ./...`, `cargo test --no-fail-fast` and `pytest`; a Makefile that only
builds does not hide them. A project with no check of its own at all runs the command its brief's `## Check` names —
read narrowly, from that section alone: a line each from its first fenced block, else a `quoted` command at the start
of a line (after a list mark, `run` or `check:` at most). A command is two words or more, or one of a few runners that
are a check alone, or a script of the project run by its path (`./scripts/check.sh`); every part of it (joined by
`&&`) starts with a program on the `PATH` or a file in the project, never with a word that proves nothing or
destroys (`true`, `test`, `echo`, `rm`, in any case); it passes the guard; four at most. In the fence a `#` line is
a comment, and a fence holding a line of prose (`expect 0 failures`) is not a list of checks.

**A brief's check is judged by its own exit status.** `npm test 2>&1 | tail -20` ends as `tail` does, and would pass
over a red suite. So a check behind a pipe, a `;`, `||` or a lone `&`, with a substitution or a redirect, behind
`env` or `nice` in front of a word that proves nothing, handed to `sh -c`, or quoted under a later heading is not
taken for the check: the DONE is left for you, as with no check at all. `2>&1` and `&&` stay. `xargs …`, `command
-v`, `type`, `which`, `PATH=…`, `env -P` and `make -i` / `-n` are no checks; `make <target>` is one only when the
makefile has the target; `timeout N` in front is taken off, since Sumo keeps its own limit. In a project that has
checks of its own, the check a brief names as its proof is run beside them, and has to pass.
 Sumo reads it when the job is made and keeps it in its
own record, so a job that rewrites its brief does not pick the check that judges it, and the verdict says `this
project declares no check command of its own, so the brief's own check is the one that judges this job`. If the
brief names nothing that can be run either, DONE is left to you, as below. Each has 9 minutes; the tail of its output is kept in
the job folder. A check that fails at baseline is run once more, and one whose two runs disagree is recorded
as flaky — but only one that passed in one of them: a check that failed both times, with an error line that
differed between the runs (a temporary path, a pid), never passed, and is already failing, not flaky. The baseline is taken before the job's first request; one that passed on the very same tree (the same
commit and files) is not run again, and the verdict says `not run again: it passed on this same tree at 14:02 UTC` — but only when nothing
the job did since could have changed anything: sumo counts the job's shell commands and edits, and after one of them the
check runs again.
A check that writes a file into the project is run once more on the resulting tree, with the files named; one that
never holds still is refused with them named. A script added to the project, a lockfile of another package manager
appearing, or a Makefile that only builds no longer reads as "checks no longer run" — a check really gone still does. At the end, a check that passed at baseline and fails now is also run once more before it is held
against the job.

| Verdict | Effect |
|---|---|
| A check fails that passed at baseline, and fails again when run once more (or ran past its 9 minutes) | **Blocks DONE** |
| A check fails and no baseline was taken | **Blocks DONE** (nothing proves it was already broken) |
| An existing test was edited, renamed or deleted | **Blocks DONE**, unless the job was created with `--tests-may-change` |
| A declared check was removed or its definition changed | **Blocks DONE** (`--tests-may-change` allows definition changes, not removals) |
| Files changed while checks ran | **Blocks DONE**; the checks are run once more on the resulting tree, and it blocks only if files move again |
| A test file, secret file or key changed only by commits that landed while no command of the job's was running | **Unverified**: not waved through as somebody else's, and not refused for good — when a commit landed does not prove who made it. Stays open until you `--accept`; the verdict names the files and the commits. One the job's own shell could have committed, or that the job edited too, **blocks DONE** |
| A secret was added (`ghp_…`, `sk-…`, `AKIA…`, PEM block, JWT) or a secret file (`.env`, `*.pem`, `id_rsa`) is in the change | **Blocks DONE** |
| A check was already failing at baseline and a test fails now that did not fail then | **Blocks DONE** |
| A check was already failing at baseline and still is, with the same tests failing | Allowed; both outputs kept — unless the job changed nothing, or the brief's `## Check` names that check as its proof: then it **blocks DONE**, and that check has to pass |
| A check was already failing at baseline and its failing tests can't all be named from the output — fewer named than the runner counts, a run that stopped early (pytest's `-x`, cargo without `--no-fail-fast`), or a failure no earlier run names, so a new one cannot be told from the old | **Unverified**: stays open, both outputs kept, until you `--accept` |
| The job worked only in files git ignores | **Unverified**: it is not told "no work was done"; left for you to `--accept` |
| The brief's `## Check` is behind a pipe, a `;`, a redirect or another shape whose exit status is not the check's | **Unverified**: stays open until you `--accept` |
| A guarded file (`.envrc`, `.npmrc`, `.mcp.json`, an editor's or an agent's settings folder) is in the change | Flagged in the verdict; asked about before the change is brought back |
| The project declares no check command, and its brief's `## Check` names nothing that can be run | **Unverified**: stays open until you `--accept` |
| A check fails, then passes when run once more, or was flaky at baseline (it passed in one of its two runs there) | Allowed; printed as flaky for a human to judge |
| `look at:` added `eslint-disable`, `@ts-ignore`, `# noqa`, `it.skip` / `test.only`, `t.Skip(` … | Allowed; printed for a human to judge |
| `look at:` a checker's settings file changed (`tsconfig*.json`, eslint, jest/vitest config, `pytest.ini`, `ruff.toml`, …) | Allowed; printed for a human to judge |
| `look at:` added `password=`, `token=`, or a long random string | Allowed; printed for a human to judge |
| `note:` not a git repo | Stated, never guessed |

**Naming a failure.** A failing test is named with the file, target or package it was printed under, so two tests
called `works` in two files are two. pytest's `FAILED` and `ERROR` lines, unittest's, go's `--- FAIL` and build
failures, cargo's targets, node's, TAP, jest, vitest and mocha are read; a test's time beside its name is left out,
so a slower run does not make it look new. The runner's own count of failures must be matched by the names. A
Cargo project's test check is `cargo test --no-fail-fast`, so every target runs.

**Escape hatches.** A worker whose DONE is refused is told how to proceed: fix it, finish as `FAILED`, or `sumo
job ask`. A DONE that cannot be verified here (no check, or results that cannot be compared) is the user's to
accept: the worker asks you with its `ask` tool instead of finishing `FAILED`, and one that finishes `FAILED` after
that is not retried one step up, which would meet the same wall. You (never the job itself) can take the work with
`sumo job finish <id> --status DONE --accept "<why>"`: it is marked `DONE (UNVERIFIED …)`, and is never the
attempt picked from several. So a worker's plain `STATUS: DONE` means a declared check ran and agreed.
Only worker jobs are verified; a scout's or reviewer's `DONE` is not.

**Two kinds of unverified work the chat's model may take.** With its `job` tool (`accept`) the chat's model may
close such a worker itself in two cases, on evidence it gives in a sentence — what it ran or read:

- `no_check`: the project has no check at all — none declared, none from its toolchain, none the brief names that
  can be run;
- `others_commits`: the only thing in the way is tests changed by somebody else's commits — ones this chat saw land
  while no shell command of its own, or of a job it runs, was running.

The checks are run again first, and only their fresh verdict counts. The report then says "Accepted without
verification by the chat's model", why, and the evidence, and the model is told to tell you it was taken this way.
Refused, and yours:

- a check that failed or could not be compared, a secret in the change, work git cannot see, tests the job itself
  changed, and anything else that stands in the way beside the one kind named;
- a project outside git, where nothing shows what the job changed;
- for `others_commits`, a job in a worktree of its own (nobody else commits there), and a commit the chat cannot
  show it was at rest for: one that landed while a shell command of the chat or of one of its jobs ran, from before
  the chat first looked at the branch, or from a session closed and picked up again;
- files changed since the DONE was refused, and a job that has gone on since — answered, told something, run again.

[SECURITY.md](https://github.com/sumododda/sumo-agents/blob/main/SECURITY.md) says what the rule does not see.

- Someone else's commits count only when they landed while none of the job's shell commands was running (only a
  shell command of the job's can commit) and the job's editor and shell never touched the file: a commit made during
  one of the job's own bash calls is the job's, so a collaborator's commit in that window is held against it. A commit
  that does count as someone else's is still not passed over: a test, secret file or key it changed leaves the DONE for
  you to accept.
- In a git project, a baseline requested after the first edit is refused (it would hide the job's own
  breakage); every failing check then counts as the job's.
- New test files are always welcome; only pre-existing tests are protected.

**The report** has two extra sections: **Concerns** (finished but unsure) and **Decisions** (each call made on
your behalf: what, why, the cost if wrong). A trap the job met goes under `## Learned` and is kept as a fact — held
for you to confirm when the job read the web or an MCP server. Workers settle small questions themselves and stop to ask only for
something destructive, security-sensitive, outside the project, or too unclear to do without guessing.

## Reviews

```sh
sumo job new --project <slug> --agent reviewer --reviews <job-id> --title "review j12"   # a job's change
sumo job new --project <slug> --agent reviewer --title "review the tree"                  # uncommitted changes
```

Put what was asked for on stdin; the review is against that, not taste. The reviewer gets the full change as
one file (`changes.diff`; `sumo job changes <id>` writes it for any worker job in a git repository), the original
brief with its task as a numbered list to give a verdict on, and the author's report marked as *claims, not facts*.

It reports: asked vs. built · findings, worst first · minor items (listed, never a reason to reopen) · what the
change alone couldn't show.

The reviewer runs in a fresh context. One created with `--reviews` runs on at least the judged job's model, at
`medium` effort or more: as strong as the worker, not necessarily stronger. Treat findings as claims too;
`guides/review.md` ends with how to receive them. A retry of a reviewed job carries the review's findings.
