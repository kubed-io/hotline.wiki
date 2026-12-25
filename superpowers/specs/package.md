# Package

The distribution, what it depends on, and the image it ships as.

## Use cases

- A developer installs the wheel and runs `hotline` with no config, and gets a working server on
  the memory engine, the default (`tests/test_e2e.py` runs the real composition, with agents
  configured, on it).
- An operator runs the image with `STORE_ENGINE=redis` and `REDIS_HOST` pointing at Redis, and two
  replicas share every task (`tests/test_replicas.py`).

## The distribution

**PKG-1.** The distribution is `kubed-hotline`; the import package is `kubed.hotline`; the CLI is
`hotline`; the image is `kubed/hotline`.

**PKG-2.** `kubed/` is a PEP 420 namespace with no `__init__.py`. Every subpackage under
`kubed/hotline` is listed in `[tool.setuptools].packages`. `tests/test_packaging.py` enforces both.

**PKG-3.** Python 3.11 is the floor. Pull requests test 3.11 and 3.15; `main` and releases sweep
3.11 to 3.15.

**PKG-4.** FastMCP and MCP names are imported through `kubed.mcp`, never from `fastmcp` directly.
`kubed-mcp` owns the FastMCP pin.

## Dependencies

**PKG-5.** Hotline depends on `kubed-mcp[tasks,store]` as a base dependency, not an
extra: the server can't run without the store (`kubed-mcp` STO-12), and Docket already requires
`redis`. The range is `kubed-mcp>=0.16.0,<0.17`: its store, tasks component, bus and `Inbox` (its STO,
TSK, BUS and QUE areas), which Mail and Members need, and its resource libraries (RES), which
Epic 7's `a2a://` resources build on.

**PKG-6.** The `telemetry` extra is `kubed-mcp[telemetry]` in the same range as the
base dependency; `test_packaging` holds the two ranges equal.

**PKG-7.** `httpx2` is a declared runtime dependency (the backends call it
directly). It is the HTTP client the MCP SDK under FastMCP already requires, so Hotline installs no
second one.

**PKG-8.** A clean wheel install carries no `pyroscope`.

**PKG-11.** The distribution registers its backends in the entry-point group
`backends.hotline.kubed.io` (BCK-20), in `pyproject.toml`, and `tests/test_backends.py`
discovers them. Entry points exist only in an installed distribution, so a checkout is run after
`pip install -e .`, never from a bare `PYTHONPATH`.

**PKG-12.** *(proposed)* The distribution registers its notifiers, `webhook` and `redis`, in the
entry-point group `notifiers.hotline.kubed.io` (MAIL-38), as it registers its backends. Another
distribution adds one the same way.

## The image

**PKG-9.** The image runs as a non-root user and installs the runtime requirements that
`scripts/requirements.py` exports from `pyproject.toml`, plus the `telemetry` extra.

**PKG-10.** The image sets `TRANSPORT=http`, `HOST=0.0.0.0` and `PORT=8000`, because a plain
`hotline` serves stdio, and `--transport http` binds 127.0.0.1 (`kubed-mcp`'s defaults).
Env beats a mounted `config.yaml`, so a `transport` or `server` in the file is shadowed in the
container: override them with env vars or flags. `test_packaging` holds the three.
