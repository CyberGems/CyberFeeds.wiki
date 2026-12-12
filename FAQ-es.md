[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la resolución de problemas de CyberFeeds.

---

## General

### ¿Qué es CyberFeeds?
CyberFeeds es un lector de feeds RSS/Atom gratuito y de código abierto para Windows. Permite suscribirse a fuentes, leer artículos, organizar la lectura y recibir notificaciones de artículos nuevos.

### ¿CyberFeeds es gratuito?
Sí. CyberFeeds es completamente gratuito y de código abierto bajo la licencia GPL-3.0-only. No hay funciones de pago, anuncios ni seguimiento. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberFeeds#%EF%B8%8F-donate).

### ¿Qué plataformas son compatibles?
CyberFeeds publica actualmente solo compilaciones para Windows x64. Los objetivos macOS y Linux existen en la configuración de empaquetado, pero no forman parte de CI ni de las versiones publicadas.

### ¿Funciona CyberFeeds sin conexión?
Sí. CyberFeeds guarda todos los datos en local y permite leer artículos en caché sin conexión. La descarga de fuentes, la extracción del contenido completo, la traducción y la reproducción de YouTube sí necesitan internet.

---

## Fuentes

### ¿Qué formatos de feed se admiten?
- RSS 0.9x, 1.0, 2.0
- Atom 1.0
- Feeds XML con detección automática

### ¿Puedo suscribirme a Reddit?
Sí. Escribe `r/subreddit` o `u/nombredeusuario` en el diálogo Añadir fuente. CyberFeeds usa una cadena de respaldo (RSS → API JSON) para una integración fiable con Reddit.

### ¿Puedo suscribirme a canales de YouTube?
Sí. Pega la URL de un canal, lista de reproducción o vídeo de YouTube (por ejemplo, `youtube.com/@NombreCanal`) en el diálogo Añadir fuente. CyberFeeds la resuelve al feed RSS y permite reproducir los artículos de vídeo dentro del lector; no hacen falta extensiones del navegador ni buscar IDs de canal a mano. Consulta [Canales de YouTube](YouTube-es) para más detalles.

### ¿Puedo elegir si los vídeos de YouTube se abren en CyberFeeds o en mi navegador?
Sí. En **Configuración → General → Reproducir videos de YouTube en CyberFeeds**, activa o desactiva esa opción. Si está activado, al pulsar el botón de reproducción sobre la miniatura el vídeo se reproduce dentro del visor de artículos (empezando en pausa para evitar sonidos repentinos). Si está desactivado, el vídeo se abre directamente en tu navegador web predeterminado.

### ¿Cómo importo fuentes de otro lector?
1. Exporta un archivo OPML desde tu lector anterior
2. En CyberFeeds: Configuración → Respaldo y Datos → Importar OPML
3. Se importan todas las fuentes y carpetas

### ¿Qué es el Doctor de fuentes?
El Doctor de fuentes diagnostica problemas como URL rotas, redirecciones y errores SSL. Ábrelo desde la barra lateral, el menú Más de la barra de título o Configuración → Respaldo y Datos → Almacenamiento y diagnóstico, e inicia un análisis.

### ¿Puedo organizar las fuentes en carpetas?
Sí. Crea carpetas con Añadir carpeta y arrastra las fuentes a ellas.

---

## Artículos

### ¿Cómo funciona la extracción del contenido completo?
CyberFeeds abre la URL del artículo y extrae el contenido principal en un subproceso de trabajo. Así obtiene texto limpio y legible incluso en fuentes que solo publican resúmenes. Los artículos de YouTube usan los metadatos del feed y no necesitan extracción de página completa.

### ¿Puedo buscar o traducir el texto seleccionado?
Sí. Selecciona texto en el visor de artículos (incluidos los títulos, desde el primer carácter con suavidad) para abrir la barra flotante y elige **Buscar**, **Copiar** o **Traducir**. La barra se puede desactivar en Configuración → General.

### ¿Puedo marcar artículos con estrella para más tarde?
Sí. Haz clic en la estrella del visor de artículos. Los artículos con estrella se conservan y se pueden filtrar.

### ¿Qué pasa con los artículos eliminados?
Los artículos eliminados van a la papelera y permanecen allí 30 días antes de purgarse automáticamente. Puedes restaurarlos durante ese plazo.

### ¿Cómo marco todos los artículos como leídos?
Clic derecho en una fuente → Marcar todo como leído. O usa el botón Marcar todo como leído de la barra de herramientas.

### ¿Puedo buscar artículos?
Sí. Usa el campo de búsqueda de la lista de artículos. Con la búsqueda instantánea activada, los resultados se actualizan mientras escribes; si no, pulsa Intro. La búsqueda cubre títulos, resúmenes y contenido completo.

---

## Notificaciones

### ¿Cómo funcionan las notificaciones?
Cuando llegan artículos nuevos aparece una ventana de notificaciones personalizada. Puedes hacer clic para abrir el artículo o descartar la notificación.

### ¿Por qué el historial de notificaciones es rápido incluso con miles de elementos?
CyberFeeds usa renderizado progresivo por lotes mediante `IntersectionObserver`, cargando de 50 a 80 tarjetas mientras te desplazas en lugar de montar miles de elementos del DOM y tooltips activos a la vez. Además, los eventos de notificaciones entrantes en tiempo real se agrupan en lotes de 500 ms, evitando congelones y picos de CPU o memoria.

### ¿Puedo silenciar fuentes concretas?
Sí. Ve a Configuración → Notificaciones → Filtros por fuente para silenciar fuentes concretas. El número de fuentes silenciadas se muestra en una insignia específica de la cabecera de la sección.

### ¿Qué son los filtros por palabra clave?
Los filtros por palabra clave solo te avisan de los artículos que contienen determinadas palabras. Añádelas en Configuración → Notificaciones.

### ¿Qué es posponer?
Posponer suprime temporalmente todas las notificaciones durante un tiempo determinado. Es útil para reuniones o trabajo concentrado.

### ¿Pueden aparecer notificaciones con aplicaciones a pantalla completa?
Por defecto se suprimen durante las aplicaciones a pantalla completa (juegos, vídeos, presentaciones). Puedes configurarlo en los ajustes.

---

## Personalización

### ¿Qué temas hay disponibles?
- CyberFeeds (tema oscuro de alto contraste por defecto)
- Escala de grises (tema oscuro monocromo sin distracciones)
- Claro (tema diurno cálido y nítido)

### ¿Puedo cambiar el diseño?
Sí. Elige entre diseños de 3 paneles, 2 paneles, 1 panel o división horizontal en Configuración.

### ¿Recuerda CyberFeeds en qué monitor estaba abierto con varios monitores?
Sí. CyberFeeds recuerda las coordenadas de la ventana y el estado del monitor al minimizar a la bandeja del sistema. Al restaurar desde la bandeja, las notificaciones o una segunda instancia, coloca la ventana en el monitor guardado antes de maximizarla.

### ¿Puedo usar un navegador personalizado?
Sí. Establece una ruta de navegador personalizada en Configuración → General para abrir los artículos en tu navegador preferido.

### ¿Qué preferencias de lectura puedo ajustar?
- Tamaño de letra
- Interlineado
- Ancho máximo del contenido
- Vista de lectura adaptada al tema (sigue el tema de la aplicación)
- Reproducir vídeos de YouTube en la app (incrustado frente al navegador predeterminado)

---

## Privacidad

### ¿Mis datos se guardan en la nube?
No. Todos los datos se guardan en local, en una base de datos SQLite. No hay cuentas ni telemetría.

Algunas funciones se conectan a servicios externos cuando las usas:
- La descarga de fuentes y la extracción del contenido completo contactan con los sitios a los que estás suscrito
- Traducir envía el texto seleccionado a Google Translate, con MyMemory como respaldo
- Buscar abre el texto seleccionado como búsqueda de Google en tu navegador
- La reproducción de YouTube en la app carga el vídeo desde YouTube
- La comprobación de actualizaciones contacta con GitHub

### ¿Qué datos se guardan en local?
- Suscripciones a fuentes
- Artículos y estado de lectura
- Ajustes y preferencias
- Historial de notificaciones

### Política de privacidad

La declaración completa de la app, con la lista de conexiones automáticas y cómo desactivarlas, está en [PRIVACY.es.md](https://github.com/CyberGems/CyberFeeds/blob/main/PRIVACY.es.md). La declaración general de la suite está en [cybergems.org/es/privacy](https://cybergems.org/es/privacy).

---

## Resolución de problemas

### Windows muestra un aviso de SmartScreen al instalar
Es normal en las versiones nuevas hasta que Windows les dé reputación suficiente; consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen): haz clic en **Más información** y después en **Ejecutar de todos modos**.

### Las fuentes no se actualizan
- Comprueba tu conexión a internet
- Verifica el intervalo de sondeo en Configuración
- Prueba el botón Actualizar de la barra lateral o superior
- Abre el Doctor de fuentes desde la barra lateral, el menú Más de la barra de título o Configuración → Respaldo y Datos → Almacenamiento y diagnóstico

### Los feeds de YouTube fallan con HTTP 404
Los servidores de Google para los feeds RSS de YouTube (`https://www.youtube.com/feeds/videos.xml`) tienen una ventana de mantenimiento diaria recurrente, normalmente entre las **05:00 y las 08:00 UTC**.

- Durante esa ventana, YouTube devuelve HTTP 404 (No encontrado) para todos los feeds de canal de toda la plataforma.
- Si te encuentras con este error, inténtalo fuera de esa franja.
- CyberFeeds volverá a sincronizar automáticamente cuando el servicio de YouTube esté disponible.

### No aparecen las notificaciones
- Comprueba si las notificaciones están activadas en Configuración
- Verifica que la fuente no esté silenciada
- Comprueba si la posposición está activa
- Asegúrate de que los ajustes de monitor son correctos

### Los artículos no extraen el contenido completo
- Activa la obtención automática del contenido completo en Configuración
- Algunos sitios bloquean la extracción de contenido
- Prueba el respaldo del modo lectura

### La aplicación va lenta con muchas fuentes
- Aumenta el intervalo de sondeo
- Activa la limpieza de artículos antiguos
- Reduce el número de favoritos o de fuentes

### Los atajos no funcionan
- Comprueba si hay conflictos con otras aplicaciones
- Verifica los atajos en Configuración → Teclado
- Los cambios se aplican al instante. Si un atajo no responde, comprueba conflictos con otras aplicaciones.

---

## Colaborar

### ¿Cómo informo de un error?
Abre una incidencia en [GitHub Issues](https://github.com/CyberGems/CyberFeeds/issues) con:
- Versión de CyberFeeds
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado frente al obtenido

### ¿Cómo aporto código?
1. Haz un fork del repositorio
2. Crea una rama para tu función
3. Envía una solicitud de cambios
4. Describe tus cambios en la descripción de la solicitud

### ¿Cómo ayudo con las traducciones?
Los textos están en `src/shared/locales/<language>.json` (el inglés es la referencia); `src/shared/translations.ts` solo asocia códigos de idioma con esos catálogos. Envía un pull request por catálogo.

### ¿Cómo puedo donar?
Consulta la [sección Donar](https://github.com/CyberGems/CyberFeeds#%EF%B8%8F-donate) del README principal.

