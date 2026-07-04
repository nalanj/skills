---
name: golang-views
license: MIT
description: Documents the views folder convention for this project. Use when creating or modifying views, templates, layouts, pages, or partials. Defines the hierarchy and file naming conventions.
---

# Views Convention

This project organizes view templates in a structured hierarchy with clear separation of concerns.

## Folder Structure

```
internal/http/views/
├── loader.go         # Template loading and rendering
├── layouts/          # Page wrappers that define structure and blocks
├── pages/            # Page-specific templates that use layouts
└── partials/         # Reusable component templates
```

All view files use the `.tmpl.html` extension.

## loader.go

The `loader.go` file contains the template rendering logic. Use `views.RenderPage(layoutName, pageName, data)` to render a page with the given layout and data. This file lives in `internal/http/views/loader.go`.

## Layouts (`internal/http/views/layouts/`)

Layouts define the outermost structure of pages and should be easy to reuse across multiple pages.

**Purpose:** Define page structure, include global assets (CSS, fonts), and declare blocks that child pages can fill.

**Naming:** Use descriptive names like `default.tmpl.html`, `admin.tmpl.html`, etc.

**Characteristics:**
- Always the outermost content in the page hierarchy
- Define named blocks that pages can fill with `{{block "name"}}{{end}}`
- Should be minimal and focused on structure
- Include any global CSS, meta tags, and script imports

**Example layout:**
```html
{{define "layout"}}
<!DOCTYPE html>
<html>
<head>
    <title>{{block "title"}}Default Title{{end}}</title>
    {{block "head"}}{{end}}
</head>
<body>
    {{block "content"}}{{end}}
    {{block "scripts"}}{{end}}
</body>
</html>
{{end}}
```

## Pages (`internal/http/views/pages/`)

Pages are the main content templates that define what appears on each route.

**Purpose:** Define the content for a specific page, referencing a layout and filling in its blocks.

**Naming:** Use route-based names like `index.tmpl.html`, `search.tmpl.html`, `admin/dashboard.tmpl.html`, etc.

**Characteristics:**
- Must use a layout via `{{define "content"}}` block
- Should be focused on page-specific content
- Should not include global structure (that's the layout's job)

**Example page:**
```html
{{define "content"}}
<h1>Welcome</h1>
<p>This is the page content.</p>
{{end}}
```

## Partials (`internal/http/views/partials/`)

Partials are reusable HTML snippets that can be included anywhere.

**Purpose:** Define reusable components like buttons, cards, form fields, or any repeated HTML structure.

**Naming:** Use component names like `button.tmpl.html`, `card.tmpl.html`, `form_field.tmpl.html`, etc.

**Characteristics:**
- Should be small and focused on a single component
- Should accept template data for dynamic content
- Can be included in pages, layouts, or other partials
- Useful for UI components that appear in multiple places
- Loaded at render time via `ParseFS` from `internal/http/views/partials/`

**Note:** Components that need standalone rendering (like `components.Footer()`) embed their templates separately in `components/templates/`.

**Example partial:**
```html
{{define "button"}}
<button class="btn {{.Class}}">{{.Text}}</button>
{{end}}
```

## Best Practices

1. **Layout first:** When creating a new page, first ensure a suitable layout exists or create one with the needed blocks.
2. **Single responsibility:** Partials should focus on one thing. Split complex components into smaller pieces.
3. **Descriptive names:** Use clear, descriptive names that indicate the purpose of each file.
4. **Block naming:** Use descriptive block names in layouts (e.g., `{{block "page-title"}}` not `{{block "t"}}`).
5. **Content vs structure:** Pages should define content, layouts should define structure. Don't mix concerns.

## Example Workflow

To add a new feature page:

1. Check if a suitable layout exists in `internal/http/views/layouts/`
2. Create the page file in `internal/http/views/pages/` with `.tmpl.html` extension
3. Define content within the page that fills the layout's blocks
4. Use `views.RenderPage("layoutName", "pageName", data)` in your handler (from `internal/http/views` package)
