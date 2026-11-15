[English](Settings) · **Español**

# Configuración

CyberFeeds ofrece numerosas opciones organizadas en categorías dentro del panel de Configuración.

---

## Categorías de configuración

### General
| Opción | Descripción |
|---|---|
| **Idioma** | Idioma de la interfaz: inglés o español |
| **Personalización** | Configura el nombre mostrado, déjalo vacío para saludos genéricos o usa el título de usuario por defecto |
| **Vista previa del asistente de bienvenida** | Reabre el asistente del primer inicio; aplica idioma y tema en vivo sin añadir fuentes |
| **Saludos de bienvenida** | Activa el ticker dinámico en la barra de título y la pantalla de bienvenida |
| **Intervalo de sondeo** | Frecuencia de comprobación de artículos nuevos en las fuentes (por defecto: 15 minutos) |
| **Retardo de descarga al iniciar** | Espera antes de la primera descarga al abrir (inmediata, 5 s, 10 s, 15 s) |
| **Sondear solo sin foco** | Pausa las descargas en segundo plano mientras lees para conservar la posición de la lista |
| **Búsqueda instantánea** | Busca artículos mientras escribes o exige pulsar Intro |
| **Barra flotante de selección** | Muestra Buscar, Copiar y Traducir al seleccionar texto del artículo |
| **Reproducir YouTube en la app** | Alterna el reproductor incrustado o la apertura en el navegador predeterminado |
| **Navegador externo** | Detecta los navegadores instalados (Chrome, Edge, Firefox, Brave, Opera, Vivaldi) o configura un ejecutable personalizado |
| **Abrir artículos en pestañas** | Alterna entre pestañas independientes o la lectura directa en el panel lector |
| **Pestañas al iniciar** | Restaura las pestañas de la sesión anterior o empieza limpio (desactivado si el modo de pestañas está apagado) |
| **Iniciar con Windows** | Se abre al iniciar sesión |
| **Iniciar minimizado** | Arranca en la bandeja del sistema (requiere inicio automático) |
| **Minimizar a la bandeja** | Minimiza la ventana a la bandeja al cerrar |
| **Aviso del botón de cerrar** | Elige entre minimizar a la bandeja, salir o preguntar cada vez |

---

### Apariencia
| Opción | Descripción |
|---|---|
| **Tema** | CyberFeeds (oscuro), Escala de grises (monocromo), Claro |
| **Diseño** | 3 paneles, 2 paneles, 1 panel, división horizontal |
| **Mostrar miniaturas** | Muestra las imágenes destacadas en la lista de artículos |
| **Escala de la interfaz** | Zoom general de la aplicación (disponible en Configuración y en la pantalla de bienvenida) |
| **Tamaño de letra de la barra lateral** | Control independiente para la barra lateral |
| **Tamaño de letra de la lista** | Control independiente para la lista de artículos |
| **Tamaño de texto del lector** | Control independiente para el lector |
| **Recomendaciones de la suite** | Muestra u oculta la franja «Más de CyberGems» en Acerca de y en el menú de la bandeja |

---

### Filtros y reglas
| Opción | Descripción |
|---|---|
| **Temas prioritarios (Destacados)** | Palabras clave que marcan artículos prioritarios con una insignia de estrella |
| **Temas silenciados (Reglas)** | Oculta automáticamente o marca como leídos los artículos que coinciden con ciertas palabras clave |

---

### Notificaciones
| Opción | Descripción |
|---|---|
| **Activar notificaciones** | Interruptor maestro |
| **Posición** | Esquina de la pantalla para las tarjetas |
| **Pantalla / Monitor** | Elige la pantalla activa o un monitor concreto |
| **Duración** | Temporizador de visibilidad de las tarjetas |
| **Modo de visualización** | Automático, Detallado o Compacto |
| **Sonido de aviso** | Sonido predeterminado o archivo de audio personalizado |
| **Límite del historial** | Capacidad del historial (o Ilimitado) |

---

### Teclado
| Opción | Descripción |
|---|---|
| **Atajos globales / de app** | Configura los atajos de la aplicación y los globales |

---

### Copias y datos
| Opción | Descripción |
|---|---|
| **Importar/exportar OPML** | Importa o exporta fuentes conservando la estructura de carpetas |
| **Copias automáticas programadas** | Copias periódicas automatizadas con rotación |
| **Copia y restauración global** | Exporta o importa la configuración completa (fuentes, carpetas, favoritos, ajustes) |
| **Mantenimiento** | Optimización de la base de datos y limpieza automática de artículos leídos |
| **Almacenamiento y diagnóstico** | Abre la carpeta de datos local y consulta el espacio de la biblioteca |
| **Zona de peligro** | Restablece los ajustes o elimina todas las fuentes |

---

## Temas

### Temas disponibles
| Tema | Descripción |
|---|---|
| **CyberFeeds** | Tema oscuro de alto contraste por defecto |
| **Escala de grises** | Tema oscuro monocromo sin distracciones |
| **Claro** | Tema diurno cálido y nítido |

### Aplicación del tema
- Los temas se aplican al instante en todos los paneles y diálogos
- Variables CSS personalizadas por tema
- El lector y las tarjetas de notificación siguen el tema elegido en la aplicación

---

## Gestión de datos

### Copia de seguridad
Crea una copia completa de tus datos:
1. Ve a Configuración → Copias y datos → **Copia de seguridad**
2. Elige la ubicación de guardado
3. La copia incluye: fuentes, artículos y ajustes

### Restaurar
Restaura desde una copia de seguridad:
1. Ve a Configuración → Copias y datos → **Restaurar**
2. Selecciona el archivo de la copia
3. La aplicación se reinicia con los datos restaurados

### Importar/exportar OPML
| Acción | Descripción |
|---|---|
| **Importar OPML** | Añade fuentes de otro lector |
| **Exportar OPML** | Exporta fuentes para copia o migración |

### Limpieza y mantenimiento del almacenamiento
| Opción | Descripción |
|---|---|
| **Limpiar artículos leídos** | Elimina automáticamente los artículos leídos más antiguos que el umbral elegido (p. ej., 7, 14, 30 o 90 días) |
| **Alcance selectivo de la limpieza** | Apunta a artículos leídos, miniaturas huérfanas y compactación de SQLite (VACUUM) por separado o combinados |
| **Progreso y respuesta en vivo** | Banner en tiempo real con el progreso, los bytes liberados y el estado de la operación |
| **Limpieza automática al iniciar** | Ejecuta las rutinas de limpieza configuradas al abrir la aplicación |

---

## Navegador personalizado

Configura un navegador propio para abrir artículos:
1. Ve a Configuración → General
2. Establece la **Ruta del navegador personalizado** o elige uno de los detectados
3. Los artículos se abren en tu navegador preferido

---

## Estado de la ventana y varios monitores

CyberFeeds recuerda el estado de la ventana entre sesiones y configuraciones con varios monitores:
- Posición, dimensiones y estado maximizado de la ventana
- Monitor activo: se conservan los límites de pantalla al minimizar a la bandeja del sistema
- Al restaurar desde la bandeja, las notificaciones o una segunda instancia, la ventana vuelve y se maximiza con precisión en la pantalla guardada
- Tamaños de los paneles y posiciones de los divisores
- Estado plegado de la barra lateral
- Última fuente y último artículo seleccionados

El estado se guarda automáticamente y se restaura al abrir la aplicación.
