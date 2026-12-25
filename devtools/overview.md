# Devtools Overview

Vio Devtools connects a running Vio app to AI agents. An agent can read the page, click and type, run store actions, and check the result, without screenshots or CSS selectors.

There are two ways to use it:

- **[MCP tools](./mcp-tools)** for MCP clients such as Claude Code, Claude Desktop and Cursor
- **[The `vio` CLI](./cli)** for coding agents and scripts that run shell commands

Both drive the same page and offer the same operations.

## What an agent can do

- **Debug**: read state, recent events and errors
- **Test**: act on the page, then assert on text, routes and state
- **Operate**: run named store actions, with confirmation for the risky ones
- **Build UI**: fill a [spec view](/guide/generated-ui) with a validated JSON description of a screen

## How it works

```
AI agent ── MCP (stdio) ──┐
                          ├── Devtools server ── WebSocket :3100 ── Your app
vio CLI ── HTTP :3101 ────┘        (Node.js)                       (browser)
```

1. **Your app** calls `connectDevtools(app)`, which opens a WebSocket to the server.
2. **The server** passes each request to the app and returns the answer. A request times out after 5 seconds.
3. **The agent** reaches the server over MCP, or through the CLI's local control port.

For example, when an agent calls `vio_act({ ref: "button:Add", action: "click" })`, the browser runs `app.act("button:Add", "click")`. The agent gets back only the lines of the page that changed.

## One page at a time

The server drives one page. When you open the app in a second tab, the newer tab takes over and the older one stands by until the newer one closes. `vio status` shows which page is connected.

Pages reconnect by themselves when the server restarts.

## Security

The server is meant for local development:

- Both ports accept connections from your own machine only.
- The WebSocket rejects pages that aren't served from localhost, unless you allow their origin.
- The control port rejects all browser requests.
- You can require a token on both ports.

See [Setup](./setup#environment-variables) for the settings. Connect devtools in development builds only, because a connected agent has full control of the app.

## Next steps

- [Setup](./setup): install and connect devtools
- [MCP Tools Reference](./mcp-tools): every tool and its parameters
- [CLI](./cli): commands, exit codes and scripts
- [Agent API](/guide/agent-api): the same operations from code
