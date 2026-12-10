---
title: Testing · GitHub Actions
---

# Testing · GitHub Actions

Workflow: `.github/workflows/ci.yml`. Push y PR a `main`. Dos jobs, `cancel-in-progress`.

## Job `test-and-build`

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
- name: Install dependencies
  run: npm ci
- name: Run lint
  run: npm run lint
- name: Run tests (headless)
  run: npm run test:ci
- name: Build application
  run: npm run build
```

`test:ci` es `ng test --watch=false --browsers=ChromeHeadless`. Ubuntu Latest trae Chrome.

## Job `maestro`

```yaml
- name: Install Maestro
  run: |
    curl -fsSL https://get.maestro.mobile.dev | bash
    echo "$HOME/.maestro/bin" >> "$GITHUB_PATH"
- name: Start the app
  run: npm start > dev-server.log 2>&1 &   # y espera a que :4200 responda
- name: Run the Maestro flows
  run: maestro test --headless --screen-size 1280x1400 .maestro/
```

Corre los 9 flujos de `.maestro/` ([e2e](./15-testing-e2e.md)) contra `ng serve` en :4200. `MAESTRO_VERSION: 2.12.1` fija la versión del CLI, y `actions/setup-java` pone Java 21, sin el que Maestro no arranca. El runner no tiene pantalla, así que Chromium va headless, en una ventana de tamaño fijo. Si un flujo falla, el job sube las capturas y los logs de `~/.maestro/tests` como artefacto `maestro-debug`.

## Por qué no hay errores de entorno

| Riesgo | Mitigación |
|--------|------------|
| Neon no está en Actions | Unitarios mockean `SqliteService`; no se llama a Auth |
| sql.js WASM | Los tests no abren SQLite real |
| Lockfile | `npm ci` |
| Build rota el PWA | El job incluye `npm run build` |

Badge en el README: `CI` → ese workflow.

## Lo que falta en el workflow

Los 11 tests del servidor MCP (`npm run test:mcp`) no se ejecutan en CI.
