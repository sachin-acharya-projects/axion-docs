# Getting Started

This page walks through installing axion, scaffolding a project, and running
your first server. See the [table of contents](README.md) for the rest of the
guide.

## Installation

axion requires **Python 3.12 or newer**.

```bash
pip install axion-framework
```

Database/ORM support is an optional extra:

```bash
pip install "axion-framework[db]"
```

Pydantic-based validation and OpenAPI docs (Swagger UI / ReDoc) are also optional:

```bash
pip install "axion-framework[api]"
```

## Scaffolding a project

The CLI generates a complete project layout:

```bash
axion startproject my_app
cd my_app
```

This creates:

```text
my_app/
├── config/
│   └── settings.py   # project settings overrides
├── static/
│   ├── css/
│   ├── js/
│   └── imgs/
├── views/
│   └── index.html    # a Jinja2 template
└── main.py           # the application entry point
```

## Your first application

Edit `main.py`:

```python
from axion import WebServer
from axion.http import Request, Response

app = WebServer(debug=True)


@app.route("/")
def index(request: Request, response: Response):
    response.render("index.html", title="Welcome to axion")


if __name__ == "__main__":
    app.run()
```

Run it:

```bash
python main.py
```

Then open <http://127.0.0.1:8000/>.

With hot reload (restarts on code changes):

```bash
axion run main.py --reload
```

## A JSON API route

Route handlers receive a `Request` and a `Response`. Send JSON with
`response.json(...)`:

```python
from axion import WebServer
from axion.http import Response

app = WebServer(debug=True)


@app.route("/api/health")
def health(response: Response):
    response.json({"status": "ok", "service": "axion"})


if __name__ == "__main__":
    app.run()
```

By default a route only answers **GET**. Pass `methods` to allow others:

```python
@app.route("/api/users", methods=["GET", "POST"])
def users(response: Response):
    ...
```

## Validating request bodies

### Option 1: Pydantic (requires `pip install axion-framework[api]`)

Annotate a handler argument with a Pydantic model and axion parses and
validates the JSON body for you. Invalid or missing bodies produce a `400`
automatically.

```python
from pydantic import BaseModel

from axion import WebServer
from axion.http import Response

app = WebServer(debug=True)


class User(BaseModel):
    name: str
    age: int


@app.route("/api/user", methods=["POST"])
def create_user(user: User, response: Response):
    response.json({"message": f"Hello {user.name}", "data": user.model_dump()})


if __name__ == "__main__":
    app.run()
```

### Option 2: `@validate` decorator (no extra dependencies)

Use the `@validate` decorator with any class — Pydantic models, dataclasses
with `__post_init__`, or plain classes. The decorator reads the JSON body,
constructs the schema, and injects the validated instance.

```python
import dataclasses

from axion import WebServer
from axion.http import Request, Response
from axion.middleware import validate

app = WebServer(debug=True)


@dataclasses.dataclass(frozen=True)
class User:
    name: str
    age: int

    def __post_init__(self):
        if not self.name:
            raise ValueError("name is required")
        if self.age < 0:
            raise ValueError("age must be non-negative")


@app.route("/api/user", methods=["POST"])
@validate(User)
def create_user(request: Request, response: Response, body: User):
    response.json({"message": f"Hello {body.name}", "data": {"name": body.name, "age": body.age}})


if __name__ == "__main__":
    app.run()
```

Invalid bodies produce a `400` with the validation error message.

## Next steps

- Learn about [routing](routing.md), parameters, and error handlers.
- Read about the [Request and Response](request-response.md) objects.
- Add [middleware](middleware.md) for cross-cutting concerns.
- Turn on [database support](database.md) for persistence.
