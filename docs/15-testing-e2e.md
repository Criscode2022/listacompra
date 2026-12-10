---
title: Testing · e2e
---

# Testing · e2e

Este repo **no** incluye Playwright. Los recorridos de la app los cubren 9 flujos de [Maestro](https://maestro.dev) en `.maestro/`, que usan la lista en Chromium como una persona, en local y en CI.

| Flujo | Comprueba |
|-------|-----------|
| `smoke.yaml` | La app abre en Lista y cada pestaña muestra su estado vacío |
| `add-product-form.yaml` | El diálogo no guarda un nombre vacío, corta a 30 caracteres, cancela sin guardar, guarda con Enter y rechaza un duplicado sin mirar mayúsculas |
| `restock-cycle.yaml` | El ciclo de un producto: entra en la Despensa, pasa a la Lista, se compra y vuelve a la Lista con la cantidad a 1 |
| `edit-quantity.yaml` | La cantidad se edita desde su etiqueta; 0 se rechaza |
| `urgent.yaml` | Los urgentes viven solo en Urgente, no admiten duplicados y desaparecen al marcarlos |
| `search-and-filter.yaml` | Chips de categoría y buscador, solos y juntos, en la Despensa y en la Lista |
| `basic-mode.yaml` | El modo básico oculta categorías y filtros, y sobrevive a una recarga |
| `delete-products.yaml` | Un clic en ✕ no borra; "Eliminar todos los productos" pide confirmación y vacía todas las pestañas |
| `persistence.yaml` | Una recarga conserva productos, cantidades, comprados y urgentes (SQLite en IndexedDB) |

```bash
npm start                # en :4200
maestro test .maestro/   # los 9 flujos
maestro test --headless --screen-size 1280x1400 .maestro/   # igual que CI, sin ventana
```

Borrar un solo producto pide doble clic en su ✕, y el driver web de Maestro manda un doble toque (`doubleTapOn`) como dos clics sueltos, a 100 ms, que nunca disparan `dblclick`: ese camino no está cubierto.

Los agentes tienen además el servidor MCP de Maestro (`maestro` en `.mcp.json`), que arranca `scripts/maestro-mcp.mjs`: inspecciona la pantalla, corre un flujo y ayuda a escribir los nuevos. El script busca Java y el CLI, porque Maestro no arranca sin `JAVA_HOME`.

## En CI

El job `maestro` de `ci.yml` instala Java y Maestro 2.12.1, arranca `npm start` y corre los 9 flujos en Chromium headless, en una ventana de 1280×1400. Si un flujo falla, sube sus capturas y logs como artefacto `maestro-debug` ([CI](./16-testing-ci.md)).

Comprobado el 10 de diciembre de 2026: los 9 flujos pasan en local, con ventana y headless.
