# Store

The `Store` class provides centralized state management for Vio applications. It holds global state, processes actions, and notifies subscribers when state changes.

## Import

```ts
import { Store } from '@elicondigital/vio'
```

::: tip
You typically do not create a `Store` directly. Instead, pass a `StoreConfig` to [`createApp`](./create-app) and use `app.dispatch()` / `app.getStore()`. The `Store` class is exported for advanced use cases and testing.
:::

## Signature

```ts
class Store {
  constructor(config: StoreConfig, bus: EventBus)
  getState(): Record<string, unknown>
  dispatch(action: string, payload?: unknown): void
  subscribe(cb: StoreSubscriber): () => void
  hasAction(action: string): boolean
  actionNames(): string[]
  replace(state: Record<string, unknown>): void
  readonly meta: Record<string, ActionMeta>
}
```

## Constructor

```ts
new Store(config: StoreConfig, bus: EventBus)
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | [`StoreConfig`](./types#storeconfig) | Yes | Store configuration with initial state and actions |
| `bus` | [`EventBus`](./event-bus) | Yes | Event bus instance for emitting store events |

### StoreConfig

```ts
interface StoreConfig {
  state: Record<string, unknown>
  actions: Record<string, StoreAction>
  meta?: Record<string, ActionMeta>
  freeze?: boolean
}

interface StoreAction {
  (state: Record<string, unknown>, payload?: unknown): Record<string, unknown>
}
```

| Property | Type | Description |
|----------|------|-------------|
| `state` | `Record<string, unknown>` | Initial state object |
| `actions` | `Record<string, StoreAction>` | Map of action name to handler function. Each handler receives the current state and an optional payload, and must return the new state. |
| `meta` | `Record<string, ActionMeta>` | Descriptions of actions for agents. See [below](#meta) |
| `freeze` | `boolean` | Freeze state so changing it in place throws. Default `true` |

### Describing actions with `meta` {#meta}

```ts
interface ActionMeta {
  doc?: string
  params?: string
  confirm?: boolean
}
```

| Property | Description |
|----------|-------------|
| `doc` | One line saying what the action does |
| `params` | Shape of the payload, such as `text:string` |
| `confirm` | `app.invoke()` refuses to run the action without `{ confirm: true }` |

`app.manifest()` shows these to agents. See the [Agent API guide](/guide/agent-api#describing-store-actions).

## Methods

### getState()

Returns a shallow copy of the current store state. Nested values are frozen unless `freeze` is `false`.

```ts
getState(): Record<string, unknown>
```

```ts
const state = store.getState()
console.log(state.count) // 0
```

### dispatch(action, payload?)

Runs a named action. The handler is called with the current state and the payload, and its return value becomes the new state.

After a dispatch:
1. A `store:change` event is emitted on the event bus with `action`, `payload`, `prev`, and `next` in the payload.
2. All subscribers are notified with the new and previous state.

```ts
dispatch(action: string, payload?: unknown): void
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | `string` | Yes | Action name matching a key in `StoreConfig.actions` |
| `payload` | `unknown` | No | Data to pass to the action handler |

```ts
store.dispatch('increment')
store.dispatch('addTodo', { text: 'Learn Vio' })
```

::: warning
Throws if the action doesn't exist, if it changes the state in place (`E_MUTATION`), or if it doesn't return an object (`E_ACTION_RESULT`).
:::

### subscribe(cb)

Registers a callback that is invoked whenever the store state changes. Returns an unsubscribe function.

```ts
subscribe(cb: StoreSubscriber): () => void
```

The subscriber callback signature:

```ts
type StoreSubscriber = (
  newState: Record<string, unknown>,
  prevState: Record<string, unknown>
) => void
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `cb` | `StoreSubscriber` | Callback receiving new state and previous state |

```ts
const unsubscribe = store.subscribe((newState, prevState) => {
  console.log('State changed from', prevState, 'to', newState)
})

// Stop listening
unsubscribe()
```

### hasAction(action)

Returns whether an action with that name exists.

### actionNames()

Returns the names of all actions.

### replace(state)

Replaces the whole state and notifies subscribers. The `store:change` event has the action name `@replace`. Vio uses it to restore state when a [batch](/guide/batch-operations#when-something-fails) fails.

## Events Emitted

The store emits the following event on the event bus after every dispatch:

| Event | Payload |
|-------|---------|
| `store:change` | `{ action: string, payload: Record<string, unknown>, prev: Record<string, unknown>, next: Record<string, unknown> }` |

## Full Example

```ts
import { createApp, defineComponent } from '@elicondigital/vio'

const Counter = defineComponent({
  name: 'Counter',
  render: (_state, ctx) => ({
    tag: 'div',
    children: [
      { tag: 'p', children: [`Global count: ${ctx.store.count}`] },
      { tag: 'button', props: { onClick: () => ctx.dispatch('increment') }, children: ['+'] },
      { tag: 'button', props: { onClick: () => ctx.dispatch('decrement') }, children: ['-'] }
    ]
  })
})

const app = createApp({
  root: '#app',
  routes: [{ path: '/', component: Counter }],
  store: {
    state: { count: 0 },
    actions: {
      increment: (state) => ({ ...state, count: (state.count as number) + 1 }),
      decrement: (state) => ({ ...state, count: (state.count as number) - 1 }),
      set: (state, value) => ({ ...state, count: value })
    }
  }
})

app.on('store:change', (e) => {
  console.log(`[${e.payload.action}]`, e.payload.prev, '->', e.payload.next)
})

app.mount()
app.dispatch('increment')
app.dispatch('set', 10)
```

## Related

- [StoreConfig type](./types#storeconfig)
- [State Management guide](/guide/state-management)
- [createApp](./create-app)
- [EventBus](./event-bus)
