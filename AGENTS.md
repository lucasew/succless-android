# Project Conventions

## Where Things Live
- `layouts/` -> HTML templates
- `content/app/` -> App entries (markdown files)
- `config.yaml` -> Site configuration

## Global Rules
- Linting and formatting must be handled exclusively by `workspaced` via `mise`. Do not install individual linters manually.
- The project uses `mise` for dependency and task management. Tools must always be pinned to exact versions in `mise.toml`.
- Errors must never be silently swallowed or logged directly with `console.error` at the call site.
