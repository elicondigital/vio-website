# Generated UI

An agent can describe a screen as JSON instead of writing code. You decide which components it may use, and Vio checks every description before it reaches the page.

This lives in a separate entry point, `@elicondigital/vio/spec`, so apps that don't use it don't load it.

## Quick start

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'
import { defineCatalog, defineSpecView } from '@elicondigital/vio/spec'

// 1. A component agents may use
const Badge = defineComponent({
  name: 'Badge',
  render: (_state, ctx) => ({
    tag: 'span',
    props: { class: ['badge', String(ctx.props.tone ?? 'info')] },
    children: [String(ctx.props.label)]
  })
})

// 2. The catalog of allowed components
const catalog = defineCatalog({
  components: {
    Badge: {
      component: Badge,
      doc: 'Status label',
      props: { 'label!': 'string', tone: ['info', 'warn'] }
    }
  }
})

// 3. A component that renders specs
const View = defineSpecView({ name: 'View', catalog, actions: ['toggle'] })

interface Todo { id: number; text: string; done: boolean }

const app = createApp({
  root: '#app',
  routes: [{ path: '/', component: View }],
  store: {
    state: { todos: [{ id: 1, text: 'Buy milk', done: false }] },
    actions: {
      toggle: (s, id) => ({
        ...s,
        todos: (s.todos as Todo[]).map(t => t.id === id ? { ...t, done: !t.done } : t)
      })
    }
  }
})
app.mount()

// 4. The agent fills it in
app.patchState('View', [{
  op: 'replace',
  path: '/spec',
  value: {
    root: 'page',
    nodes: {
      page: { type: 'section', children: ['status', 'list'] },
      status: { type: 'Badge', props: { label: 'Live' } },
      list: { type: 'ul', children: ['row'] },
      row: {
        type: 'li',
        each: '/todos',
        key: 'id',
        text: { $item: '/text' },
        props: { onClick: { $action: 'toggle', args: { $item: '/id' } } }
      }
    }
  }
}])
```

From outside the page, an agent makes the same change with the [`vio_state`](/devtools/mcp-tools#vio-state) tool. It finds the catalog and spec format in `app.manifest().docs`.

## The catalog

Each entry names a component and the props a spec may set:

| Field | Description |
|-------|-------------|
| `component` | The component to render |
| `doc` | One line telling agents what it's for |
| `props` | Allowed props and their types. End a name with `!` to make it required |
| `children` | Set to `true` to accept children, passed to the component as `ctx.props.children` |

A prop type is `string`, `number`, `boolean`, `array`, `object`, `action`, `any`, or an array of allowed values.

Specs can also use common HTML tags such as `div`, `button` and `table`. To limit them, pass your own list: `defineCatalog({ components, html: ['div', 'p'] })`.

## The spec format

A spec is a flat map of nodes, plus the ID of the root one:

| Node field | Description |
|------------|-------------|
| `type` | A catalog component or an allowed HTML tag |
| `props` | Props for it |
| `text` | Text shown before the children |
| `children` | IDs of child nodes. Each node can be used once |
| `each` | Repeat this node for every item of an array in the store |
| `key` | Item field that identifies each repeated node |

Because nodes are flat, an agent can change one without resending the screen:

```typescript
app.patchState('View', [
  { op: 'replace', path: '/spec/nodes/status/props/label', value: 'Offline' }
])
```

### Values

| Value | Meaning |
|-------|---------|
| `{ $state: '/user/name' }` | Read from the store |
| `{ $item: '/text' }` | Read from the current item, inside `each` |
| `{ $action: 'toggle', args }` | Run a store action. Use it for `on*` props and `action` props |
| `{ $event: 'value' }` | Inside `args`, the input's `value` or `checked` |

## Validation

An invalid spec is never rendered. The view shows its errors instead, where the agent can read them with `app.see()`:

```
E_SPEC_PROP /nodes/status/props/lable: Badge has no prop "lable"; did you mean "label"?
```

These are always rejected: unknown tags and components, functions, handlers that aren't `$action`, raw HTML props, `__proto__` keys, cycles, and specs that are too large or too deep.

List your store actions in `actions`, as in the example above. Otherwise the action names in a spec aren't checked.

You can also validate a spec yourself. See the [Spec API](/api/spec).
