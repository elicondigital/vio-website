# Batch Operations

`app.batch()` applies several changes at once. The page updates a single time at the end, so users never see the steps in between.

```typescript
app.batch([
  { action: 'setState', target: 'App/Profile', payload: { name: 'Alice' } },
  { action: 'dispatch', payload: { action: 'addPoints', payload: 5 } },
  { action: 'navigate', target: '/dashboard' }
])
```

Operations run in order, and the page is up to date when `batch` returns.

## Operations

| `action` | `target` | `payload` |
|----------|----------|-----------|
| `setState` | Component instance ID | State to merge |
| `dispatch` | -- | `{ action, payload }`: the store action and its payload |
| `removeComponent` | Component instance ID | -- |
| `navigate` | Route path | -- |

Use `app.getComponentTree()` to find instance IDs. See [Component IDs](./components#component-ids).

::: tip
A component removed with `removeComponent` comes back when its parent renders again, if the parent still includes it. To hide something for good, change the state that shows it.
:::

## When something fails

Vio checks every operation before running any of them. If one names an unknown action, component or store action, `batch` throws and nothing changes.

If an operation throws while running, component state and the store go back to what they were, and `batch` throws the error. Navigation and removed components aren't undone.

```typescript
try {
  app.batch([
    { action: 'dispatch', payload: { action: 'addPoints', payload: 5 } },
    { action: 'setState', target: 'Missing', payload: { open: true } }
  ])
} catch (err) {
  console.error(err) // E_NO_INSTANCE batch[1]: no instance with id "Missing"
}
```

## Events

| Event | Payload | When |
|-------|---------|------|
| `batch:start` | `{ operations }` | After the checks, before the first operation |
| `batch:end` | `{ operations }`, plus `error` if it failed | After the last operation, or after a failure is undone |

```typescript
app.on('batch:end', (e) => {
  console.log(`Batch of ${e.payload.operations} finished`, e.payload.error ?? '')
})
```

The events for each operation, such as `state:change`, are emitted as usual.

## Example: finishing a form

```typescript
app.batch([
  { action: 'setState', target: 'App/ContactForm', payload: { name: '', email: '', message: '' } },
  { action: 'dispatch', payload: { action: 'notify', payload: 'Message sent!' } },
  { action: 'navigate', target: '/thank-you' }
])
```
