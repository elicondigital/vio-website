# Upgrading to 3.0

Vio moved from `@atrotos` to `@elicondigital`, and version 3.0 has breaking changes. This page covers moving from `@atrotos/vio` 2.0.0 and `@atrotos/vio-devtools` 0.1.0.

## 1. Change the packages

```bash
npm uninstall @atrotos/vio @atrotos/vio-devtools
npm install @elicondigital/vio @elicondigital/vio-devtools
```

Leave out the devtools package if you don't use it. Then replace `@atrotos/` with `@elicondigital/` in your imports and in `.mcp.json`.

## 2. Update render functions

The second argument of `render` is now a [context object](./components#componentcontext) instead of the store. The store is `ctx.store`:

```typescript
// Before
render(state, store) {
  return { tag: 'p', children: [String(store?.theme)] }
}

// After
render(state, ctx) {
  return { tag: 'p', children: [String(ctx.store.theme)] }
}
```

The context also has `setState`, `dispatch`, `props` and `route`, so event handlers can now update state directly.

## 3. Check the behavior changes

| Area | What changed |
|------|--------------|
| Store state | Frozen by default. An action that mutates it throws `E_MUTATION`. As a stopgap, set `freeze: false` in the store config |
| Store actions | Must return an object, or they throw `E_ACTION_RESULT` |
| Instance IDs | Now based on position: `Counter`, `App/List/Item[3]`. They were `Counter-1` |
| Nested components | Each one is now a real instance with its own state and lifecycle hooks |
| `app.setState` | Throws `E_NO_INSTANCE` when the ID doesn't exist |
| Batches | Checked before they run. Unknown actions, IDs and store actions throw. State is restored if an operation fails |
| Batch actions | `addComponent` and `updateProps` are gone from the types. They never did anything |
| Same component on two routes | Keeps its state when you move between them, instead of remounting |
| Unknown routes | The page is cleared and `route:notfound` is emitted. Add a `*` route to show a 404 page |
| Route guards | Run even without a store. Only `true` allows the route, and a string redirects |
| Form inputs | `value` and `checked` follow your state. If a handler doesn't accept an edit, it's undone |
| Unsafe content | Script tags, `innerHTML` and similar are [dropped](./errors-and-safety#blocked-content) |

### Inputs

This is the change most likely to show up in existing pages. If you set `value`, also update it from `onInput`:

```typescript
{
  tag: 'input',
  props: {
    value: state.name,
    onInput: (e: Event) => ctx.setState({ name: (e.target as HTMLInputElement).value })
  }
}
```

## 4. Update devtools {#devtools}

Version 0.2.0 replaces the 11 MCP tools with 8. Update any prompts or scripts that name the old ones:

| Old tool | Use instead |
|----------|-------------|
| `vio_get_state`, `vio_get_store` | `vio_state` |
| `vio_set_state` | `vio_state` with `set` or `patch` |
| `vio_dispatch` | `vio_invoke` |
| `vio_navigate` | `vio_nav` |
| `vio_get_component_tree` | `vio_debug` with `tree` |
| `vio_get_event_history` | `vio_debug` with `events` |
| `vio_get_registered_components` | `vio_manifest`, which lists mounted components |
| `vio_batch`, `vio_emit`, `vio_remove_component` | No equivalent tool. Call `app.batch()`, `app.emit()` or `app.removeComponent()` in code |

New tools let agents read and operate the page itself: `vio_see`, `vio_act` and `vio_assert`. See the [MCP Tools Reference](/devtools/mcp-tools).

## What's new

- [Agent API](./agent-api): see, operate and check a running app
- [Generated UI](./generated-ui): screens described as validated JSON
- [Error boundaries](./errors-and-safety)
- [The `vio` CLI](/devtools/cli)
