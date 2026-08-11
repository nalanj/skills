---
name: pocketbase-js-extending
description: >
  Reference documentation for extending PocketBase with JavaScript (the JSVM /
  pb_hooks system, embedded goja engine, PocketBase v0.17+). Use this skill
  whenever the user writes or debugs PocketBase server-side JavaScript:
  *.pb.js hook files, custom routes (routerAdd), record/collection operations,
  DB queries with $app.db(), migrations, cron jobs, sending emails or HTTP
  requests, realtime messaging, filesystem access, logging, or console commands
  inside PocketBase. Trigger phrases: "PocketBase hook", "pb_hooks",
  "extend PocketBase with JS", "PocketBase JavaScript", "onRecordAfterCreate",
  "routerAdd", "$app.findRecordById", "PocketBase migration in JS".
---

# PocketBase JSVM — Extend PocketBase with JavaScript

PocketBase (v0.17+) embeds an ES5/ES6-mostly JavaScript engine (goja). Server-side
customizations live in `*.pb.js` files inside the `pb_hooks` directory next to the
executable; they hot-reload on change (UNIX) and load in filename sort order.

This skill is a local mirror of the official "Extend with JavaScript" docs
(https://pocketbase.io/docs/js-overview/). **Read only the reference file(s)
relevant to the user's task** — do not load everything.

## Non-negotiable gotchas (read first, they cause most bugs)

1. **Handler scope isolation**: every hook/route handler is serialized and run in
   its own context. Variables declared outside a handler are NOT visible inside
   it. Share code via `require(`${__hooks}/utils.js`)` *inside* the handler.
2. **CJS only**: `require()` works (CommonJS, local path or node_modules);
   ESM must be pre-bundled. No `window`/`fs`/`fetch`/`buffer` — this is not Node.
3. **camelCase Go bindings**: `app.FindRecordById(...)` → `$app.findRecordById(...)`.
   Go errors become thrown JS exceptions.
4. **Relative paths resolve against the process CWD**, not `pb_hooks`. Use the
   `__hooks` global for absolute hook paths.
5. **No `setTimeout`/`setInterval`** inside handlers; no concurrency per handler.
6. **JSON DB fields** need `record.get()` / `record.set()`, not property access.
7. Prefer Go bindings (e.g. `$security.randomString(10)`) over pure-JS heavy
   computation; tune parallelism with `--hooksPool=N`.
8. **`$http.send()` does NOT throw on 4xx/5xx** — only network errors throw.
   Always check `res.statusCode` and log `res.body` for failed webhook/API calls.
9. Type declarations for editor completion: `/// <reference path="../pb_data/types.d.ts" />`
   (full generated API reference: https://pocketbase.io/jsvm/index.html).

## Quick example

```js
// pb_hooks/main.pb.js
routerAdd("GET", "/hello/{name}", (e) => {
    return e.json(200, { "message": "Hello " + e.request.pathValue("name") })
})
onRecordAfterUpdateSuccess((e) => {
    console.log("user updated...", e.record.get("email"))
    e.next()
}, "users")
```

## Table of contents — reference docs

| Topic | Reference file | What it covers |
|---|---|---|
| Overview & engine caveats | [references/js-overview.md](references/js-overview.md) | goja engine, global objects (`$app`, `$apis`, `$os`, `$security`, `__hooks`), TS types, module loading, performance, limitations |
| Event hooks | [references/js-event-hooks.md](references/js-event-hooks.md) | All `on*` hooks: app/bootstrap/serve, mailer, realtime, record model (create/update/delete/auth/OTP), collection model, request hooks; long file with its own TOC |
| Routing | [references/js-routing.md](references/js-routing.md) | `routerAdd`, path params, request/response helpers (`e.json`, `e.html`, file serving), middlewares, `bind`ing, error handling |
| Database | [references/js-database.md](references/js-database.md) | `$app.db()` query builder: select/insert/update/delete, expressions, transactions, raw SQL |
| Record operations | [references/js-records.md](references/js-records.md) | Find/create/update/delete records, expand relations, file upload to records, auth record operations |
| Collection operations | [references/js-collections.md](references/js-collections.md) | Create/edit/delete collections programmatically, field definitions |
| Migrations | [references/js-migrations.md](references/js-migrations.md) | `migrate` files in `pb_migrations`, `migrate create`, automigrate, snapshot collections |
| Jobs scheduling | [references/js-jobs-scheduling.md](references/js-jobs-scheduling.md) | `cronAdd`, cron syntax, running/removing jobs |
| Sending emails | [references/js-sending-emails.md](references/js-sending-emails.md) | `$app.newMailClient()`, `MailerMessage`, custom SMTP |
| Rendering templates | [references/js-rendering-templates.md](references/js-rendering-templates.md) | `$template.loadFiles().render()`, HTML emails/pages from templates |
| Console commands | [references/js-console-commands.md](references/js-console-commands.md) | `$app.rootCmd.addCommand(...)`, custom CLI commands, flags |
| Sending HTTP requests | [references/js-sending-http-requests.md](references/js-sending-http-requests.md) | `$http.send()`, GET/POST, headers, timeouts, form/multipart bodies |
| Realtime messaging | [references/js-realtime.md](references/js-realtime.md) | Subscriptions, sending custom realtime messages to clients |
| Filesystem | [references/js-filesystem.md](references/js-filesystem.md) | `$filesystem`, serving files, S3 backends, file upload/download helpers |
| Logging | [references/js-logging.md](references/js-logging.md) | `$app.logger()`, structured logs, querying the logs DB |

## How to use this skill

1. Identify which topic(s) the task touches and read the matching reference file(s).
2. Write code following the reference's API signatures exactly — the JSVM API is
   camelCase Go, and hallucinated method names are the main failure mode.
3. Respect the gotchas above (especially handler scope isolation and `get`/`set`
   for JSON fields).
4. For APIs not covered here, consult the generated types reference:
   https://pocketbase.io/jsvm/index.html
