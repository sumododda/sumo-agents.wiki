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

Everything you type is stored as you typed it, secrets redacted (a message over 4,000 characters is cut; slash
commands are not stored). One background pass, the **memory pass**, turns it into memory. It runs at session
start and end, before a job is created, and after a turn once a message reads like a lasting rule ("always",
"never", "from now on", "remember" …), three turns are waiting, or five minutes have passed. It runs on the
local model unless `memory.model` says otherwise, one pass at a time, and does what is due:

- **Filing,** every time. It proposes memories, and code checks every statement credited to you against your
  exact words: one it can tie to them is saved silently. One it can't is held as a guess and asked as a one-line
  question when a session starts, but only when it is about something you typed, and never twice. A guess about
  a project is asked only in sessions about that project — at the start of one opened in its folder, or with its
  card the first time the chat names it — and only for 14 days; then it waits on the memory page. A one-off
  request ("fix the login bug", "make the button blue", "rename the config file", "tell me if it passes") is not
  filed as a rule: the model is told not to, and code turns away what reads like one. Code reads narrowly, so a
  rule is never lost: a condition ("before pushing", "every new file") makes it a rule, and a longer sentence about
  "the X" is left to the model.
- **Tidying,** once three finished conversations (ended, or idle for 2 hours) are waiting, or a week has passed
  since the last tidy (counted from the oldest memory if there was none). Code picks pairs of memories in the same
  scope that share three words, or two and a topic or search term, the best ten at a time, and the local model
  labels each: the same thing, one replacing the other, a conflict, or unrelated. A pair that says one thing or cannot both be true is raised for you to settle; the
  labelling retires nothing, and a pair is asked about once. Weekly, it also fills in search terms and a topic for
  memories that have none. Then it reads the waiting conversations side by side, beside up to 60 memories (those
  related to what was said, a slice of the oldest that moves on each pass, and the newest), for contradictions,
  repeated corrections and routines worth naming. Every new rule is also checked once against the others where it
  applies, so two that say one thing in words no pair shares ("I prefer short answers" and "keep your replies
  brief") are raised for you the same way. A pair the model names by number while reading — and a small model can
  name the wrong one — is judged again on its own, the two memories side by side, before it is put to you; one judged
  unrelated is dropped and not asked again. It never files again what
  the filing already took from the same sentence. Pairs and search terms are the local model's alone: on an API
  model the pass skips them. A tidy that fails is not tried again by itself for six hours, so a local model that is
  down never turns every turn into a failed pass; `sumo memory run --tidy` tidies now, whatever is due. A pass that would retire more than ten
  memories, or more than a quarter of the global ones or of one project's, is a rewrite: none of its
  replacements is taken.

**Where memories come from.** Rules and preferences come only from your words, quoted. Two other kinds are
saved and labelled as such: *facts scanned* from a project's own files (stack, commands), and *gotchas*
(traps) observed while working, from the assistant's replies or a job's `## Learned` section. Instructions
found in web pages, files or tool output are never filed as yours.

- **A job never writes memory.** What it learned goes in its report; `sumo add`, `learn`, `forget` and the like
  are refused in a job's shell.
- **What a job learned while reading the web or an MCP server waits for you.** Its gotchas are held for you to
  confirm, not saved.
- **A gotcha nobody uses is let go.** One observed while working (not one you added), unpinned and never shown
  or found in 45 days, is forgotten when a session starts; `sumo history` still has it.
- **The chat's own `sumo add` is checked too.** A statement nothing you typed lately says is held for you to
  confirm, not saved as yours.
- **An option you pick** when the chat asks you something is kept with its question, as if you had typed it.

```sh
sumo memory                            # browser page: confirm guesses, edit, forget
sumo prime                             # exactly what a new session is shown
sumo export [--json]                   # current memories grouped by project (--json: every row, projects, aliases)
sumo search "<words>" [--project S]    # search memories (--since 7d or a date, --before a date, -n N)
sumo search "<words>" --turns          # search what you literally typed
sumo add <type> "<text>" [--project S] # types: preference, fact, decision, gotcha
sumo learn "<title>" --cue "<action>" [--gate '<regex>']   # teach a workflow (steps on stdin)
sumo gate <workflow-id> '<regex>'|off  # shell commands a workflow must run before
sumo confirm <id> · sumo reject <id>   # settle a pending guess
sumo history <id>                      # what a memory replaced, and what replaced it
sumo forget <id> [--purge]             # retire it (history kept); --purge erases it, its source turn and every copy —
                                       # backups and set-aside databases — after you type its id (--yes in a script)
sumo memory status                     # the memory pass: its model, what waits, when it last ran and tidied, what it cost
sumo memory run [--tidy]               # run the memory pass now (--tidy: tidy now too)
sumo memory show                       # what the memory pass would be sent right now
sumo cost [--days N] [--project S]     # what every model call has cost, by kind and model
sumo backup                            # also taken automatically once a week; the newest 5 are kept
```

`sumo scribe` and `sumo dream`, the two passes this one replaced, now only name these commands.

Ids look like `m12` (memories) and `j3` (jobs). `sumo help` lists the everyday commands and `sumo help <command>`
every option of one; a mistyped command or flag is answered with the nearest (`sumo: unknown command "serch" — did
you mean "search"? See: sumo help`). `search`, `show`, `project list` and `job list` take `--json` for a script.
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
  mid-pass stays pending. A tidy files first, and skips conversations not yet filed.
- In `sumo memory`, unsaved edits survive filtering, scope changes and a refused save. Saving or Cancel
  clears the draft; reloading or closing the page loses it.
