[English](Feed-Management) · **Español**

# Gestión de fuentes

CyberFeeds admite suscripción universal con detección automática, integración con Reddit y YouTube, e importación y exportación OPML.

---

## Añadir fuentes

### Suscribirse por URL
1. Haz clic en el botón **Añadir fuente**
2. Escribe la URL del feed (RSS, Atom o XML)
3. Haz clic en **Vista previa** para ver los detalles antes de suscribirte
4. Haz clic en **Suscribirse** para añadir la fuente

Después de suscribirte, la nueva fuente queda seleccionada y a la vista en la barra lateral con desplazamiento automático. Si cayó en una carpeta colapsada, la carpeta se despliega para que la veas enseguida.

### Detección de feeds
Si escribes la URL de un sitio web en lugar de la de un feed:
- CyberFeeds detecta automáticamente los feeds RSS/Atom de la página
- Muestra una lista de los feeds disponibles
- Selecciona el feed al que quieres suscribirte

### Vista previa del feed
Antes de suscribirte, la vista previa muestra:
- Título y descripción del feed
- URL del sitio web
- Hora de la última actualización
- Número de artículos
- Formato del feed (RSS/Atom/XML)

---

## Integración con Reddit

### Suscribirse a subreddits
CyberFeeds admite feeds de Reddit de forma nativa:
- Escribe el nombre `r/subreddit` (p. ej., `r/programming`)
- O escribe la URL completa de Reddit (p. ej., `https://reddit.com/r/programming`)
- CyberFeeds usa una cadena de respaldo: RSS → API JSON

### Suscribirse a usuarios
- Escribe `u/nombredeusuario` para las publicaciones de un usuario
- O escribe la URL completa del perfil

### Funciones de Reddit
- Iconos y metadatos del subreddit
- Etiquetas de las publicaciones
- Las imágenes de galerías y feeds de Reddit pueden servir de vista previa; las miniaturas faltantes también pueden recuperarse de los metadatos públicos del artículo, incluso si el feed y la noticia usan dominios distintos
- Las publicaciones que Reddit marca como eliminadas se filtran de los resultados entrantes del feed
- Enlaces directos a los comentarios

---

## Canales de YouTube

CyberFeeds ofrece **compatibilidad de primera clase con canales de YouTube**. Puedes suscribirte a cualquier canal o lista de reproducción simplemente pegando su URL: sin extensiones del navegador, sin buscar IDs de canal a mano y sin servicios de terceros.

### Formatos de URL admitidos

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

### Cómo funciona

1. Pega cualquier URL de canal, vídeo o lista de reproducción de YouTube en el diálogo **Añadir fuente**
2. CyberFeeds la detecta automáticamente como fuente de YouTube
3. Resuelve la URL al feed RSS canónico (`youtube.com/feeds/videos.xml`) mediante oEmbed o los metadatos del canal
4. Los vídeos aparecen en tu feed con miniaturas, títulos, controles de reproducción y enlaces directos

### Funciones

- **Resolución automática del feed**: no hace falta buscar IDs de canal manualmente
- **Eliminación de duplicados**: los vídeos se deduplican por su ID canónico, evitando artículos repetidos
- **Miniaturas directas**: se obtienen directamente del CDN de YouTube (`ytimg.com`), para que carguen de forma fiable
- **Reproducción integrada**: reproduce un vídeo en el visor de artículos o abre la página original de YouTube
- **Enlaces de visionado**: los enlaces de los artículos apuntan directamente a `youtube.com/watch?v=ID` para verlos con un clic
- **Vista previa del feed**: antes de suscribirte puedes previsualizar los vídeos, el título y el recuento de artículos del canal

Consulta la página específica de [Canales de YouTube](YouTube-es) para más información y para resolver las ventanas diarias de mantenimiento 404 de Google.

---

## Organización de fuentes

### Carpetas
Organiza las fuentes en carpetas:
- Crea carpetas con **Añadir carpeta**
- Arrastra las fuentes a las carpetas
- Pliega y despliega las carpetas en la barra lateral

