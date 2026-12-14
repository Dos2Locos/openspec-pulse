# Proposal

## Why

Desde Orca 1.4.310 hay varias ventanas, pero la API de plugins (host API 1.10) solo expone un workspace enfocado: el de la sesión global de la ventana principal (`resolveActiveWorktreeContext`). El tablero abierto en una ventana secundaria queda vacío o con error si la ventana principal enfoca otro workspace, aunque el tablero ya sabe a qué workspace pertenece por su marcador. Además, el botón de refrescar del panel reutiliza el workspace guardado y no corrige un contexto que se ha quedado atrás cuando se pierde un `workspace.changed` (issue de Orca #47227).

## What Changes

- El tablero usa siempre el workspace de su marcador `.orca/openspec.pulse-board`, sin depender del foco de la ventana principal.
- El worker acepta ese workspace en las peticiones del tablero solo si existe, es local y su marcador lo nombra; las lecturas no cambian la barra de estado ni los vigilantes de archivos del workspace enfocado.
- Las acciones de agente e inicialización desde el tablero siguen exigiendo que su workspace sea el enfocado; si no lo es, no se envía nada.
- El refresco del panel (botón y refresco periódico) vuelve a leer el workspace enfocado antes de recargar.

Fuera de alcance: que el panel lateral de una ventana secundaria siga a su propia ventana. Necesita que Orca exponga el workspace de la ventana de cada panel.

## Capabilities

### Modified Capabilities

- `main-area-board`: el tablero queda fijado a su workspace y el panel relee el foco al refrescar.
