# axion User Guide

Welcome to the axion documentation. This guide is a practical manual for
building web applications with **axion**, a lightweight, modular, and fast web
framework written in Python using native sockets.

axion supports both **server-side rendering** (Jinja2 templates) and **API
development** (Pydantic validation, DRF-style serializers), with optional
out-of-the-box **SQLAlchemy database** support.

---

## Table of Contents

Start with [Getting Started](getting-started.md), then follow the topics that
match what you are building.

### First steps

- [**Getting Started**](getting-started.md) — install axion, scaffold a
  project, write your first route, and run the server.
- [**Routing**](routing.md) — routes, path parameters, HTTP methods, async
  handlers, error handling, and modular routers.

### Core concepts

- [**Request & Response**](request-response.md) — the `Request` and `Response`
  objects, sending JSON/HTML, headers, cookies, and status codes.
- [**Middleware**](middleware.md) — global, path-scoped, and per-route
  middleware, including callable and hook-object styles.
- [**Database & ORM**](database.md) — SQLAlchemy models, request-scoped
  sessions, automatic commits/rollbacks, and dependency injection.
- [**Serializers**](serializers.md) — DRF-style request/response serialization
  with per-field and cross-field validation hooks.

### Building a full site

- [**Commands & Queries (CQRS)**](cqrs.md) — an application-architecture
  playbook for separating reads from writes.

- [**Templates & Static Files**](templates-static.md) — server-side rendering
  with Jinja2 and serving CSS, JS, and images.
- [**UI Components**](ui.md) — build HTML structures in Python with a
  widget-style component system.
- [**Security**](security.md) — CSRF protection and CORS.
- [**Configuration**](configuration.md) — every framework setting and how to
  override it.
- [**Command-Line Interface**](cli.md) — `axion startproject`, `axion run`,
  and hot reloading.

---

## Example Application

A fully working example that demonstrates all of the above is available in the
[`example/`](../example/) directory (SSR homepage, a REST API with nested
serializers, middleware in all three styles, and SQLite persistence).

Run it from inside the `example` directory:

```bash
cd example
python main.py
```

Then open <http://127.0.0.1:8000/>.

For a multi-page SSR storefront (template inheritance, static assets, path
parameters), see [`example-store/`](../example-store/):

```bash
cd example-store
python main.py
```

---

## Support

- Report issues and bugs on the
  [issue tracker](https://github.com/sachin-acharya-projects/axion/issues).
- This project is licensed under the MIT License.
