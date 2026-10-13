## Web search

The chat and `scout` jobs have `web_search` and `web_fetch`, the Anthropic API's server-side tools. They run
inside the request: no key, no dependency, nothing executed locally. Searches show as `Search(…)` with results,
fetches as `Fetch(…)` with size, and cited pages are listed under the reply.

- **Workers and reviewers don't get them.** A web page is someone else's words and is kept out of the
  conversations that change or judge code.
- **This is not a hard boundary.** The chat that reads a page also has a shell with your environment; only the
  model's judgment stands between them.
- **Cost:** a search is $0.01 plus tokens (logged in the ledger); a fetch is tokens only. One search plus one
  page is roughly 30k tokens of context, so research across many pages belongs in a scout.
- Pages are cut at ~20k tokens; PDFs come whole. No cap on searches per reply.
- Both tools are called directly, because the newer code-filtered variant is refused on a Claude Code token.

## MCP servers

Sumo connects to MCP servers you configure (Azure DevOps, Slack, …). None are set up by default. Config lives in
`~/.sumo-agents/mcp.json` in Claude Code's format, so an existing config can be pasted in.

```sh
sumo mcp add azure-devops -- npx -y @azure-devops/mcp <your-org>                    # stdio process
sumo mcp add slack --env 'SLACK_TOKEN=${SLACK_TOKEN}' -- npx -y <the slack server>  # pass a token by name
sumo mcp add remote --url https://host/mcp --header 'Authorization=Bearer ${TOKEN}' # streamable HTTP
sumo mcp                                       # all servers: status, tools, what may run unasked (/mcp in chat)
sumo mcp tools <name>                          # one server's tools
sumo mcp allow <name> <tool>|all               # run without asking (`revoke` undoes it)
sumo mcp remove <name>
```

**Secrets.** `${NAME}` is filled from your shell when the server starts, so the file never holds a token. An
unset name refuses that server with the reason. A stdio server inherits your environment (minus Sumo's own
credential) plus any `--env` entries, and gets Sumo's `node` first on `PATH` so `npx` is found. Use full paths:
servers start in Sumo's working directory.

**Context cost.** Tools are deferred behind Anthropic's tool search: no schema enters the context until the
model searches for it, so 40 unused tools cost nothing per turn and the cache is untouched. The system prompt
only names each server and its tool count. The chat and all jobs get the same tools.

**Permissions.** Every call is checked against an allow list. An unlisted tool asks on the chat's screen:
`y` once, `a` always (written to the file), `n` refuse, Esc stop the turn (for a background job's call, Esc refuses
just that call). Jobs delegated from the chat ask on the same screen, tagged with their id. With nobody to ask (`sumo job run` in a terminal, or piped chat) the call
is refused with the `sumo mcp allow` command that would permit it. A refusal is final for that call.

**Behavior.** Output gets the same size cap and redaction as any tool output; images and files are described,
not sent. A crashed server restarts on the next call; one that fails to connect is reported and skipped for the
session. Servers connect once per `sumo chat`, so server changes apply to the next one; allow-list changes apply at once.

**Not supported yet:** the legacy HTTP+SSE transport, OAuth sign-in to remote servers (use a header token),
images to the model, MCP resources and prompts.
