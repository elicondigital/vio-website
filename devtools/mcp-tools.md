# MCP Tools Reference

Vio Devtools gives an AI agent 8 MCP tools. Each one maps to a method of the [Agent API](/guide/agent-api), so what you learn here also applies in code and in the [CLI](./cli).

| Tool | Use it to |
|------|-----------|
| [`vio_manifest`](#vio-manifest) | List routes, store actions, mounted components and their docs |
| [`vio_see`](#vio-see) | Read the page as compact text |
| [`vio_act`](#vio-act) | Click, fill, select and press |
| [`vio_invoke`](#vio-invoke) | Run a store action |
| [`vio_assert`](#vio-assert) | Wait for a condition and check it |
| [`vio_state`](#vio-state) | Read state, or change a component's state |
| [`vio_nav`](#vio-nav) | Go to a route |
| [`vio_debug`](#vio-debug) | Inspect the component tree, recent events or errors |

::: tip Upgrading from 0.1.0
These replace the 11 tools of version 0.1.0. See [what replaced each tool](/guide/upgrading#devtools).
:::

## Refs and queries {#refs}

`vio_see` gives every element a ref such as `e5`. A ref stays the same for as long as the element is on the page.

Anywhere a tool takes a `ref`, you can pass a query instead:

| Query | Matches |
|-------|---------|
| `button:Add` | The button named "Add" |
| `textbox` | The only text box on the page |
| `button.delete` | The button with class `delete` |
| `group:Eggs>button.toggle` | The toggle button inside the group named "Eggs" |
| `e20>button` | The button inside element `e20` |

Names match exactly first (ignoring case), then by substring. If a query matches nothing or more than one element, the tool returns an error. For ambiguous matches, the error lists the candidates.

## vio_manifest

Describes what the app can do. Call it first. It takes no parameters.

```json
{
  "route": "/",
  "routes": ["/", "/admin (guard)"],
  "actions": { "addTodo": "text:string · Add a todo", "clear": "confirm" },
  "components": ["App", "TodoList"]
}
```

The text next to each action comes from the store's [`meta`](/api/store#meta). `docs` is included when a mounted component defines `doc`, as [spec views](/guide/generated-ui) do.

## vio_see

Returns the page as text, one line per meaningful element.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `diff` | `boolean` | No | Return only what changed since the last snapshot with the same options |
| `ref` | `string` | No | Show only this element and its contents |
| `depth` | `number` | No | Maximum nesting. Deeper lines collapse into `(+N)`. Default 12 |
| `page` | `number` | No | Page of a long list to show, starting at 0. Lists are split every 50 children |

```
route=/
e1 app
 e2 main
  e3 form: e4 textbox "New todo" val="", e5 button "Add"
  e6 list
   e7 item "Buy milk": e8 checkbox, e9 button "Delete"
```

In a diff, `+` marks an added line, `~` a changed or moved one, and `-` a removed one. If nothing changed, the result is `no changes`.

Password fields show as `***`. Add a `data-vio-redact` attribute to hide the value of any other field.

## vio_act

Acts on an element, then returns a diff of the page.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ref` | `string` | Yes | A ref or [query](#refs) |
| `action` | `string` | Yes | `click`, `fill`, `check`, `uncheck`, `select`, `press`, `focus`, `blur`, `hover` or `submit` |
| `value` | `string` | No | Text for `fill`, option value for `select`, key for `press` (default `Enter`) |

```json
{ "ref": "textbox:New todo", "action": "fill", "value": "Buy eggs" }
```

## vio_invoke

Runs a named store action, then returns a diff of the page. Prefer it to clicking when an action exists for what you want.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | `string` | Yes | Store action name |
| `payload` | any | No | Passed to the action |
| `confirm` | `boolean` | No | Required for actions marked `confirm` in the manifest. Set it only after the user approves |

```json
{ "action": "addTodo", "payload": "Buy eggs" }
```

Without `confirm`, a protected action fails with `E_CONFIRM` and doesn't run.

## vio_assert

Waits until every given condition holds, then returns `{ "pass": true }`. If time runs out, it returns `{ "pass": false, "detail": "..." }`, where `detail` says what was found instead.

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | `string` | The page contains this text. With `ref`, that element contains it |
| `route` | `string` | The current route path equals this |
| `state` | `string` | JSON Pointer into the store, or into a component's state when `of` is set |
| `of` | `string` | Component instance ID that `state` refers to |
| `equals` | any | Expected value at `state`. Without it, the value only has to exist |
| `ref` | `string` | Element to check, as a ref or query |
| `checked` | `boolean` | Whether the `ref` element is checked |
| `role` | `string` | At least one element has this role, such as `item` |
| `count` | `number` | Exact number of elements with that `role` |
| `not` | `boolean` | Invert the whole check |
| `timeout` | `number` | How long to keep trying, in milliseconds. Default 1000, maximum 4000 |

```json
{ "text": "1 item left", "role": "item", "count": 1 }
```

## vio_state

Reads the store or a component's state, or changes a component's state.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | `string` | No | Component instance ID. Without it, the tool reads the store |
| `path` | `string` | No | JSON Pointer to one value, such as `/todos/0/text` |
| `set` | `object` | No | Merged into the component's state. Needs `id` |
| `patch` | `array` | No | JSON Patch applied to the component's state. Needs `id` |

Reads and `set` return the value at `path`. `patch` returns a diff of the page. Its operations are `add`, `remove`, `replace` and `test`. If one fails, none are applied.

```json
{
  "id": "App/Counter",
  "patch": [{ "op": "replace", "path": "/count", "value": 5 }]
}
```

The store can't be written directly. Use `vio_invoke`, so changes always go through your actions.

## vio_nav

Goes to a route, then returns a diff of the page. Fails with `E_NOT_FOUND` when no route matches.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | `string` | Yes | Route path, such as `/users/42?tab=posts` |

## vio_debug

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `what` | `string` | Yes | `tree`, `events` or `errors` |
| `limit` | `number` | No | Number of events or errors to return. Default 20 |

- `tree` returns every mounted component with its ID, state and props. Use it to find IDs for `vio_state`.
- `events` returns recent events from the [event bus](/guide/event-bus).
- `errors` returns recent `component:error`, `listener:error`, `security:blocked` and `route:notfound` events.

## Errors

A failed call returns `isError: true` and a message. Most start with a code and say how to fix the problem:

| Message | What to do |
|---------|------------|
| `No Vio app connected` | Open the app and make sure it calls `connectDevtools(app)` |
| `Timeout: ...` | The app took over 5 seconds to answer. Check that the page isn't frozen |
| `E_REF` | The element is gone. Call `vio_see` for fresh refs |
| `E_FIND` | No element matches the query. Check roles and names with `vio_see` |
| `E_AMBIGUOUS` | Several elements match. Add a name, class or parent |
| `E_DISABLED` | The element is disabled |
| `E_UNKNOWN_ACTION` | No such store action. The message lists the available ones |
| `E_CONFIRM` | Ask the user, then call again with `confirm: true` |
