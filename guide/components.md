# Components

Components are the building blocks of a Vio application. A component is a plain object that describes **what** to render, not **how** -- it returns a JSON-like tree of `{ tag, props, children }` descriptors that the renderer converts to DOM elements.

## Defining a Component

Use `defineComponent()` to create a component definition:

```typescript
import { defineComponent } from '@elicondigital/vio'

const MyComponent = defineComponent({
  name: 'MyComponent',
  state: { message: 'Hello' },
  render(state) {
    return {
      tag: 'div',
      children: [String(state.message)]
    }
  }
})
```

### `defineComponent()` Options

| Option      | Type                                                              | Required | Description                                          |
|-------------|-------------------------------------------------------------------|----------|------------------------------------------------------|
| `name`      | `string`                                                          | Yes      | Unique name for the component                        |
| `state`     | `Record<string, unknown>`                                         | No       | Initial local state (defaults to `{}`)               |
| `render`    | `(state, ctx) => VioNodeDescriptor \| null`                       | Yes      | Pure function that returns the component tree         |
| `onMount`   | `(ctx: ComponentContext) => void \| (() => void)`                 | No       | Called after DOM insertion; may return a cleanup function |
| `onUpdate`  | `(ctx: ComponentContext, prevState: Record<string, unknown>) => void` | No  | Called after state changes                           |
| `onUnmount` | `(ctx: ComponentContext) => void`                                 | No       | Called before removal from DOM                       |
| `onError`   | `(error: Error, ctx: ComponentContext) => VioNodeDescriptor \| null` | No   | Returns fallback UI when rendering fails. See [Errors and Safety](./errors-and-safety) |
| `doc`       | `string`                                                          | No       | Note for agents, shown in `app.manifest()` while mounted |

The return value of `defineComponent()` is a `ComponentDef` object that can be used in routes or nested inside other components.

## The Render Function

`render` receives the component's **local state** and a [**context object**](#componentcontext), and returns a `VioNodeDescriptor`, or `null` to show nothing.

```typescript
render(state: Record<string, unknown>, ctx: ComponentContext): VioNodeDescriptor | null
```

It must be **pure**: the same state, props and store always give the same tree. Change state from event handlers and lifecycle hooks, never while rendering.

```typescript
const UserCard = defineComponent({
  name: 'UserCard',
  state: { name: 'Alice', role: 'Admin' },
  render(state, ctx) {
    return {
      tag: 'div',
      props: { class: 'user-card' },
      children: [
        { tag: 'h2', children: [String(state.name)] },
        { tag: 'span', props: { class: 'role' }, children: [String(state.role)] },
        ctx.store.theme === 'dark'
          ? { tag: 'p', children: ['Dark mode active'] }
          : null
      ]
    }
  }
})
```

::: tip
`render` runs again whenever the component's state or props change, or the global store updates. Vio then updates only the DOM nodes that changed.
:::

## VioNodeDescriptor

Every render function returns a `VioNodeDescriptor`. This is the core data structure of Vio:

```typescript
interface VioNodeDescriptor {
  tag: string | RenderFunction | ComponentDef
  props?: Record<string, unknown>
  children?: VioChild[]
  key?: string | number
}

type VioChild = VioNodeDescriptor | string | number | boolean | null | undefined | VioChild[]
```

### `tag`

The `tag` field determines what gets rendered:

