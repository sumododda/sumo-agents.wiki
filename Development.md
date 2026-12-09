## Development

```sh
git clone https://github.com/sumododda/sumo-agents.git ~/sumo-agents && cd ~/sumo-agents
npm ci                     # install locked dependencies
node bin/sumo.mjs setup    # point ~/.sumo-agents/bin/sumo at this clone instead of the package
npm run build:bin          # optional: a standalone binary in dist/sumo-agents/ (needs Bun); move the folder whole
```

Then `sumo` runs straight from the repo, so edited code is live immediately. Changes reach `main`
only through a pull request, which runs the suite once; merging runs nothing again. A release is a GitHub Release tagged `v` and the version in `package.json`, on a commit on `main`:
it is checked (tag, branch, version) and published once approved — the suite ran on its pull request. A prerelease carries a version like `0.9.0-rc.1`
and goes to npm's `next` tag.

```sh
npm test                                                           # offline suite (1,526 tests on Dec 9 2026, macOS), recorded answers, no real model calls
node probes/scope-accuracy.mjs                                     # live: the model the memory pass runs on, on 30 turns — six calls, a cent or so
node probes/scope-accuracy.mjs <model>                             # the same turns on another model, to compare
node probes/memory-quality.mjs                                     # live: memory over time, ten scenarios — five calls a run, a cent or so
node --disable-warning=ExperimentalWarning test/router-probes.mjs  # live: the router's grading set, a paid call a probe
node probes/route-replay.mjs                                       # live: your last 40 jobs put to the router again (--card: with your scorecard; --stored: no call)
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs  # live: eight small jobs, scored on what they never saw
node probes/job-graph.mjs                                          # live: two jobs, one after the other, and a question the chat's model answers (--dry: no request)
node probes/stream-idle.mjs                                        # live: how quiet a reply gets, against the 90 s bound (--dry: no request)
node probes/cursor-job.mjs [composer|grok|cursor/<id>]            # live: one small job on Cursor, a few cents of CURSOR_API_KEY's usage
```

