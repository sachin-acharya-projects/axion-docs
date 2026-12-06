# OpenAPI / Swagger

axion generates an **OpenAPI 3.1.0** spec from your route registrations and
serves interactive documentation via bundled Swagger UI and ReDoc — no
external CDN required.

## Quick start

```python
from axion import WebServer
from axion.http import Request, Response

app = WebServer()
app.enable_swagger()

@app.route("/health")
def health(response: Response):
    """Check service health.
    tags: [system]
    """
    response.json({"status": "ok"})

app.run()
```

Visit **`/docs`** for Swagger UI or **`/redoc`** for ReDoc. The raw spec is
available at **`/openapi.json`**.

## Route-level metadata

Pass OpenAPI parameters directly to `@app.route()`:

```python
@app.route(
    "/users",
    methods=["GET", "POST"],
    tags=["users"],
    summary="List or create users",
    deprecated=False,
)
```

The `@app.doc()` decorator takes priority when you need finer control:

```python
@app.route("/users", methods=["POST"])
@app.doc(tags=["users"], summary="Create a new user")
def create_user(response: Response):
    ...
```

**Metadata priority:** `@app.doc()` > `@app.route()` params > docstring.

## Docstring fallbacks

If no metadata is provided via decorators, axion parses the handler's
docstring:

```python
@app.route("/users")
def list_users(response: Response):
    """List all active users.

    Returns a paginated list of users.
    tags: [users, admin]
    """
```

- **First line** becomes the summary.
- **Remaining lines** become the description.
- `tags: [...]` directive sets tags.

## Request body detection

axion detects request body schemas from:

1. **Pydantic `BaseModel`** parameters (requires `[api]` extra)
2. **`dataclasses.dataclass`** parameters
3. **`@validate` decorator** schemas

```python
import dataclasses
from axion.middleware import validate

@dataclasses.dataclass(frozen=True)
class CreateUser:
    username: str
    email: str

@app.route("/users", methods=["POST"])
@validate(CreateUser)
def create_user(request: Request, response: Response, body: CreateUser):
    ...
```

## Path parameters

Path parameters are automatically included in the spec with correct types:

```python
@app.route("/users/<int:user_id>")
def get_user(response: Response, user_id: int):
    ...

@app.route("/items/<uuid:item_id>")
def get_item(response: Response, item_id: uuid.UUID):
    ...
```

## Disabling docs in production

```python
app.enable_swagger()
# ... register routes ...
app.disable_docs()  # returns 404 for /docs, /redoc, /openapi.json
```

## Endpoints

| Path | Description |
|------|-------------|
| `/docs` | Swagger UI |
| `/redoc` | ReDoc |
| `/openapi.json` | Raw OpenAPI 3.1.0 spec |
| `/openapi-static/*` | Bundled JS/CSS assets |
