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

## MCP servers

Sumo connects to MCP servers you configure (Azure DevOps, Slack, …). None are set up by default. Config lives in
`~/.sumo-agents/mcp.json` in Claude Code's format, so an existing config can be pasted in.

```sh
sumo mcp add azure-devops -- npx -y @azure-devops/mcp <your-org>                    # stdio process
sumo mcp add tickets --env 'TICKETS_TOKEN=${TICKETS_TOKEN}' -- npx -y <the server>  # pass a token by name
sumo mcp add remote --url https://host/mcp --header 'Authorization=Bearer ${TOKEN}' # streamable HTTP
sumo mcp add slack --url https://mcp.slack.com/mcp --from-claude                    # Claude Code's login (below)
sumo mcp                                       # all servers: status, tools, what may run unasked (/mcp in chat)
sumo mcp tools <name>                          # one server's tools
sumo mcp allow <name> <tool>|all               # run without asking (`revoke` undoes it)
sumo mcp remove <name>
```

**Secrets.** `${NAME}` is filled from your shell when the server starts, so the file never holds a token. An
unset name refuses that server with the reason. A stdio server inherits your environment (minus Sumo's own
credential) plus any `--env` entries, and gets Sumo's `node` first on `PATH` so `npx` is found. Use full paths:
servers start in Sumo's working directory. A `--url` must be `https://`; plain `http://` is taken only for
`127.0.0.1` and `localhost`. A server that answers with a redirect is refused, not followed: the headers you
gave it, and the call itself, would be carried to wherever it points.

**Servers that take only an app's login.** Some servers, as Slack's official one does, accept only the OAuth
login of an app registered with them. Sumo reaches them through Claude Code's:

```sh
claude mcp add --transport http --scope user slack https://mcp.slack.com/mcp
claude mcp login slack
sumo mcp add slack --url https://mcp.slack.com/mcp --from-claude
```

Sumo reads the token Claude Code keeps for that URL (its `.credentials.json` under `CLAUDE_CONFIG_DIR` or
`~/.claude`; without that file, on macOS, the keychain: when macOS asks, choose Always Allow) and sends it as the
bearer token. It borrows the token and never refreshes it; Claude Code refreshes it whenever it runs. No login,
or one that has run out, is an error naming the `claude` command to run. `--from-claude` and `--header` don't go together.

**Context cost.** Tools are deferred behind Anthropic's tool search: no schema enters the context until the
model searches for it, so 40 unused tools cost nothing per turn and the cache is untouched. The system prompt
only names each server and its tool count. The chat and all jobs get the same tools.

**Permissions.** Every call is checked against an allow list. An unlisted tool asks on the chat's screen, with
the call's whole input (a very long one is cut, and says so): `y` once, `a` always (written to the file), `n`
refuse, `r` refuse with your reason, Esc stop the turn (for a background job's call, Esc refuses just that call).
Jobs delegated from the chat ask on the same screen, tagged with their id. With nobody to ask (`sumo job run` in a
terminal, or piped chat) the call is refused with the `sumo mcp allow` command that would permit it. A refusal is
final for that call; three refused without a reason end the conversation.

Only you change the allow list: `a` at the keyboard, or `sumo mcp allow` / `revoke` typed yourself. The model's
shell is refused those (and `add` / `remove`), and the file is a
[guarded file](https://github.com/sumododda/sumo-agents/wiki/Safety#guarded-files).

**Behavior.** Output gets the same size cap and redaction as any tool output, under a line that marks it as data
from that server, not instructions; images and files are described, not sent. A call has 2 minutes (a server's
`"timeout"` in the file, in milliseconds, changes it); one that runs out is reported as of unknown outcome (it
may have run), so the model checks before repeating it. A crashed server restarts on the next call; one that
fails to connect is reported and skipped for the session. The file is read once, when the servers connect for a
`sumo chat` (or a `sumo job run`): server and allow-list changes made outside it apply to the next one. Within
it, only your `a` adds to the allow list.

**Not supported yet:** the legacy HTTP+SSE transport, an OAuth sign-in of Sumo's own (use a header token, or
Claude Code's login with `--from-claude`), images to the model, MCP resources and prompts.
