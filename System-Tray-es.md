[English](System-Tray) · **Español**

# Bandeja del sistema

CyberFeeds vive en el área de notificación y sigue consultando los feeds con la ventana principal oculta. El icono de la bandeja abre un menú emergente propio, con el tema y el idioma de la app, así que las acciones más habituales están a un clic derecho de distancia.

---

## Icono de la bandeja

| Estado | Aspecto |
|---|---|
| **En reposo** | Icono estático de CyberFeeds. |
| **Actualizando** | Pulso animado de cuatro fotogramas mientras se actualizan los feeds o corre una operación por lotes. |

La información emergente muestra `CyberFeeds · <atajo de mostrar/ocultar>` cuando hay un atajo global configurado, y `CyberFeeds · Actualizando feeds...` mientras se actualiza. Windows limita las informaciones emergentes de la bandeja a 63 caracteres, así que el texto largo se recorta.

La animación del icono se pausa con el menú abierto o el cursor sobre el icono, y se reanuda cuando continúa la actualización.

---

## Tarjeta principal

| Elemento | Acción |
|---|---|
| **Cabecera** | Logo, nombre y versión. Al hacer clic se abre **Acerca de CyberFeeds**. |
| **Fila de estado** | `Visible`, `Minimizado` u `Oculto`, con un punto de color. |
| **Mostrar / Ocultar CyberFeeds** | Muestra u oculta la ventana principal. Junto al elemento se muestra el atajo de mostrar/ocultar. |
| **Actualizar feeds** | Consulta todos los feeds al momento. El icono gira mientras dura la petición y junto a la etiqueta se muestra el atajo de actualización. |
| **Pausar feeds / Reactivar feeds** | Desactiva o reactiva la consulta automática sin abrir Configuración. |
| **Configuración...** | Abre la configuración de CyberFeeds, con el atajo de configuración junto a la etiqueta. |
| **Ayuda** | Abre el panel de ayuda. |
| **Más de CyberGems** | Abre el panel del suite. Se oculta cuando la franja del suite está desactivada en Configuración. |
| **Salir de CyberFeeds** | Cierra la app, incluida la consulta de feeds. |

---

## Ayuda

| Elemento | Acción |
|---|---|
| **Documentación en línea** | Abre el wiki de CyberFeeds. |
| **Preguntas frecuentes** | Abre las FAQ del wiki. |
| **Registro de cambios** | Abre la lista de versiones. |
| **Sitio web** | Abre cybergems.org. |
| **Donar** | Abre la sección de donaciones del repositorio. |
| **Reportar un problema** | Abre la página de incidencias de GitHub. |
| **Buscar actualizaciones...** | Busca una versión nueva a petición. |
| **Acerca de CyberFeeds...** | Abre el diálogo Acerca de. |

---

## Más de CyberGems

Una cabecera de marca, una fila por app del suite con su icono y una descripción breve, y una entrada **Más detalles online...** que abre la página de apps de cybergems.org.

---

## Configuración relacionada

- **Minimizar a la bandeja** y **Aviso al cerrar**: elige si cerrar oculta la ventana, sale o pregunta cada vez. Consulta [Configuración](Settings-es).
- **Iniciar minimizado** mantiene los arranques por inicio de sesión en la bandeja.
- **Memoria multimonitor**: la ventana vuelve a la pantalla que usaba cuando se ocultó en la bandeja.

---

## Notas

- El menú se cierra al hacer clic fuera o al pulsar `Esc`; las flechas recorren los elementos.
- Pausar los feeds desde la bandeja afecta a la consulta automática; el intervalo configurado se conserva y vuelve a aplicarse al reactivarlos.
