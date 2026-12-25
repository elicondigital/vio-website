# State Management

Vio provides two complementary systems for managing data: **local component state** for UI-specific data and a **global store** for shared application state. Both are immutable — every change produces a new state object, never a mutation.

## Local Component State

Every component can declare an initial `state` object inside `defineComponent`. This state is private to the component instance.

```typescript
import { defineComponent } from '@elicondigital/vio'

const Counter = defineComponent({
  name: 'Counter',
  state: { count: 0 },
  render(state, ctx) {
    return {
      tag: 'div',
      children: [
        { tag: 'p', children: [`Count: ${state.count}`] },
        {
          tag: 'button',
          props: { onClick: () => ctx.setState({ count: (state.count as number) + 1 }) },
          children: ['Increment']
        }
      ]
    }
  }
})
```

The `state` property is shallow-copied when the component mounts, so each instance gets its own copy of the initial state.

### Updating State with `setState`

Use `setState` to update a component's state. It performs a **partial merge** — you only provide the fields you want to change, and the rest are preserved.

```typescript
const Counter = defineComponent({
  name: 'Counter',
  state: { count: 0, label: 'My Counter' },
  onMount(ctx) {
    // Only updates `count`; `label` is preserved
    ctx.setState({ count: 1 })
  },
  render(state) {
    return {
      tag: 'div',
      children: [
        { tag: 'h3', children: [state.label as string] },
        { tag: 'span', children: [`${state.count}`] }
      ]
    }
  }
})
```

You can also call `setState` from outside the component through the app instance:

```typescript
const app = createApp({ root: '#app', routes: [{ path: '/', component: Counter }] })
app.mount()

// Update by instance ID
app.setState('Counter', { count: 10 })
```

