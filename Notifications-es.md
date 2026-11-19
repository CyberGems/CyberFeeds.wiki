[English](Notifications) · **Español**

# Notificaciones

CyberFeeds incluye una ventana de notificaciones personalizada que te avisa de los artículos nuevos, con agrupación, filtros por palabra clave, posposición e historial.

---

## Descripción general

Cuando se publican artículos nuevos:
- Aparece una ventana de notificaciones personalizada
- Todos los artículos nuevos detectados en un ciclo de sondeo se agrupan en un único lote unificado
- Los artículos se ordenan por fecha de publicación, con el contenido más reciente arriba
- Al desplazarte con la rueda del ratón se pausa automáticamente el temporizador de ocultado para no perder el punto de lectura
- Haz clic para abrir el artículo
- Configura qué fuentes y palabras clave generan avisos

---

## Ventana de notificaciones

### Apariencia
La ventana de notificaciones personalizada es:
- Transparente y sin marco
- Sigue el tema oscuro, Gris o Claro de la aplicación
- Recupera su fondo transparente al volver de la suspensión del PC
- Colocable en cualquier esquina de la pantalla
- Compatible con varios monitores
- Poco intrusiva (no roba el foco)

### Contenido de la notificación
Cada notificación muestra:
- Nombre e icono de la fuente
- Título del artículo
- Hora de recepción (cuando se recibió la notificación)
- Miniatura (si hay)
- Descripción de varias líneas
- Botones de acción

### Botones de acción
| Botón | Acción |
|---|---|
| **Abrir** | Abre el artículo en el visor |
| **Navegador** | Abre en el navegador externo |
| **Descartar** | Cierra la notificación |
| **Descartar todo** | Cierra todas las notificaciones |

---

## Ajustes de notificaciones

### General
| Opción | Descripción |
|---|---|
| **Activar notificaciones** | Interruptor maestro |
| **Posición** | Esquina de la pantalla para las notificaciones |
| **Monitor** | Monitor de destino |
| **Duración** | Tiempo que permanecen visibles |
| **Pila máxima** | Número máximo de notificaciones simultáneas |
| **Modo de visualización** | Tarjetas automáticas, detalladas o compactas |
| **Sonido** | Reproduce un sonido con las notificaciones |
| **Sonido personalizado** | Archivo de sonido propio |
| **Márgenes X/Y** | Separación respecto al borde de la pantalla |
| **Ancho/alto máximo** | Límites de tamaño de la notificación |

### Comportamiento
| Opción | Descripción |
|---|---|
| **Desactivar en pantalla completa** | Suprime durante juegos o vídeos |
| **Comportamiento al abrir** | Abrir en el navegador o en la app |
| **Mostrar miniaturas** | Incluye la miniatura del artículo |
| **Precargar imágenes** | Carga las miniaturas en la notificación |
| **Cerrar al ver en la app** | Descarta todas las tarjetas al abrir un artículo en CyberFeeds |
| **Límite del historial** | Máximo de elementos guardados o Ilimitado |

---

## Filtros por fuente

### Fuentes silenciadas
Silencia fuentes para suprimir sus notificaciones:
1. Ve a Configuración → Notificaciones
2. Selecciona las fuentes que quieres silenciar
3. Las fuentes silenciadas no generarán notificaciones
4. Sus artículos se descargan con normalidad

En Configuración se muestra una insignia específica con el número exacto de fuentes silenciadas, sin desplazar los controles cercanos.

### Control por fuente
Clic derecho en una fuente → **Ajustes de notificaciones**:
- Silenciar o reactivar la fuente
- Definir palabras clave personalizadas para esa fuente

---

## Filtros por palabra clave

### Cómo funcionan las palabras clave
Solo se avisa de los artículos que coinciden con las palabras clave:
- Añade palabras a la lista de seguimiento
- Las notificaciones se disparan solo para los artículos que coinciden
- No distingue mayúsculas y minúsculas

### Configuración
1. Ve a Configuración → Notificaciones → **Filtros por palabra clave**
2. Añade palabras clave (una por línea)
3. Opcionalmente, indica las fuentes a vigilar

### Ejemplos
```
bitcoin          → Avisar de cualquier artículo que mencione "bitcoin"
IA, aprendizaje automático  → Avisar de "IA" o "aprendizaje automático"
```

---

## Posponer

### Posponer todas las notificaciones
La tarjeta de notificaciones tiene un único botón **Posponer**: un clic silencia todos los avisos durante la duración configurada en Configuración.
- El botón lleva la duración configurada, por ejemplo **Pausar 30m**, y su información emergente dice *Pausar notificaciones durante 30m*
- No hay menú de duraciones en la tarjeta: la duración se elige una vez en Configuración y la reutiliza cada posposición

