## Development

```sh
git clone https://github.com/sumododda/sumo-agents.git ~/sumo-agents && cd ~/sumo-agents
npm ci                     # install locked dependencies
node bin/sumo.mjs setup    # point ~/.sumo-agents/bin/sumo at this clone instead of the package
```

Then `sumo` runs straight from the repo, so edited code is live immediately. A release is a commit on
`main` that raises the version in `package.json`: the workflow runs the suite and publishes it.

```sh
npm test                                                           # offline suite, recorded answers, no real model calls
node probes/scope-accuracy.mjs                                     # live: local memory writer on 30 turns, $0, ~90 s
node probes/scope-accuracy.mjs haiku                               # same turns on Haiku, ~9 cents
node --disable-warning=ExperimentalWarning test/router-probes.mjs  # live: the router's grading set
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs  # live: eight small jobs, scored on what they never saw
```

### The coding eval

The offline suite can't tell whether a change to the loop, prompts, tools or router makes jobs come out right
more often or cheaper. `probes/coding-eval.mjs` runs eight small real jobs (six worker, two scout). Each is a
one-page project written fresh, handed over as a brief, and scored on what the job never saw: hidden tests, files
it was told not to touch, a test it was asked to add, and for scouts the answer lines the report must give.

Each task has a tempting wrong answer that looks done: `quantity || 1` passes the given test but treats 0 as 1;
a bug whose tests already pass can be left under a `DONE`; the test can be edited to match the code.

```sh
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --list
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs                         # routed by the router
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --route sonnet/medium   # pin the route: only the harness varies
node --disable-warning=ExperimentalWarning probes/coding-eval.mjs --task cart-quantity --runs 3 --json before.json
```

Each job prints `PASS`, `FAIL` or `FALSE DONE` (said DONE but was wrong, counted separately since nobody
re-checks a DONE), with route, requests, time and cost, plus a total line. It needs a credential and the router
model, runs in its own home, and reads the real one only for the router model, the llama-server path and which
models are on. Run it before and after a change, on a pinned route, more than once: eight tasks is a small sample.

The eval is itself tested (`test/coding-eval.test.mjs`): stand-in agents run the tasks through the real job
machinery, and the score must tell a correct agent (passes all eight) from a sloppy one (the lazy fix, the idle
DONE, the edited test, the report with an extra name).

## Repository layout

```
AGENTS.md              the chat's system prompt (its Coding section also goes to every job)
prompts/               agent.md (job system prompt) · scribe.md, dream.md (memory passes)
guides/                fix, feature, review (auto-loaded) · memory, projects, workflows, delegation (read on demand)
bin/sumo.mjs           the `sumo` CLI entry point
spinner.txt, logo.txt  the working-line phrases and the empty-chat lion

src/
  cli.mjs              command parsing and dispatch
  setup.mjs            setup, doctor, config defaults, the model download
  catalog.mjs          the API models and their on/off switches
  auth.mjs             credentials and the API client

  chat.mjs             the chat · hooks.mjs session policy as events
  ui.mjs               the chat screen (Ink, loaded only by `sumo chat`) · editor.mjs the input box · tty.mjs markdown on the terminal
  loop.mjs             the agent loop every conversation runs in
  tools.mjs            the shell and editor, with their policy · guard.mjs the refused commands
  web.mjs              web search and fetch · mcp.mjs MCP servers, transports, allow list
  sessions.mjs         sessions, turns, context thresholds, saved state · transcript.mjs · images.mjs

  memory.mjs           the memory store · db.mjs SQLite schema and full-text search
  scribe.mjs           the writer pass · dream.mjs the consolidation pass · apply.mjs the only way a suggestion becomes a memory
  prime.mjs            the block a session starts with · recall.mjs searching memory before asking
  workflows.mjs        taught workflows and their gates · guides.mjs auto-loaded guides
  redact.mjs           secret scrubbing · page.mjs, page.html the `sumo memory` page · export.mjs

  projects.mjs         the project registry · scan.mjs, card.mjs what a project declares, as a card
  jobs.mjs             jobs · jobtools.mjs the tools a job gets · verify.mjs the checks behind DONE
  route.mjs            routing for jobs and `auto` chat turns, and per-route stats
  local-server.mjs     the llama-server behind the router and memory passes · model.mjs calls to it and the API
  herdr.mjs            a Herdr tab per job, to watch it work

test/                  offline suite (`*.test.mjs`), plus router-probes.mjs, the live router grading set
probes/                live measurements: memory scope, the coding eval (tasks in coding-eval-tasks.mjs)
docs/                  ADR-runtime.md (why Sumo owns its runtime) · PLAN.md (original design) · skills-plan.md
BRIEFING.md            the 2026-10-07 hardening briefing
```

Stack: Node, the Anthropic SDK, Ink, and SQLite full-text search (`node:sqlite`, FTS5).
