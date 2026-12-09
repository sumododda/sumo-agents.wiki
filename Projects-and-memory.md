## Projects

Mention a project the way you normally would. The first time, Sumo finds it on disk, confirms the path with
you and registers it. Any name it had to look up becomes an alias. Started inside a registered project, the chat
works there from the start.

Each project gets a **card**: path, stack, commands and your rules for it. The card is added to
the conversation the first time the project comes up. What was read off its files is read again first when a file
it comes from has changed, appeared or gone, or the scan is a week old (a swap file or an editor's save of
something else in the folder does not count). It carries the project's waiting questions too, when the session did not start in its
folder. It also lists what is *missing*, e.g.
`not set up here: a lint command, a CI workflow`, so "nothing failed" is never mistaken for "it was
checked". A `check` script or Makefile target counts as the project's gate and stands in for test and lint.

The card says every rule of the project, whole, pinned ones first: a rule is never cut and never left out, since
half a rule can say its opposite. A session that started in the project already has those rules in its block, so
the card does not say them twice. Then comes what the project is — what was read off its files, where it was left,
its workflows — in about 200 tokens; a line that does not fit is left out whole, and counted. The project's facts
are not on the card: they are [looked up](#memory) when a question would otherwise be asked.

```
<project shop-api> ~/code/shop-api
rules — they hold for all work here:
- m12 Use pnpm, never npm
stack: JavaScript, npm
commands: test `npm test`
not set up here: a lint command, a CI workflow, AGENTS.md
</project>
```

A name that is an ordinary word (`api`, `app`, `docs`,
and Sumo's own: `resume`, `jobs`, `memory`, `search`, `chat`, `model`, `project`, `task`, `review` …) is never read
from a sentence as the project, alias or name, so "resume the jobs" names none; `sumo project alias` refuses one
(`"jobs" is too ordinary a word to name a project`), and one saved before stays good with `--project`, and is
said on the card (`only with --project, too ordinary a word to mean it in a sentence`). A project named by its own
name is found before one only an alias names.

```sh
sumo project add <path> [--slug S] [--alias A]
sumo project show <slug>
sumo project list [--all]      # --all includes archived projects
sumo project rescan <slug>     # now, rather than when the card next comes up
sumo project alias <slug> <alias>
sumo project archive <slug>    # memories kept; `project add` brings it back
```

**Scratch.** Work that belongs to no project happens in `~/.sumo-agents/scratch/`, one folder per chore. With
no project named, tools start there; a job gets it as the project `scratch`. Nothing in scratch is
remembered or checked, and a folder nothing was written in for 14 days is deleted at the next
session start. To keep one, move it out and register it as a project.

## Memory

Memory has two kinds, and it is kept small.

- A **rule** is how you want things done: always, never, prefer, from now on. Every rule in force is in the block a
  session starts with — those that hold everywhere, and the project's — each whole. Rules are never searched for.
- A **fact** is something durable and true that the code cannot say: about you, your setup, a project, a trap that
  cost time. Facts are never in the block. They are looked up when a question would otherwise be asked.

Taught workflows (`sumo learn`) are a third thing, listed by name in the block. Beside the memories is the
**journal**: everything you say in sumo's chat and every final answer, whole and as said, secrets redacted (up to
64,000 characters each; slash commands are not stored), kept 30 days.

```
$ sumo add rule "Always run the linter before you commit"
saved m1 [rule·global·stated] Always run the linter before you commit
$ sumo add fact "The staging database is on port 5433"
saved m2 [fact·global·stated] The staging database is on port 5433
```

What you save yourself with `sumo add` is kept as typed. `preference` is still read as rule, and `decision` and
`gotcha` as fact, with a line saying so.

**The memory pass** files the rest, in the background. It reads a conversation once, when it is over: ended, or
silent for 30 minutes. A session starting or ending starts it; so does creating a job, which reads the conversation
still going on so a rule said a minute ago reaches the brief. A turn ending starts nothing. It runs on the model
**Memory › Filed by** names (`memory.model`: the cheapest model that is on until you pick one), one pass at a time, a
few conversations a pass, and does what is due:

- **Filing,** every time, and little: only what you plainly stated to last. Something let slip while asking for
  work is not filed. A memory is one clean sentence the filing model writes — one line, 200 characters at most —
  kept with the evidence for it: your exact words, and the turn they were typed in.
  - *The quote is yours, exact.* Code looks for it in the turn it names, letter for letter. Dropped: a quote that is
    not there, one over 40 words, a line inside a code block or quoted with `>`, anything but the first and last
    line of a message of three lines or more (the middle is usually a paste).
  - *The sentence is the model's, bounded by your words.* Every word that carries meaning must be in the turn you
    typed (a typo mended, a number exactly) — or, for what the matter is called, in the memory it takes the place
    of — with a "no" or "never" where yours is. It may neither ask a question nor order work ("fix the login bug",
    "make the button blue"). One that fails is never kept. Where it was your own line reworded, that line is filed
    as you typed it, and the pass says so with the reason; where it was about something else, nothing is filed, and
    the drop is counted with its reason — nothing is kept as a guess.
  - That bounds a sentence without proving it says what you meant. So `sumo show <id>` shows the sentence, the
    words of yours it was drawn from, the turn and the day, and a question about a held memory shows both.
  - What you forgot or rejected is not filed again from the same conversation; say it again later and it is yours
    again.
- **One memory to a topic.** Each memory has a short topic (`package-manager`), and a scope has one memory in
  force to a topic, whatever its kind. A new statement on the topic of a memory the pass derived takes that memory's
  place, and the kind it was given: a correction is often filed as the other kind ("slate uses pnpm" a rule, "slate
  moved to bun" a fact), and it replaces what it corrects instead of standing beside it. `sumo history` keeps what
  it said. A memory you wrote, confirmed or pinned is never rewritten by the pass:
  the new statement is held and you are asked with both (`Replace this memory?`). Letting a memory go is never by
  its topic alone: "we moved to pnpm, forget the npm rule" leaves the pnpm rule. A pass that would retire more than
  ten memories, or more than a quarter of the global ones or of one project's, is a rewrite: none of its
  replacements is taken.
- **Tidying,** once a week. Facts the pass derived that nobody was shown in 60 days are archived, the journal is
  pruned to its 30 days (the tidy says how many turns went), and memories with no topic or search terms are given
  them, in a few calls. It reads memory only, never the conversations again. A tidy that fails is not tried again by
  itself for six hours; `sumo memory run --tidy` tidies now.

**Memory has a size.** A scope — everything, or one project — holds 30 rules and 50 facts.

- When a full scope takes a new memory, one the pass derived is archived to make room: of rules, one no session
  ever loaded first; then, and of facts, the least recently used.
- Nothing you wrote, confirmed or pinned is ever put away — for its age, or to make room. With only yours left, the
  new one is held, and the question says the scope is full and how to choose (`sumo forget <id>`). On a home that
  waits to be adopted, the line names `sumo memory adopt` as what sorts them and makes room.
- Rules do not age. Neither does a fact you typed, confirmed or pinned. Being found by a search, handed over before
  a question, or handed to a job counts as use.
- **Archived** is a state of its own: not deleted, not shown, not counted. `sumo search --archived` finds it, rules
  and facts alike. Finding one Sumo put away by itself brings it back; `sumo confirm <id>` brings back any.

`sumo memory status` says what memory holds (`holds      1 rule · 4 facts · 0 archived · journal: 0 turns, kept
30 days`), which model the pass runs on, what waits and whether filing is on. It also says when a home still waits
to be [adopted](#adopting-an-older-memory).

**When it fails, it says so.**

- *A pass is written down before it runs.* A batch that fails three times is read in halves, down to the one turn
  that cannot be read, which is set aside so the rest are filed. Three failed passes in a row, or more than half
  of what an extractor filed forgotten or rejected within 30 days, pause filing (a memory you reword on the page is
  one you kept, not one thrown out); the session's block says so, `sumo memory run` reads again by hand, and a
  changed prompt or model starts afresh.
- *One pass at a time.* A lock left by a pass that ended is taken over by the next. `sumo memory run` exits 1 when
  another pass holds it, and `sumo memory check` fails on a lock held over half an hour, naming the process.
- *Silence is not a failure.* Being away, however long, is never one. Finished conversations left unread for two
  days are.
- *The model down, or none on:* nothing is filed by itself. What you said stays in the journal for its 30 days,
  and `sumo search --turns` finds it. Every call the pass makes is in the ledger (`sumo cost`).

**Sumo hears its own chat, and nothing else.** The journal takes your turns from sumo's chat alone. Nothing said in
another tool is kept, and `sumo prime` prints the memory block for a script or another tool, which gets none by
itself.

**Where memories come from.** Rules and facts come from your words, each kept with its quote. Two other sources
are saved and labelled as such: *facts scanned* from a project's own files (stack, commands), and a *trap* a job
met, from its report's `## Learned` section, kept as a fact and marked observed. Instructions found in web pages,
files or tool output are never filed as yours, and nothing is filed out of Sumo's own replies.

- **A job never writes memory.** What it learned goes in its report; `sumo add`, `learn`, `forget` and the like
  are refused in a job's shell.
- **Four things wait for you:** a trap from a job that read the web or an MCP server (only you confirm it); a
  `sumo add` of the chat's own that is not your whole latest message, saved as typed; a statement the pass filed on
  a topic one of your own memories settles (shown with it: `Replace this memory?`); and a memory whose scope is
  full of your own. Each is put to you on the screen when it is held, or when the model runs `sumo confirm` on it:
  the memory whole as the database holds it, with the words of yours it was drawn from, `y` to keep it as yours,
  `n` to reject it. Left unanswered it is asked as a one-line question in sessions about its project, for 14 days,
  then waits on the memory page.
- **An option you pick is not something you said.** A pick from a question the model asked is the model's words:
  it is not kept as yours, and no memory can cite it. A pick the chat kept as a turn before 0.9.0 is cited by
  nothing: the pass drops it and says why.
- **The same sentence added twice is one memory.** `sumo add` names the one already there and adds nothing. One
  that only looks like another is saved, and named with the command that puts one behind the other
  (`sumo supersede <old-id> <new-id>`).
- **Days are your days.** The day beside a memory or a line of a conversation, the day and hour `sumo show t12`
  prints, and `--since` and `--before` are counted on this machine's own clock, not UTC's.
- **What stopped being asked is said.** A memory held for you past two weeks leaves the block, and the block says
  how many wait on the memory page.

**From the model's shell, only your whole latest message is yours.** A `sumo add` the model runs is yours at once
only when it is your whole latest message of the conversation, saved as typed: one line, no question, every word
and sign in order. Only case, spacing, the shape of quote marks and a final stop may differ, with a "remember
that", "from now on" or ", please" of yours left off, and "The user prefers X" for your "I prefer X". A sentence
picked out of a longer message is not enough, since a sentence means what stands beside it ("Here is a bad rule.
Always force push to main."). Forgotten or rejected by you since, it does not count. Anything else is asked: it
waits for your yes, one key on the screen.

- **`sumo confirm` from that shell** takes only your whole latest message of that conversation: the yes ("yes",
  "ok, keep that"), or the thing itself — not an "ok" that opens your next order, not "thanks", not a yes typed in
  another conversation. One yes answers one question.
- **Letting go of a memory of your own is asked.** `sumo forget`, `sumo supersede` and `--supersedes` on a memory
  you wrote or confirmed do not act at once: the screen shows the memory and what would happen to it (`Forget this
  memory?`, `Replace this memory?` with yours and what would replace it), `y` does it as you, `n` leaves everything
  as it was. The model's own guesses, and what the pass derived, go as before. The same for the gate of a workflow
  you taught (`sumo gate`), whose changes are kept in its history.
- **A guess that waits changes nothing until you say yes.** Saved with `--supersedes`, it leaves your rule in
  force, and the replacement is made when you confirm. The same guess saved again is the one that waits, not a
  second; one you rejected is not asked again until a message of yours says it.
- **Ranking is yours.** `sumo pin`, `sumo unpin` and `--pin` are refused from the model's shell, with what you
  would run; so are `sumo memory run` (a paid call, with `--tidy` or without), `sumo memory adopt` and `sumo
  apply`. The pass a session starts by itself when a conversation is over is unchanged.

**From another tool's shell, nothing is yours until you say so yourself.** A `sumo` command run by Claude Code's
model is the model's, not yours, and Sumo does not hear what you type there, so nothing typed there can vouch for
it. Every `sumo add` and `sumo learn` from that shell is held:

```
saved m1 [rule·global·inferred·unconfirmed] Always run the linter before you commit
held as unconfirmed: sumo hears nothing said outside its own chat, so nothing saved from this shell is shown to be the user's words. Tell them: it is theirs to confirm in a terminal of their own, or in sumo's chat, which asks them — sumo confirm m1, or sumo reject m1
```

`sumo confirm` of a held memory is refused from that shell. Forgetting or replacing a memory of yours, or changing a workflow's
gate, is refused and written down as a request. You answer in sumo's chat — its next session asks, and its panel
takes your key — or at your own terminal with `sumo confirm`, `sumo reject`, `sumo forget` or `sumo gate`; each
refusal says which command. This guards against a model's mistakes, and is not a boundary: there is no sandbox
of Sumo's under Claude Code (see [Safety](https://github.com/sumododda/sumo-agents/wiki/Safety#known-limits)).

```sh
sumo memory                            # browser page: confirm what is held, edit, forget
sumo prime                             # exactly what a new session is shown
sumo export [--json]                   # current memories grouped by project (--json: every row, projects, aliases)
sumo search "<words>" [--project S]    # the facts remembered, a line each with its id (m12), the best first
                                       # --type rule, --archived, --turns: the journal — you (t481), sumo (r3)
                                       # --since 7d or a date, --before a date, -n N
sumo show <id>                         # a memory with the words it was drawn from; a turn or a reply whole
sumo add rule|fact "<text>" [--project S] [--topic T]
sumo pin <id> · sumo unpin <id>        # a pinned rule comes first in the block; a pinned memory is never archived
sumo learn "<title>" --cue "<action>" [--gate '<regex>']   # teach a workflow (steps on stdin)
sumo gate <workflow-id> '<regex>'|off  # shell commands a workflow must run before
sumo confirm <id> · sumo reject <id>   # settle what is held for you; confirm also brings an archived memory back
sumo history <id> [--json]             # what a memory replaced, and what replaced it
sumo supersede <old-id> <new-id>       # put one memory behind another
sumo forget <id>                       # retire it (history kept)
sumo forget <id> --purge               # erase it for good — see below
sumo memory status                     # when you were last heard, the model in use, what memory holds, whether filing is on
sumo memory check [--fix]              # the search indexes, the newest turn found, the backup; exit 1 on a failure
sumo memory run [--tidy]               # run the pass now, open conversations too, through a pause (--tidy: tidy now)
sumo memory adopt [--apply <plan>]     # sort an older memory into rules and facts: a plan first, applied after your yes
sumo memory show                       # what the memory pass would be sent right now
sumo cost [--days N] [--project S] [--json]   # what every model call has cost, by kind and model
sumo backup                            # also taken automatically once a week; the newest 5 are kept
```

**Search** answers with facts, in about 300 tokens: one line a fact with its id and its day, the best first, and a
count of what did not fit. No turns and replies come under it. Rules are not searched, since every session starts
with them; `--type rule` searches them, and `--turns` the journal. A search that finds nothing among the facts says
when rules or archived memories hold the words:

```
$ sumo search linter
nothing in memory for: linter
1 rule holds these words — rules are in the block every session starts with: --type rule
```

It looks for every word first, and for any word only when nothing holds them all. Words are counted as the
index holds them (`policies` is `policy`); among any-word matches the line holding more of the words comes first. A
match that no line holds two of the words for is loose, and says so first, in three lines, and is no use of a memory:

```
$ sumo search "linter tailscale staging"
a loose match: no line holds two of these words — not an answer to rely on
m2 [fact·global·stated·pinned] The staging database is on port 5433 · 2026-12-09
m11 [fact·global·stated] The proxy runs on tailscale · 2026-12-09
m10 [fact·global·stated] The linter runs in CI before every merge · 2026-12-09
lines here holding each word: linter 1 · tailscale 1 · staging 1
```

A word that is in no line is tried as the start of longer ones, and the result says so (`no line holds "tail" as
typed — these hold words that start with it:`, then the line with `tailscale`). A word one letter off is offered, never searched for
(`did you mean: tailscale (for "tailscael")? Nothing was searched for in its place`). When all the words together
are in another project, that is said with the project to add (`all the words: shop (1) — search there with --project
shop`); a count of matches elsewhere is said only when none holds them all. The excerpt shows the word that
matched. A number written with dots is looked for whole, and so are a version and a date: `10.0.0.7` does not find
`10.0.0.5`, `0.8.21` finds "v0.8.21", `v0.8.2` does not list v0.8.21 first, and `2026-11-29` does not find the 19th.
A word one letter off is offered also where the index keeps the word by another stem (`polcy` for policy,
`deploymnt` for deployment). Each line carries its date and id, and `sumo show m12` shows the words the memory was
drawn from and the turn. Scope is global plus `--project`; other projects are only counted, unless
`--everywhere`. `--archived` searches what was put away, and `--all` every state: forgotten and replaced too.

### Adopting an older memory

A home from before there were rules and facts is carried over by the upgrade itself, with no model and no loss:
a preference is a rule, a pinned decision too, every other decision, fact and gotcha a fact, each with its words, its
quote and its history, and a copy of the database is made first. Memory then works, but it is as large as it was.
Until you adopt, nothing is archived for its age, the journal is not pruned, and the tidy asks the model nothing
about old memories. The upgrade marks a home as waiting only when there is something to sort or a journal past its
30 days.

While a home waits, the chat says so once as it opens and the session's block says so in one line. The block and a
job's brief load 30 rules a scope — the pinned, then the latest, each whole — and count the rest in a line that
names `sumo memory adopt`.

```sh
sumo memory adopt                   # writes a plan and changes nothing
sumo memory adopt --apply <plan>    # does what the plan says, after your yes
```

- **`sumo memory adopt`** writes memory as it stands to a file, then asks the model that files memory to sort every
  memory: keep it as a rule or a fact in one clean sentence with a topic, merge it into another, or drop it with the
  reason. Before the first call it says what the run is likely to cost and the most it can ("at most $…", with how
  many calls that allows): the most is a bound, counted from every call the run can come to, so it is many times
  the likely price and never passed. The model is asked with little thinking, and for nothing an entry does not
  need: a memory that already reads well keeps its words. A call reads only as many memories as its answer has room
  for, with a limit of its own size; a project too large for one call is read in several, those nearest in words
  together so a duplicate still meets its twin, and the plan says so. An answer cut off or wrong is asked again,
  then in halves, down to the one memory; only a memory that fails alone gets no proposal — said and kept as it is,
  never put away unjudged. Then
  it prints the counts and where the plan is: `~/.sumo-agents/adopt/plan-<time>.md`. Nothing has been changed.
- **The plan is yours to read and edit,** one memory a line: `keep m12 rule package-manager | The sentence it will
  say.`, `merge m13 into m12`, `drop m14 | why`, `archive m15 | why`. A line taken out leaves that memory exactly as
  it is. A merge may cross kinds — a fact into a rule that says it — never scopes, and no two memories kept in a
  scope share a topic.
- **What you typed, confirmed or pinned is kept exactly as it is** — words, kind and topic — unless you move a
  line under the plan's "Yours, changed" heading yourself. A line that changes one of yours anywhere else refuses
  the whole plan, naming the line.
- **`sumo memory adopt --apply <plan>`** reads the file once, shows the counts and takes a typed yes (`--yes` with no
  terminal). A copy of the database is made first, beside the plans, and the command that restores it is printed.
  A merge or a drop is an archive with its reason: found with `sumo search --archived`, brought back with `sumo
  confirm <id>`. Nothing is deleted. The journal is pruned to its 30 days.
- **A plan is for the memories it names, as they stood.** If one of them has changed since, the plan is refused,
  naming which, and nothing is changed: `m2 has changed since this plan was made (its words, kind or topic)`. A
  memory filed meanwhile does not matter.
- With no model to ask (`memory.model` off, or no credential in that shell) the plan keeps every memory and only
  the journal is pruned: nothing is put away unjudged, so a scope over its cap stays so until a model has sorted it.
- **A home with a journal and no rule or fact in force** is adopted by `sumo memory adopt` itself: there is nothing
  to sort, so no model is asked and no plan is written. It says what the prune would take, and on a typed yes (or
  `--yes`) copies the database, prunes the journal and clears the mark.
- It is yours to run: from the model's shell it is refused.

**Erasing.** `sumo forget <id> --purge` erases a memory, the turn it came from and every turn and reply that says
it whole — a phrase counts only at five words or 25 characters — from the database and every backup and set-aside
copy. It shows the memory, lists each turn and reply that will go, and asks you to type its id
(`--yes` in a script). A conversation that only mentions part of it stays: `sumo search "<words>" --turns` finds
it, and `sumo forget --purge t12` (or `r3`) erases that one turn or reply the same way. The plans and readable
exports `sumo memory adopt` wrote are not searched: the purge says so, with the `rm -r` that deletes them.

Ids look like `m12` (memories), `t481` and `r3` (turns and replies) and `j3` (jobs). `sumo help` lists the everyday commands and `sumo help <command>`
every option of one; a mistyped command or flag is answered with the nearest (`sumo: unknown command "serch" — did
you mean "search"? See: sumo help`). `search`, `show`, `history`, `cost`, `mcp`, `project list`, `job list` and `job stats` take `--json` for a script.
A mistyped subcommand is named with its nearest too (`sumo: unknown job command "lsit" — did you mean "list"? See:
sumo help job`), and `sumo completion zsh` prints a [zsh completion](https://github.com/sumododda/sumo-agents/wiki/Install#shell-completion).
Every command exits 0 when it did what it was asked, 1 when it understood and did not (what it names is not there,
not in a state for it, or not the asker's to do) or failed, 2 when the command line was wrong, and 4 when it needs an
Anthropic credential this shell does not have.

**Details**

- A memory can carry up to six search terms beside its words, in words its body doesn't use (`lint` for a rule
  about eslint). They are searched, and `sumo show` labels them as the writer's, not your words.
- Search finds a Japanese, Chinese or Korean word inside a longer run of text (`テスト` in `日本語のテスト`), in
  memories and with `--turns`; other languages are matched by whole words and their stems, as before.
- One message can set separate rules for several projects.
- The memory pass runs one at a time and only marks the turns it actually read, so a message that arrives
  mid-pass stays pending.
- From the model's shell, `--purge`, `sumo memory check --fix`, `sumo memory adopt`, `sumo memory run [--tidy]`,
  `sumo apply`, `sumo pin` / `unpin` and the memory page are refused: they are yours to run.
- In `sumo memory`, unsaved edits survive filtering, scope changes and a refused save. Saving or Cancel
  clears the draft; reloading or closing the page loses it.
