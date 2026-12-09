## Using the chat

Run `sumo chat` and talk. Started inside a registered project, the chat works there from the start. Piped input
(`echo … | sumo chat`) prints plain lines instead of the full screen.

### Commands

| Command | What it does |
|---|---|
| `/fix`, `/feature`, `/review` | Load that [coding guide](https://github.com/sumododda/sumo-agents/wiki/Jobs#coding-guides) for this message. Alone, with no words after it, each says what it needs and sends nothing. |
| `/model [model] [effort]` | Show or set the chat model, e.g. `/model opus high`, `/model haiku`, `/model auto`; it answers as the status line says the route (`opus · high`). Tab after `/model ` lists the models with what each is for, the one in use marked `(current)`, and then the efforts. A new effort on the same model keeps the cache (it is said in the conversation); a new model costs one uncached turn. On auto the route is held: it goes up at once and comes down only after three lower picks in a row, unless the cache has gone cold (five minutes) or the conversation is small (under 20k tokens), where a switch costs next to nothing; a turn of four words or fewer on one line is a follow-up: the router is asked, and the route may go up but never down (`kept: follow-up` on the status row). A chat on auto that already has a route stays on it when the sorter cannot answer (`kept: not sorted`). After `/new` the first message is routed afresh. A model's name typed in a turn is not read as the task. The model is told which model and effort it runs on whenever that changes, so "which model are you?" gets a true answer. |
| `/new`, `/clear` | Start a fresh session. The old one scrolls up; it is not wiped. Refused while a background job is at work. |
| `/handoff` | The model writes a hand-off of this session, and a fresh one starts from it (see [below](#context-and-sessions)). |
| `/resume [id]` | Without an id, list saved sessions (newest first, heavy ones marked) and say how to open one. With one, reopen it and redraw its last five turns as you typed them — `/fix …` as the command, `!ls` as the line with what it printed, and no job's report as your words; that is refused while a background job is at work. |
| `/undo` | Put back the files the editor changed in the last turn that changed any; again for the turn before. Every file is checked first against what the editor last wrote, by what it holds: one changed since (by you, the shell, a formatter) keeps the whole turn and is named. Put it back and `/undo` again, or just `/undo` again: that lets the turn go, keeps your file as it is, and reaches the turn before. A file rewritten in place with the same content (`sed -i`, an editor's safe save) is no change. An undo cut off halfway goes on from there. Changes made through the shell are not tracked. |
| `/diff` | Every file the editor has changed in this session, drawn as edits are: a file it made by its top, one that is gone as `Delete(file) −N`, one it changed a region at a time — what went and what came there, at the line it is on now, with a line of what stayed on either side. It starts from the session's start, kept apart from the twenty turns `/undo` walks back, so a file edited in the first turn is still there in the thirtieth. A file changed by more than 1000 lines is said to be, without a count. A start that was not kept is said with the bound that kept it out: a file over 1.0 MB, or a session already holding 16.0 MB of them. A turn undone is no longer in it; like `/undo`, it does not see what the shell changed. |
| `/copy` · `/copy code` · `/copy 2` | Copy the last reply, or its last code block, to the clipboard exactly as written. A number goes further back. |
| `/context` | How full the context is, and what the session has done and cost: its turns and tool calls, on any model, then tokens and dollars by model. Piped too. |
| `/export [path]` | Write the conversation to a Markdown file: the path given, or `~/.sumo-agents/exports/`. It never writes over a file that is there: it names the file and asks for another name, or a folder. |
| `/thinking on` · `off` | Show or hide the model's thinking under the working line. |
| `/memory` | Open the memory in your browser: rules, facts, and what is held for you, each held memory with the words of yours it was drawn from and what a yes would replace. To tidy it now, run `sumo memory run --tidy` yourself: from the model's shell it is refused. |
| `/mcp` | List MCP servers, their tools and what may run unasked. |
| `/model composer` · `/model cursor/grok-4.6 high` · `/model claude-opus-4-8` | Every model Discover switched on runs the chat, by its name: Claude's others by their ids, and [Cursor's models](https://github.com/sumododda/sumo-agents/wiki/Jobs#cursors-models), with `CURSOR_API_KEY` in the shell sumo started from: Sumo's tools, approvals and `/undo`, Cursor's web search, which Sumo cannot see, so the session is taken to have read the web. `/model` and auto move the chat between Claude and Cursor at any turn. What a turn on Cursor did joins the conversation as on Claude — each call and what came back, then the reply — so Claude knows it after a switch. A turn on Cursor is told what was said since its last, in words, without images or thinking, by the same Cursor agent, also after the chat moves into a project; one Cursor no longer has is replaced by a new one told the whole conversation. Pictures you paste go with your message. `/handoff` from Cursor is written by Sonnet. Without the key they are not offered, and asking for one says why. |
| `/scorecard` | Have the strongest Claude model on, at its highest effort, read the benchmarks on the web and write the [scorecard](https://github.com/sumododda/sumo-agents/wiki/Jobs#the-scorecard) routing reads: each search, page and write is a step, Esc stops it. Then what it said, what it cost and the saved scores as a table. Nothing of it goes into the conversation. A chat that starts with no scorecard to read has one written in the background, and says so, then once how it ended and what it cost (**Routing › Scorecard** turns that off). |
| `/stop [job]` | Stop a background job (e.g. `/stop j43`), and say what was queued behind it. |
| `! <command>` | Run a shell command yourself, including ones the agent is refused. The model sees its output. One that failed is drawn red with its `(exit N)`, and the model reads the same. It runs only as [one line you can see whole](#what-runs-on-enter). |
| `/help` | The commands and the keys most reached for, each description under its command. |
| `/exit`, `/quit` | Leave. |

`/help`, `/thinking`, `/context`, `/copy` and `/exit` only touch the screen, so they answer at once while the
model works; they do not wait to be queued. `/config` waits for the turn to end: a route changed while a turn works
would land inside that turn. A line that starts with a path (`/tmp is full, why?`) is sent as a message,
not read as a command; words after `/new` are refused, and the session goes on, and `/help me` is refused the same way.

A mistyped command is answered under what you typed, with the nearest one: `no command /hlep — did you mean /help?`
Like `/copy` with nothing to copy, that is a note, not an error: nothing went wrong.

From the shell: `sumo chat --model M --effort E` starts on that route, and `sumo chat --resume [id]` reopens a
session (the newest if no id). Leaving says the command that picks the session up again, and what it cost.

### Keys

| Key | Action |
|---|---|
| Enter | Send. While the model works, it reads the message with its next step (see below). |
| `\`+Enter, Shift-Enter, Option-Enter, Ctrl-J | New line |
| Up / Down | Between the lines of the message (a wrapped draft too, a row at a time), then through what you sent before (last 50, kept across sessions: a message of several lines comes back as several lines; a message carrying a paste marker, `[Pasted text #1 …]`, is recalled only in the chat it was typed in and is not kept). On an empty box, Up takes back a queued message. |
| Tab, then Enter | Tab finishes a command; Enter then runs it as it stands (`/cop⇥⏎` copies the reply). Tab again or an arrow picks one of its choices. |
| Ctrl-R | Search what you sent before: type to narrow, Ctrl-R again to go further back, Enter keeps it, Esc puts your draft back |
| `?` | On an empty box: the keys most reached for |
| `/` | Command menu |
| `@` + letters | Insert a file path from the project's git tree (Enter or Tab to accept, Esc to dismiss). It goes in as a name (`./!odd-name`), never as a command. When it offers no file it says why: git lists none here, or none by that name. |
| `1`–`9` | On a question, with an empty box: pick that option |
| Ctrl-V | Paste an image from the clipboard (macOS). Dropping an image file also works. |
| Ctrl-G | Edit the message in `$VISUAL` / `$EDITOR` |
| Ctrl-O | Open the whole conversation, every command and its full output, in `$PAGER` (or `less`) |
| Esc | Close the menu or an open job; otherwise interrupt the current turn. With nothing to stop it says `nothing to interrupt · ctrl-c twice leaves`. |
| Ctrl-C | Clear the box (Up or Ctrl-Y brings it back). On an empty box: stop the running turn, or press twice within 2 s to exit — the second only when it is the very next key: a command typed and sent in between starts the count again. |
| Ctrl-D | Exit (on an empty box) |
| Ctrl-L | Draw the screen again |
| Ctrl-Z | Suspend the chat to the shell when nothing is at work; `fg` brings it back |
| Ctrl-A / Ctrl-E, Ctrl-B / Ctrl-F, Ctrl-U / Ctrl-K, Ctrl-W, Option-Backspace / Option-D, Option-←/→ | Readline-style editing |
| Ctrl-Y · Ctrl-_ | Put back what was cut last · undo the last change to the box |
| Down, then Enter | Step onto a background job and open it (see [Jobs](https://github.com/sumododda/sumo-agents/wiki/Jobs#jobs-and-delegation)) |

A paste of more than 12 lines or 2,000 characters stands in the box as a marker (`[Pasted text #1 +120 lines]`)
and is sent whole.

**A paste is sent as the box shows it.** Everything that enters the box — typed, pasted, written in the editor
(Ctrl-G), recalled — is cleaned the same way. Colour codes, a title sequence, a bell, a NUL, the control strings a
terminal swallows and characters nobody sees (direction overrides, zero-width spaces, invisible fillers) are taken
out, and the row says how many. An escape left open takes itself out, not the words after it; a line separator
(U+2028) is a line's end. What changes how words read stays: the joiners of an emoji, the non-joiner of Persian,
Telugu and Hindi, the Arabic number signs, the tag letters of England's flag. Lines that arrive in one burst from a
terminal that does not mark a paste are a paste too: their line ends are not Enters. A paste mark inside a paste is
taken out, so a paste cannot end itself early and type the rest as keys.

### What runs on Enter

What runs is what is on the screen at Enter. A note pasted into an empty box that happens to begin with `!` is
never run as a shell command.

- **A `!` line runs only as one line you can see whole.** The box must hold one line, with no `[Pasted text …]`
  or `[Image #…]` marker, and show every row of it. A paste of several lines, or a line longer than the box shows,
  is not run. Otherwise nothing runs, nothing is sent, the text stays and the row says why — however the text came
  to the box: typed, pasted, recalled with Up or Ctrl-R, taken back from the queue. Nothing remembers where a text
  came from: a line is judged as it is shown, and one line in sight runs.
- **No hidden characters.** A `!` line that lost anything to the cleaning above (`!echo safe` with a hidden
  `;touch x;` after it), or that holds a joiner, a variation selector or `�`, is not run.
- **An Enter of its own.** A command is run by an Enter you press after the text is there. One that arrived in the
  same read as the text — a macro, a paste the terminal did not mark, a line cut off where a read ends — runs
  nothing, and the row says `press Enter again to run it`. An Enter that came with a paste sends nothing at all.
- **"In sight" is judged against the rows the window really leaves the box** — under the jobs listed there, in a
  window four rows tall — and on the text at its widest, every letter outside plain ASCII counted as two columns
  and a tab as the columns it is drawn in, so a row drawn wider than it was counted can never hide the start of a
  command.
- **A `/` command runs when its name stands in sight;** a log pasted after `/fix ` is its words. A paste at the
  start of the box that was not shown whole on one line, or lost hidden characters, is a message while it leads
  that box.

### Sending while it works

- A **message** sent mid-turn is read with the model's next request, in the same turn (shown as `next step:`,
  or `when j<id> reports:` while the turn waits on a job).
- A **command, `!` line or image** waits for the turn to end (shown as `queued:`) — except the commands that only
  touch the screen, listed under the table above, which answer at once. What you type while `/handoff` is written
  waits for the new session and is sent once there.
- Stopping the turn puts everything queued back in the box.

### What the screen shows

The screen is the one from 0.4.0, tidied (Nov 2026): the name in sunset block letters, `⏺ Tool(…)` for each step
with what came back under `⎿`, your messages behind an orange bar, a rounded box to type in, a question to approve
in a yellow frame.

```
█▀▀ █ █ █▀▄▀█ █▀█   sonnet · low  sumo 0.9.0
▄▄█ █▄█ █ ▀ █ █▄█   shop-api (main) · ~/code/shop-api

┃ the cart total is wrong when a coupon is applied — fix it and add a test

✗ Bash(npm test) · 1s
  ⎿  ✖ cart › coupon on a taxed cart (0.6ms)
       AssertionError: expected 98.01 to equal 99
     … +5 lines
     ℹ fail 1
     (exit 1)

⏺ Update(src/cart.js:9) +2 −2
  ⎿  9 -   let sum = subtotal + tax(subtotal);
     9 +   const discounted = applyCoupon(subtotal, coupon);

⏺ Bash(npm test) · 1s
  ⎿  ✓ 14 passed

⏺ Fixed: the coupon now comes off the subtotal, before tax.

  25s · 7 calls · edited cart.js, cart.test.js · ↓ 2.6k tokens · $0.06

╭──────────────────────────────────────────────────────────────────────────────╮
│ >                                                                            │
╰──────────────────────────────────────────────────────────────────────────────╯
  sonnet · low · 11k context · $0.06   shop-api (main)    / commands · ? keys
```

- **The header:** the route and the version (`sumo 0.9.0`) beside the name, and under them the project the tools
  work in with its branch, then the folder it is. Opened in a folder that is not a project, that is scratch, and the
  header says so: `sumo project add .` there makes the folder a project. Until something is said, a faint line under
  it suggests what to try, and the box says `Ask anything`; the keys are in the row under the box.
- **Your messages** at full weight with a bar down the side. Images appear as `[Image #1]`.
- **Tool calls:** a command shows its first three lines, and while it runs, its last three lines of output and the
  elapsed time. When done: a failed command shows the lines that say what failed (a test's `✖`, an assertion, an
  error), then its last two lines (the exit code, why it was stopped or declined), and counts the rest; a test command
  whose count has no failure is that count in one row (`✓ 14 passed`, from node, TAP, jest/vitest, pytest, cargo or
  mocha); anything else, and any output of six lines or fewer, as before — its first two and last three lines — all
  without the command's colour codes. Output that reads as a diff is drawn in green and red. A failed call is marked `✗`. A file in the project is named
  from it, in the call and in what came back; one outside by its whole path, spelled the same in the call and in the
  question that asks about it. Reads in a row are one
  line, by file name (a folder only when two names clash): `Read 3 files (a.js, b.js, +1)`. A new file shows its top. An edit shows as a numbered diff with a line
  of context and a `+1 −1` count (a side that is nothing is not said: `+3`, not `+3 −0`): each removed line stands
  over the line that replaced it, the changed part marked in reverse video. A blank line at the end of a reply is
  the row between it and what follows: never two blank rows in a row. Which guide rode in with your message
  (`guide: fix`) is in the pager, not under your words.
- **Replies** rendered as markdown: bold, italics, lists, task boxes, quotes, code blocks in their language's
  colours, and tables (one too wide for the window, with three columns or more, is shown a record per row).
  A code block is drawn from the first column with nothing around it, and a long line of code is left whole
  for your terminal to wrap. Select it and copy, and you get the code as written: no indent, no line broken
  in two. Commands to run and drafts to send come in code blocks for this reason. Prose is wrapped by sumo
  under the reply's mark, so `/copy` is the way to take a whole reply as written.
  Addresses are links. The line still arriving never shows a half-made mark: an open code span is drawn as code
  already, a link by its words until its address has come.
  - A list stands at the reply's margin, its `•` under the first letter of the paragraph over it. An item that
    wraps goes on under its words, whatever its marker's width (`10.`), and a nested list sits two columns in. A
    list written with a blank line between its items is drawn close, as one list.
  - A quote's bar stands at the margin too, upright on every row the quote wraps to.
  - The blank rows are the screen's, not the model's: one row over and under a heading, a code block, a table and a
    rule, whether or not the reply left one, never two, and none before a reply's first words.
  - A table whose cells fold has a rule between its rows, so the second line of a cell is not read as a row.
  - While a reply arrives, nothing above the line being written moves: a mark with no word after it yet (`-`, `1.`,
    `##`) draws nothing, and a table is drawn from its rule on and grows a row at a time. Words that flood in are
    drawn a frame at a time, every one, in order.
- **A working line** while the model is busy: the time, the output tokens so far, and the last three lines of its
  thinking summary below it (`/thinking off` hides them). A request being sent again counts down
  (`retrying in 8s · attempt 2/6`); the scroll says why once, and again only when the reason changes. A reply
  that broke off mid-stream is dropped, as the model never had it, and the scroll says
  `the reply broke off: … · asking again`. So is one that began and then sent nothing at all for 90 seconds. A checklist in the reply becomes a plan line under it
  (`plan 2/5 · next: …`). It says so if the model goes quiet for 20 seconds with nothing running. In a narrow
  window the token count gives way first, then the phrase is cut between words; `esc to interrupt` always stays.
  While a question waits for your answer the line steps aside, and the question alone says so.
  `chat.screen still` keeps the line still.
- **A question to approve** is a yellow frame: the question, why it is asked (faint), what would run set in, and its
  keys, each key in bold. In a window too short for all of what would run, it shows as much as fits and counts the
  rest — answer `n` and ask for less — so the screen and your scrollback are never wiped to draw it. The call it is
  about stands over it in one row.
- **Errors** are marked `✗` and go on under their own words; what the API said comes faint underneath. A failure the
  API meets is said in words with what to do — a request it refused for a reason of its own (an image too big, a
  model it does not know) as `the API refused the request`, with its reason below.
- **A reply the model declines** is dropped from the screen, and an error says what to do: rephrase the request,
  or `/model` to try another model.
- **A summary line** after any turn that made calls or took 10+ seconds: duration (from a second up), calls, files
  edited, output tokens, cost. If the turn took 10+ seconds and the window is in the background, it also rings a bell and sends
  a notification (OSC 9). So does a question waiting for your answer, and a background job's report.
  `chat.notify off` turns this off.
- **The status line** under the box: model and effort, context size, session cost, and the project and branch.
  The size turns yellow past 60k and red past 150k, where `/handoff` is added beside it. On auto the route is said
  there too (`auto → opus · high`), and when the conversation stayed where it was against the router's pick, why, in a
  few words: `auto → opus · high · kept: follow-up`. Past `chat.budget`
  dollars the screen says so once, and the cost turns yellow. What the row was saying is let go when a turn starts.
- **The window title:** `sumo · <project>`, marked while working or waiting. Where the terminal draws one, the
  tab shows a progress mark while the chat works.

**A small window keeps the box in sight.** At ten rows the command menu and the `?` keys take the rows there are
and count the rest, down to a window six rows tall, so what you are typing is never pushed off the top. Hints are
not cut inside a key: Ctrl-R's keys break between keys onto a second row, and fold at 40 columns; a message waiting
keeps "↑ takes it back" whole. A narrow window still says "ctrl-c again to leave". Wide characters do not make the
box taller than the window. A question stays inside the window down to 30×8 (see [Questions](#questions)).

The memory block — your rules, and where things stand — goes to the model, not the screen (only warnings in it are shown). Opening the chat scrolls
old terminal output up rather than wiping it; resizing redraws from the top and does wipe it.

**Customize:** the working-line phrases come from `spinner.txt` (one per line, rotated every five seconds),
and the lion shown in an empty chat from `logo.txt` — whole, in the middle of the window, when the window has room
for it; a window too short, or a menu that takes its rows, leaves it out rather than cutting it.

**Without colour or motion.** `chat.screen plain` draws the chat for a screen reader: words, not pictures (no logo,
the name said rather than drawn in blocks), ASCII marks (`*` a call, `x` a failure, `>` before your messages), no
frame around the box or a question, a table read as records (each row's fields one under the other), a code block
opened with `code (js):` and closed with `end of code`, and nothing that moves or ticks — the working line and a
running command show no clock. `NO_COLOR` set to anything turns colour off on the whole screen; the cursor in the box and the changed part
of an edit stay in reverse video, which is not colour. Every setting is in [Install](https://github.com/sumododda/sumo-agents/wiki/Install#configuration).

### Questions

One question stands at a time, above the box, with the keys that answer it named under it.

- **The model's own question,** asked before it builds: its options are numbered. The arrows and Enter pick one,
  `1`–`9` picks that one, or type an answer of your own. The screen keeps a pick
  under the question as `you chose …`. A pick is not something you said: the options are the model's words, so a
  pick is never kept in memory as yours.
- **A call waiting for your word** stands in a yellow panel of its own, showing exactly what would run or change
  (a change as `-`/`+` lines), as plain text: a terminal code in the call is drawn as a visible mark (`␛`, `^X`),
  never acted on, so what would be written is what you see. A long line
  wraps rather than being cut, a long run of spaces shows as `⟨N spaces⟩`, and past the panel's cap it says how
  many characters are not shown. Each kind takes only its own keys, and a key that answers nothing explains every
  one of them, Esc's too, in the panel itself:
  - a command the sandbox blocked (`Run this once outside the sandbox?`): `y` runs it once outside the sandbox, `n` no;
    where the refused path names a folder, `d` opens that folder for the session (`d allow other-repo/ for the
    session`, its whole path shown in the panel) and the command runs again inside the sandbox;
  - a command the guard held back because it destroys something (`Run this command?`, with why): `y` runs it this
    once, `n` no;
  - a memory the model saved that nothing you typed says, one a job learned reading the web, or one whose scope is
    full of your own (`Keep this in memory?`, the memory whole, and where it came from — for one the pass filed,
    the words of yours it was drawn from): `y` keeps it as yours, `n` rejects it;
  - the model's shell letting go of a memory of your own (`Forget this memory?`), or replacing one
    (`Replace this memory?`, what would replace it shown first, then yours): `y` does it as you, `n` leaves
    everything as it was. They are asked as themselves, not as a command to run. `Replace this memory?` is also how
    a statement the memory pass filed on a topic one of your own memories settles is put to you;
  - a change to a file outside the project: `y` once, `a` that file for the session, `d` its directory for the
    session (named by its last folder, `d all of app/, session`: the file's whole path is just above), `n` no;
  - a change to a guarded file: `y` once, `n` no;
  - an MCP tool not on the allow list: `y` once, `a` always, `n` no.

**Never a yes to a memory that is not on the screen.** The three memory questions take `y` only when every word
of the memory, and of what would replace it, is in the panel. In a window too small for that the whole of it is put
in the scrollback above, the panel counts what it left out, and `y` says what it waits for; `n` and Esc always
answer.

Any of these can be refused with your reason: `r`, type why, Enter (Esc goes back to the question). The model reads
it as what to do instead. Esc interrupts the turn (`esc to interrupt`, as the working line says it); for a background
job's call it refuses just that call. Questions from
several jobs queue, and the one shown says how many wait behind it. What each kind guards is on the
[Safety](https://github.com/sumododda/sumo-agents/wiki/Safety#outside-the-project) page.

## Context and sessions

Model quality drops with the absolute size of the context, not the fraction of the window used, and the drop
is measurable from tens of thousands of tokens. **A new task deserves a new session.**

- **Gauge.** The context size (to the nearest k) is shown in the status line, or the plain prompt
  (`sumo opus · high 92k>`); `/context` shows it against 150k. With your next message after the context passes
  60k, the agent is told once — and told to say nothing of it to you — to work leaner: heavy reading goes to
  sub-agents, decisions into a note. That first notice is the model's alone: it says nothing of it to you, since the
  status line already turns yellow. Past 150k it ends one reply with one line about `/handoff` and `/new`, and
  never says it again. A fresh
  session resets this.
- **Boundary nudge.** `sumo job finish` and `sumo job abandon` suggest `/new` when the latest chat session is
  past 150k.
- **Hand-off.** `/handoff` asks the model for a hand-off of the piece in hand: the task as given, decisions and
  why, what was tried, what is done and what is next, the files, commands and error text, what you said. A fresh
  session starts with it, and it rides in with your next message. If none can be written, the session goes on.
- **Nothing is lost.** When a reply reports finished work on a project, the memory pass records where it
  stopped (a finished job records itself), and the next session's memory block brings back the latest three of
  the last 14 days.
  Open jobs resume from their briefs. `/resume` restores a session whole for 30 days, for the price of one
  uncached turn.
- **Old tool output is cleared first.** Past 100k tokens the API drops the oldest tool results, at least 40k at a
  time, keeping the last five. Each clear writes the conversation to the cache again, so it is done rarely and in
  big pieces. Your answers to the model's questions are never cleared; the conversation itself is untouched.
- **Jobs are compacted, not stopped.** At 150k tokens (at the end of a tool round), a job's conversation is
  summarized server-side, keeping the task, decisions, attempts, progress, next step and exact names and
  errors. The files it changed, its last check verdict and its notes ride after the summary. The job continues
  from it, pointed at `sumo job brief <id>` for anything left out. Not repeated within three turns. A request
  refused as "prompt is too long" is summarized once the same way and sent again. The chat isn't compacted; it
  has its nudges and `/handoff`.
- **Resumed sessions carry no thinking.** A thinking block is bound to the exact history it was made in, and a
  saved session has secrets redacted and images removed. `/resume` sends the words and calls only.

Sessions are saved after every turn, with secrets redacted and images removed. A session open in another
terminal can't be resumed. `/resume` lists a saved session only when the journal knows its conversation, newest by
the last thing said in it: the model's shell cannot write the saved sessions, nor plant one to be picked up.
