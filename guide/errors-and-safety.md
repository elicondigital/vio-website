# Errors and Safety

## Error boundaries

When a component throws while rendering, the error goes to the nearest component with an `onError` hook: itself, or a parent. That component's contents are replaced with whatever the hook returns:

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

const Price = defineComponent({
  name: 'Price',
  render(_state, ctx) {
    const price = ctx.store.price as { amount: number } | null
    return { tag: 'p', children: [price!.amount.toFixed(2)] }
  }
})

const Page = defineComponent({
  name: 'Page',
  render: () => ({ tag: 'main', children: [{ tag: Price }] }),
  onError: (error) => ({
    tag: 'p',
    props: { role: 'alert' },
    children: [`Something went wrong: ${error.message}`]
  })
})

const app = createApp({
  root: '#app',
  routes: [{ path: '/', component: Page }],
  store: {
    state: { price: null },
    actions: { setPrice: (s, amount) => ({ ...s, price: { amount } }) }
  }
})

app.mount()                  // shows the fallback
app.dispatch('setPrice', 5)  // renders again and shows 5.00
```

Vio tries again on the next change to the boundary's state or props, or to the store.

`onError` covers rendering. Errors in lifecycle hooks and event handlers don't reach it. Without a boundary, a render error is thrown to whoever triggered the update, such as the `app.dispatch()` call.

## Finding errors

Vio reports problems on the [event bus](./event-bus):

```typescript
app.on('component:error', (e) => {
  console.error(e.payload.id, e.payload.phase, e.payload.message)
})
```

An event listener that throws doesn't affect the others. The error is logged to the console and recorded in the event history as `listener:error`.

Most errors start with a code, such as `E_NO_INSTANCE`. Errors from components are [`VioError`](/api/types#vioerror) objects with `code` and `componentId` properties.

| Code | Meaning |
|------|---------|
| `E_RENDER` | A component threw while rendering |
| `E_MOUNT`, `E_UPDATE`, `E_UNMOUNT` | A lifecycle hook threw |
| `E_NO_INSTANCE` | No mounted component has that ID |
| `E_MUTATION` | A store action changed state instead of returning a new object |
| `E_ACTION_RESULT` | A store action didn't return an object |
| `E_UPDATE_LOOP` | State kept changing during updates, often from `setState` in `onUpdate` |
| `E_REDIRECT_LOOP` | Route guards redirected more than 10 times |

## Blocked content

Vio never puts these on the page, even if a component returns them:

- The tags `script`, `base`, `meta`, `object`, `embed`, `frame`, `frameset` and `applet`
- Props that insert raw HTML: `innerHTML`, `outerHTML`, `srcdoc` and `dangerouslySetInnerHTML`
- Event handlers given as strings, such as `onClick: 'doSomething()'`
- `javascript:` and `vbscript:` URLs, and `data:` URLs that aren't images

Each one emits a `security:blocked` event. Use it to find out why something is missing:

```typescript
app.on('security:blocked', (e) => {
  console.warn('Blocked:', e.payload)
})
```

There's no setting to turn this off. To use a library that manages its own HTML, get an element with `ctx.getRef()` in `onMount` and pass it to the library.

::: warning
This reduces the risk of script injection, but it doesn't replace checking data on your server.
:::
