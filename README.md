# Ferra View

A dependency-free HTML template engine for [Ferra](https://github.com/ferra-lang/ferra).

Ferra View supports escaped interpolation, conditionals, loops, partials, and layouts through a deliberately small runtime API.

## Features

- HTML escaping by default.
- Explicit raw interpolation for trusted markup.
- Conditionals with optional `else` branches.
- Scalar and row-based iteration.
- Named partials and layout inheritance.
- Strict mode for missing values and templates.
- No external dependencies.

## Quick start

```ferra
let mut engine = view::new_engine();
engine.add_template("layout", "<html><body>{{yield}}</body></html>");
engine.add_template(
    "page",
    "{{#extends \"layout\"}}<h1>Hello {{ name }}</h1>",
);

let mut ctx = view::new_context();
ctx.set("name", "<Ferra>");

let html = engine.render("page", &ctx)?;
// <html><body><h1>Hello &lt;Ferra&gt;</h1></body></html>
```

For one-shot rendering without a named template:

```ferra
let html = view::render("Hello {{ name }}", &ctx)?;
```

## Template syntax

| Syntax | Description |
| --- | --- |
| `{{ name }}` | Escaped value |
| `{{{ name }}}` | Raw value |
| `{{! comment }}` | Comment |
| `{{#if name}}...{{else}}...{{/if}}` | Conditional |
| `{{#each items}}...{{else}}...{{/each}}` | Iteration |
| `{{> partial }}` | Named partial |
| `{{#extends "layout"}}` | Layout inheritance |
| `{{yield}}` | Layout content slot |

Inside loops, use `{{ this }}` for scalar items, row field names for structured rows, and `{{ @index }}`, `{{ @first }}`, or `{{ @last }}` for position metadata.

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

Contexts use flat keys. Expressions, filters, helper functions, whitespace control, compile-time template checks, and streaming output are outside the current scope.

## License

See [LICENSE](LICENSE).
