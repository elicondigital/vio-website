# Types

Reference for Vio's TypeScript types.

## Import

```ts
import type {
  ActionMeta,
  ActKind,
  AppConfig,
  AssertCondition,
  AssertResult,
  BatchOperation,
  ComponentContext,
  ComponentDef,
  ComponentInstance,
  ComponentTreeNode,
  Manifest,
  PatchOp,
  RenderFunction,
  Route,
  RouteGuard,
  RouteInfo,
  SeeOptions,
  StoreConfig,
  VioApp,
  VioChild,
  VioEvent,
  VioForm,
  VioNodeDescriptor
} from '@elicondigital/vio'
```

`RouteMatch`, `VioEventType`, `FormConfig`, `FieldDef` and `HttpResponse` are described here but aren't exported. The types for generated UI are in the [Spec API](./spec).

---

## VioNodeDescriptor {#vionodedescriptor}

Describes a virtual DOM node in Vio's rendering system.

```ts
interface VioNodeDescriptor {
  tag: string | RenderFunction | ComponentDef
  props?: Record<string, unknown>
  children?: VioChild[]
  key?: string | number
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `tag` | `string \| RenderFunction \| ComponentDef` | Yes | HTML tag name, a render function, or a component definition |
| `props` | `Record<string, unknown>` | No | Element attributes and properties |
| `children` | `VioChild[]` | No | Child nodes |
| `key` | `string \| number` | No | Identifies an item in a list, so it keeps its element and state when the list changes |

```ts
const node: VioNodeDescriptor = {
  tag: 'div',
  props: { class: 'container', id: 'main' },
  children: [
    { tag: 'h1', children: ['Hello'] },
    { tag: 'p', children: ['Welcome to Vio'] }
  ]
}
```

---

## VioChild {#viochild}

A union type representing any valid child of a `VioNodeDescriptor`.

```ts
type VioChild = VioNodeDescriptor | string | number | boolean | null | undefined | VioChild[]
```

Strings and numbers are rendered as text nodes. `boolean`, `null`, and `undefined` are ignored during rendering. Arrays are flattened.

---

## RenderFunction {#renderfunction}

The function signature for a component's render method.

```ts
type RenderFunction = (
  state: Record<string, unknown>,
  ctx: ComponentContext
) => VioNodeDescriptor | null
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `state` | `Record<string, unknown>` | The component's local state |
| `ctx` | [`ComponentContext`](#componentcontext) | Props, store, route and update functions |

Return `null` to show nothing.

---

## ComponentDef {#componentdef}

Defines the shape and behavior of a component.

```ts
interface ComponentDef {
  name: string
  doc?: string
  state?: Record<string, unknown>
  render: RenderFunction
  onMount?: (ctx: ComponentContext) => void | (() => void)
  onUpdate?: (ctx: ComponentContext, prevState: Record<string, unknown>) => void
  onUnmount?: (ctx: ComponentContext) => void
  onError?: (error: Error, ctx: ComponentContext) => VioNodeDescriptor | null
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | `string` | Yes | Component name |
| `doc` | `string` | No | Note for agents, shown in `app.manifest()` while mounted |
| `state` | `Record<string, unknown>` | No | Initial state |
| `render` | `RenderFunction` | Yes | Render function returning a virtual node |
| `onMount` | `(ctx: ComponentContext) => void \| (() => void)` | No | Called after mount; may return cleanup function |
| `onUpdate` | `(ctx: ComponentContext, prevState) => void` | No | Called after state changes |
| `onUnmount` | `(ctx: ComponentContext) => void` | No | Called before removal |
| `onError` | `(error: Error, ctx: ComponentContext) => VioNodeDescriptor \| null` | No | Returns fallback UI when rendering fails |

See: [defineComponent](./define-component)

---

## ComponentContext {#componentcontext}

Passed to `render` and the lifecycle hooks.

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

See: [defineComponent - ComponentContext](./define-component#componentcontext)

---

## ComponentInstance {#componentinstance}

Represents a mounted component tracked by the runtime.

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

See: [defineComponent - ComponentInstance](./define-component#componentinstance)

---

## ComponentTreeNode {#componenttreenode}

Returned by `app.getComponentTree()`. It contains plain data only.

```ts
interface ComponentTreeNode {
  id: string
  name: string
  state: Record<string, unknown>
  props?: Record<string, unknown>
  key?: string | number
  children: ComponentTreeNode[]
}
```

---

## Route {#route}

Defines a route mapping between a URL path and a component.

```ts
interface Route {
  path: string
  component: ComponentDef
  guard?: RouteGuard
}

type RouteGuard = (store: Record<string, unknown>) => boolean | string
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `path` | `string` | Yes | URL pattern (supports `:param` dynamic segments and `*` wildcard) |
| `component` | `ComponentDef` | Yes | Component to render when matched |
| `guard` | `RouteGuard` | No | Return `true` to allow, `false` to skip this route, or a path to redirect to |

See: [Router](./router)

---

## RouteInfo {#routeinfo}

The current route, from `ctx.route` or `app.getRoute()`.

```ts
interface RouteInfo {
  path: string
  params: Record<string, string>
  query: Record<string, string>
}
```

---

## RouteMatch {#routematch}

Returned by the router when a path matches a route.

```ts
interface RouteMatch {
  component: ComponentDef
  params: Record<string, string>
  path: string
  query: Record<string, string>
}
```

| Property | Type | Description |
|----------|------|-------------|
| `component` | `ComponentDef` | The matched component |
| `params` | `Record<string, string>` | Dynamic path parameters |
| `path` | `string` | The matched pathname |
| `query` | `Record<string, string>` | Parsed query string parameters |

See: [Router](./router)

---

## StoreConfig {#storeconfig}

Configuration for the global store.

```ts
interface StoreConfig {
  state: Record<string, unknown>
  actions: Record<string, StoreAction>
  meta?: Record<string, ActionMeta>
  freeze?: boolean
}

interface StoreAction {
  (state: Record<string, unknown>, payload?: unknown): Record<string, unknown>
}

interface ActionMeta {
  doc?: string
  params?: string
  confirm?: boolean
}
```

| Property | Type | Description |
|----------|------|-------------|
| `state` | `Record<string, unknown>` | Initial store state |
| `actions` | `Record<string, StoreAction>` | Map of action name to handler. Each handler receives the current state and optional payload, and returns the new state. |
| `meta` | `Record<string, ActionMeta>` | Descriptions of actions for agents |
| `freeze` | `boolean` | Freeze state so changing it in place throws. Default `true` |

See: [Store](./store)

---

## AppConfig {#appconfig}

Configuration passed to [`createApp`](./create-app).

```ts
interface AppConfig {
  root: string | HTMLElement
  routes?: Route[]
  store?: StoreConfig
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `root` | `string \| HTMLElement` | Yes | CSS selector or DOM element to mount the app into |
| `routes` | `Route[]` | No | Route definitions for client-side routing |
| `store` | `StoreConfig` | No | Global store configuration |

See: [createApp](./create-app)

---

## VioEvent {#vioevent}

Represents an event emitted on the event bus.

```ts
interface VioEvent {
  type: VioEventType | string
  payload: Record<string, unknown>
  timestamp: number
  seq: number
}
```

| Property | Type | Description |
|----------|------|-------------|
| `type` | `VioEventType \| string` | Event type (built-in or custom) |
| `payload` | `Record<string, unknown>` | Event data |
| `timestamp` | `number` | Unix timestamp in milliseconds (`Date.now()`) |
| `seq` | `number` | Increases by 1 with each event, so it orders events from the same millisecond |

See: [EventBus](./event-bus)

---

## VioEventType {#vioeventtype}

A union of all built-in event type strings.

```ts
type VioEventType =
  | 'state:change'
  | 'store:change'
  | 'component:mount'
  | 'component:update'
  | 'component:unmount'
  | 'component:error'
  | 'route:before'
  | 'route:change'
  | 'route:after'
  | 'route:notfound'
  | 'security:blocked'
  | 'batch:start'
  | 'batch:end'
  | 'app:destroy'
  | 'listener:error'
```

`component:update` is part of the type but isn't emitted. Listen for `state:change` instead.

See the [event reference](/guide/event-bus#event-reference) for payloads.

---

## BatchOperation {#batchoperation}

Describes a single operation within a batch call.

```ts
interface BatchOperation {
  action: 'setState' | 'removeComponent' | 'dispatch' | 'navigate'
  target?: string
  payload?: unknown
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `action` | `string` | Yes | The operation type |
| `target` | `string` | No | Instance ID or path, depending on the action |
| `payload` | `unknown` | No | Data for the operation |

### Supported Actions

| Action | `target` | `payload` | Description |
|--------|----------|-----------|-------------|
| `setState` | Instance ID | `Record<string, unknown>` | Merge state into a component |
| `dispatch` | -- | `{ action: string, payload?: unknown }` | Run a store action |
| `removeComponent` | Instance ID | -- | Unmount a component |
| `navigate` | Path string | -- | Navigate to a route |

See: [createApp - batch](./create-app#batch-ops), [Batch Operations guide](/guide/batch-operations)

---

## PatchOp {#patchop}

One JSON Patch operation, for `app.patchState()`. `path` is a JSON Pointer, and `-` as the last part adds to the end of an array.

```ts
type PatchOp =
  | { op: 'add' | 'replace' | 'test'; path: string; value: unknown }
  | { op: 'remove'; path: string }
```

`applyPatch(doc, ops)` is also exported. It returns a changed copy and leaves `doc` as it was.

---

## Manifest {#manifest}

Returned by `app.manifest()`.

```ts
interface Manifest {
  route: string | null
  routes: string[]
  actions: Record<string, string>
  components: string[]
  docs?: Record<string, string>
}
```

| Property | Description |
|----------|-------------|
| `route` | Current path with its query |
| `routes` | Route patterns. Guarded ones end with ` (guard)` |
| `actions` | Store action name to its description from `meta` |
| `components` | Names of mounted components |
| `docs` | Component ID to its `doc`, for components that have one |

---

## SeeOptions {#seeoptions}

Options for `app.see()`.

```ts
interface SeeOptions {
  diff?: boolean
  ref?: string
  depth?: number
  page?: number
  pageSize?: number
}
```

| Property | Default | Description |
|----------|---------|-------------|
| `diff` | `false` | Return only changes since the last snapshot with the same options |
| `ref` | -- | Show only this element and its contents |
| `depth` | `12` | Maximum nesting |
| `page` | `0` | Page of long lists to show |
| `pageSize` | `50` | Children per page |

---

## ActKind {#actkind}

Actions for `app.act()`.

```ts
type ActKind =
  | 'click' | 'fill' | 'check' | 'uncheck' | 'select'
  | 'press' | 'focus' | 'blur' | 'hover' | 'submit'
```

---

## AssertCondition {#assertcondition}

What `app.assert()` waits for. Every field you give must hold.

```ts
interface AssertCondition {
  text?: string
  route?: string
  state?: string
  of?: string
  equals?: unknown
  ref?: string
  value?: string
  checked?: boolean
  role?: string
  count?: number
  not?: boolean
  timeout?: number
}
```

| Property | Description |
|----------|-------------|
| `text` | The page contains this text. With `ref`, that element contains it |
| `route` | The current route path equals this |
| `state` | JSON Pointer into the store, or into component state when `of` is set |
| `of` | Component ID that `state` refers to |
| `equals` | Expected value at `state` |
| `ref` | Element to check, as a ref or query |
| `value`, `checked` | Expected value or checked state of the `ref` element |
| `role`, `count` | Number of elements with this role. At least one without `count` |
| `not` | Invert the whole check |
| `timeout` | Milliseconds to keep trying. Default 1000, maximum 4000 |

---

## AssertResult {#assertresult}

```ts
interface AssertResult {
  pass: boolean
  detail?: string
}
```

`detail` says what was found instead when the check fails.

---

## VioError {#vioerror}

The error class for component and rendering failures. It's exported as a value, so you can use `instanceof`.

```ts
class VioError extends Error {
  code: string
  componentId?: string
}
```

See: [Errors and Safety](/guide/errors-and-safety#finding-errors)

---

## VioForm {#vioform}

Interface for form objects returned by [`createForm`](./forms).

```ts
interface VioForm {
  getValues(): Record<string, unknown>
  setValue(field: string, value: unknown): void
  validate(): Record<string, string | null>
  isValid(): boolean
  reset(): void
  toNodeDescriptor(): VioNodeDescriptor
}
```

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getValues()` | `Record<string, unknown>` | Get all current field values |
| `setValue(field, value)` | `void` | Set a field value |
| `validate()` | `Record<string, string \| null>` | Run all validators; returns errors map |
| `isValid()` | `boolean` | `true` if all fields pass validation |
| `reset()` | `void` | Reset all fields to initial values |
| `toNodeDescriptor()` | `VioNodeDescriptor` | Generate a form node descriptor |

See: [Forms](./forms)

---

## FormConfig {#formconfig}

Configuration for [`createForm`](./forms).

```ts
interface FormConfig {
  fields: Record<string, FieldDef>
  onSubmit?: (values: Record<string, unknown>) => void
}
```

See: [Forms](./forms)

---

## FieldDef {#fielddef}

Defines a single form field.

```ts
interface FieldDef {
  initial: unknown
  validate?: (value: unknown) => string | null
  label?: string
  type?: string
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `initial` | `unknown` | Yes | Initial value |
| `validate` | `(value: unknown) => string \| null` | No | Validation function; return `null` for valid or an error message |
| `label` | `string` | No | Display label |
| `type` | `string` | No | HTML input type (defaults to `'text'`) |

See: [Forms](./forms)

---

## HttpResponse {#httpresponse}

Response object returned by all `HttpClient` methods.

```ts
interface HttpResponse<T = unknown> {
  data: T
  status: number
  headers: Headers
}
```

| Property | Type | Description |
|----------|------|-------------|
| `data` | `T` | Parsed response body |
| `status` | `number` | HTTP status code |
| `headers` | `Headers` | Standard `Headers` object |

See: [HttpClient](./http-client)
