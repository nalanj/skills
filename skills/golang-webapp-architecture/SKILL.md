---
name: golang-webapp-architecture
license: MIT
description: How to structing code within a Golang web application. Use this when determining how to structure new code and where to put it.
---

# Golang Web App Architecture

When building Golang web applications, follow these guidelines to build out robust, well-organized systems.

## Folder and File Structure

Create folders only as needed, not upfront.

```
/ (project root)
├── cmd
│   └── [service]
│       └── main.go
├── migrations  # per-service migrations, as needed
│   └── [service]
├── internal
│   ├── config/
│   ├── utils/
│   │   ├── [util].go
│   │   └── [util].test.go
│   ├── queries
│   │   └── [service]  # one folder per external service
│   │       ├── [entity].go
│   │       └── [entity].test.go
│   ├── commands
│   │   └── [entity]
│   │       ├── [action].go
│   │       └── [action].test.go
│   └── http
│       ├── views
│       │   ├── loader.go   # Template loading and rendering (RenderPage function)
│       │   ├── layouts/
│       │   ├── pages/
│       │   └── partials/
│       ├── middleware
│       │   ├── [middleware].go
│       │   └── [middleware].test.go
│       └── handlers
│           └── [entity]
│               ├── [action].go
│               └── [action].test.go
```


## Dependency Rules

- `http` can call `commands` and `queries`
- `commands` can call `queries`
- `queries` can call external services
- `cmd` can call `http` (for servers) and `commands` (for CLIs/jobs)
- `utils` can be called by `cmd` and any layer in `internal/`
- Nothing in `internal/` is importable from outside the project
- Propagate `context.Context` through all layers

## Layers

Data models belong in the layer where they make sense, not in a separate location.

### cmd

Application entry points. Wire up dependencies and start servers, or run one-off jobs.

### migrations

Database schema changes per service. Keep migrations small and reversible.

### internal/queries

Wrapper code for external services (databases, object storage, other APIs). Functions are named with the entity (e.g., `pg.CreateUser`). Return data structures, not HTTP responses or raw database results.

### internal/commands

Business logic layer. Glue services together into meaningful operations. Always include an identity (who is performing the action) and an argument struct (what data is needed).

### internal/http/handlers

Receive HTTP requests, decode input, call commands, encode and return responses. No business logic here. Only call commands, not queries directly.

### internal/http/middleware

Request/response processing that wraps handlers (auth, logging, rate limiting, etc.).

### internal/http/views

HTML templates for server-rendered pages, using Go's `html/template`. Organized into layouts, pages, and partials. All template files use the `.tmpl.html` extension.

Template rendering is handled by `loader.go` via `views.RenderPage(layoutName, pageName, data)`.

### internal/utils

Generic utilities shared across layers (strings, dates, validation, etc.).

### internal/config

Configuration loading and access. Centralize config so it can be passed to dependent layers.

## Adding a New Page

To add a new server-rendered page:

1. **Create the handler** in `internal/http/handlers/[entity]/[action].go`
2. **Call a command** from the handler to get the page data (no direct queries in handlers)
3. **Render the page** using `views.RenderPage("layoutName", "pageName", data)` from `internal/http/views`
4. **Create the layout** (if needed) in `internal/http/views/layouts/[name].tmpl.html`
5. **Create the page template** in `internal/http/views/pages/[route].tmpl.html`
6. **Extract reusable components** into `internal/http/views/partials/[component].tmpl.html`

For detailed template conventions (naming, block usage, partial composition), see the [golang-views skill](#golang-views).

## See Also

- [golang-views](#golang-views) — Detailed template conventions for layouts, pages, and partials


