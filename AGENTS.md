# Agent guide: db kind rewind

A macOS desktop widget (Tauri v2 + React 19 + Rust) that gives local Postgres databases "save states". Read `.cursorrules` for the product and style rules; this file covers how to work on the code.

## Layout

- `src/App.tsx`: the whole UI and all state. Calls Rust through `invoke()`, or a mock layer when not running in Tauri (`isTauri` checks `window.__TAURI_INTERNALS__`).
- `src/App.css`: global styles. New component styles go in CSS Modules (`*.module.css`). No Tailwind.
- `src-tauri/src/lib.rs`: the Rust backend. Tauri commands: `connect_db`, `list_snapshots`, `create_snapshot`, `zero_return` (rewind), `delete_snapshot`. (`main.rs` only calls `run()`.)
- `src-tauri/tauri.conf.json`: window config (352×560, transparent, no decorations, `macOSPrivateApi`).
- `docs/`: README media (screenshot, demo video).

## How snapshots work

A snapshot is a full copy of the database, made with `CREATE DATABASE "<snap>" WITH TEMPLATE "<db>"`. Rewind terminates connections to the target, drops it, and recreates it from the snapshot template. Everything goes through an admin connection to the `postgres` database.

Known issue: identifiers are put into SQL with `format!` and aren't escaped. Validate or quote names before you widen what input reaches these queries.

## Rules

- Keep Rust dumb: it's a thin SQL bridge, and state lives in React. Prefer the simplest fix to a compiler error.
- Check Tauri v2 docs (https://v2.tauri.app/llms.txt) before writing Tauri code.
- Any new backend command needs a matching mock branch in `App.tsx` so `npm run dev` keeps working without Postgres.

## Verify before committing

There are no automated tests yet. CI (`.github/workflows/ci.yml`) runs these on every PR and push to main; run them locally first:

```zsh
npm run build                                   # tsc type-check + vite build
cd src-tauri && cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
```

To check the UI without Postgres, run `npm run dev` and open http://localhost:1420 (mock mode). To check the real backend, run `npm run tauri dev` with a local Postgres running.
