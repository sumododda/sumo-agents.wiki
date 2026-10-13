## Using the chat

Run `sumo chat` and talk. Piped input (`echo … | sumo chat`) prints plain lines instead of the full screen.

### Commands

| Command | What it does |
|---|---|
| `/fix`, `/feature`, `/review` | Load that [coding guide](https://github.com/sumododda/sumo-agents/wiki/Jobs#coding-guides) for this message. |
| `/model [model] [effort]` | Show or set the chat model, e.g. `/model opus high`, `/model haiku`, `/model auto`. Changing the model costs one uncached turn. |
| `/new` | Start a fresh session. The old one scrolls up; it is not wiped. Refused while a background job is at work. |
| `/resume [id]` | Without an id, list saved sessions (newest first, heavy ones marked). With one, reopen it and redraw its last five turns. Refused while a background job is at work. |
| `/copy` · `/copy code` | Copy the last reply, or its last code block, to the clipboard exactly as written. |
| `/dream` | Tidy the memory now and report what changed. |
| `/memory` | Open the memory in your browser. |
| `/mcp` | List MCP servers, their tools and what may run unasked. |
| `/stop [job]` | Stop a background job (e.g. `/stop j43`). |
| `! <command>` | Run a shell command yourself, including ones the agent is refused. The model sees its output. |
| `/help` | List commands and keys. |
| `/exit`, `/quit` | Leave. |

From the shell: `sumo chat --model M --effort E` starts on that route, and `sumo chat --resume [id]` reopens a
session (the newest if no id).

### Keys

| Key | Action |
|---|---|
| `\`+Enter, Shift-Enter, Option-Enter, Ctrl-J | New line |
| Up | Previous messages (last 50, kept across sessions). On an empty box, takes back a queued message. |
| `/` | Command menu |
| `@` + letters | Insert a file path from the project's git tree (Enter or Tab to accept, Esc to dismiss) |
| Ctrl-V | Paste an image from the clipboard (macOS). Dropping an image file also works. |
| Ctrl-G | Edit the message in `$VISUAL` / `$EDITOR` |
| Ctrl-O | Open the whole conversation, every command and its full output, in `$PAGER` (or `less`) |
| Esc | Close the menu or an open job; otherwise stop the current turn |
| Ctrl-C | Clear the box. On an empty box: stop the running turn, or press twice within 2 s to exit. |
| Ctrl-D | Exit (on an empty box) |
| Ctrl-A / Ctrl-E, Ctrl-U / Ctrl-K, Ctrl-W, Option-←/→ | Readline-style editing (`/help` lists them all) |
| Down, then Enter | Step onto a background job and open it (see [Jobs](https://github.com/sumododda/sumo-agents/wiki/Jobs#jobs-and-delegation)) |

### Sending while it works

- A **message** sent mid-turn is read with the model's next request, in the same turn (shown as `next step:`,
  or `when j<id> reports:` while the turn waits on a job).
- A **command or image** waits for the turn to end (shown as `queued:`).
- Stopping the turn puts everything queued back in the box.

### What the screen shows

- **Your messages** at full weight with a bar down the side. Images appear as `[Image #1]`.
- **Tool calls:** a command shows its first lines, and while it runs, its last three lines of output and the
  elapsed time. When done: the first two and last three lines of output. Edits show as numbered diffs with
  context and a `+1 −1` count.
- **Replies** rendered as markdown: bold, italics, lists, task boxes, quotes, code blocks and tables.
- **A working line** while the model is busy, with the last three lines of its thinking summary below it
  (every model but Haiku). It says so if the model goes quiet for 20 seconds with nothing running.
- **A summary line** after any turn that made calls or took 10+ seconds: duration, calls, files edited, cost.
  If the turn took 10+ seconds and the window is in the background, it also rings a bell and sends a
  notification (OSC 9). So does an MCP call waiting for your approval, and a background job's report.
  `chat.notify off` turns this off.
- **The status line** under the box: model and effort, context size, session cost, and the project and branch.
- **The window title:** `sumo · <project>`, marked while working or waiting.

The memory block goes to the model, not the screen (only warnings in it are shown). Opening the chat scrolls
old terminal output up rather than wiping it; resizing redraws from the top and does wipe it.

**Customize:** the working-line phrases come from `spinner.txt` (one per line, rotated every five seconds),
and the lion shown in an empty chat from `logo.txt`.

## Context and sessions

Model quality drops with the absolute size of the context, not the fraction of the window used, and the drop
is measurable from tens of thousands of tokens. **A new task deserves a new session.**

- **Gauge.** The context size (to the nearest k) is shown in the status line, or the plain prompt
  (`sumo opus · high 92k>`). With your next message after the context passes 80k, the agent is told once to
  finish the current piece and suggest `/new`; past 150k, to stop and note where it is. `/new` resets this.
- **Boundary nudge.** `sumo job finish` and `sumo job abandon` suggest `/new` when the latest chat session is
  past 80k.
- **Nothing is lost.** When a reply reports finished work on a project, the memory writer records where it
  stopped (a finished job records itself), and the next session's memory block brings back the latest three.
  Open jobs resume from their briefs. `/resume` restores a session whole for 30 days, for the price of one
  uncached turn.
- **Old tool output is cleared first.** Past 60k tokens the API drops the oldest tool results, keeping the
  last five; the conversation itself is untouched.
- **Jobs are compacted, not stopped.** At 150k tokens (at the end of a tool round), a job's conversation is
  summarized server-side, keeping the task, decisions, attempts, progress, next step and exact names and
  errors. The job continues from the summary, pointed at `sumo job brief <id>` for anything left out. Not
  repeated within three turns. The chat isn't compacted; it keeps its nudges.
- **Resumed sessions carry no thinking.** A thinking block is bound to the exact history it was made in, and a
  saved session has secrets redacted and images removed. `/resume` sends the words and calls only.

Sessions are saved after every turn, with secrets redacted and images removed. A session open in another
terminal can't be resumed.
