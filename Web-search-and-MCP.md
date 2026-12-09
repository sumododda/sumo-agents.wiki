## Web search

The chat and `scout` jobs have `web_search` and `web_fetch`, the Anthropic API's server-side tools. They run
inside the request: no key, no dependency, nothing executed locally. Searches show as `Search(…)` with results,
fetches as `Fetch(…)` with size, and cited pages are listed under the reply.

- **Workers and reviewers don't get them.** A web page is someone else's words and is kept out of the
  conversations that change or judge code.
- **This is not a hard boundary.** The chat that reads a page also has a shell with your environment and the
  network; the [sandbox](https://github.com/sumododda/sumo-agents/wiki/Safety#the-sandbox) holds where it writes,
  not what it sends. Only the model's judgment stands between them.
- **Cost:** a search is $0.01 plus tokens (logged in the ledger); a fetch is tokens only. One search plus one
  page is roughly 30k tokens of context, so research across many pages belongs in a scout.
- Pages are cut at ~20k tokens; PDFs come whole. No cap on searches per reply.
- Both tools are called directly, because the newer code-filtered variant is refused on a Claude Code token.
- **On Cursor's models** the search and fetch are Cursor's own, run on its servers, and given only where Claude
  has them: the chat and scouts, never workers or reviewers. Sumo never sees what they return, so a chat or scout on
  Cursor is taken to have read the web from its start: a trap it files waits for you (see [Jobs](https://github.com/sumododda/sumo-agents/wiki/Jobs#cursors-models)).

## MCP servers

Sumo connects to MCP servers you add (Azure DevOps, Slack, …). None are set up by default. They are added, switched
and removed on the settings page, under **MCP servers** (`/config` in a chat, or `sumo config` at a terminal), and
kept in Sumo's database: there is no file to edit. An `mcp.json` from an earlier Sumo is moved in once, with its
allow lists, and renamed `mcp.json.imported`.

- **+ add a server**: paste a command (`npx -y @azure-devops/mcp <your-org>`) or an address (`https://host/mcp`);
  the name is read from it. Then a login: none, Claude Code's (below), or a header (`Authorization: Bearer ${TOKEN}`)
  or variables (`TICKETS_TOKEN=${TICKETS_TOKEN}`) that name the token; a plain value such as `LOG_LEVEL=info` is
  taken as it is.
- **Bring them in from Claude Code**: the servers Claude Code knows, its own and this project's, read from
  `~/.claude.json` and never written, picked with space. One whose header or environment holds a token itself is
  listed but not brought in.
- **A server's row** opens its tools, each switched to run without asking or to ask first; `a` switches them all
  (new ones too). **remove this server** asks first.

```sh
sumo mcp [--json]       # all servers: status, tools, what may run unasked (/mcp in chat); --json: {servers}, names never values
sumo mcp tools <name>   # one server's tools
```

**Secrets.** `${NAME}` is filled from your shell when the server starts, so Sumo never keeps a token; a header or
variable typed with one in it is refused. An
unset name refuses that server with the reason, and so does a name of Sumo's own credentials (`ANTHROPIC_API_KEY`,
`CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_AUTH_TOKEN`, `CURSOR_API_KEY`): export the server's token under a name of its
own. A stdio server inherits your environment (minus those credentials) plus the variables given, and gets Sumo's `node` first on `PATH` so `npx` is found. Use full paths:
servers start in Sumo's working directory. An address must be `https://`; plain `http://` is taken only for
`127.0.0.1` and `localhost`. A server that answers with a redirect is refused, not followed: the headers you
gave it, and the call itself, would be carried to wherever it points.

**Servers that take only an app's login.** Some servers, as Slack's official one does, accept only the OAuth
login of an app registered with them. Sumo reaches them through Claude Code's:

```sh
claude mcp add --transport http --scope user slack https://mcp.slack.com/mcp
claude mcp login slack
```

Then, on the settings page, **+ add a server** with `https://mcp.slack.com/mcp` and Login: Claude Code's, or bring
it in from Claude Code's list.

Sumo reads the token Claude Code keeps for that URL (its `.credentials.json` under `CLAUDE_CONFIG_DIR` or
`~/.claude`; without that file, on macOS, the keychain: when macOS asks, choose Always Allow) and sends it as the
bearer token. It borrows the token and never refreshes it; Claude Code refreshes it whenever it runs. No login,
or one that has run out, is an error naming the `claude` command to run.

**Context cost.** Tools are deferred behind Anthropic's tool search: no schema enters the context until the
model searches for it, so 40 unused tools cost nothing per turn and the cache is untouched. The system prompt
only names each server and its tool count. The chat and all jobs get the same tools. On Cursor's models, which
have no tool search, each tool is offered with its schema, and every call goes through the same allow list.

**Permissions.** Every call is checked against an allow list. An unlisted tool asks on the chat's screen, with
the call's whole input (a very long one is cut, and says so): `y` once, `a` always (kept for later chats), `n`
refuse, `r` refuse with your reason, Esc stop the turn (for a background job's call, Esc refuses just that call).
Jobs delegated from the chat ask on the same screen, tagged with their id. With nobody to ask (`sumo job run` in a
terminal, or piped chat) the call is refused, naming the row on the settings page that would permit it. A refusal is
final for that call; three refused without a reason end the conversation.

Only you change the allow list: `a` at the keyboard, or the settings page. The page needs you at a terminal, which
the model's shell never is, and `mcp.json` stays a
[guarded file](https://github.com/sumododda/sumo-agents/wiki/Safety#guarded-files), so a file planted there is never
read. A change made on the page reaches a chat already open when it starts again; an `a` answer applies at once.

**Behavior.** Output gets the same size cap and redaction as any tool output, under a line that marks it as data
from that server, not instructions; one too long to show is kept whole in a file, and the cut names it; images and files are described, not sent. A call has 2 minutes (a server's
`"timeout"` in the file, in milliseconds, changes it); one that runs out is reported as of unknown outcome (it
may have run), so the model checks before repeating it. A crashed server restarts on the next call; one that
fails to connect is reported and skipped for the session. The file is read once, when the servers connect for a
`sumo chat` (or a `sumo job run`): server and allow-list changes made outside it apply to the next one. Within
it, only your `a` adds to the allow list.

**Not supported yet:** the legacy HTTP+SSE transport, an OAuth sign-in of Sumo's own (use a header token, or
Claude Code's login with `--from-claude`), images to the model, MCP resources and prompts.
