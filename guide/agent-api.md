# Agent API

Every Vio app has a small API for AI agents. It lets an agent see the page as text, operate it, and check the result, without screenshots or CSS selectors.

You can call it from code or tests. Agents outside the page reach the same methods through the [MCP tools](/devtools/mcp-tools) or the [CLI](/devtools/cli).

| Method | Returns |
|--------|---------|
| `app.manifest()` | Routes, store actions, mounted components and docs |
| `app.see(options?)` | The page as text |
| `app.find(query)` | The ref of one element |
| `app.act(ref, action, value?)` | A diff of the page |
| `app.invoke(action, payload?, options?)` | A diff of the page |
| `app.assert(condition)` | `{ pass, detail }` |
| `app.patchState(id, ops)` | Nothing. Applies a JSON Patch to a component's state |

## A complete example

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

interface Todo { id: number; text: string }

const Todos = defineComponent({
  name: 'Todos',
  state: { draft: '' },
  render(state, ctx) {
    const todos = ctx.store.todos as Todo[]
    return {
      tag: 'main',
      children: [
        {
          tag: 'input',
          props: {
            placeholder: 'New todo',
            value: state.draft,
            onInput: (e: Event) => ctx.setState({ draft: (e.target as HTMLInputElement).value })
          }
        },
        {
          tag: 'button',
          props: {
            onClick: () => {
              ctx.dispatch('add', state.draft)
              ctx.setState({ draft: '' })
            }
          },
          children: ['Add']
        },
        { tag: 'ul', children: todos.map(t => ({ tag: 'li', key: t.id, children: [t.text] })) }
      ]
    }
  }
})

const app = createApp({
  root: '#app',
  routes: [{ path: '/', component: Todos }],
  store: {
    state: { todos: [] },
    actions: {
      add: (s, text) => {
        const todos = s.todos as Todo[]
        return { ...s, todos: [...todos, { id: todos.length + 1, text: String(text) }] }
      },
      clear: (s) => ({ ...s, todos: [] })
    },
    meta: {
      add: { params: 'text:string', doc: 'Add a todo' },
      clear: { doc: 'Delete every todo', confirm: true }
    }
  }
})
app.mount()

console.log(app.see())

await app.act('textbox:New todo', 'fill', 'Buy milk')
await app.act('button:Add', 'click')
await app.invoke('add', 'Buy eggs')

const result = await app.assert({ text: 'Buy eggs', role: 'item', count: 2 })
console.log(result.pass) // true
```

## Seeing the page

`app.see()` returns one line per meaningful element. Layout wrappers are left out, and each element gets a ref that stays the same while it's on the page:

```
route=/
e1 app
 e2 main: e3 textbox "New todo" val="", e4 button "Add", e5 list
```

An element with only a few simple children shows them on its own line, after a colon.

| Option | Description |
|--------|-------------|
| `diff` | Return only what changed since the last snapshot with the same options |
| `ref` | Show one element and its contents |
| `depth` | Maximum nesting. Default 12 |
| `page`, `pageSize` | Page through long lists. Default 50 children per page |

Good HTML makes good snapshots. Use real buttons, labels, lists and headings, and add `aria-label` where the text alone isn't clear.

Password values are hidden. Add `data-vio-redact` to any other field whose value agents shouldn't read.

## Acting on it

`app.act()` works like a user. It takes a ref or a [query](/devtools/mcp-tools#refs) such as `button:Add`:

```typescript
await app.act('textbox:Email', 'fill', 'ada@example.com')
await app.act('group:Buy milk>button.delete', 'click')
await app.act('textbox:Email', 'press', 'Enter')
```

`app.invoke()` runs a store action by name. It's more reliable than clicking, because it doesn't depend on the layout.

Both wait for the page to update, then return a diff:

```
+ e6 item "Buy milk" in e5
```

## Describing store actions

Agents learn what your actions do from the store's `meta`:

```typescript
const store = {
  state: { todos: [] },
  actions: {
    add: (s: Record<string, unknown>, text: unknown) => ({ ...s, todos: [...(s.todos as unknown[]), text] }),
    clear: (s: Record<string, unknown>) => ({ ...s, todos: [] })
  },
  meta: {
    add: { params: 'text:string', doc: 'Add a todo' },
    clear: { doc: 'Delete every todo', confirm: true }
  }
}
```

An action with `confirm: true` fails with `E_CONFIRM` unless it's called with `{ confirm: true }`. Use it for anything the user should approve first.

::: warning
`confirm` only applies to `app.invoke()` and the tools built on it. It's a reminder for well-behaved agents, not access control: `app.dispatch()` and clicking a button still run the action.
:::

## Checking the result

`app.assert()` retries until the condition holds, for up to 1 second by default. It returns a result instead of throwing:

```typescript
await app.assert({ text: 'Saved' })
await app.assert({ route: '/done' })
await app.assert({ state: '/todos/0/text', equals: 'Buy milk' })
await app.assert({ ref: 'checkbox:Done', checked: true })
await app.assert({ text: 'Loading', not: true, timeout: 3000 })
```

When it fails, `detail` says what was found instead. See [`AssertCondition`](/api/types#assertcondition) for every field.

## Changing component state

`app.patchState()` applies a JSON Patch to one component's state. If any operation fails, none are applied:

```typescript
app.patchState('Todos', [
  { op: 'replace', path: '/draft', value: 'Buy bread' }
])
```

The supported operations are `add`, `remove`, `replace` and `test`. This is also how agents edit [generated UI](./generated-ui).

## Instructions for agents

The npm package includes `AGENTS.md`, a short summary of the framework and this API. Point your coding agent at `node_modules/@elicondigital/vio/AGENTS.md`.