Every live probe is a paid call to a model of yours: Sumo runs none on your Mac. Each runs in a throwaway home and
leaves nothing behind. `job-graph` and `stream-idle` were first run live on Dec 9 2026; what they found is on the
[Quality bar](https://github.com/sumododda/sumo-agents/wiki/Quality-bar).

### The coding eval

The offline suite can't tell whether a change to the loop, prompts, tools or router makes jobs come out right
more often or cheaper. `probes/coding-eval.mjs` runs eight small real jobs (six worker, two scout), or with
`--hard` four harder ones (three worker, one scout) for when every route passes the first eight. Each is a
one-page project written fresh, handed over as a brief, and scored on what the job never saw: hidden tests, files
it was told not to touch, a test it was asked to add, and for scouts the answer lines the report must give.

Each task has a tempting wrong answer that looks done: `quantity || 1` passes the given test but treats 0 as 1;
a bug whose tests already pass can be left under a `DONE`; the test can be edited to match the code.

```sh
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --list
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs                         # routed by the router
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --route sonnet/medium   # pin the route: only the harness varies
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --task cart-quantity --runs 3 --json before.json
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --hard --route sonnet/medium            # the harder four
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --route sonnet/medium --drop AGENTS.md:32   # one prompt line gone
```

`--no-guides` runs with no guide loaded unasked (it sets `SUMO_AGENTS_GUIDES=off` for its own jobs) and `--advisor`
with `jobs.advisor` on, so one thing changes at a time.
`--drop <file>:<line>` takes one line of `AGENTS.md`, `prompts/*.md` or `guides/*.md` out for the run, with the
file on disk untouched: a prompt line is a claim that it helps, and a run without it tests the claim. A line that
isn't there is refused before anything is paid for.

Each job prints `PASS`, `FAIL` or `FALSE DONE` (said DONE but was wrong, counted separately since nobody
re-checks a DONE), with route, requests, time and cost, plus a total line. With `--runs N` the total also gives
pass^N (tasks that passed every run) beside pass@N (passed at least once): a wide gap is a harness that isn't
consistent. It needs a credential, runs in its own home, and reads the real one only for
which models are on and which one sorts; a pinned route turns its model on in that home.
Run it before and after a change, on a pinned route, more than once: eight tasks is a small sample.

The standing instructions come in two weights, `full` and `lean`, by where the model stands on the scorecard
(`src/weight.mjs`). The cut has not been measured by the eval yet: `SUMO_AGENTS_PROMPT_WEIGHT=full|lean` sets one
weight for every model, to compare them on the same route.

The eval is itself tested (`test/coding-eval.test.mjs`, `test/coding-eval-hard.test.mjs`): stand-in agents run
the tasks through the real job machinery, and the score must tell a correct agent (passes every task) from a
sloppy one (the lazy fix, the idle DONE, the edited test, the report with an extra name).

### Against other harnesses

`probes/paired-eval.mjs` runs the same tasks through native sumo, Claude Code (`claude --print`) and
sumo-harness, so a number is sumo against something, not only against itself. Each run gets its own copy of the
same seeded commit, the same brief and the same hidden scoring after it exits. The order rotates between
repetitions. `--route` pins the model and effort, and `--budget-usd` is the total, split evenly between runs:
native sumo holds its share by counting tokens before each request, Claude Code by `--max-budget-usd`.
sumo-harness has no spend limit of its own, so it runs only with `--external-cap`, which says you enforce one.

```sh
node probes/paired-eval.mjs --list
node probes/paired-eval.mjs --route sonnet/medium --budget-usd 2 --dry-run      # the plan, nothing paid
node probes/paired-eval.mjs --route sonnet/medium --budget-usd 4 --task cart-quantity,who-calls --runs 2 --json paired.json
node probes/paired-eval.mjs --route sonnet/medium --budget-usd 3 --harnesses native,claude-code,sumo-harness --sibling-bin ~/sumo-harness/bin/sumo.js --external-cap
```

It prints a row per run and, per harness, verified DONE, false DONE, seconds and dollars per verified task
(none when a harness reports no cost). The runner is tested offline with stand-in CLIs
(`test/paired-eval.test.mjs`, `test/harness-adapters.test.mjs`, `test/eval-budget.test.mjs`).

The chat screen is tested as you see it: `test/fixtures/fake-tty.mjs` is a terminal that isn't there. Tests run
the real screen in it at a given width, type keys into it and read what it shows.

### The memory probe

`probes/memory-quality.mjs` asks whether memory stays right, and small, over time. Twelve scripted lines in five
conversations go through the session events the chat raises, in a fresh home; the memory pass reads each
conversation when it is over. Ten scenarios are judged on what memory then holds: a correction takes the place of
what it corrects, a thing said twice in other words is one memory, a fact that changed leaves one memory, the
newer, and keeps the old one in history, a standing rule is kept in its project, how to do things is a rule and
what is so is a fact, a request for work is never filed, nothing is held as a guess, every memory carries your own
words from the turn it names, letter for letter, and every memory is one sentence on one line, 200 characters at
most, with a topic. How much memory holds at the end is counted beside them, and each pass is printed with
everything it filed and every proposal the rules dropped, with the reason: a statement that left nothing was either
never proposed or dropped there. `--runs k` uses k fresh homes and
gives pass^k beside pass@k; `--model m` runs the pass on another model, to compare. Every call is paid for: five
calls a run, a cent or so on a small model. Its judges are tested on final states made by hand
(`test/memory-quality.test.mjs`).

## Repository layout

```
AGENTS.md              the chat's system prompt (its Coding section also goes to every job)
prompts/               agent.md (job system prompt) · scribe.md, dream.md (the memory pass: filing, tidying) · adopt.md (`sumo memory adopt`)
guides/                fix, feature, review (auto-loaded) · memory, projects, workflows, delegation (read on demand)
bin/sumo.mjs           the `sumo` CLI entry point
spinner.txt, logo.txt  the working-line phrases and the empty-chat lion
scripts/build-bin.mjs  `npm run build:bin`: the standalone binary, built with Bun

src/
  cli.mjs              command parsing and dispatch
  setup.mjs            setup, doctor, config defaults, what an earlier Sumo left behind · settings.mjs the settings page
  catalog.mjs          every model Discover lists and tries, Claude's and Cursor's, their switches, prices and order
  auth.mjs             credentials and the API client
  paths.mjs            where the home and the repo are · sqlite.mjs node:sqlite, or bun:sqlite in the binary

  chat.mjs             the chat · hooks.mjs session policy as events
  ui.mjs               the chat screen (Ink, loaded only by `sumo chat`) · editor.mjs the input box · tty.mjs markdown on the terminal
  loop.mjs             the agent loop every conversation runs in · advisor.mjs a job asking the next model up
  tools.mjs            the shell and editor, with their policy · guard.mjs the refused commands
  sandbox.mjs          the macOS sandbox around the model's shell
  web.mjs              web search and fetch · mcp.mjs MCP servers, transports, allow list
  sessions.mjs         sessions, the journal of turns and replies, context thresholds, saved state · transcript.mjs · images.mjs
  lock.mjs             one holder per job run or chat session · logs.mjs Sumo's own logs, rotated, and crash files

  memory.mjs           the memory store · db.mjs SQLite schema, migrations and full-text search
  render.mjs           memories as an agent reads them · text.mjs words, stems, token estimates, did-you-mean
  keeper.mjs           the memory pass · scribe.mjs its filing · dream.mjs its tidying (archive, prune, topics) · apply.mjs the only way a suggestion becomes a memory
  ledger.mjs           the extractor's version and how its filing stands · adopt.mjs `sumo memory adopt`
  search.mjs           the one search: facts, and the journal with `--turns` · check.mjs memory's self-checks and status
  prime.mjs            the block a session starts with · recall.mjs searching memory before asking
  workflows.mjs        taught workflows and their gates · guides.mjs auto-loaded guides
  redact.mjs           secret scrubbing · page.mjs, page.html the `sumo memory` page · export.mjs export and backups

  projects.mjs         the project registry · scan.mjs, card.mjs what a project declares, as a card
  jobs.mjs             jobs · jobtools.mjs the tools a job gets · verify.mjs the checks behind DONE
  worktree.mjs         a second worker's own git worktree, and bringing its change back
  route.mjs            routing for jobs and `auto` chat turns, and per-route stats · scorecard.mjs the scorecard a model writes, checked and placed
  weight.mjs           which weight of the standing instructions a model is given
  cursor.mjs           a conversation on a Cursor model, through the Cursor SDK, answered by Sumo's tools
  cost.mjs             `sumo cost`: the ledger by kind and model, and why the cache was written again
  model.mjs            a question put to a model outside a conversation (the sorter, the memory pass), and the prices
  herdr.mjs            a Herdr tab per job, to watch it work

test/                  offline suite (`*.test.mjs`), plus router-probes.mjs, the live router grading set
test/fixtures/         stand-ins: a fake terminal, a model and an MCP server; old databases, for the migrations
probes/                live measurements: memory scope, memory quality, the coding eval (tasks in coding-eval-tasks.mjs and coding-eval-hard.mjs), the job graph, route replay
```

Stack: Node, the Anthropic SDK, the Cursor SDK (for Cursor's models), Ink and React, and SQLite full-text search (`node:sqlite`, FTS5; `bun:sqlite` in
the standalone binary).
