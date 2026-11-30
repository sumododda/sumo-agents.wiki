## Projects

Mention a project the way you normally would. The first time, Sumo finds it on disk, confirms the path with
you and registers it. Any name it had to look up becomes an alias. Started inside a registered project, the chat
works there from the start.

Each project gets a **card**: path, stack, commands, your rules for it and known gotchas. The card is added to
the conversation the first time the project comes up, its facts read again first when a file they come from has
changed, appeared or gone, or the scan is a week old (a swap file or an editor's save of something else in the
folder does not count). It carries the project's waiting questions too, when the session did not start in its
folder. It also lists what is *missing*, e.g.
`not set up here: a lint command, a CI workflow`, so "nothing failed" is never mistaken for "it was
checked". A `check` script or Makefile target counts as the project's gate and stands in for test and lint.

The card shows a rule whole or names it (`rule m301 (sumo show m301)`, for one too long for a line), never half a
sentence: a rule cut mid-sentence can say its opposite. Within a kind, pinned memories come first, then what was
said in the last 14 days, then what was used last — found by a search, or handed over before a question. Being on the
card is not use: it counts a line once, the first time it shows it, so the rules already there do not hold their
place for ever and a rule said this week reaches the card. A name that is an ordinary word (`api`, `app`, `docs`,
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

Memory is two layers. The **journal** keeps everything you say and every final answer, whole and as said, secrets
redacted (up to 64,000 characters each; slash commands are not stored). **Memories** are the short statements a
session starts with. A memory is either yours — what you told Sumo to remember, confirmed or edited, kept word for
word and never rebuilt — or *derived*: drawn from the journal by one background pass, the **memory pass**, each
citing the turn it came from and marked with the extractor that drew it (the prompt, the model and the rules,
as a short version).

The pass reads a conversation once, when it is over: ended, or silent for 30 minutes. A session starting or ending
starts it; so does creating a job, which reads the conversation still going on so a rule said a minute ago reaches
the brief. A turn ending starts nothing. It runs on the local model unless `memory.model` says otherwise, one pass
at a time, a few conversations a pass, and does what is due:

- **Filing,** every time. The model points at a turn and quotes it; code looks for those exact words in that turn,
  and the memory is the whole sentence they sit in, as you typed it. The model writes no sentence that is kept.
  What cannot be found in your words is dropped and counted — nothing is kept as a guess. Also dropped: a quote
  over 40 words, a sentence over 300 characters (it stays in the journal, where search finds it), a line inside a
  code block or quoted with `>`, anything but the first and last line of a message of three lines or more (the
  middle is usually a paste), a request for work ("fix the login bug", "make the button blue"), and a bare
  agreement ("ok do that"). A condition makes a request a rule again ("run the tests before pushing"). What you
  forgot or rejected is not filed again from the same conversation; say it again later and it is yours again. Only
  your letting go keeps a statement out: one a rebuild let go can be filed again.
- **A fact that changed.** A new statement that looks like a memory already there ("slate uses pnpm", then "slate
  uses bun") is put to the local model as a pair: the same thing is not filed twice, a replacement retires the old
  one (history kept), a conflict is raised for you. The pass never replaces a memory you wrote yourself: both
  stand and you are asked. A pass that would retire more than ten memories, or more than a quarter of the global
  ones or of one project's, is a rewrite: none of its replacements is taken.
- **Tidying,** once a week (counted from the oldest memory if there was no tidy yet), and made again in a few calls
  until it has caught up with what was said since (five calls at most for each step: one call a week once left most
  rules unchecked and most memories without search terms). It reads memory only, never
  the conversations again: it fills in search terms and a topic for memories that have none, checks each new rule
  once against the others where it applies, so two that say one thing in words no pair shares ("I prefer short
  answers" and "keep your replies brief") are found, and judges pairs that share words, each pair side by side
  and once. What says one thing or cannot both be true is raised for you to settle; the tidy retires nothing. It
  runs on the local model only. A tidy that fails is not tried again by itself for six hours; `sumo memory run
  --tidy` tidies now.

**When it fails, it says so.**

- *A hook that cannot write* (a busy database, any error) puts the event in a spool, `~/.sumo-agents/spool/`, and
  the next event that gets through replays it. A line that fails three times is set aside, kept and counted; one
  set aside while the spool is being read is never lost.
- *A pass is written down before it runs.* A batch that fails three times is read in halves, down to the one turn
  that cannot be read, which is set aside so the rest are filed. Three failed passes in a row, or more than half
  of what an extractor filed forgotten or rejected within 30 days, pause filing (a memory you reword on the page is
  one you kept, not one thrown out); the session's block says so, `sumo memory run` reads again by hand, and a
  changed prompt or model starts afresh.
- *One pass at a time.* A lock left by a pass that ended is taken over by the next. `sumo memory run` exits 1 when
  another pass holds it, and `sumo memory check` fails on a lock held over half an hour, naming the process.
- *Not being heard is a failure; silence is not.* When sumo commands are run from Claude Code and no turn has
  come from it for a day (its hook lines are gone), `sumo memory status`, `sumo memory check` and `sumo doctor`
  fail, the session's block says so, and the command itself says it once a day. Being away, however long, is
  never a failure. `sumo help hooks` prints the lines to add to Claude Code's settings; Sumo never edits them, and
  memory is never drawn from Claude Code's transcript files — the reply arrives in the hook's own event.
- *The local model down:* the pass retries on the cheapest API model that is on, if a credential is set — two
  calls at most in a pass nobody asked for — and the block and the status say the fallback was used. Every call to
  a hosted model is in the ledger (`sumo cost`). With no model at all, the journal and search keep working.

**Where memories come from.** Rules and preferences come only from your words, quoted. Two other kinds are
saved and labelled as such: *facts scanned* from a project's own files (stack, commands), and *gotchas*
(traps) observed while working, from the assistant's replies or a job's `## Learned` section. Instructions
found in web pages, files or tool output are never filed as yours.

- **A job never writes memory.** What it learned goes in its report; `sumo add`, `learn`, `forget` and the like
  are refused in a job's shell.
- **Two things wait for you:** a trap from a conversation that read the web or an MCP server (only you confirm it),
  and a `sumo add` of the chat's own that is not your whole latest message, saved as typed. Each is put to you on the screen when it is held,
  or when the model runs `sumo confirm` on it: `Keep this in memory?`, the memory whole as the database holds it,
  `y` to keep it as yours, `n` to reject it. Left unanswered it is asked as a one-line question in sessions about
  its project, for 14 days, then waits on the memory page. A notice about two memories (a look-alike, a clash) is
  asked for two weeks from the day it was raised and on three different days at most — a day counts once, however many sessions start on it — then it waits on
  the memory page too.
- **A gotcha nobody uses is let go.** One observed while working (not one you added), unpinned and never shown
  or found in 45 days, is forgotten when a session starts; `sumo history` still has it.
- **An option you pick is not something you said.** A pick from a question the model asked is the model's words:
  it is not kept as yours, and no memory can cite it. A pick the chat kept as a turn before 0.9.0 is cited by
  nothing: the pass drops it and says why.
- **The same sentence added twice is one memory.** `sumo add` names the one already there and adds nothing.
- **Days are your days.** The day beside a memory or a line of a conversation, the day and hour `sumo show t12`
  prints, `--since` and `--before`, and the three days a notice is asked on are counted on this machine's own
  clock, not UTC's.
- **What stopped being asked is said.** A memory held for you past two weeks, or a notice past its three days,
  leaves the block, and the block says how many wait on the memory page. A notice about a project's rule and one
  that holds everywhere is asked with the project's card, also in a session started elsewhere.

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
  would run; so are `sumo memory run --tidy` and `sumo apply`.

**Claude Code's shell is the model's shell.** A `sumo` command Claude Code's model runs is held to the same rules
as Sumo's own chat. Your whole latest message, heard through the hooks, is yours; anything else is asked in the
block and confirmed after your yes in the conversation:

```
saved m1 [pref·global·inferred·unconfirmed] Keep replies short
held as unconfirmed: nothing the user typed lately says this, so it is theirs to confirm — sumo confirm m1, or sumo reject m1
only the user's whole latest message, saved as typed, is theirs at once — anything else is asked
```

Asked to forget or replace a memory of yours, or to change a workflow's gate, it is refused; the request is kept
and shown in the block, and the same command passes once your whole next message is a yes — or the command itself,
"forget m1". A guess the block asks about in a later conversation can be confirmed there. What you type after `!`
in Claude Code has no terminal either and is treated the same: say yes in the conversation, or run it in a terminal
of your own (`sumo help hooks`). This guards against a model's mistakes, and is not a boundary: there is no sandbox
of Sumo's under Claude Code (see [Safety](https://github.com/sumododda/sumo-agents/wiki/Safety#known-limits)).

```sh
sumo memory                            # browser page: confirm what is held, edit, forget
sumo prime                             # exactly what a new session is shown
sumo export [--json]                   # current memories grouped by project (--json: every row, projects, aliases)
sumo search "<words>" [--project S]    # one search: memories (m12), then conversations — you (t481), sumo (r3)
                                       # --since 7d or a date, --before a date, -n N, --turns: conversations only
sumo show <id>                         # a memory, a turn or a reply whole, with what was said around it
sumo add <type> "<text>" [--project S] # types: preference, fact, decision, gotcha
sumo pin <id> · sumo unpin <id>        # pinned comes first where room is short: the card, the session's block
sumo learn "<title>" --cue "<action>" [--gate '<regex>']   # teach a workflow (steps on stdin)
sumo gate <workflow-id> '<regex>'|off  # shell commands a workflow must run before
sumo confirm <id> · sumo reject <id>   # settle what is held for you
sumo history <id> [--json]             # what a memory replaced, and what replaced it
sumo supersede <old-id> <new-id>       # put one memory behind another
sumo forget <id>                       # retire it (history kept)
sumo forget <id> --purge               # erase it for good — see below
sumo memory status                     # heard and from where, the model in use, what waits, whether filing is on
sumo memory check [--fix]              # the search indexes, the newest turn found, the spool, the backup; exit 1 on a failure
sumo memory run [--tidy]               # run the pass now, open conversations too, through a pause (--tidy: tidy now)
sumo memory rebuild [--dry-run]        # read the journal again with today's extractor; --dry-run only shows the difference
sumo memory eval                       # score search and the extractor on your own history
sumo memory show                       # what the memory pass would be sent right now
sumo cost [--days N] [--project S] [--json]   # what every model call has cost, by kind and model
sumo backup                            # also taken automatically once a week; the newest 5 are kept
```

**Search** looks for every word first, and for any word only when nothing holds them all. Words are counted as the
index holds them (`policies` is `policy`); among any-word matches the line holding more of the words comes first. A
match that no line holds two of the words for is loose, and says so first, in three lines, and is no use of a memory:

```
a loose match: no line holds two of these words — not an answer to rely on
m2 [pref·global·stated] always run the linter before you commit · 2026-11-29
m4 [fact·global·stated] the proxy runs on tailscale · 2026-11-29
m3 [fact·global·stated] cache policies are set by the proxy · 2026-11-29
lines here holding each word: linter 1 · proxy 2
```

A word that is in no line is tried as the start of longer ones, and the result says so (`no line holds "qwen" as
typed — these hold words that start with it:`, then `Qwen3-4B`). A word one letter off is offered, never searched for
(`did you mean: tailscale (for "tailscael")? Nothing was searched for in its place`). When all the words together
are in another project, that is said with the project to add (`all the words: shop (1) — search there with --project
shop`); a count of matches elsewhere is said only when none holds them all. The excerpt shows the word that
matched. A number written with dots is looked for whole, and so are a version and a date: `10.0.0.7` does not find
`10.0.0.5`, `0.8.21` finds "v0.8.21", `v0.8.2` does not list v0.8.21 first, and `2026-11-29` does not find the 19th.
A word one letter off is offered also where the index keeps the word by another stem (`polcy` for policy,
`deploymnt` for deployment). Each line carries its date and id, and `sumo show m12` names the turn the memory was
drawn from (`from: t481`). Scope is global plus `--project`; other projects are only counted, unless
`--everywhere`.

**Rebuild and eval.** `sumo memory rebuild` shows what today's extractor would add and which derived memories it
would no longer file, then files the first and lets go the second, history kept (`--since`, `--limit N`
conversations; each batch is a model call). It never touches what you said to remember, confirmed or pinned, and
keeps a memory that replaced another. `sumo memory eval` runs again the searches that once found nothing, leaving
out the questions Sumo itself once recorded as misses (`left out: N that were questions sumo was about to ask, not
searches`), and replays the extractor on turns behind memories you threw out (they must stay out) and behind ones you stated
(they must be kept); it exits 1 when this extractor scores below the last other one.

**Erasing.** `sumo forget <id> --purge` erases a memory, the turn it came from and every turn and reply that says
it whole — a phrase counts only at five words or 25 characters — from the database, every backup and set-aside
copy, and the spool. It shows the memory, lists each turn and reply that will go, and asks you to type its id
(`--yes` in a script). A conversation that only mentions part of it stays: `sumo search "<words>" --turns` finds
it, and `sumo forget --purge t12` (or `r3`) erases that one turn or reply the same way.

Ids look like `m12` (memories), `t481` and `r3` (turns and replies) and `j3` (jobs). `sumo help` lists the everyday commands and `sumo help <command>`
every option of one; a mistyped command or flag is answered with the nearest (`sumo: unknown command "serch" — did
you mean "search"? See: sumo help`). `search`, `show`, `history`, `cost`, `mcp`, `project list`, `job list` and `job stats` take `--json` for a script.
A mistyped subcommand is named with its nearest too (`sumo: unknown job command "lsit" — did you mean "list"? See:
sumo help job`), and `sumo completion zsh` prints a [zsh completion](https://github.com/sumododda/sumo-agents/wiki/Install#shell-completion).
Every command exits 0 when it did what it was asked, 1 when it understood and did not (what it names is not there,
not in a state for it, or not the asker's to do) or failed, 2 when the command line was wrong, and 4 when it needs an
Anthropic credential this shell does not have.

**Details**

- Corrections that differ by one word or a case-sensitive name are kept as separate statements. Similar
  memories, and two that cannot both be true, are raised for you to settle in a session about their project (in
  any session, when both are global).
- A memory can carry up to six search terms beside its words, in words its body doesn't use (`lint` for a rule
  about eslint). They are searched, and `sumo show` labels them as the writer's, not your words.
- Search finds a Japanese, Chinese or Korean word inside a longer run of text (`テスト` in `日本語のテスト`), in
  memories and with `--turns`; other languages are matched by whole words and their stems, as before.
- When the memory block runs out of room, what has gone unused longest is left out first. A search still finds
  it, and being found brings it back.
- One message can set separate rules for several projects.
- The memory pass runs one at a time and only marks the turns it actually read, so a message that arrives
  mid-pass stays pending.
- From the model's shell, `--purge`, `sumo memory rebuild` (without `--dry-run`), `sumo memory check --fix`,
  `sumo memory eval`, `sumo memory run --tidy`, `sumo apply`, `sumo pin` / `unpin` and the memory page are refused:
  they are yours to run. A `--dry-run` from there reads only the
  newest five conversations (unless `--limit` says), and never on a hosted model.
- In `sumo memory`, unsaved edits survive filtering, scope changes and a refused save. Saving or Cancel
  clears the draft; reloading or closing the page loses it.