This throws `E_NO_INSTANCE` if no mounted component has that ID. See [Component IDs](./components#component-ids).

### How setState Triggers Re-renders

When `setState` is called, Vio follows this cycle:

1. The new state is created by merging: `{ ...currentState, ...partial }`
2. A `state:change` event is emitted on the event bus
3. The component's `render` function runs with the new state
4. Vio compares the new tree with the previous one and updates only the DOM nodes that changed
5. The `onUpdate` hook runs with the previous state

Rendering is synchronous, so the page is up to date when `setState` returns.

```typescript
const Timer = defineComponent({
  name: 'Timer',
  state: { seconds: 0 },
  onMount(ctx) {
    const interval = setInterval(() => {
      const current = ctx.getState()
      ctx.setState({ seconds: (current.seconds as number) + 1 })
    }, 1000)
    // Return cleanup function
    return () => clearInterval(interval)
  },
  onUpdate(ctx, prevState) {
    console.log(`Timer updated: ${prevState.seconds} → ${ctx.getState().seconds}`)
  },
  render(state) {
    return {
      tag: 'div',
      props: { class: 'timer' },
      children: [`Elapsed: ${state.seconds}s`]
    }
  }
})
```

::: tip
Return the full tree every time. Vio works out what changed. If you call `setState` inside `onUpdate`, check that something changed first, or Vio stops with `E_UPDATE_LOOP`.
:::

## Global Store

For state that needs to be shared across components — user authentication, theme preferences, shopping cart data — use the global store.

### Defining a Store

A store is configured with `state` (initial values) and `actions` (pure reducer functions):

```typescript
import { createApp } from '@elicondigital/vio'

const store = {
  state: {
    user: null,
    theme: 'dark',
    notifications: []
  },
  actions: {
    setUser(state, user) {
      return { ...state, user }
    },
    setTheme(state, theme) {
      return { ...state, theme }
    },
    addNotification(state, notification) {
      return {
        ...state,
        notifications: [...(state.notifications as any[]), notification]
      }
    },
    clearNotifications(state) {
      return { ...state, notifications: [] }
    }
  }
}

const app = createApp({
  root: '#app',
  store,
  routes: [{ path: '/', component: HomeComponent }]
})
```

### Actions Are Pure Reducers

Every action is a function that receives the current state and an optional payload, and **returns a brand-new state object**:

```typescript
(currentState, payload?) => newState
```

::: warning
Actions must **never** change the state object directly. Store state is frozen, so an action that tries throws `E_MUTATION`. Vio replaces the entire state with whatever your action returns, so spread the old state to keep the other fields.
:::

```typescript
// CORRECT — returns new state
const actions = {
  increment(state) {
    return { ...state, count: (state.count as number) + 1 }
  },
  addItem(state, item) {
    return { ...state, items: [...(state.items as any[]), item] }
  }
}

// WRONG — mutates state in place
const badActions = {
  increment(state) {
    state.count = (state.count as number) + 1  // throws E_MUTATION
    return state
  }
}
```

If existing code depends on changing state in place, set `freeze: false` next to `state` and `actions` while you fix it.

### Dispatching Actions

In a component, use `ctx.dispatch()`:

```typescript
{ tag: 'button', props: { onClick: () => ctx.dispatch('setTheme', 'light') }, children: ['Light'] }
```

Elsewhere, use `app.dispatch()`:

```typescript
app.dispatch('setUser', { id: 1, name: 'Alice' })
app.dispatch('setTheme', 'light')
app.dispatch('addNotification', { text: 'Welcome!', type: 'info' })
app.dispatch('clearNotifications')
```

If you dispatch an action that does not exist, Vio throws an error:

```typescript
app.dispatch('unknownAction')
// Error: Unknown store action: "unknownAction"
```

### Accessing Store State in Render

Read the store from `ctx.store`:

```typescript
const Header = defineComponent({
  name: 'Header',
  render(_state, ctx) {
    const user = ctx.store.user as { name: string } | null

    return {
      tag: 'header',
      props: { class: ['header', String(ctx.store.theme)] },
      children: [
        { tag: 'span', children: [user ? `Hello, ${user.name}` : 'Guest'] }
      ]
    }
  }
})
```

::: tip
When the store changes, all mounted components render again. You don't need to subscribe.
:::

### Describing Actions for Agents

Add `meta` to tell AI agents what your actions do, and which ones need the user's approval:

```typescript
const store = {
  state: { notifications: [] },
  actions: { /* ... */ },
  meta: {
    addNotification: { params: '{text:string}', doc: 'Show a notification' },
    clearNotifications: { doc: 'Remove all notifications', confirm: true }
  }
}
```

See [Agent API](./agent-api#describing-store-actions).

### Store Subscriptions

You can subscribe to store changes directly for side effects like logging, persistence, or analytics:

```typescript
// Subscribe returns an unsubscribe function
const unsubscribe = app.on('store:change', (event) => {
  console.log('Action:', event.payload.action)
  console.log('Previous state:', event.payload.prev)
  console.log('New state:', event.payload.next)
})

// Later, stop listening
unsubscribe()
```

You can also use the `store:change` event for persistence:

```typescript
app.on('store:change', (event) => {
  localStorage.setItem('appState', JSON.stringify(event.payload.next))
})
```

### Reading Store State

Outside of render functions, read the current store state with `app.getStore()`:

```typescript
const currentState = app.getStore()
console.log(currentState.user)
console.log(currentState.theme)
```

This returns a copy, so assigning to its fields has no effect on the store. Nested values are frozen.

## Local State vs Global Store

| Concern | Local State | Global Store |
|---------|-------------|--------------|
| Scope | Single component instance | Entire application |
| Access | `state` in `render` | `ctx.store` |
| Update | `ctx.setState({ ... })` | `ctx.dispatch('action', payload)` |
| Triggers re-render of | That component and those inside it | All mounted components |
| Use for | UI state, form inputs, toggles | Auth, settings, shared data |

::: tip When to use which
Use **local state** for data that only one component cares about — toggle flags, input values, animation state. Use the **global store** for data that multiple components need to read or that should survive navigation between routes.
:::

## Complete Example

Here is a full example combining local and global state:

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

interface Todo { id: number; text: string; done: boolean }

let nextId = 1

const store = {
  state: { todos: [], filter: 'all' },
  actions: {
    addTodo: (state: Record<string, unknown>, text: unknown) => ({
      ...state,
      todos: [...(state.todos as Todo[]), { id: nextId++, text: String(text), done: false }]
    }),
    toggleTodo: (state: Record<string, unknown>, id: unknown) => ({
      ...state,
      todos: (state.todos as Todo[]).map(t => t.id === id ? { ...t, done: !t.done } : t)
    }),
    setFilter: (state: Record<string, unknown>, filter: unknown) => ({ ...state, filter })
  }
}

const TodoApp = defineComponent({
  name: 'TodoApp',
  state: { draft: '' },  // local: only this component needs it
  render(state, ctx) {
    const filter = ctx.store.filter
    const todos = (ctx.store.todos as Todo[]).filter(t =>
      filter === 'done' ? t.done : filter === 'active' ? !t.done : true
    )

    return {
      tag: 'div',
      children: [
        { tag: 'h1', children: ['Todo List'] },
        {
          tag: 'input',
          props: {
            value: state.draft,
            placeholder: 'Add a todo...',
            onInput: (e: Event) => ctx.setState({ draft: (e.target as HTMLInputElement).value })
          }
        },
        {
          tag: 'button',
          props: {
            onClick: () => {
              ctx.dispatch('addTodo', state.draft)
              ctx.setState({ draft: '' })
            }
          },
          children: ['Add']
        },
        {
          tag: 'ul',
          children: todos.map(todo => ({
            tag: 'li',
            key: todo.id,
            props: {
              style: { textDecoration: todo.done ? 'line-through' : 'none' },
              onClick: () => ctx.dispatch('toggleTodo', todo.id)
            },
            children: [todo.text]
          }))
        }
      ]
    }
  }
})

const app = createApp({
  root: '#app',
  store,
  routes: [{ path: '/', component: TodoApp }]
})

app.mount()

// Store actions also work from outside components
app.dispatch('addTodo', 'Read the Vio docs')
app.dispatch('addTodo', 'Build something')
app.dispatch('toggleTodo', 1)
app.dispatch('setFilter', 'active')
```