### Lista de fuentes
La barra lateral muestra:
- Favicon de la fuente
- Título de la fuente
- Contador de no leídos
- Agrupación por carpetas

### Encontrar una fuente
Usa el cuadro de búsqueda de la parte superior de la barra lateral para filtrar fuentes por título o URL mientras escribes.

- Las carpetas con coincidencias se despliegan mientras la búsqueda está activa; tu estado guardado de pliegue no cambia.
- Las fuentes inteligentes (Todas, Sin leer, Leídas) se ocultan durante la búsqueda, y aparece un mensaje breve cuando nada coincide.
- Limpia la búsqueda con el botón ✕ o con Escape para restaurar la columna normal.

![Filtrando la barra lateral con la búsqueda de fuentes, con las carpetas coincidentes desplegadas](images/feed-search-es.png)

*La búsqueda en la barra lateral filtra fuentes por título o URL y despliega las carpetas con coincidencias.*

### Editar fuentes
Haz clic derecho en una fuente para ver las opciones:
| Acción | Descripción |
|---|---|
| **Editar** | Cambia la URL, el título o la carpeta |
| **Actualizar** | Descarga artículos nuevos manualmente |
| **Cancelar suscripción** | Elimina la fuente |
| **Marcar todo como leído** | Marca todos los artículos como leídos |

---

## Importación y exportación OPML

La importación y exportación OPML están documentadas en [Copias de seguridad](Backup-es).

## Sondeo en segundo plano

### Actualización automática
CyberFeeds consulta las fuentes en segundo plano:
- Intervalo configurable (por defecto: 15 minutos)
- Solo sondea mientras la aplicación está abierta
- Subprocesos de trabajo para descargas en paralelo

### Ajustes de sondeo
| Opción | Descripción |
|---|---|
| **Intervalo de sondeo** | Minutos entre ciclos de actualización |
| **Descargar al iniciar** | Obtiene artículos al abrir la aplicación |
| **Sondear solo sin foco** | Reduce el consumo de recursos mientras estás activo |
| **Obtener contenido completo automáticamente** | Extrae el texto completo del artículo automáticamente |

### Actualización manual
- Haz clic en **Actualizar** para consultar todas las fuentes al instante
- Haz clic derecho en una fuente → **Actualizar** para consultar solo esa
- Atajo global para la descarga (configurable)

---

## Doctor de fuentes

El Doctor de fuentes diagnostica problemas:
- Detecta fuentes rotas
- Identifica problemas de redirección
- Comprueba errores de certificados SSL
- Muestra el último error devuelto por una fuente

### Usar el Doctor de fuentes
1. Abre **Doctor de fuentes** desde la barra lateral, el menú Más de la barra de título o Configuración → Respaldo y Datos → Almacenamiento y diagnóstico
2. Haz clic en **Iniciar análisis** para probar todas las fuentes suscritas
3. Los resultados muestran los problemas encontrados
4. Elimina una fuente directamente desde un resultado con error si ya no la quieres

---

## Estado de las fuentes

Las fuentes pueden mostrar indicadores de estado:
| Estado | Significado |
|---|---|
| **Activa** | La fuente funciona con normalidad |
| **Error** | La última descarga ha fallado |
| **Vacía** | La fuente no tiene artículos |
| **Cargando** | Se está descargando en este momento |

---

## Extracción de artículos

### Extracción del contenido completo
CyberFeeds extrae el texto completo del artículo:
- Se ejecuta en subprocesos de trabajo dedicados
- Analiza el contenido del artículo desde su URL
- Si la extracción falla, recurre al resumen del feed
- Modo lectura para una vista limpia

### Ajustes de extracción
| Opción | Descripción |
|---|---|
| **Obtener contenido completo automáticamente** | Extrae al descargar el artículo |
| **Respaldo del modo lectura** | Usa el modo lectura cuando esté disponible |
| **Precargar imágenes** | Carga las imágenes en el visor de artículos |
