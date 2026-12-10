# This app

Rules and context for this app only. Agents read this file after [PROJECT.md](PROJECT.md), and where the two differ, this file wins, except that it can't loosen the rules on secrets and Neon. PROJECT.md comes from the template, and `npm run update-from-template` brings in its newer versions. That update never changes this file, so keep everything specific to this app here.

## What the app is

Lista de la compra is a shopping list, in Spanish, with three tabs: Despensa (every product), Lista (what is left to buy, exportable to PDF) and Urgente (high-priority products). Products are stored on the device in SQLite. An optional cloud mode syncs through Neon; sign-in is only required once cloud mode is on. `netlify/mcp/` is an MCP server that lets agents manage users and shopping tasks.

## Decisions

- The app type is `ionic-pwa`: the Angular service worker (`ngsw-config.json`) and a manifest. It is also an Android app through Capacitor 5; keep Capacitor.
- The app is on Angular 17, Ionic 7, Angular Material 17 and Tailwind 3. AGENTS.md and PROJECT.md describe Angular 20 and later: use only the APIs Angular 17 has (for example no Signal Forms and no `linkedSignal()`), and don't upgrade unless the user asks.
- Screens use Ionic components and Tailwind; Angular Material is there for snackbars. Spartan UI and `ai-elements` are not installed, so PROJECT.md's rules for them don't apply here.
- Products live in SQLite in the browser: `SqliteService` runs sql.js (SQLite compiled to WebAssembly, loaded from `/assets`) and saves the whole database file to IndexedDB (`listacompra-db`) after each change. The README's stack list still says Ionic Storage; that is out of date.
- `DataService` holds the products as a signal, and an effect writes every change to SQLite once the first load has finished, so an empty list is never saved over the stored one at startup. Keep the app usable offline with cloud mode off.

## Rules

- Checks, as CI runs them: `npm run lint`, `npm run test:ci`, `npm run build`. The MCP server has its own tests: `npm run test:mcp`.
- While `HANDOFF.md` exists, read its traps before editing layout CSS: several margin fixes that look right are wrong for this Ionic version.
- `docs/` is the case study that cristiancode.dev publishes: a push to `main` that changes it rebuilds the portfolio. Keep secrets, connection strings and private notes out of it.
- Browser tests run with Maestro (web support is in beta, Chromium only, a 1200×800 desktop window). Flows live in `.maestro/` and open `http://localhost:4200`: `npm start`, then `maestro test .maestro/`. CI runs them too, in the `maestro` job of `ci.yml`: headless, in a 1280×1400 window, with Maestro 2.12.1. `subflows/` holds shared steps and is not run on its own. The app opens on Lista, and at Maestro's desktop size the sidebar's brand name also reads "Lista", so tap the tab with `below: "Despensa"`. Configuración is an overlay, so `childOf: ion-overlay-.*` finds it rather than an alert opened over it. In Maestro's web driver an element's text is only its own text nodes, untrimmed, so a text Angular wraps in spaces needs a regex (`"\\s*Save\\s*"`), and an `aria-label` is read as the element's `id`. Agents get Maestro's MCP server as `maestro` in `.mcp.json` (Cursor and Antigravity link to it) and `.vscode/mcp.json`, added to the template's servers: keep it when the template updates. Each config runs `node scripts/maestro-mcp.mjs`, which sets `JAVA_HOME` to Homebrew's OpenJDK when it is unset (Maestro fails without Java, and that JDK is not on the PATH), finds the CLI, and serves from the repository root. The CLI comes from `brew install mobile-dev-inc/tap/maestro`.
