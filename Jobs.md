## Jobs and delegation

The chat does small things itself. For big, parallel or reading-heavy work it calls its `delegate` tool: a
written brief becomes a **job**, routed to a model by the [router](https://github.com/sumododda/sumo-agents/wiki/Jobs#routing-which-model-a-job-gets).

| Role | Tools | For |
|---|---|---|
| `scout` | shell, web search and fetch, job tools | finding, tracing, auditing, summarizing |
| `worker` | shell, editor, `baseline` / `verify`, job tools | building and fixing |
| `reviewer` | shell, job tools | judging a change it didn't write |

Job tools are `note`, `ask`, `search_memory` and `finish`. A job gets its brief (with the project card and
your global rules), a short system prompt carrying the Coding rules from `AGENTS.md`, and the tools for its role.
Every role also gets the MCP tools, and with `jobs.advisor on` an `advisor` that asks the next model up. The
brief says where the project stands (branch, uncommitted files, toolchain); a scout's also points at what
earlier scouts answered to much the same question.

**In the chat, jobs run in the background.** The `delegate` call returns at once and you keep working.
Several `delegate` calls in one reply run in parallel, four jobs at most at once.

- Each running job has a row under the box: `⏺ j43 scout — Map the parser · 2m 10s · 14 tool calls · working`.
  Above them is a row for the chat itself (`⏺ main · working`). Under the `Delegate(…)` call that started it,
  a job is told in place: who took it, on what route, and where to follow it (`sumo job watch <id>`, or its
  Herdr tab).
- Inside Herdr, each job also gets a tab of its own, named after it, where `sumo job watch` shows its work and
  tells Herdr it is working. The tab closes when the job's run ends, however it ended: done, failed, stopped, or
  the chat closed. If the chat crashes, the tab closes itself a few seconds later. A tab whose watcher never
  started is closed and the chat says so. What the tab showed stays in the job's record (Enter on the job, or
  `sumo job watch <id>`).
- **Down** steps onto a job, **Enter** opens its live record (each call, the top of its output, what it
  said). Then `@ message` talks to it, Ctrl-O shows the full record, and Esc closes it.
- `@ …` messages the one running job; `@j<id> …` a specific one. The job reads it with its next request.
- When a job reports, it is drawn as `Report(j43 …)`: how it ended (✓ done, ✗ failed, ■ stopped by you), its
  time, turns, calls, cost and route, then the top of what it said. The chat model picks the work back up on
  its own; after three such turns in a row, further reports wait for your next message. The report is marked
  as an automated event, never as your words, and a long one is cut to about 1,500 tokens for the model
  (the rest is `sumo job show <id>`).
