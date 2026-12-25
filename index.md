---
layout: home
hero:
  name: Vio
  text: The AI-Agent-First Frontend Framework
  tagline: Pure JSON components. Immutable state. Full observability. MCP-ready.
  actions:
    - theme: brand
      text: Get Started
      link: /guide/getting-started
    - theme: alt
      text: View on GitHub
      link: https://github.com/elicondigital/vio
features:
  - icon: "{ }"
    title: JSON-to-DOM
    details: Components return pure data structures — no JSX, no templates. Every component tree is a plain JSON object that can be serialized, logged, or sent over the wire.
  - icon: "fn"
    title: Immutable State
    details: All state changes are functional transformations. Local component state and global store both use pure reducer patterns with no mutations.
  - icon: "~>"
    title: Event Bus
    details: Every mutation flows through an observable event stream. Subscribe to state changes, route transitions, component lifecycle, and custom events. Full history tracking.
  - icon: "#/"
    title: Routing
    details: Hash-based routing with parameterized paths, query string parsing, and route guards. Guards allow, skip or redirect based on store state.
  - icon: "AI"
    title: MCP Devtools and CLI
    details: Any AI agent can see your running app as text, click and type, run store actions and check the result, through MCP tools or the vio command.
  - icon: "<>"
    title: Components
    details: Define components with pure render functions, local state, and lifecycle hooks. Mount, update, and unmount with full programmatic control.
  - icon: "[]"
    title: Forms
    details: Declarative form definitions with field validation, auto-generated HTML, and programmatic value access. Create forms from config, render as component trees.
  - icon: "|>"
    title: Batch Operations
    details: Apply several changes with one render — setState, dispatch, navigate and more. Every operation is checked first, and state is restored if one fails.
---
