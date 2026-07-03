# AGENTS.md

## Cursor Cloud specific instructions

### Overview

**Neon CAD** is a zero-build, zero-dependency static web application (vanilla JS + ES modules) for engineering/infrastructure CAD on Yandex Maps. All external dependencies are loaded via CDN `<script>` tags in `index.html`. There is no `package.json`, no bundler, no linter, and no test framework.

### Running the app

Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/` in Chrome. The app requires internet access for:
- Yandex Maps API (core rendering engine)
- Google Fonts (Roboto Mono)

### Key caveats

- **No build step** — changes to `.js`/`.css`/`.html` are picked up on browser refresh.
- **No linting or tests** — there is no configured linter or automated test suite.
- **External backend API** — data persistence uses a remote REST API at the URL defined in `src/config.js` (`API_URL`). The backend is NOT part of this repo; save/load functionality depends on that external server being reachable.
- **ES modules require HTTP** — opening `index.html` via `file://` protocol will fail. Always serve over HTTP.
- **Yandex Maps API key** is hardcoded in `index.html`. If it expires, the map won't render.

### Project structure

| Path | Purpose |
|------|---------|
| `index.html` | Single HTML entry point with all UI markup and CDN imports |
| `src/main.js` | App entry point — initializes core, UI, loads saved data |
| `src/cad-core.js` | Core CAD engine — map init, drawing, geometry |
| `src/ui-manager.js` | UI controller — toolbar, modals, menus, shortcuts |
| `src/storage.js` | Data persistence — serialize/deserialize, REST save/load |
| `src/config.js` | Config constants — colors, translations, API URL |
| `src/state.js` | Global app state |
| `src/utils.js` | Utility functions |
| `src/style.css` | All CSS styles |