### Duración de la posposición
**Configuración → Notificaciones → Duración de posponer** es un único desplegable que fija la duración usada por el botón: 15m, 30m, 1h, 2h, 4h, 8h o 24h. El valor predeterminado es 30m.

| Opción | Descripción |
|---|---|
| **15m / 30m** | Pausa breve |
| **1h / 2h** | Reunión o trabajo concentrado |
| **4h / 8h** | Media jornada o un turno completo |
| **24h** | Un día entero |

### Estado de la posposición
- La posposición silencia los avisos y el sonido mientras las entradas nuevas siguen llegando al historial y a la deduplicación
- Pulsar el botón otra vez inicia una pausa nueva desde ese momento
- La pausa no aparece en el menú de la bandeja: vive en la ventana de notificaciones y en **Configuración → Notificaciones**, y termina sola cuando se cumple el tiempo

---

## Historial de notificaciones

### Panel de historial
Consulta notificaciones anteriores:
- Accede desde el panel Historial de notificaciones o el panel Bandeja de entrada
- Muestra las entradas recientes con iconos de fuente y miniaturas cuando hay
- Busca el historial conservado por título del artículo, nombre del feed o contenido; pulsa **Ctrl+F** con el panel abierto para enfocar el campo
- **Renderizado progresivo por lotes**: usa `IntersectionObserver` para dibujar los elementos por tandas (de 50 a 80 tarjetas). Así evita que el DOM se dispare y que la interfaz se congele incluso con más de 1000 notificaciones guardadas.
- **Insignias adaptables**: la insignia de notificaciones de la barra superior adopta el color de acento del tema activo. Si las notificaciones guardadas alcanzan el límite configurado, la insignia pasa a un indicador rojo de aviso.
- **Limitación de eventos por lotes**: las notificaciones entrantes en tiempo real durante la descarga de fuentes se agrupan con lotes de 500 ms para que la interfaz no se retrase.
- Opción para vaciar el historial y borrar todas las entradas

### Ajustes del historial
| Opción | Descripción |
|---|---|
| **Elementos máximos** | Máximo de notificaciones a guardar, por defecto 1000 |
| **Ilimitado** | Pon el límite en Ilimitado para conservar todo el historial |

### Historial en la bandeja
El menú de la bandeja no tiene submenú de notificaciones: no hay ninguna entrada **Notificaciones recientes** ni una acción **Ver todas las notificaciones**. El historial vive en el panel de historial y en la ventana de notificaciones, mientras que el menú de la bandeja se limita a la ventana de la app, los feeds, la configuración, la ayuda, la lista de la suite y salir.

---

## Detección de pantalla completa

### Supresión automática
Cuando se detectan aplicaciones a pantalla completa:
- Se suprimen las notificaciones
- No hay ventanas emergentes durante juegos o presentaciones
- Los artículos se ponen en cola para entregarse después

### Método de detección
CyberFeeds detecta ventanas a pantalla completa:
- Juegos en modo pantalla completa
- Reproductores de vídeo
- Software de presentaciones
- Cualquier aplicación a pantalla completa

### Opciones de comportamiento
| Opción | Descripción |
|---|---|
| **Suprimir todo** | Sin notificaciones durante la pantalla completa |
| **Suprimir sonido** | Solo visual, sin audio |
| **Mostrar en silencio** | Sin sonido ni animación |

---

## Configuración de sonido

### Sonidos integrados
El sonido de notificación predeterminado se reproduce cuando:
- Llegan artículos nuevos
- (Si el sonido está activado en los ajustes)

### Sonidos personalizados
Sustitúyelo por tu propio archivo:
1. Ve a Configuración → Notificaciones
2. Activa **Sonido**
3. Selecciona el archivo de sonido personalizado
4. Formatos admitidos: MP3, WAV, OGG

---

## Posición de las notificaciones

### Posiciones disponibles
| Posición | Descripción |
|---|---|
| **Abajo a la izquierda** | Valor por defecto |
| **Arriba a la izquierda** | Esquina superior izquierda |
| **Arriba al centro** | Centrada en el borde superior |
| **Arriba a la derecha** | Esquina superior derecha |
| **Abajo al centro** | Centrada sobre la barra de tareas |
| **Abajo a la derecha** | Sobre la barra de tareas |

### Varios monitores
- Selecciona el monitor de destino de las notificaciones
- Las notificaciones aparecen en el monitor configurado
- Es independiente de la posición de la ventana principal
