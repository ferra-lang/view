# view

A small HTML template engine for [Ferra](https://github.com/ferra-lang/ferra):
variable interpolation with HTML escaping by default, loops,
conditionals, partials, and layout inheritance. No dependencies.

Part of the Ferra ecosystem (wave 1). Status: 0.1.0, local
development; not yet published to a registry or GitHub.

## Quick start

```toml
[dependencies]
view = { path = "../view" }
```

```ferra
let mut engine = view::new_engine();
engine.add_template("layout", "<html><body>{{yield}}</body></html>");
engine.add_template("page",
    "{{#extends \"layout\"}}<h1>Hello {{ name }}</h1><ul>{{#each items}}<li>{{ name }}</li>{{/each}}</ul>");

let mut ctx = view::new_context();
ctx.set("name", "<Dat>");
ctx.push_row("items");
ctx.row_set("items", "name", "pen");

let html = engine.render("page", &ctx); // Result<String, String>
// <html><body><h1>Hello &lt;Dat&gt;</h1><ul><li>pen</li></ul></body></html>
```

One-shot rendering without named templates: `view::render(source, &ctx)`.

## Syntax

| Syntax | Meaning |
|---|---|
| `{{ name }}` | variable, HTML-escaped (`& < > " '`) |
| `{{{ name }}}` | variable, raw/unescaped |
| `{{! comment }}` | comment |
| `{{#if name}}…{{else}}…{{/if}}` | conditional; truthy = present, non-empty, not `"false"`/`"0"` |
| `{{#each items}}…{{else}}…{{/each}}` | loop; `{{else}}` renders when empty |
| `{{ this }}`, `{{ field }}` | scalar item / row field inside `#each` |
| `{{ @index }}`, `{{ @first }}`, `{{ @last }}` | loop position (also usable in `#if`) |
| `{{> partial }}` | include a named template with the same context |
| `{{#extends "layout"}}` + `{{#block "x"}}…{{/block}}` | layout inheritance |
| `{{yield}}`, `{{yield "x"}}` | block slot in a layout (`{{yield}}` = `"content"`) |

If a template extends a layout and defines no `"content"` block,
its loose content becomes the `"content"` block. For a simple
single-slot layout there is also
`engine.render_with_layout(layout, page, &ctx)`, where the layout
uses `{{{ body }}}`.

## Context

Names are flat keys — `{{ user.name }}` reads the key
`"user.name"` (Ferra has no `Vec<Struct>`, so there is no nested
object model). Inside `#each`, row fields shadow top-level vars;
missing names fall through to the top level.

```ferra
ctx.set("title", "Home");
ctx.set_int("count", 3);
ctx.set_bool("admin", true);
ctx.push_item("tags", "ferra");        // scalar list: {{ this }}
ctx.push_row("items");                 // record list
ctx.row_set("items", "name", "pen");   // fields of the latest row
ctx.row_set_int("items", "price", 3);
ctx.row_set_bool("items", "sale", true);
```

Missing variables render as `""`. With `engine.set_strict(true)`
they (and missing lists/blocks) are an `Err` instead. Syntax
errors — unclosed tag or block, mismatched close, unknown
partial/layout, stray `{{else}}`/`{{/if}}` — are always `Err`
with a message naming the problem.

## Example

`examples/demo` renders a page with a layout, a partial, a loop
with `@index`/`#if`, and escaping:

```sh
cd examples/demo && ferra run
```

## Tests

```sh
ferra test   # 13 tests
```

## Limits

- Flat context only: no nested objects, no expressions, no
  filters/helpers, no whitespace control (`{{~ }}`).
- Templates are strings registered in code; loading from files
  is the caller's job (`std::fs::read` + `add_template`).
- No compile-time checking of template syntax or variable names
  (strict mode catches missing names at render time).
- Rendering is recursive string building; fine for pages, not
  a streaming renderer.

## License

See `LICENSE` (placeholder — license to be chosen by the
project owner before publication).