- **`string`** -- An HTML element. For example, `'div'`, `'button'`, `'input'`.
- **`ComponentDef`** -- A nested component definition (the return value of `defineComponent()`). See [Nesting Components](#nesting-components) below.
- **A render function** -- A small component without its own definition. Define it once, outside `render`.

### `props`

An object of HTML attributes and event handlers:

```typescript
{
  tag: 'button',
  props: {
    class: 'btn primary',            // HTML class attribute
    id: 'submit-btn',                // HTML id attribute
    disabled: true,                  // Boolean attribute
    style: { color: 'red', fontSize: '14px' }, // Style object
    onClick: () => console.log('clicked'),     // Event handler
    onMouseEnter: (e) => console.log(e),       // Any DOM event
  },
  children: ['Submit']
}
```

Props handling rules:

| Prop | Behavior |
|------|----------|
| `on*` with a function | Added as a DOM event listener: `onClick` listens for `click` |
| `class` | A string, an array, or an object such as `{ active: isActive }` |
| `style` | A string or an object |
| `value`, `checked` | Controlled: the input always shows what your state says |
| `ref` | A name for [`ctx.getRef()`](#getting-dom-elements) |
| `true` | Sets the attribute with no value |
| `false`, `null`, `undefined` | Removes the attribute |
| Anything else | Set as an attribute |

Props that could run scripts, such as `innerHTML` and `javascript:` links, are [dropped](./errors-and-safety#blocked-content).

#### Inputs

An input with a `value` follows your state, so update that state from `onInput`. Otherwise the user's typing is lost on the next render:

```typescript
{
  tag: 'input',
  props: {
    value: state.name,
    onInput: (e: Event) => ctx.setState({ name: (e.target as HTMLInputElement).value })
  }
}
```

For a checkbox, use `checked` with `onChange`.

### `children`

An array of child nodes. Each child can be:

- **`VioNodeDescriptor`** -- A nested element or component
- **`string`** -- Rendered as a text node
- **`number`** -- Converted to a string text node
- **`boolean | null | undefined`** -- Ignored (useful for conditional rendering)
- **An array of children** -- Flattened, so you can use `items.map(...)` next to other children

```typescript
{
  tag: 'ul',
  children: [
    { tag: 'li', children: ['Item 1'] },
    { tag: 'li', children: ['Item 2'] },
    showThird ? { tag: 'li', children: ['Item 3'] } : null,  // conditional
    { tag: 'li', children: [`Total: ${count}`] }              // interpolation
  ]
}
```

### `key`

Give every item in a list a `key` that identifies it. When the list changes, each item keeps its DOM node, focus and component state:

```typescript
{
  tag: 'ul',
  children: items.map(item => ({
    tag: 'li',
    key: item.id,
    children: [item.label]
  }))
}
```

## Nesting Components

To render one component inside another, use its definition as the `tag`. The child reads what you pass from `ctx.props`:

```typescript
const Badge = defineComponent({
  name: 'Badge',
  render(_state, ctx) {
    return {
      tag: 'span',
      props: { class: 'badge', style: { backgroundColor: String(ctx.props.color ?? 'blue') } },
      children: [String(ctx.props.label)]
    }
  }
})

const Profile = defineComponent({
  name: 'Profile',
  state: { username: 'alice' },
  render(state) {
    return {
      tag: 'div',
      children: [
        { tag: 'h2', children: [String(state.username)] },
        { tag: Badge, props: { label: 'Admin', color: 'green' } }
      ]
    }
  }
})
```

Each nested component is a real instance, with its own state, lifecycle hooks and ID. It keeps its state when the parent renders again.

To let a child tell its parent something, pass a function as a prop:

```typescript
{ tag: SearchBox, props: { onSearch: (text: string) => ctx.setState({ query: text }) } }
```

::: tip
Props are also merged into the first argument of `render`, where they override state with the same name. This keeps older components working. Use `ctx.props` in new code.
:::

## Local State

Each component has its own local state object. The initial state is defined in `defineComponent()`:

```typescript
const TodoList = defineComponent({
  name: 'TodoList',
  state: {
    items: [],
    filter: 'all'
  },
  render(state) {
    return {
      tag: 'div',
      children: [
        { tag: 'h2', children: [`Filter: ${state.filter}`] },
        // ... render items
      ]
    }
  }
})
```

### Updating State

Call `ctx.setState()` with the fields to change. The rest stay as they are, and the component renders again.

From an event handler:

```typescript
const Toggle = defineComponent({
  name: 'Toggle',
  state: { on: false },
  render(state, ctx) {
    return {
      tag: 'button',
      props: { onClick: () => ctx.setState({ on: !state.on }) },
      children: [state.on ? 'On' : 'Off']
    }
  }
})
```

From a lifecycle hook:

```typescript
const Timer = defineComponent({
  name: 'Timer',
  state: { seconds: 0 },
  render(state) {
    return {
      tag: 'div',
      children: [`Elapsed: ${state.seconds}s`]
    }
  },
  onMount(ctx) {
    const interval = setInterval(() => {
      const current = ctx.getState()
      ctx.setState({ seconds: (current.seconds as number) + 1 })
    }, 1000)

    // Return a cleanup function to clear the interval
    return () => clearInterval(interval)
  }
})
```

From outside the component, use its [ID](#component-ids):

```typescript
const app = createApp({ root: '#app', routes: [{ path: '/', component: Timer }] })
app.mount()

app.setState('Timer', { seconds: 100 })  // Jump to 100 seconds
```

::: warning
State updates are **partial merges**, not replacements. Calling `setState({ seconds: 5 })` keeps all other state fields intact.
:::

## Lifecycle Hooks

Components have three lifecycle hooks that run at specific points in the component's life.

### `onMount(ctx)`

Called **after** the component is inserted into the DOM. Use it to set up timers, subscriptions, or other side effects.

If `onMount` returns a function, that function is called as a **cleanup** when the component is unmounted -- similar to the cleanup pattern in React's `useEffect`.

```typescript
const LiveClock = defineComponent({
  name: 'LiveClock',
  state: { time: new Date().toLocaleTimeString() },
  render(state) {
    return { tag: 'time', children: [String(state.time)] }
  },
  onMount(ctx) {
    const id = setInterval(() => {
      ctx.setState({ time: new Date().toLocaleTimeString() })
    }, 1000)

    return () => clearInterval(id)  // Cleanup on unmount
  }
})
```

### `onUpdate(ctx, prevState)`

Called **after** `setState` has updated the DOM. Receives the `ComponentContext` and the **previous state**. It doesn't run when only props or the store changed.

```typescript
const Search = defineComponent({
  name: 'Search',
  state: { query: '', results: [] },
  render(state, ctx) {
    return {
      tag: 'div',
      children: [
        {
          tag: 'input',
          props: {
            value: state.query,
            onInput: (e: Event) => ctx.setState({ query: (e.target as HTMLInputElement).value })
          }
        },
        {
          tag: 'ul',
          children: (state.results as string[]).map(r => ({
            tag: 'li', children: [r]
          }))
        }
      ]
    }
  },
  onUpdate(ctx, prevState) {
    const current = ctx.getState()
    if (current.query !== prevState.query) {
      console.log(`Query changed from "${prevState.query}" to "${current.query}"`)
      // Could trigger a search API call here
    }
  }
})
```

### `onUnmount(ctx)`

Called **before** the component is removed from the DOM. Use it for final cleanup that is not covered by the `onMount` return function.

```typescript
const Tracker = defineComponent({
  name: 'Tracker',
  state: {},
  render() {
    return { tag: 'div', children: ['Tracking...'] }
  },
  onUnmount(ctx) {
    console.log('Tracker is being removed')
    // Send analytics, close connections, etc.
  }
})
```

### Lifecycle Order

1. `render()` -- produces the initial descriptor tree
2. DOM elements are created and inserted
3. **`onMount(ctx)`** -- component is now in the DOM
4. On state change: `render()` runs again, DOM is patched, then **`onUpdate(ctx, prevState)`**
5. On removal: nested components are cleaned up first, then the `onMount` cleanup function runs (if returned), then **`onUnmount(ctx)`**, then DOM removal

## ComponentContext

`render` and every lifecycle hook receive a `ComponentContext`. It's how a component reaches everything outside its own state:

| Field | Description |
|-------|-------------|
| `id` | This instance's ID |
| `props` | Props from the parent. Route components get `{ params, query }` |
| `store` | The global store's state, or `{}` without a store |
| `route` | The current route: `{ path, params, query }` |
| `setState(partial)` | Merge changes into local state and render again |
| `getState()` | A copy of the current local state |
| `dispatch(action, payload?)` | Run a [store action](./state-management#dispatching-actions) |
| `emit(event, payload?)` | Emit an event on the [event bus](./event-bus) |
| `getRef(name)` | The DOM element with that `ref`, or `null` |

### Getting DOM elements

Give an element a `ref`, then get it with `ctx.getRef()` once the component is mounted:

```typescript
const SearchBox = defineComponent({
  name: 'SearchBox',
  render: () => ({ tag: 'input', props: { ref: 'field', placeholder: 'Search' } }),
  onMount(ctx) {
    (ctx.getRef('field') as HTMLInputElement | null)?.focus()
  }
})
```

### Emitting events

```typescript
const Player = defineComponent({
  name: 'Player',
  render: (_state, ctx) => ({
    tag: 'button',
    props: { onClick: () => ctx.emit('player:start', { track: 7 }) },
    children: ['Play']
  })
})
```

Vio adds the instance ID to the payload as `component`. Listen with `app.on()`:

```typescript
app.on('player:start', (event) => {
  console.log(event.payload) // { component: 'Player', track: 7 }
})
```

## Component IDs

Every mounted component has an ID based on its place in the tree:

| ID | Meaning |
|----|---------|
| `App` | The route's component |
| `App/TodoList` | `TodoList` inside `App` |
| `App/TodoList/Item[3]` | The `Item` with key `3` |
| `App/Badge.1` | The second `Badge` without a key inside `App` |

Use the ID to reach a component from the app object:

```typescript
app.setState('App/TodoList', { filter: 'done' })
app.getState('App/TodoList')
```

The path contains components only, not HTML elements. Give list items a `key` so their IDs don't depend on their position.

## Component Tree

`app.getComponentTree()` returns every mounted component, starting at the root:

```typescript
console.log(app.getComponentTree())
// {
//   id: 'Profile',
//   name: 'Profile',
//   state: { username: 'alice' },
//   props: { params: {}, query: {} },
//   children: [
//     { id: 'Profile/Badge', name: 'Badge', state: {}, props: { label: 'Admin', color: 'green' }, children: [] }
//   ]
// }
```

The result is plain data that's safe to serialize: functions are left out.

## Component Registry

`app.register()` keeps a list of component names, which you can read back with `app.getRegisteredComponents()`. You don't need to register a component to use it:

```typescript
app.register(Counter)
app.register(TodoList)

console.log(app.getRegisteredComponents())
// ['Counter', 'TodoList']
```

::: warning
Registering a component with a name that is already taken will throw an error. Each component name must be unique within the registry.
:::

## Full Example

A counter with a reusable button, lifecycle hooks and events:

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

const Button = defineComponent({
  name: 'Button',
  render(_state, ctx) {
    return {
      tag: 'button',
      props: { class: ['btn', `btn-${ctx.props.variant ?? 'primary'}`], onClick: ctx.props.onPress },
      children: [String(ctx.props.label)]
    }
  }
})

const Counter = defineComponent({
  name: 'Counter',
  state: { count: 0 },
  render(state, ctx) {
    const count = state.count as number
    return {
      tag: 'div',
      props: { class: 'counter' },
      children: [
        { tag: 'h1', children: [`Count: ${count}`] },
        { tag: Button, key: 'add', props: { label: 'Increment', onPress: () => ctx.setState({ count: count + 1 }) } },
        { tag: Button, key: 'reset', props: { label: 'Reset', variant: 'secondary', onPress: () => ctx.setState({ count: 0 }) } }
      ]
    }
  },
  onUpdate(ctx, prevState) {
    ctx.emit('counter:updated', { from: prevState.count, to: ctx.getState().count })
  }
})

const app = createApp({
  root: '#app',
  routes: [{ path: '/', component: Counter }]
})

app.on('counter:updated', (e) => {
  console.log(`Count went from ${e.payload.from} to ${e.payload.to}`)
})

app.mount()
app.setState('Counter', { count: 42 })
```