- Esc stops the chat's turn, not the jobs. `/stop` (or `/stop j43`) stops a job.
- A job's question (an MCP tool not allowed yet, a command the sandbox blocked, a change to a file outside
  the project or a guarded one) is put to you on the same screen, tagged with its id, with that kind's keys
  (see [Safety](https://github.com/sumododda/sumo-agents/wiki/Safety)). Esc refuses just that call; the job
  goes on. Questions from several jobs queue. A job's own `ask` stops it as needing input; answer with
  `sumo job answer` and run it again.
- `/new` and `/resume <id>` are refused while a job is running: wait for its report, or `/stop` it. Leaving
  the chat stops running jobs; they can be resumed later.

In a piped chat, a `delegate` call blocks and returns the report. `sumo job run` runs one job in the foreground.

**Jobs persist.** Briefs, notes, answers, reports and check results live in `~/.sumo-agents/jobs/<id>/`. Resume
one with `delegate` and its id, or `sumo job run <id>`.

**Two workers never share a working tree.** In a git project with a commit, a second worker gets a git
worktree of its own in its job folder, with the project's installed dependencies (`node_modules`, `.venv`)
linked in read-only. Done, its change is brought back to the project, but not while another worker is at
work there: then it is kept as a patch, with the command that applies it. Failed, the tree goes and its change
is kept in the job folder: `changes.diff` to read, and `change.patch` whole, binary files included, for
`git apply`. If either can't be written, the tree stays. A linked dependency that loads the project's own source
(a workspace package, an editable Python install) would test the project's code, not the worker's: baseline and
verify name it and judge nothing until it is installed in the worktree. Outside git, the chat runs one worker per project at a time and
`sumo job new` warns when another is running there.

**Several attempts.** `--attempts 2|3` (the `attempts` field of `delegate`) runs a worker task two or three
times on one route, each in a worktree of its own (git projects only). Once all have closed, the attempt
verified DONE is brought back; of several, Sonnet picks the one that does all the task asks with the least
that wasn't asked (the smallest change if no pick comes back). It costs that many runs.

**Limits.** A job's run stops at `jobs.budget` dollars ($10) or `jobs.minutes` minutes (60); `0` means none.
The time limit cuts off a request still in flight, and no tool starts after it.
At 80% it is told once to close with `finish`. A run has 150 requests at most and is told three before the end.

**Job tools run as separate `sumo` processes**, so a worker's checks never stall the chat or other jobs. A job
that stops without calling `finish` is told once to close itself. A worker's checks run in the
[sandbox](https://github.com/sumododda/sumo-agents/wiki/Safety#the-sandbox) its shell is in. The Anthropic credential never enters a
shell: `sumo job run` and `sumo job new` typed into the chat's shell are refused with a pointer to `delegate`.

```sh
sumo job new --project S --title T [--agent scout|worker|reviewer]   # brief on stdin
             [--guide fix|feature|review|none] [--reviews <id>] [--tests-may-change] [--attempts 2|3]
sumo job run <id>          # run it, then what follows unasked (a retry, a review); append & to background it
sumo job list [--all] · show <id> · watch <id> · brief <id> · changes <id>
sumo job tell <id> · answer <id>    # text on stdin
sumo job abandon <id>
sumo job retry <id>        # failed, or reviewed with 3+ Important: same task, previous notes, report and review findings attached, routed afresh
sumo job stats [--project S]
```

## Routing: which model a job gets

The chat model never decides this. When a job is created or retried, a local 4B model (Qwen3-4B via
llama.cpp) reads the role, title, task, the project's stack and history, and the models it may pick: the
ones that are on, from `jobs.floor` up. It classifies the job (kind, how much code it touches, risk) and
answers with a model, an effort and a one-sentence reason. It runs locally, costs nothing, and takes about a
second once loaded.

```
created j27 [worker·sumo-agents·not started] Session hygiene: context gauge …
route: opus/high — router: a new feature across hooks and sessions with tests; policy: a first attempt runs at high effort at most (the router said opus/xhigh)
run it: sumo job run j27   (append & to carry on without waiting for it) — inside the chat: delegate with job j27
```

An open job is said as it is: `not started` until a run takes it, `running` while one holds it, `stopped` when a
stop (its budget, its time, Esc) left it open, `needs_input` while it waits on you.

- **Code holds the answer to a few rules,** and says so after the router's reason (`policy: …`). There are
  no override flags or per-project rules.
  - `jobs.floor` (default `haiku`): no job starts below it while a model at or above it is on.
  - A first attempt runs at `high` effort at most, and a worker's starts on Opus, not Fable, while Opus is on.
  - A scout's first attempt runs on `sonnet/low`, not Haiku, while Sonnet is on.
  - A retry of a job that failed or drew 3+ Important findings runs at least one step above it: the next
    model up that is on, or one effort up on the top one.
  - A reviewer created with `--reviews` runs on at least the judged job's model, at `medium` effort or more.
- **If the router fails** (missing, errors, or answers something invalid), the command exits with an error
  and **no job is created**. `sumo doctor` fails while the router is missing.
- **Scouts are judged as reading.** Finding and describing are routine; only judging (an audit, a review, a
  bug hunt) is hard. Without this, audits and summaries were read as "novel changes" and sent to the most
  expensive model.
- **History is evidence against a route only:** a model/effort that failed in this project, or that a
  review found Important issues in. Clean runs are left out, since a router shown one keeps choosing it.
- **A retry** is routed like a new job, plus what the previous attempt ran on and how it ended.
- **Effort is real.** It is sent as `output_config.effort`, and the ledger records which model actually
  answered each request.
- Models: `haiku`, `sonnet`, `opus`, `fable` (only those [switched on](https://github.com/sumododda/sumo-agents/wiki/Install#configuration)). Effort: `low`,
  `medium`, `high`, `xhigh`, `max`.

**Retried and reviewed without asking.** Once a worker closes, `sumo job run` and the chat go on:

- A failed first attempt is retried once, one step up. A retry is not
  retried this way, nor one of several attempts, nor a job Sumo told to close near its budget, time or
  request limit; `sumo job retry` still does those.
- Work verified DONE in git is reviewed by a reviewer job when the router called it risky (security,
  credentials, money, migrations, concurrency). `jobs.review` is `risky` (default), `all` or `off`. Work taken
  with `--accept` is not reviewed: a review adds to the checks, it doesn't stand in for them.

The retry or review runs under the same call and is reported with the job it follows.

**Routes are graded by reviews, not by green checks.** A worker's `DONE` only proves the checks passed; on this
machine, Sonnet workers that passed their checks still had Important issues found in the Opus reviews that
followed. So when a reviewer created with `--reviews <id>` finishes, the number of items under its report's
Findings heading is stored on the job it judged as its Important count. That is what the router's history and
`sumo job stats` report (per role and route: jobs, done, failed, reviewed, average Important, requests, time, cost).

**Testing the router.** `test/router-probes.mjs` runs the real router in a throwaway home over 18 labelled
tasks, each with the cheapest and dearest acceptable route, and reports how many were routed too high or too
low. It needs `sumo setup` done (the local model and llama-server) and takes about two minutes. Run it after
changing the router's prompt, history or model:

```sh
node --disable-warning=ExperimentalWarning test/router-probes.mjs
```

Six of the 18 are scout tasks labelled from this machine's ledger: Haiku scouts took 39–77 requests and
$0.15–$0.50 per job (on Haiku 4.5), while one on `sonnet/low` did a similar audit in 6 requests for $0.07. For
anything beyond a single lookup, Haiku was not the cheap option, so a scout now starts on Sonnet. Measured
2026-10-10: 15, 15 and 16 of 18 right across three histories (14, 14 and 15 before scouts had their own prompt).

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
sumo job baseline <id>  worker's first step: run the checks before any edit and record what already fails
   … the worker works …
sumo job verify <id>    run the same checks and give a verdict, without closing anything
sumo job finish <id> --status DONE
                       the first: answered with the task as a numbered checklist; nothing is run
                       the next: reuse that verdict if no files changed since, otherwise re-run;
                       refuse DONE while anything blocks
```

**The first DONE** is answered, not taken: the task, what changed since the job began, and a numbered list to
answer one by one with what in the change or a tool result shows it. Each line of the task's Goal, Must not
change, Non-goals and Check is an item, then: debug output and scratch files removed; tests changed only if
the task allows it; every claim backed by a tool result from this run; the input most likely to break the
change named, and run; no change the job didn't make reverted or overwritten. The worker fixes what is not
so and calls `finish` again, which goes on to the checks. It is asked once per job. A reviewer of the job is
given the same list to judge.

**The checks** are the project's `check` script or Makefile target if it has one, otherwise its `test`, `lint`
and `typecheck` commands (the ones on the project card). Each has 9 minutes; the tail of its output is kept in
the job folder. A check that fails at baseline is run once more, and one whose two runs disagree is recorded
as flaky. At the end, a check that passed at baseline and fails now is also run once more before it is held
against the job.

| Verdict | Effect |
|---|---|
| A check fails that passed at baseline, and fails again when run once more (or ran past its 9 minutes) | **Blocks DONE** |
| A check fails and no baseline was taken | **Blocks DONE** (nothing proves it was already broken) |
| An existing test was edited, renamed or deleted | **Blocks DONE**, unless the job was created with `--tests-may-change` |
| A declared check was removed or its definition changed | **Blocks DONE** (`--tests-may-change` allows definition changes, not removals) |
| Files changed while checks ran | **Blocks DONE**; verify again once files settle |
| A secret was added (`ghp_…`, `sk-…`, `AKIA…`, PEM block, JWT) or a secret file (`.env`, `*.pem`, `id_rsa`) is in the change | **Blocks DONE** |
| A check was already failing at baseline and a test fails now that did not fail then | **Blocks DONE** |
| A check was already failing at baseline and still is, with the same tests failing | Allowed; both outputs kept |
| A check was already failing at baseline and its failing tests can't be named from the output | **Unverified**: stays open, both outputs kept, until you `--accept` |
| The project declares no check command | **Unverified**: stays open until you `--accept` |
| A check fails, then passes when run once more, or was flaky at baseline | Allowed; printed as flaky for a human to judge |
| `look at:` added `eslint-disable`, `@ts-ignore`, `# noqa`, `it.skip` / `test.only`, `t.Skip(` … | Allowed; printed for a human to judge |
| `look at:` a checker's settings file changed (`tsconfig*.json`, eslint, jest/vitest config, `pytest.ini`, `ruff.toml`, …) | Allowed; printed for a human to judge |
| `look at:` added `password=`, `token=`, or a long random string | Allowed; printed for a human to judge |
| `note:` not a git repo | Stated, never guessed |

**Escape hatches.** A refused worker is told how to proceed: fix it, finish as `FAILED`, or `sumo job ask`. When
the checks can't run on this machine, or there are none, you (never the job itself) can take the work with
`sumo job finish <id> --status DONE --accept "<why>"`: it is marked `DONE (UNVERIFIED …)`, and is never the
attempt picked from several. So a worker's plain `STATUS: DONE` means a declared check ran and agreed.
Only worker jobs are verified; a scout's or reviewer's `DONE` is not.

- In a git project, a baseline requested after the first edit is refused (it would hide the job's own
  breakage); every failing check then counts as the job's.
- New test files are always welcome; only pre-existing tests are protected.

**The report** has two extra sections: **Concerns** (finished but unsure) and **Decisions** (each call made on
your behalf: what, why, the cost if wrong). Workers settle small questions themselves and stop to ask only for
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
