# db kind rewind

Save states for your local Postgres databases. A native macOS desktop widget built with Tauri v2, React, and Rust.

When a migration goes sideways or a test run trashes your seed data, you shouldn't have to rebuild your database from scratch. db kind rewind is a quick save-state sidekick: snapshot your local database in one click, and rewind to it when things go wrong.

> [!WARNING]
> This project is a work in progress and isn't ready for production use. Contributions to help get it there are welcome.

![db kind rewind widget next to Postgres.app, showing the demo_shop database with two saved snapshots](docs/screenshot.webp)

### Demo

![Demo: connecting to a database, saving snapshots, and rewinding](docs/demo.gif)

## Development

### Frontend

The frontend lives in `src/`. Styles use **CSS Modules** (`*.module.css`).

### Mock mode

```zsh
npm run dev
```

Open `http://localhost:1420` in a browser. Tauri runtime isn't present, so a mock layer handles all backend calls. Any connection string will "work" without touching a real database. Published builds always run in the webview. End users never receive mock mode, so, great for iterating on UI. 

### Tauri mode (real backend)

```zsh
npm run tauri dev
```

Runs inside Tauri's webview with the full Rust backend. `invoke()` calls hit real Postgres, so you'll need a running instance (e.g. via [Postgres.app](https://postgresapp.com)).

## To do

- [ ] Test color theme on OS
- [ ] Add keyboard shortcuts

## License

[MIT](LICENSE)
