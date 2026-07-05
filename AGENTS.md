# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is
This is a **static, content-only blog repository** ("CSS探索之旅"), not a buildable software
project. It contains:
- `posts/` — blog articles written in Markdown (categorized: `css/`, `job/`, `life/`, `about/`)
- `gitpress.json` — blog configuration consumed by the external hosted [GitPress](https://gitpress.org) platform
- `index.html` — a stub that redirects the browser to the hosted site (`http://doyoe.gitpress.org/`)

There is **no package manager, no dependencies, no lockfile, no build step, and no test suite**.
The live blog is rendered by the external GitPress SaaS from these files; the rendering engine is
**not** part of this repo, so the fully-rendered blog cannot be reproduced locally.

### Dependencies / setup
Nothing to install. The update script is intentionally a no-op.

### Developing / previewing content locally
The realistic dev workflow is: edit Markdown under `posts/` and preview via a static file server.

```bash
python3 -m http.server 8000   # from repo root; serves posts/ and gitpress.json
```

Gotcha: Python's `http.server` serves `.md` files without a `charset=utf-8` header, so the
Chinese content renders as garbled "mojibake" in the browser even though the underlying bytes are
valid UTF-8 (verify with `curl` if in doubt). This is a limitation of the bare dev server, not the
content — GitPress renders the posts correctly with UTF-8.

### Lint / test / build
None exist. There is nothing to lint, test, or build.
