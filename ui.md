# UI Components

axion ships a small hierarchical UI system for building HTML structures
directly in Python — similar to Flutter widgets or JSX elements. Components
compose via nesting and render to plain HTML strings you can send with
`response.send()` or embed in a Jinja2 template.

## Basic usage

```python
from axion.ui import Button, Div, H1, P, Text

page = Div(
    H1("Welcome"),
    P("Build UIs in pure Python."),
    Button("Get started", class_="btn-primary", type="button"),
    class_="hero",
)
html = page.render()
```

Rendering output:

```html
<div class="hero">
  <h1>Welcome</h1>
  <p>Build UIs in pure Python.</p>
  <button class="btn-primary" type="button">Get started</button>
</div>
```

## Available elements

| Component | Tag        |
| --------- | ---------- |
| `Div`     | `<div>`    |
| `Span`    | `<span>`   |
| `H1`      | `<h1>`     |
| `P`       | `<p>`      |
| `Button`  | `<button>` |
| `Form`    | `<form>`   |
| `Input`   | `<input />` (self-closing) |
| `Text`    | plain text node (no wrapper element) |

All of them subclass `Component`, so you can pass any of them as children of
another.

## Props

Keyword arguments become HTML attributes. Names follow Python conventions and
are converted automatically:

- `class_="hero"` → `class="hero"` (trailing underscore is stripped, as in
  Django/Flask form fields)
- `data_test_id="1"` → `data-test-id="1"` (underscores become dashes)

Attribute values and text children are HTML-escaped automatically.

## Children

Pass children as positional arguments (or a single list):

```python
from axion.ui import Div, H1, P

Div(H1("Title"), P("Body")).render()
# <div><h1>Title</h1><p>Body</p></div>

items = [P("one"), P("two")]
Div(*items).render()
# <div><p>one</p><p>two</p></div>
```

## Using with responses

```python
from axion import Response
from axion.ui import Div, H1

@app.route("/widget")
def widget(_: Request, response: Response) -> None:
    body = Div(H1("Hello from axion"), class_="page").render()
    response.send(body, 200, {"Content-Type": "text/html; charset=utf-8"})
```

Components render to strings, so they compose freely with Jinja2 templates —
for example, render a component inside a template via a context variable.
