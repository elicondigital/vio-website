# createApp

Creates and returns a Vio application instance. This is the main entry point for every Vio application.

## Import

```ts
import { createApp } from '@elicondigital/vio'
```

## Signature

```ts
function createApp(config: AppConfig): VioApp
```

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `config` | [`AppConfig`](./types#appconfig) | Yes | Application configuration object |

### AppConfig

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `root` | `string \| HTMLElement` | Yes | CSS selector string or DOM element to mount into |
| `routes` | [`Route[]`](./types#route) | No | Array of route definitions for the router |
| `store` | [`StoreConfig`](./types#storeconfig) | No | Global store configuration |

## Return Type

Returns a [`VioApp`](#vioapp-interface) instance.

## VioApp Interface

```ts
interface VioApp {
  mount(): void
  destroy(): void

  // Component state
  setState(instanceId: string, partial: Record<string, unknown>): void
  patchState(instanceId: string, ops: PatchOp[]): void
  getState(instanceId: string): Record<string, unknown>
  getComponentTree(): ComponentTreeNode
  removeComponent(instanceId: string): void

  // Store
  dispatch(action: string, payload?: unknown): void
  getStore(): Record<string, unknown>

  // Routing
  navigate(path: string): boolean
  getRoute(): RouteInfo | null

  // Events
  on(event: string, handler: (e: any) => void): () => void
  emit(event: string, payload?: Record<string, unknown>): void
  getEventHistory(): { type: string; payload: Record<string, unknown>; timestamp: number }[]

  // Several changes at once
  batch(ops: BatchOperation[]): void

  // Agent API
  manifest(): Manifest
  see(opts?: SeeOptions): string
  find(query: string): string
  act(ref: string, action: ActKind, value?: string): Promise<string>
  invoke(action: string, payload?: unknown, opts?: { confirm?: boolean }): Promise<string>
  assert(cond: AssertCondition): Promise<AssertResult>

  // Component names
  register(def: ComponentDef): void
  getRegisteredComponents(): string[]
}
```

## Methods

### mount()

Mounts the application to the DOM. If routes are configured, resolves the current hash-based URL and renders the matching component. Registers a `hashchange` listener for client-side navigation. Without routes, `mount()` does nothing.

```ts
mount(): void
```

```ts
const app = createApp({ root: '#app', routes })
app.mount()
```

### destroy()

Unmounts everything, stops listening for URL changes, and clears the event bus. Create a new app to start again.

```ts
destroy(): void
```

### setState(instanceId, partial)

Merges a partial state object into the state of a mounted component instance. Throws `E_NO_INSTANCE` if no instance has that ID. See [Component IDs](/guide/components#component-ids).

```ts
setState(instanceId: string, partial: Record<string, unknown>): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `instanceId` | `string` | The unique ID of the component instance |
| `partial` | `Record<string, unknown>` | Partial state to merge |

```ts
app.setState('Counter', { count: 5 })
```

### patchState(instanceId, ops)

Applies a JSON Patch to a component's state. If one operation fails, none are applied and it throws `E_PATCH`.

```ts
patchState(instanceId: string, ops: PatchOp[]): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `instanceId` | `string` | The unique ID of the component instance |
| `ops` | [`PatchOp[]`](./types#patchop) | `add`, `remove`, `replace` and `test` operations |

```ts
app.patchState('TodoList', [{ op: 'add', path: '/items/-', value: 'Buy milk' }])
```

### getState(instanceId)

Returns a shallow copy of the current state for a component instance. Returns an empty object if the instance is not found.

```ts
getState(instanceId: string): Record<string, unknown>
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `instanceId` | `string` | The unique ID of the component instance |

```ts
const state = app.getState('Counter')
console.log(state.count) // 5
```

### dispatch(action, payload?)

Runs a store action. In components, use `ctx.dispatch()`.

```ts
dispatch(action: string, payload?: unknown): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `action` | `string` | The action name (must match a key in `StoreConfig.actions`) |
| `payload` | `unknown` | Optional payload passed to the action handler |

```ts
app.dispatch('increment')
app.dispatch('addTodo', { text: 'Learn Vio' })
```

::: warning
Throws if there's no store, if the action doesn't exist, or if the action changes state in place (`E_MUTATION`) or doesn't return an object (`E_ACTION_RESULT`).
:::

### getStore()

Returns a shallow copy of the current global store state. Returns an empty object if no store is configured.

```ts
getStore(): Record<string, unknown>
```

```ts
const storeState = app.getStore()
console.log(storeState.count) // current count
```

### on(event, handler)

Subscribes to an event on the internal event bus. Returns an unsubscribe function.

```ts
on(event: string, handler: (e: any) => void): () => void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `event` | `string` | Event type to listen for (e.g., `'store:change'`, `'route:change'`, or custom events) |
| `handler` | `(e: any) => void` | Callback invoked with the event object |

```ts
const unsubscribe = app.on('store:change', (e) => {
  console.log('Store changed:', e.payload)
})

// Later, stop listening
unsubscribe()
```

### emit(event, payload?)

Emits an event on the internal event bus.

```ts
emit(event: string, payload?: Record<string, unknown>): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `event` | `string` | Event type to emit |
| `payload` | `Record<string, unknown>` | Optional event payload (defaults to `{}`) |

```ts
app.emit('user:action', { action: 'click', target: 'button' })
```

### register(def)

Adds a component to the list returned by `getRegisteredComponents()`. You don't need this to use a component.

```ts
register(def: ComponentDef): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `def` | [`ComponentDef`](./types#componentdef) | Component definition to register |

```ts
import { defineComponent } from '@elicondigital/vio'

const MyButton = defineComponent({
  name: 'MyButton',
  render: () => ({ tag: 'button', children: ['Click me'] })
})

app.register(MyButton)
```

::: warning
Throws `Error` if a component with the same name is already registered.
:::

### getRegisteredComponents()

Returns an array of names of all registered components.

```ts
getRegisteredComponents(): string[]
```

```ts
const names = app.getRegisteredComponents()
// ['MyButton', 'Header', 'Footer']
```

### removeComponent(instanceId)

Unmounts a component and removes it from the DOM. Does nothing if the ID doesn't exist. A nested component comes back when its parent renders again, if the parent still includes it. Removing the root also stops the app from following URL changes.

```ts
removeComponent(instanceId: string): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `instanceId` | `string` | The unique ID of the component instance to remove |

```ts
app.removeComponent('App/Banner')
```

### getComponentTree()

Returns a tree representation of the currently mounted component hierarchy starting from the root instance.

```ts
getComponentTree(): ComponentTreeNode
```

```ts
const tree = app.getComponentTree()
console.log(tree.name) // 'App'
console.log(tree.children.map(c => c.id)) // ['App/Header', 'App/TodoList']
```

See [`ComponentTreeNode`](./types#componenttreenode).

### navigate(path)

Goes to a route: updates the URL hash and shows the matching component. Returns `false` if no route matches. In that case the page is cleared and `route:notfound` is emitted.

```ts
navigate(path: string): boolean
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | `string` | The path to navigate to (e.g., `'/about'` or `'/users/42'`) |

```ts
app.navigate('/about')
app.navigate('/users/42')
```

::: warning
Throws `Error` if no routes were provided in the `AppConfig`.
:::

### getRoute()

Returns the current route, or `null` if none matched.

```ts
getRoute(): RouteInfo | null
```

```ts
app.navigate('/users/42?tab=posts')
app.getRoute()
// { path: '/users/42', params: { id: '42' }, query: { tab: 'posts' } }
```

### batch(ops)

Applies several operations with a single render. All of them are checked first, and state is restored if one fails. Supported actions: `setState`, `dispatch`, `removeComponent`, `navigate`. See the [Batch Operations guide](/guide/batch-operations).

```ts
batch(ops: BatchOperation[]): void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `ops` | [`BatchOperation[]`](./types#batchoperation) | Array of operations to execute |

```ts
app.batch([
  { action: 'setState', target: 'Counter', payload: { count: 0 } },
  { action: 'dispatch', payload: { action: 'reset' } },
  { action: 'navigate', target: '/home' }
])
```

### getEventHistory()

Returns the last 100 events, oldest first.

```ts
getEventHistory(): {
  type: string
  payload: Record<string, unknown>
  timestamp: number
}[]
```

```ts
const history = app.getEventHistory()
history.forEach((event) => {
  console.log(`[${event.type}]`, event.payload)
})
```

## Agent API methods

These let agents and tests operate the app. The [Agent API guide](/guide/agent-api) explains them with examples.

### manifest()

Returns the routes, store actions, mounted components and their docs. See [`Manifest`](./types#manifest).

### see(opts?)

Returns the page as text. See [`SeeOptions`](./types#seeoptions).

### find(query)

Returns the ref of the one element matching a [query](/devtools/mcp-tools#refs). Throws `E_FIND` if nothing matches, or `E_AMBIGUOUS` if several do.

### act(ref, action, value?)

Acts on an element, then resolves to a diff of the page. `ref` can be a query. See [`ActKind`](./types#actkind) for the actions.

### invoke(action, payload?, opts?)

Runs a store action, then resolves to a diff of the page. Rejects with `E_CONFIRM` when the action's `meta` has `confirm: true` and you didn't pass `{ confirm: true }`.

### assert(cond)

Retries until the condition holds or time runs out, then resolves to [`AssertResult`](./types#assertresult). It doesn't throw when the check fails. See [`AssertCondition`](./types#assertcondition).

## Full Example

```ts
import { createApp, defineComponent } from '@elicondigital/vio'

const Home = defineComponent({
  name: 'Home',
  state: { count: 0 },
  render: (state) => ({
    tag: 'div',
    children: [
      { tag: 'h1', children: ['Home'] },
      { tag: 'p', children: [`Count: ${state.count}`] }
    ]
  })
})

const app = createApp({
  root: '#app',
  routes: [
    { path: '/', component: Home }
  ],
  store: {
    state: { theme: 'dark' },
    actions: {
      setTheme: (state, theme) => ({ ...state, theme })
    }
  }
})

app.on('store:change', (e) => {
  console.log('Store updated:', e.payload)
})

app.mount()
```

## Related

- [AppConfig type](./types#appconfig)
- [defineComponent](./define-component)
- [Store](./store)
- [Router](./router)
- [Batch Operations guide](/guide/batch-operations)
- [Agent API guide](/guide/agent-api)
