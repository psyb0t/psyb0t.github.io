# Project guide

This repository builds the static site for psyb0t.github.io. The Python build script lives in `scripts/build.py` and writes to `_site/` by default.

- `make build` generates the site.
- `make preview` builds and serves it locally.
- `make test` runs the tests.
- `make lint` runs Ruff and mypy.

The README covers the profile checkout, GitHub authentication and development dependencies.
