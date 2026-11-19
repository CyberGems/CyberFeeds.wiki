**English** · [Español](Backup-es)

# Backup

CyberFeeds keeps your library on your own computer. Two kinds of copies protect it: scheduled automatic backups with rotation, and the global backup and restore tools in **Settings → Backup & Data**.

## Manual backup and restore

### Backup

1. Go to Settings → Backup & Data → **Global Backup & Restore**
2. Press **Export Backup** and choose the save location
3. The backup includes feeds, folders, settings and your favorited (starred) articles; regular read and unread articles are not included

### Restore

1. Go to Settings → Backup & Data → **Global Backup & Restore**
2. Press **Import Backup**, select the file and confirm the overwrite
3. Feeds, folders and settings are replaced, the regular article list is cleared, favorites are kept and the app reloads

## Automatic backups

**Scheduled Automatic Backups** create periodic copies in the background and manage their rotation, so a mistake or a bad sync is never final. They are configured in the same **Backup & Data** section and are on by default.

| Setting | Options / Default |
|---|---|
| **Enable automatic backups** | On by default |
| **Backup frequency** | On application startup, daily (default), weekly or monthly |
| **Max backups to keep** | How many automatic copies to keep; 3 by default, and the oldest files are rotated out when a new one is written |
| **Backup folder** | The default folder inside the app data directory, or any folder you pick; **Reset to Default** returns to it |
| **Back Up Now** | Creates a copy immediately |
| **Available Automatic Backups** | Each file with its timestamp, size and **Restore** / **Delete** actions |

Automatic copies are named `cyberfeeds_backup_YYYY-MM-DD_HH-mm-ss.json`.

## OPML import and export

OPML covers the subscription list rather than the article library, so it is the exchange format with other readers.

### Import OPML

1. Go to Settings → Backup & Data → **Import OPML**
2. Select the `.opml` file
3. Folder structure is preserved and duplicate feeds are detected

### Export OPML

1. Go to Settings → Backup & Data → **Export OPML**
2. Choose the save location
3. All feeds and folders are exported

The format is standard OPML 2.0: compatible with all major RSS readers, preserving the folder structure, feed URLs and titles.

## Related

- [Settings](Settings) — every tab, including maintenance and the danger zone
- [Feed Management](Feed-Management) — subscriptions, folders and feed actions
- [Installation & Setup](Installation-and-Setup) — where the library lives
