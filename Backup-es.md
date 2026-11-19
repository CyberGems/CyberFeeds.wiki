[English](Backup) · **Español**

# Copias de seguridad

CyberFeeds guarda tu biblioteca en tu propio equipo. Dos tipos de copia la protegen: las copias automáticas programadas con rotación y las herramientas globales de copia y restauración en **Configuración → Copias y datos**.

## Copia y restauración manual

### Copia de seguridad

1. Ve a Configuración → Copias y datos → **Copia de seguridad y restauración global**
2. Pulsa **Exportar copia** y elige dónde guardarla
3. La copia incluye fuentes, carpetas, configuración y tus artículos favoritos (marcados); los artículos normales, leídos o no, no se incluyen

### Restaurar

1. Ve a Configuración → Copias y datos → **Copia de seguridad y restauración global**
2. Pulsa **Importar copia**, selecciona el archivo y confirma que se sobrescribirá
3. Se reemplazan fuentes, carpetas y configuración, se vacía la lista de artículos normales, se conservan los favoritos y la aplicación se recarga

## Copias automáticas

Las **copias automáticas programadas** crean copias periódicas en segundo plano y gestionan su rotación, así que un error o una sincronización fallida nunca es definitivo. Se configuran en la misma sección **Copias y datos** y están activadas por defecto.

| Ajuste | Opciones / Predeterminado |
|---|---|
| **Activar copias automáticas** | Activadas por defecto |
| **Frecuencia** | Al iniciar la aplicación, diaria (predeterminado), semanal o mensual |
| **Máximo de copias a conservar** | Cuántas copias automáticas conservar; 3 por defecto, y los archivos más antiguos rotan al escribir uno nuevo |
| **Carpeta de copias** | La carpeta predeterminada dentro del directorio de datos de la app, o cualquier carpeta que elijas; **Restablecer** vuelve a ella |
| **Copiar ahora** | Crea una copia inmediatamente |
| **Copias automáticas disponibles** | Cada archivo con su fecha, tamaño y acciones **Restaurar** / **Eliminar** |

Las copias automáticas se llaman `cyberfeeds_backup_YYYY-MM-DD_HH-mm-ss.json`.

## Importar y exportar OPML

OPML cubre la lista de suscripciones y no la biblioteca de artículos, por lo que es el formato de intercambio con otros lectores.

### Importar OPML

1. Ve a Configuración → Copias y datos → **Importar OPML**
2. Selecciona el archivo `.opml`
3. La estructura de carpetas se conserva y las fuentes duplicadas se detectan

### Exportar OPML

1. Ve a Configuración → Copias y datos → **Exportar OPML**
2. Elige dónde guardarlo
3. Se exportan todas las fuentes y carpetas

El formato es OPML 2.0 estándar: compatible con los principales lectores RSS, conserva la estructura de carpetas, las URL de las fuentes y sus títulos.

## Relacionado

- [Configuración](Settings-es) — todas las pestañas, incluido el mantenimiento y la zona de peligro
- [Gestión de fuentes](Feed-Management-es) — suscripciones, carpetas y acciones de las fuentes
- [Instalación y configuración](Installation-and-Setup-es) — dónde vive la biblioteca
