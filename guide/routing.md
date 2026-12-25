# Routing

Vio includes a built-in hash-based router. Routes map URL paths to components, support dynamic parameters and query strings, and can be protected with guard functions.

## Defining Routes

A route is an object with a `path` and a `component`. Optionally, add a `guard` function for access control.

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

const Home = defineComponent({
  name: 'Home',
  render() {
    return { tag: 'h1', children: ['Home Page'] }
  }
})

const About = defineComponent({
  name: 'About',
  render() {
    return { tag: 'h1', children: ['About Page'] }
  }
})

const app = createApp({
  root: '#app',
  routes: [
    { path: '/', component: Home },
    { path: '/about', component: About }
  ]
})

app.mount()
```

Routes are matched in order. The first route whose pattern matches the current path wins. If no route matches, the page is cleared, `route:notfound` is emitted and `app.navigate()` returns `false`. Add a [catch-all route](#wildcard-catch-all-route) to show a 404 page instead.

### Route Interface

```typescript
interface Route {
  path: string
  component: ComponentDef
  guard?: (store: Record<string, unknown>) => boolean | string
}
```

## Hash-Based Routing

Vio uses **hash-based URLs**. The path portion comes after the `#` in the URL:

```
https://myapp.com/#/           → matches "/"
https://myapp.com/#/about      → matches "/about"
https://myapp.com/#/users/42   → matches "/users/:id"
```

When `app.mount()` is called, Vio reads the current `window.location.hash` and navigates to the matching route. It also listens for the browser's `hashchange` event, so the back/forward buttons work automatically.

::: tip
Hash-based routing works with static file hosts (GitHub Pages, S3, Netlify) without any server configuration. No rewrite rules needed.
:::

## Route Parameters

Use the `:param` syntax for parts of the path that vary. The component reads them from `ctx.route`:

```typescript
const UserProfile = defineComponent({
  name: 'UserProfile',
  render(_state, ctx) {
    return {
      tag: 'div',
      children: [
        { tag: 'h1', children: ['User Profile'] },
        { tag: 'p', children: [`User ID: ${ctx.route.params.id}`] }
      ]
    }
  }
})

const routes = [
  { path: '/', component: Home },
  { path: '/users/:id', component: UserProfile },
  { path: '/posts/:category/:slug', component: PostPage }
]
```

At `/users/42`, `ctx.route` is:

```typescript
{ path: '/users/42', params: { id: '42' }, query: {} }
```

Any component can read `ctx.route`, not only the route's own. The route's component also gets `params` and `query` as props. Outside components, use `app.getRoute()`.

::: warning
Route parameters are always strings. If you need a number, parse it yourself: `Number(params.id)`.
:::

## Query Strings

Query strings are parsed into `ctx.route.query`:

```
#/search?q=vio&page=2
```

```typescript
{
  path: '/search',
  params: {},
  query: { q: 'vio', page: '2' }
}
```

Keys and values are URL-decoded, and `+` becomes a space. Query parameters are always strings, like route params.

## Moving Between Routes

When the next route uses a different component, the old one is unmounted and the new one mounted.

When it uses the **same** component, such as going from `/users/1` to `/users/2`, the component stays mounted and keeps its local state. It renders again with the new route. `onMount` doesn't run again, so load data for a new `id` in response to `route:after`, or keep it in the store.

## Route Guards

Guards are functions that control access to a route. A guard receives the current **store state** and returns one of:

| Return value | Result |
|--------------|--------|
| `true` | The route is allowed |
| `false` | The route is skipped, and the next matching route is tried |
| A path, such as `'/login'` | Redirect there |

Only `true` allows the route. A value that is merely truthy, such as a user object, doesn't.

```typescript
const store = {
  state: {
    user: null,
    isAdmin: false
  },
  actions: {
    login(state, user) {
      return { ...state, user, isAdmin: user.role === 'admin' }
    },
    logout(state) {
      return { ...state, user: null, isAdmin: false }
    }
  }
}

const routes = [
  { path: '/', component: Home },
  { path: '/login', component: LoginPage },
  {
    path: '/dashboard',
    component: Dashboard,
    guard: (store) => store.user !== null || '/login'
  },
  {
    path: '/admin',
    component: AdminPanel,
    guard: (store) => store.isAdmin === true
  }
]

const app = createApp({ root: '#app', store, routes })
app.mount()
```

Visitors who aren't logged in are sent from `/dashboard` to `/login`. `/admin` is skipped for anyone who isn't an admin, so they see your catch-all route, if you have one.

