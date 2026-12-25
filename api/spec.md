# Spec API

Functions for rendering screens described as JSON. For an introduction, see [Generated UI](/guide/generated-ui).

## Import

```ts
import {
  defineCatalog,
  defineSpecView,
  describeCatalog,
  validateSpec,
  formatErrors,
  specToNode,
  DEFAULT_HTML
} from '@elicondigital/vio/spec'
```

## defineCatalog(def)

Defines what a spec may use.

```ts
function defineCatalog(def: {
  components?: Record<string, CatalogEntry>
  html?: string[]
}): Catalog

interface CatalogEntry {
  component: ComponentDef
  doc?: string
  props?: Record<string, PropType | PropDef>
  children?: boolean
}

interface PropDef {
  type: PropType
  required?: boolean
}

type PropType =
  | 'string' | 'number' | 'boolean' | 'array' | 'object' | 'action' | 'any'
  | readonly (string | number)[]
```

| Property | Description |
|----------|-------------|
| `components` | Components a spec may use, by name |
| `html` | HTML tags a spec may use. Defaults to `DEFAULT_HTML` |

Mark a prop as required with `!` after its name, or with `{ type, required: true }`.

## defineSpecView(opts)

Creates a component that renders the spec in its `spec` state, or in its `spec` prop. An invalid spec shows its errors instead.

```ts
function defineSpecView(opts: SpecViewOptions): ComponentDef
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `catalog` | `Catalog` | Required | What the spec may use |
| `name` | `string` | `'SpecView'` | Component name, used in its instance ID |
| `spec` | `Spec \| null` | `null` | Initial spec |
| `actions` | `string[]` | -- | Store actions the spec may run. Without it, action names aren't checked |
| `maxNodes` | `number` | `2000` | Maximum number of nodes |
| `maxDepth` | `number` | `32` | Maximum nesting |
| `maxText` | `number` | `10000` | Maximum length of a node's text |

The view describes its catalog and the spec format in `app.manifest().docs`.

## describeCatalog(catalog)

Returns the catalog and spec format as short text, for use in a prompt.

```ts
function describeCatalog(catalog: Catalog): string
```

## validateSpec(spec, catalog, opts?)

Checks a spec and returns every problem found. An empty array means it's safe to render.

```ts
function validateSpec(spec: unknown, catalog: Catalog, opts?: ValidateOptions): SpecError[]

interface SpecError {
  code: string
  path: string
  message: string
}
```

`path` is a JSON Pointer into the spec. `opts` takes `actions`, `maxNodes`, `maxDepth` and `maxText`, as above.

```ts
const errors = validateSpec(spec, catalog, { actions: ['toggle'] })
if (errors.length) console.error(formatErrors(errors))
```

## formatErrors(errors)

Turns errors into text, one per line.

```ts
function formatErrors(errors: SpecError[]): string
```

## specToNode(spec, catalog, ctx)

Turns a spec into a node descriptor, for use in your own component.

```ts
function specToNode(
  spec: Spec,
  catalog: Catalog,
  ctx: Pick<ComponentContext, 'store' | 'dispatch'>
): VioNodeDescriptor | null
```

::: warning
`specToNode` doesn't check the spec. Call `validateSpec` first.
:::

## Spec

```ts
interface Spec {
  vio?: 1
  root: string
  nodes: Record<string, SpecNode>
}

interface SpecNode {
  type: string
  props?: Record<string, unknown>
  text?: unknown
  children?: string[]
  each?: unknown
  key?: string
}
```

See [The spec format](/guide/generated-ui#the-spec-format) for what each field does.
