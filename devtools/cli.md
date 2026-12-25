# CLI

The `vio` command drives a running app from the shell. It does the same things as the [MCP tools](./mcp-tools), and suits coding agents and scripts that work better with commands.

## Getting started

Install the package and [connect your app](./setup#browser-side-setup), then start the bridge:

```bash
npm install @elicondigital/vio-devtools
npx vio serve
```

Leave it running and open your app. In another terminal:

```bash
npx vio status      # which page is connected
npx vio see         # the page as text
npx vio act button:Add click
```

If your AI client already runs the MCP server, skip `vio serve`. The CLI works through that server too.

## Commands

| Command | Description |
|---------|-------------|
| `vio serve` | Run the bridge without MCP |
| `vio status` | Show which page is connected |
| `vio manifest` | Show routes, store actions, components and docs |
| `vio see [--diff] [--ref R] [--depth N] [--page N]` | Show the page as text |
| `vio find <query>` | Print the ref for a [query](./mcp-tools#refs) |
| `vio act <ref\|query> <action> [value]` | Click, fill, select, press and so on |
| `vio invoke <action> [json] [--confirm]` | Run a store action |
| `vio assert key=value... [--not] [--timeout MS]` | Wait for a condition |
| `vio nav <path>` | Go to a route |
| `vio state [path] [--id ID] [--set JSON] [--patch JSON]` | Read state, or change a component's state |
| `vio debug tree\|events\|errors [--limit N]` | Inspect the app |
| `vio run <script.json> [--verbose]` | Run a list of steps |

Quote queries that contain spaces or `>`, because the shell treats them specially:

```bash
npx vio act "group:Buy milk>button.toggle" click
npx vio invoke addTodo '"Buy eggs"'
npx vio assert text="1 item left"
npx vio state /todos/0
```

Running `vio` with no command starts the MCP server. Use `vio help` to list the commands.

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error, such as an unknown ref or no connected app |
| `2` | An assertion failed |

## Scripts

`vio run` executes the steps in a JSON file and stops at the first failure. Use it to regression-test a flow:

```json
{
  "steps": [
    { "nav": "/" },
    { "act": ["textbox", "fill", "Write release notes"] },
    { "act": ["textbox", "press", "Enter"] },
    { "assert": { "text": "Write release notes" } },
    { "invoke": ["clear", null, { "confirm": true }] },
    { "assert": { "text": "Write release notes", "not": true } }
  ]
}
```

```bash
npx vio run todo.flow.json
```

Each step has one key, the command name. Add `--verbose` to print the output of every step.

## Configuration

The CLI and server read the same [environment variables](./setup#environment-variables). If you change a port or set a token, set it for both.
