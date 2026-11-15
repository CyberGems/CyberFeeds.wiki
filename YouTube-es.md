[English](YouTube) · **Español**

# Canales de YouTube

CyberFeeds ofrece **compatibilidad de primera clase con YouTube**. Puedes suscribirte a cualquier canal, lista de reproducción o vídeo simplemente pegando su URL: sin extensiones del navegador, sin buscar IDs de canal a mano y sin servicios de terceros.

---

## Formatos de URL admitidos

CyberFeeds detecta y resuelve automáticamente estos formatos de URL de YouTube:

| Formato | Ejemplo |
|---|---|
| Handle del canal | `https://youtube.com/@NombreCanal` |
| URL de vídeo | `https://youtube.com/watch?v=...` o `https://youtu.be/...` |
| ID de canal | `https://youtube.com/channel/UC...` |
| URL personalizada | `https://youtube.com/c/NombreCanal` |
| Nombre de usuario heredado | `https://youtube.com/user/NombreUsuario` |
| Lista de reproducción | `https://youtube.com/playlist?list=PL...` |
| Feed directo | `https://www.youtube.com/feeds/videos.xml?channel_id=UC...` |

---

## Cómo suscribirse

1. Copia cualquier URL de canal, vídeo o lista de reproducción de YouTube
2. Haz clic en **Añadir fuente** en CyberFeeds
3. Pega la URL
4. Haz clic en **Vista previa** para ver los vídeos del canal
5. Haz clic en **Suscribirse**

Los artículos de YouTube incluyen un control **Reproducir vídeo** sobre la miniatura. Puedes ver el vídeo dentro de CyberFeeds o abrir la página original en tu navegador predeterminado:

- **Preferencia de reproducción**: en **Configuración → Preferencias de lectura** puedes activar o desactivar **Reproducir vídeos de YouTube en la app**. Si está activado, al pulsar el botón de reproducción se carga un reproductor incrustado en el visor de artículos. Si está desactivado, el vídeo se abre directamente en tu navegador externo predeterminado.
- **Estado inicial en pausa**: los reproductores incrustados siempre se inicializan en pausa al abrir un artículo, para evitar reproducción en segundo plano o audio repentino.
- **Capa de reproducción mejorada**: las tarjetas de miniatura de vídeo muestran un botón de reproducción ampliado y accesible.
- **Enlace directo**: todos los artículos de YouTube incluyen la acción **Ver en YouTube** para abrir la página original en cualquier momento.

---

## Cómo funciona

1. **Detección de URL**: CyberFeeds reconoce automáticamente cualquier URL de YouTube
2. **Resolución del feed**: la URL se resuelve al feed RSS canónico (`youtube.com/feeds/videos.xml`) mediante oEmbed o los metadatos del canal
3. **Normalización del GUID**: cada vídeo recibe un GUID canónico basado en su ID, evitando duplicados
4. **Obtención de miniaturas**: las miniaturas de alta resolución se cargan directamente desde el CDN de YouTube (`ytimg.com`)
5. **Normalización de enlaces**: los enlaces de los artículos apuntan directamente a `youtube.com/watch?v=ID`
6. **Reproducción integrada**: los artículos de vídeo pueden reproducirse en un reproductor incrustado con cabeceras canónicas inyectadas, para una reproducción estable sin el error 153

---

## Funciones

- **Sin configuración**: pega cualquier URL de canal o vídeo y suscríbete
- **Eliminación de duplicados**: los vídeos se deduplican por su ID canónico
- **Miniaturas directas**: carga fiable desde el CDN de YouTube
- **Reproducción en la app o en el navegador**: elige si los vídeos se reproducen incrustados o se abren en tu navegador predeterminado
- **Inicialización en pausa**: los reproductores incrustados arrancan en pausa para que la lectura sea tranquila y controlada
- **Enlaces de visionado**: un clic para abrir los vídeos en YouTube
- **Vista previa del feed**: previsualiza vídeos, título y recuento de artículos antes de suscribirte
- **Listas de reproducción**: suscríbete a cualquier lista igual que a un canal

---

## Resolución de problemas y limitaciones conocidas

### Errores 404 de RSS de YouTube (ventana de mantenimiento diaria)

La infraestructura de Google que sirve los feeds RSS de YouTube (`https://www.youtube.com/feeds/videos.xml`) tiene una ventana de servicio recurrente cada día, normalmente entre las **05:00 y las 08:00 UTC**. Durante esa ventana, los servidores de YouTube devuelven **HTTP 404 (No encontrado)** para todos los feeds RSS de canal de toda la plataforma, incluso para canales verificados y enlaces XML directos.

Si intentas añadir o actualizar un feed de YouTube en ese momento:
- CyberFeeds indicará que los servidores RSS de YouTube no están disponibles temporalmente (HTTP 404).
- Se trata de una interrupción del servicio externo de Google, no de un problema de CyberFeeds ni de la URL de tu feed.
- Cuando Google termina la sincronización, los feeds vuelven a actualizarse con normalidad sin necesidad de volver a suscribirse.

---

## Consejos

- Puedes pegar la URL de un canal, un handle (`@nombrecanal`) o incluso la URL directa de un vídeo del canal.
- Las suscripciones a listas de reproducción funcionan igual que las de canales.
- Si un canal tiene una URL personalizada (`/c/`), CyberFeeds la resolverá correctamente.
- Las URL heredadas `/user/` también son compatibles.
