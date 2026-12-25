# Getting Started

## What is Vio?

Vio is an **AI-agent-first frontend framework**. It is designed from the ground up so that both humans and AI agents can build, inspect, and control user interfaces programmatically.

Core principles:

- **JSON-to-DOM** -- Components return plain `{ tag, props, children }` objects. No templates, no JSX, no compiler step. Any LLM can produce valid component trees.
- **Immutable state** -- State changes produce new objects. Vio compares the old and new trees and updates only what changed.
- **Observable everything** -- All mutations flow through an event bus. Every state change, route transition, and store dispatch is serializable, loggable, and replayable.
- **Agent-ready** -- Agents can read the page as text, act on it and check the result, through the [Agent API](./agent-api), [MCP tools](/devtools/mcp-tools) or the [CLI](/devtools/cli).

## Installation

::: code-group

```sh [npm]
npm install @elicondigital/vio
```

```sh [pnpm]
pnpm add @elicondigital/vio
```

```sh [yarn]
yarn add @elicondigital/vio
```

:::

Coming from `@atrotos/vio`? See [Upgrading to 3.0](./upgrading).

## Your First Component

Components in Vio are defined with `defineComponent()`. A component needs a **name**, optional initial **state**, and a **render** function that returns a `VioNodeDescriptor` -- a plain object describing what to render.

```typescript
import { defineComponent } from '@elicondigital/vio'

const Greeting = defineComponent({
  name: 'Greeting',
  state: { name: 'World' },
  render(state) {
    return {
      tag: 'h1',
      children: [`Hello, ${state.name}!`]
    }
  }
})
```

The render function receives the current `state` and a [context object](./components#componentcontext), and returns a tree of descriptors. Each descriptor has:

| Property   | Type                                        | Description                              |
|------------|---------------------------------------------|------------------------------------------|
| `tag`      | `string \| ComponentDef`                    | HTML tag name or a nested component      |
| `props`    | `Record<string, unknown>`                   | HTML attributes and event handlers       |
| `children` | `VioChild[]`                                | Child nodes: descriptors, text, numbers or nested arrays |
| `key`      | `string \| number`                          | Identifies an item in a list             |

::: tip
Because components are plain data, any tool that can produce JSON can produce a Vio component tree -- including LLMs.
:::

## Creating an App

Use `createApp()` to wire everything together. It accepts an `AppConfig` object:

```typescript
import { createApp } from '@elicondigital/vio'

const app = createApp({
  root: '#app',       // CSS selector or HTMLElement
  routes: [           // Array of Route objects
    { path: '/', component: Greeting }
  ],
  store: {            // Optional global store
    state: { theme: 'light' },
    actions: {
      toggleTheme(state) {
        return { ...state, theme: state.theme === 'light' ? 'dark' : 'light' }
      }
    }
  }
})
```

The `AppConfig` fields:

| Field    | Type                    | Required | Description                                     |
|----------|-------------------------|----------|-------------------------------------------------|
| `root`   | `string \| HTMLElement` | Yes      | The DOM element to mount into                   |
| `routes` | `Route[]`               | No       | Route definitions mapping paths to components   |
| `store`  | `StoreConfig`           | No       | Global state with pure action reducers          |

## Mounting

Call `app.mount()` to render the application into the DOM. The router reads the current URL hash and mounts the matching route component.

```typescript
app.mount()
```

Vio uses hash-based routing (`#/path`). When the hash changes, the router shows the matching component.

## Complete Example

Here is a counter with local state, and a theme in the global store:

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

const Counter = defineComponent({
  name: 'Counter',
  state: { count: 0 },
  render(state, ctx) {
    return {
      tag: 'div',
      props: { class: ['counter', String(ctx.store.theme)] },
      children: [
        { tag: 'h1', children: [`Count: ${state.count}`] },
        {
          tag: 'button',
          props: { onClick: () => ctx.setState({ count: (state.count as number) + 1 }) },
          children: ['Increment']
        },
        {
          tag: 'button',
          props: { onClick: () => ctx.dispatch('toggleTheme') },
          children: [`Theme: ${ctx.store.theme}`]
        }
      ]
    }
  },
  onMount() {
    console.log('Counter mounted')
    // onMount can return a cleanup function
    return () => console.log('Counter removed')
  }
})

const app = createApp({
  root: '#app',
  routes: [{ path: '/', component: Counter }],
  store: {
    state: { theme: 'light' },
    actions: {
      toggleTheme: (state) => ({ ...state, theme: state.theme === 'light' ? 'dark' : 'light' })
    }
  }
})

app.mount()
```

### Controlling the app from code

The app object can read and change everything while it runs:

```typescript
// Listen for events
app.on('state:change', (event) => {
  console.log('State changed:', event.payload.next)
})

// Read and update component state
app.setState('Counter', { count: 5 })
console.log(app.getState('Counter')) // { count: 5 }

// Run a global store action
app.dispatch('toggleTheme')
console.log(app.getStore()) // { theme: 'dark' }

// See the page as an agent does, and act on it
console.log(app.see())
await app.act('button:Increment', 'click')
```

`'Counter'` is the component's instance ID. Use `app.getComponentTree()` to list the IDs of everything on the page. See [Component IDs](./components#component-ids).

## HTML Setup

Your HTML file needs a root element for Vio to mount into:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My Vio App</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="./main.ts"></script>
  </body>
</html>
```

## Next Steps

Now that you have a running Vio app, explore the core concepts:

- [Components](/guide/components) -- Component definitions, lifecycle hooks, nesting, and the component tree
- [State Management](/guide/state-management) -- Global store with pure action reducers
- [Routing](/guide/routing) -- Hash-based routing with guards and parameters
- [Event Bus](/guide/event-bus) -- Observable event system for logging and debugging
- [HTTP Client](/guide/http-client) -- Fetch wrapper with interceptors
- [Forms](/guide/forms) -- Form state management and validation
- [Batch Operations](/guide/batch-operations) -- Apply several changes in one render
- [Errors and Safety](/guide/errors-and-safety) -- Error boundaries and blocked content
- [Agent API](/guide/agent-api) -- See, operate and check a running app
- [Generated UI](/guide/generated-ui) -- Let agents build screens from validated JSON
