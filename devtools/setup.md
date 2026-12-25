# Setup

Devtools has two sides: your app connects from the browser, and a local server passes requests from the AI agent.

## Installation

```bash
npm install @elicondigital/vio-devtools
```

## Browser-side setup

Call `connectDevtools` with your app, in development only:

```ts
import { createApp } from '@elicondigital/vio'
import { connectDevtools } from '@elicondigital/vio-devtools/client'

const app = createApp({
  root: '#app'
  // routes, store...
})
app.mount()

if (import.meta.env.DEV) {
  connectDevtools(app)
}
```

`import.meta.env.DEV` is provided by Vite. With another bundler, use its own development check.

### Options

```ts
connectDevtools(app, { port: 4200, token: 'my-token' })
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `port` | `number` | `3100` | WebSocket port of the server |
| `token` | `string` | None | Must match `VIO_DEVTOOLS_TOKEN` when the server sets one |
| `reconnect` | `boolean` | `true` | Reconnect when the server restarts |
| `onError` | `(err: Event) => void` | Console warning | Called when the connection fails |

It returns a connection you can close with `disconnect()`. The current socket is available as `ws`.

## Server-side setup

### With an MCP client

Add the server to your project's `.mcp.json`. Your client starts it for you:

```json
{
  "mcpServers": {
    "vio-devtools": {
      "command": "node",
      "args": ["./node_modules/@elicondigital/vio-devtools/dist/cli.js"]
    }
  }
}
```

### With the CLI

Start the server yourself and leave it running:

```bash
npx vio serve
```

See [CLI](./cli) for the commands.

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `VIO_DEVTOOLS_PORT` | `3100` | WebSocket port the app connects to |
| `VIO_DEVTOOLS_CONTROL_PORT` | WebSocket port + 1 | Control port the CLI uses |
| `VIO_DEVTOOLS_TOKEN` | None | Requires this token from the app and the CLI |
| `VIO_DEVTOOLS_ORIGINS` | None | Extra page origins to allow, separated by commas |

Set them under `env` in `.mcp.json`:

```json
{
  "mcpServers": {
    "vio-devtools": {
      "command": "node",
      "args": ["./node_modules/@elicondigital/vio-devtools/dist/cli.js"],
      "env": {
        "VIO_DEVTOOLS_PORT": "4200"
      }
    }
  }
}
```

Then pass the same port in the browser: `connectDevtools(app, { port: 4200 })`.

Pages on `localhost`, `127.0.0.1` and `[::1]` are always allowed. If your dev server uses another host, add its full origin, such as `https://dev.example.com`.

## Checking the connection

```bash
npx vio status
```

This prints `connected:` with the page's URL and title, or `no app connected`. The order you start things in doesn't matter: the page keeps trying to reconnect.

### Troubleshooting

| Symptom | Fix |
|---------|-----|
| `No Vio app connected` | Open the app and check that it calls `connectDevtools(app)` |
| `E_NO_SERVER` from the CLI | Run `npx vio serve`, or start your MCP client |
| WebSocket error in the browser console | Start the server, and check that both sides use the same port and token |
| Page never connects from a custom host | Add its origin to `VIO_DEVTOOLS_ORIGINS` |
| `another page took over` in the console | Another tab is connected. Close it, or reload this one to take over |
| Timeouts | The app didn't answer within 5 seconds. Check that the page isn't frozen |
| Port already in use | Set `VIO_DEVTOOLS_PORT`, and `port` in `connectDevtools` |
