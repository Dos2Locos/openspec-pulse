## MODIFIED Requirements

### Requirement: Tablero del workspace

El usuario SHALL poder abrir un tablero en el área principal sin sustituir el panel; ambas superficies SHALL compartir datos y mostrar el origen de worktree y estado local con señales de entrega separadas. El tablero SHALL mostrar siempre el workspace que nombra su marcador, aunque Orca enfoque otro workspace en otra ventana.

#### Scenario: Abrir tablero

- **WHEN** se activa el comando de paleta
- **THEN** se abre el editor propio asociado al workspace y el panel sigue disponible

#### Scenario: Cambio de archivo

- **WHEN** cambia tasks.md con ambas superficies abiertas
- **THEN** ambas muestran el mismo progreso actualizado

#### Scenario: Tablero en otra ventana

- **WHEN** el tablero está en una ventana y la ventana principal enfoca otro workspace
- **THEN** el tablero sigue mostrando los cambios del workspace de su marcador
- **AND** la barra de estado sigue al workspace enfocado

#### Scenario: Acción desde un tablero no enfocado

- **WHEN** se intenta enviar un comando de agente desde un tablero cuyo workspace no está enfocado
- **THEN** no se envía nada

## ADDED Requirements

### Requirement: Refresco del contexto del panel

El refresco del panel, manual o periódico, SHALL volver a leer el workspace enfocado antes de recargar sus datos.

#### Scenario: Contexto atrasado

- **WHEN** el panel muestra un workspace que ya no es el enfocado y se pulsa refrescar
- **THEN** el panel pasa al workspace enfocado y carga sus datos
