# Design

## Contexto

`workspace.readContext` y `workspace.changed` devuelven el mismo workspace a todos los paneles y al worker, con independencia de la ventana. El tablero es un editor sobre `.orca/openspec.pulse-board`, cuyo contenido (`markerWorkspace`) ya nombra su workspace.

## Decisiones

- **Fijación por petición.** El tablero añade `boardWorkspace` a cada `plugin.request`. El worker, en `handle`, valida el marcador y ejecuta el manejador dentro de un `AsyncLocalStorage` en el que `focusedWorkspace()` devuelve ese workspace. Así todos los manejadores existentes sirven al tablero sin duplicarlos.
- **Validación.** El workspace debe estar en `workspace.list`, ser local y tener un marcador regular, no enlazado y de hasta 4096 bytes, que nombre el mismo id. Si falla, `workspace_changed`.
- **Efectos globales.** Con fijación, `listChanges` no publica la barra de estado y no se cambian los vigilantes; `refreshStatus` sale del contexto fijado. La barra de estado y los vigilantes siguen el foco real.
- **Acciones con efectos fuera del plugin.** `agent.options`, `agent.prefs.set`, `agent.run` y `openspec.init` no se fijan: usan el foco real y sus comprobaciones actuales rechazan un `workspaceId` distinto.
- **Refresco del panel.** El botón y el intervalo de 60 s leen `workspace.readContext`; si el id cambió, pasan por `onWorkspace`, y si no, recargan.

## Riesgos

- El tablero no recibe `changes.changed` de su workspace si no es el enfocado; se actualiza con el refresco periódico de 60 s o con el botón.
