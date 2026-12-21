[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía explica cómo instalar CyberFeeds, compilarlo desde el código fuente y mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 4 GB |
| **Espacio en disco** | ~150 MB |
| **Entorno de ejecución** | Ninguno (Electron incluye todas las dependencias) |
| **Privilegios** | Usuario estándar |
---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga el instalador más reciente desde [Versiones](https://github.com/CyberGems/CyberFeeds/releases/latest)
2. Ejecuta el instalador `.exe`
3. Sigue el asistente de instalación
4. Abre CyberFeeds

### Qué hace el instalador
- Instala la aplicación
- Crea accesos directos en el menú Inicio
- Crea un acceso directo en el escritorio (opcional)

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutes el instalador de CyberFeeds; es normal hasta que Windows le dé reputación suficiente al archivo.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

La primera vez que CyberFeeds arranca con la biblioteca vacía, un breve asistente de bienvenida te guía por:

1. **Idioma**: elige entre inglés, español, alemán, francés, italiano o portugués (Brasil)
2. **Tema**: Oscuro, Escala de grises o Claro, aplicado en vivo mientras eliges
3. **Primeras fuentes**: pega cualquier URL de feed, elige sugerencias (versiones de CyberFeeds, r/technology, TED, BBC News, GitHub Blog) o importa una copia OPML

El asistente se puede omitir (Esc u Omitir) y no impone nada. Solo se ejecuta en el primer arranque con la biblioteca vacía; las compilaciones de producción no ofrecen un menú para volver a abrirlo, y la vista previa es solo de desarrollo.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | 22.18 o superior |
| **npm** | La más reciente |

### Preparación

```powershell
# Clonar el repositorio
git clone https://github.com/CyberGems/CyberFeeds.git
cd CyberFeeds

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev
```

### Compilar para producción

```powershell
# Compilar para Windows
npm run build:win

# Compilar directorio sin empaquetar
npm run build:unpack
```

### Resultados de la compilación
| Salida | Ubicación |
|---|---|
| **Instalador NSIS** | `dist/` |
| **Sin empaquetar** | `dist/win-unpacked/` |

---

## Inicio automático

CyberFeeds puede abrirse automáticamente al iniciar sesión:

### Activar o desactivar
- **Configuración** → General → **Iniciar con Windows**
- O bien: Configuración de Windows → Aplicaciones → Inicio → Activa CyberFeeds

---

## Actualización automática

### Cómo funciona
1. CyberFeeds comprueba periódicamente si hay novedades en las versiones de GitHub
2. Cuando detecta una actualización, aparece un diálogo interactivo con una vista rápida del historial de cambios y los aspectos destacados de la versión
3. Puedes instalarla al momento, revisar las notas completas en el navegador u omitir esa versión

### Opciones de actualización
| Opción | Descripción |
|---|---|
| **Actualización automática** | Activa o desactiva la comprobación automática |

### Actualización manual
1. Abre el diálogo **Acerca de CyberFeeds** y elige **Buscar actualizaciones**
2. O bien: descarga el instalador más reciente desde las versiones de GitHub

---

## Ubicación de los datos

### Ubicaciones predeterminadas
| Dato | Ubicación |
|---|---|
| **Base de datos y configuración** | `%APPDATA%\CyberFeeds\CyberFeeds.db` |
| **Archivos auxiliares de la base de datos** | `%APPDATA%\CyberFeeds\CyberFeeds.db-wal` y `%APPDATA%\CyberFeeds\CyberFeeds.db-shm` mientras la app está abierta |

Un `cybersfeeds.db` anterior se migra automáticamente al arrancar, junto con sus archivos WAL y SHM.

La configuración, las suscripciones, los artículos y el historial de notificaciones se guardan en la base de datos SQLite. Las compilaciones de desarrollo usan `%APPDATA%\CyberFeeds-dev`.

Las versiones incluyen tanto el instalador NSIS asistido como un ejecutable portable (`CyberFeeds-{version}-portable.exe`).

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberFeeds → Haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio
- Entrada de inicio automático

### Qué se conserva
- La base de datos y la configuración (en `%APPDATA%\CyberFeeds`)

> ⚠️ Para eliminar todos los datos, borra manualmente `%APPDATA%\CyberFeeds` después de desinstalar.
