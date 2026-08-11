# Rendering templates

> Source: https://pocketbase.io/docs/js-rendering-templates/ (PocketBase JSVM / "Extend with JavaScript" docs)

<div class="toc">

</div>

### Overview

A common task when creating custom routes or emails is the need of generating HTML output. To assist with this, PocketBase provides the global `$template` helper for parsing and rendering HTML templates.

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`` const html = $template.loadFiles(     `${__hooks}/views/base.html`,     `${__hooks}/views/partial1.html`,     `${__hooks}/views/partial2.html`, ).render(data) ``

</div>

The general flow when working with composed and nested templates is that you create "base" template(s) that defines various placeholders using the `{{template "placeholderName" .}}` or `{{block "placeholderName" .}}default...{{end}}` actions.

Then in the partials, you define the content for those placeholders using the `{{define "placeholderName"}}custom...{{end}}` action.

The dot object (`.`) in the above represents the data passed to the templates via the `render(data)` method.

By default the templates apply contextual (HTML, JS, CSS, URI) auto escaping so the generated template content should be injection-safe. To render raw/verbatim trusted content in the templates you can use the builtin `raw` function (e.g. `{{.content|raw}}`).

<div class="alert alert-info m-t-10 m-b-sm" svelte-h="svelte-172khca">

<div class="icon">

</div>

<div class="content">

For more information about the template syntax please refer to the <a href="https://pkg.go.dev/html/template#hdr-A_fuller_picture" target="_blank" rel="noopener noreferrer"><em>html/template</em></a> and <a href="https://pkg.go.dev/text/template" target="_blank" rel="noopener noreferrer"><em>text/template</em></a> package godocs. **Another great resource is also the Hashicorp's <a href="https://developer.hashicorp.com/nomad/tutorials/templates/go-template-syntax" target="_blank" rel="noopener noreferrer">Learn Go Template Syntax</a> tutorial.**

</div>

</div>

### Example HTML page with layout

Consider the following app directory structure:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`myapp/     pb_hooks/         views/             layout.html             hello.html         main.pb.js     pocketbase`

</div>

We define the content for `layout.html` as:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`<!DOCTYPE html> <html lang="en"> <head>     <title>{{block "title" .}}Default app title{{end}}</title> </head> <body>     Header...      {{block "body" .}}         Default app body...     {{end}}      Footer... </body> </html>`

</div>

We define the content for `hello.html` as:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`{{define "title"}}     Page 1 {{end}}  {{define "body"}}     <p>Hello from {{.name}}</p> {{end}}`

</div>

Then to output the final page, we'll register a custom `/hello/:name` route:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`` routerAdd("get", "/hello/{name}", (e) => {     const name = e.request.pathValue("name")      const html = $template.loadFiles(         `${__hooks}/views/layout.html`,         `${__hooks}/views/hello.html`,     ).render({         "name": name,     })      return e.html(200, html) }) ``