Guards run when navigating, not when the store changes. After logging someone out, call `app.navigate()` yourself. Without a store, guards receive `{}`.

::: warning
Guards control what the page shows. Always check permissions on your server too.
:::

### Wildcard Catch-All Route

Use `*` as the path to create a catch-all route for 404 pages:

```typescript
const NotFound = defineComponent({
  name: 'NotFound',
  render() {
    return {
      tag: 'div',
      children: [
        { tag: 'h1', children: ['404'] },
        { tag: 'p', children: ['Page not found'] }
      ]
    }
  }
})

const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About },
  { path: '*', component: NotFound }  // catches everything else
]
```

The wildcard route can also have a guard. Place it last in the array since routes are matched in order.

## Programmatic Navigation

Navigate from code using `app.navigate()`:

```typescript
// Navigate to a path
app.navigate('/about')
app.navigate('/users/42')
app.navigate('/search?q=vio')
```

This shows the matching component and updates the URL hash. It returns `true`, or `false` if no route matched. In a component, link with `href: '#/about'`.

::: warning
If no routes are configured, calling `app.navigate()` throws an error: `"No routes configured"`.
:::

## Route Events

Every successful navigation emits three events on the event bus, in order. All of them are emitted before the new component mounts:

### `route:before`

Emitted before the route change takes effect.

```typescript
app.on('route:before', (event) => {
  console.log('Leaving:', event.payload.from)  // previous path or null
  console.log('Going to:', event.payload.to)   // target path
})
```

### `route:change`

Emitted when the current route has changed.

```typescript
app.on('route:change', (event) => {
  console.log('From:', event.payload.from)
  console.log('To:', event.payload.to)
  console.log('Params:', event.payload.params)
})
```

### `route:after`

Emitted last, with the final path.

```typescript
app.on('route:after', (event) => {
  console.log('Now at:', event.payload.path)
  console.log('Params:', event.payload.params)
})
```

### `route:notfound`

Emitted instead of the others when no route matches.

```typescript
app.on('route:notfound', (event) => {
  console.log('No route for:', event.payload.path)
})
```

## Complete Example

Here is a full routing example with authentication:

```typescript
import { createApp, defineComponent } from '@elicondigital/vio'

// --- Components ---

const LoginPage = defineComponent({
  name: 'LoginPage',
  render(_state, ctx) {
    return {
      tag: 'div',
      children: [
        { tag: 'h1', children: ['Login'] },
        { tag: 'button', props: { onClick: () => ctx.dispatch('login', { name: 'Alice' }) }, children: ['Sign In'] }
      ]
    }
  }
})

const Dashboard = defineComponent({
  name: 'Dashboard',
  render(_state, ctx) {
    const user = ctx.store.user as { name: string } | null
    return {
      tag: 'div',
      children: [
        { tag: 'h1', children: [`Welcome, ${user?.name ?? 'User'}`] },
        { tag: 'a', props: { href: '#/settings' }, children: ['Settings'] }
      ]
    }
  }
})

const Settings = defineComponent({
  name: 'Settings',
  render() {
    return { tag: 'h1', children: ['Settings'] }
  }
})

const NotFound = defineComponent({
  name: 'NotFound',
  render() {
    return {
      tag: 'div',
      children: [
        { tag: 'h1', children: ['404 — Not Found'] },
        { tag: 'a', props: { href: '#/' }, children: ['Go Home'] }
      ]
    }
  }
})

// --- Store ---

const store = {
  state: { user: null },
  actions: {
    login: (state: Record<string, unknown>, user: unknown) => ({ ...state, user }),
    logout: (state: Record<string, unknown>) => ({ ...state, user: null })
  }
}

// --- Routes ---

const isLoggedIn = (store: Record<string, unknown>) => store.user !== null || '/'

const routes = [
  { path: '/', component: LoginPage },
  { path: '/dashboard', component: Dashboard, guard: isLoggedIn },
  { path: '/settings', component: Settings, guard: isLoggedIn },
  { path: '*', component: NotFound }
]

// --- App ---

const app = createApp({ root: '#app', store, routes })

// Log all route changes
app.on('route:change', (event) => {
  console.log(`Navigated: ${event.payload.from} → ${event.payload.to}`)
})

// Go to the dashboard after login
app.on('store:change', (event) => {
  if (event.payload.action === 'login') app.navigate('/dashboard')
})

app.mount()
```
