# defineComponent

Creates a component definition object from a configuration. This is the standard way to define reusable UI components in Vio.

## Import

```ts
import { defineComponent } from '@elicondigital/vio'
```

## Signature

```ts
function defineComponent(def: {
  name: string
  doc?: string
  state?: Record<string, unknown>
  render: RenderFunction
  onMount?: (ctx: ComponentContext) => void | (() => void)
  onUpdate?: (ctx: ComponentContext, prevState: Record<string, unknown>) => void
  onUnmount?: (ctx: ComponentContext) => void
  onError?: (error: Error, ctx: ComponentContext) => VioNodeDescriptor | null
}): ComponentDef
```

## Parameters

The function accepts a single configuration object with the following properties:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | `string` | Yes | Name for the component, used in its instance ID |
| `doc` | `string` | No | Note for agents, shown in `app.manifest()` while the component is mounted |
| `state` | `Record<string, unknown>` | No | Initial state object (defaults to `{}`) |
| `render` | [`RenderFunction`](#renderfunction) | Yes | Pure function that returns a node descriptor, or `null` to show nothing |
| `onMount` | `(ctx: ComponentContext) => void \| (() => void)` | No | Called when the component is mounted to the DOM. May return a cleanup function. |
| `onUpdate` | `(ctx: ComponentContext, prevState: Record<string, unknown>) => void` | No | Called after `setState` has updated the DOM |
| `onUnmount` | `(ctx: ComponentContext) => void` | No | Called just before the component is removed from the DOM |
| `onError` | `(error: Error, ctx: ComponentContext) => VioNodeDescriptor \| null` | No | [Error boundary](#onerror): returns fallback UI when this component or one inside it fails to render |

## Return Type

Returns a [`ComponentDef`](./types#componentdef) object.

## RenderFunction

```ts
type RenderFunction = (
  state: Record<string, unknown>,
  ctx: ComponentContext
) => VioNodeDescriptor | null
```

The render function receives the component's local state and its [context](#componentcontext), which holds the props, store, route and update functions. It returns a [`VioNodeDescriptor`](./types#vionodedescriptor), or `null` to show nothing.

```ts
const Counter = defineComponent({
  name: 'Counter',
  state: { count: 0 },
  render: (state, ctx) => ({
    tag: 'div',
    children: [
      { tag: 'span', children: [`Count: ${state.count}`] },
      {
        tag: 'button',
        props: { onClick: () => ctx.setState({ count: (state.count as number) + 1 }) },
        children: ['+']
      }
    ]
  })
})
```

## ComponentContext Interface {#componentcontext}

`render` and the lifecycle hooks receive a `ComponentContext`:

```ts
interface ComponentContext {
  readonly id: string
  readonly props: Record<string, unknown>
  readonly store: Record<string, unknown>
  readonly route: RouteInfo
  setState: (partial: Record<string, unknown>) => void
  getState: () => Record<string, unknown>
  dispatch: (action: string, payload?: unknown) => void
  emit: (event: string, payload?: unknown) => void
  getRef: (name: string) => Element | null
}
```

| Property | Description |
|----------|-------------|
| `id` | This instance's ID |
| `props` | Props from the parent. Route components get `{ params, query }` |
| `store` | The store's state, or `{}` without a store |
| `route` | The current [`RouteInfo`](./types#routeinfo) |

### setState(partial)

Merges a partial state into the component's current state and renders the component again. Don't call it while rendering.

| Parameter | Type | Description |
|-----------|------|-------------|
| `partial` | `Record<string, unknown>` | Key-value pairs to merge into the current state |

```ts
onMount: (ctx) => {
  ctx.setState({ loading: true })
}
```

### getState()

Returns a copy of the component's current state.

```ts
onUpdate: (ctx, prevState) => {
  const current = ctx.getState()
  if (current.count !== prevState.count) {
    console.log('Count changed!')
  }
}
```

### dispatch(action, payload?)

Runs a [store action](./store). Throws `E_NO_STORE` if the app has no store.

```ts
render: (_state, ctx) => ({
  tag: 'button',
  props: { onClick: () => ctx.dispatch('increment') },
  children: ['+']
})
```

### emit(event, payload?)

Emits an event on the application's event bus. The instance ID is added to the payload as `component`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `event` | `string` | Event type |
| `payload` | `unknown` | Optional event data |

```ts
onMount: (ctx) => {
  ctx.emit('counter:ready', { id: 'main-counter' })
}
```

### getRef(name)

Returns the element this component rendered with that `ref` prop, or `null` if it isn't on the page.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | The ref name to look up |

```ts
onMount: (ctx) => {
  const input = ctx.getRef('search-input') as HTMLInputElement | null
  input?.focus()
}
```

## ComponentInstance Type {#componentinstance}

When a component is mounted, Vio creates a `ComponentInstance` to track it internally. This type is used primarily by the runtime and devtools.

```ts
interface ComponentInstance {
  id: string
  def: ComponentDef
  state: Record<string, unknown>
  props: Record<string, unknown>
  node: VioNodeDescriptor | null
  element: Element | null
  parentId: string | null
  childIds: string[]
  key?: string | number
  cleanup?: () => void
}
```

| Property | Type | Description |
|----------|------|-------------|
| `id` | `string` | Unique ID based on the component's place in the tree, such as `App/List/Item[3]` |
| `def` | `ComponentDef` | The component definition used to create this instance |
| `state` | `Record<string, unknown>` | Current component state |
| `props` | `Record<string, unknown>` | Current props |
| `node` | `VioNodeDescriptor \| null` | Last rendered virtual node |
| `element` | `Element \| null` | The component's own top element |
| `parentId` | `string \| null` | ID of the component that contains it |
| `childIds` | `string[]` | IDs of the components inside it |
| `key` | `string \| number \| undefined` | Its key, if any |
| `cleanup` | `(() => void) \| undefined` | Cleanup function returned by `onMount`, if any |

## Lifecycle Hooks

Components have three lifecycle hooks, and `onError` for failures:

### onMount

Called once after the component is rendered and inserted into the DOM. Use this for setting up event listeners, timers, or fetching data.

If you return a function from `onMount`, it will be called as a cleanup when the component unmounts.

```ts
const Timer = defineComponent({
  name: 'Timer',
  state: { seconds: 0 },
  render: (state) => ({
    tag: 'p',
    children: [`Elapsed: ${state.seconds}s`]
  }),
  onMount: (ctx) => {
    const id = setInterval(() => {
      const { seconds } = ctx.getState() as { seconds: number }
      ctx.setState({ seconds: seconds + 1 })
    }, 1000)

    // Cleanup: stop the timer when the component unmounts
    return () => clearInterval(id)
  }
})
```

### onUpdate

Called after `setState` has updated the DOM. Receives the previous state as the second argument. It doesn't run when only props or the store changed.

```ts
const Logger = defineComponent({
  name: 'Logger',
  state: { value: '' },
  render: (state, ctx) => ({
    tag: 'input',
    props: {
      value: state.value,
      onInput: (e: Event) => ctx.setState({ value: (e.target as HTMLInputElement).value })
    }
  }),
  onUpdate: (ctx, prevState) => {
    const current = ctx.getState()
    if (current.value !== prevState.value) {
      ctx.emit('logger:changed', { value: current.value })
    }
  }
})
```

### onUnmount

Called when the component is about to be removed from the DOM. Use this for final cleanup that is not covered by the `onMount` return value.

```ts
const Tracker = defineComponent({
  name: 'Tracker',
  state: {},
  render: () => ({ tag: 'div', children: ['Tracking...'] }),
  onUnmount: (ctx) => {
    ctx.emit('tracker:stopped')
  }
})
```

### onError

Called when this component, or one inside it, throws while rendering. Return what to show instead. Vio tries the normal render again on the next change.

```ts
const Safe = defineComponent({
  name: 'Safe',
  render: () => ({ tag: 'div', children: [{ tag: Counter }] }),
  onError: (error) => ({ tag: 'p', props: { role: 'alert' }, children: [error.message] })
})
```

See [Errors and Safety](/guide/errors-and-safety).

## Full Example

```ts
import { defineComponent } from '@elicondigital/vio'

const TodoList = defineComponent({
  name: 'TodoList',
  state: { items: [], input: '' },
  render: (state, ctx) => ({
    tag: 'div',
    children: [
      { tag: 'h2', children: ['Todo List'] },
      {
        tag: 'ul',
        children: (state.items as string[]).map((item, i) => ({ tag: 'li', key: i, children: [item] }))
      },
      {
        tag: 'input',
        props: {
          value: state.input,
          placeholder: 'New item',
          onInput: (e: Event) => ctx.setState({ input: (e.target as HTMLInputElement).value })
        }
      },
      {
        tag: 'button',
        props: {
          onClick: () => ctx.setState({ items: [...(state.items as string[]), state.input], input: '' })
        },
        children: ['Add']
      }
    ]
  }),
  onUpdate: (ctx, prevState) => {
    const count = (ctx.getState().items as string[]).length
    if (count !== (prevState.items as string[]).length) ctx.emit('todo:changed', { count })
  }
})
```

## Related

- [ComponentDef type](./types#componentdef)
- [ComponentContext type](./types#componentcontext)
- [ComponentInstance type](./types#componentinstance)
- [Components guide](/guide/components)
- [createApp](./create-app)
