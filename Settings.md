**English** · [Español](Settings-es)

# Settings

CyberFeeds provides extensive configuration options organized into dedicated categories in the Settings panel.

---

## Settings Categories

### General
| Setting | Description |
|---|---|
| **Language** | Interface language: English or Spanish |
| **Personalization** | Configure display name, leave blank for greeting-only mode, or use default user title |
| **Welcome wizard preview** | Reopen the first-run welcome wizard; applies language and theme live, adds no feeds |
| **Welcoming greetings** | Toggle dynamic status ticker in the titlebar and welcome screen |
| **Polling interval** | Frequency for checking new articles across feeds (default: 15 minutes) |
| **Startup fetch delay** | Delay before first fetch when launching (immediately, 5s, 10s, 15s) |
| **Poll only when unfocused** | Pauses background fetches while reading to preserve list position |
| **Instant search** | Search articles while typing or require pressing Enter |
| **Floating selection toolbar** | Show Search, Copy, and Translate flyout when selecting article text |
| **Play YouTube in-app** | Toggle embedded YouTube player or open directly in default browser |
| **External browser** | Auto-detect installed browsers (Chrome, Edge, Firefox, Brave, Opera, Vivaldi) or configure a custom executable |
| **Open articles in tabs** | Toggle opening articles in independent tabs or viewing directly in the reader pane |
| **Article tabs startup** | Restore previous session tabs or start clean (disabled when tab mode is off) |
| **Auto-start with Windows** | Launch at sign-in |
| **Start minimized** | Start in system tray (requires Auto-start) |
| **Minimize to tray** | Minimize window to tray on close |
| **Close button prompt** | Choose between minimizing to tray, quitting, or asking each time |

---

### Appearance
| Setting | Description |
|---|---|
| **Theme** | CyberFeeds (dark), Grayscale (monochrome), Light (Claro) |
| **Layout** | 3-panel, 2-panel, 1-panel, horizontal-split |
| **Show thumbnails** | Toggle article featured images in the article list |
| **Interface scale** | Overall application zoom factor (accessible in Settings and Welcome screen) |
| **Sidebar font size** | Independent sidebar font size control |
| **List font size** | Independent article list font size control |
| **Reader text size** | Independent reader text size control |
| **Suite recommendations** | Show or hide the More from CyberGems strip in About and the tray menu |

---

### Filters & Rules
| Setting | Description |
|---|---|
| **Priority Topics (Highlights)** | Configure keywords to highlight priority articles with a star badge |
| **Muted Topics (Rules)** | Automatically hide or mark as read articles matching specific keywords |

---

### Notifications
| Setting | Description |
|---|---|
| **Enable notifications** | Master notification toggle |
| **Position** | Screen corner for notification cards |
| **Display / Monitor** | Choose active display or designated monitor |
| **Duration** | Visibility timer for notification cards |
| **Display mode** | Automatic, Detailed, or Compact |
| **Alert sound** | Default sound or custom audio file |
| **History limit** | Notification history capacity (or Unlimited) |

---

### Keyboard
| Setting | Description |
|---|---|
| **Global / App Hotkeys** | Configure application shortcuts and global hotkeys |

---

### Backup & Data
| Setting | Description |
|---|---|
| **OPML Import/Export** | Import or export feeds with folder structures preserved |
| **Scheduled Automatic Backups** | Automated periodic backups with rotation management |
| **Global Backup & Restore** | Export or import complete configuration (feeds, folders, starred articles, settings) |
| **Maintenance** | Database optimization and automatic cleanup of read articles |
| **Storage & Diagnostics** | Open local data folder and view library storage |
| **Danger Zone** | Reset settings to defaults or delete all feeds |

---

## Themes

### Available Themes
| Theme | Description |
|---|---|
| **CyberFeeds** | Default high-contrast dark theme |
| **Grayscale** | Distraction-free monochrome dark theme |
| **Light** | Crisp, warm daylight theme (Claro) |

### Theme Application
- Themes apply immediately across all panels and dialogs
- Custom CSS variables per theme
- Reader and notification cards follow the selected app theme

---

## Data Management

### Backup
Create a full backup of your data:
1. Go to Settings → Backup & Data → **Backup**
2. Choose save location
3. Backup includes: feeds, articles, settings

### Restore
Restore from a backup:
1. Go to Settings → Backup & Data → **Restore**
2. Select backup file
3. App restarts with restored data

### OPML Import/Export
| Action | Description |
|---|---|
| **Import OPML** | Add feeds from another reader |
| **Export OPML** | Export feeds for backup/transfer |

### Cleanup & Storage Maintenance
| Setting | Description |
|---|---|
| **Cleanup read articles** | Auto-delete read articles older than a selected threshold (e.g. 7, 14, 30, 90 days) |
| **Selective cleanup scope** | Target read articles, orphaned image thumbnails, and SQLite database compaction (VACUUM) individually or combined |
| **Reactive progress & feedback** | Real-time banner displaying operation progress, reclaimed storage bytes, and status |
| **Auto-cleanup on startup** | Automatically run configured cleanup routines on launch |

---

## Custom Browser

Configure a custom browser for opening articles:
1. Go to Settings → General
2. Set **Custom browser path** or select from detected browsers
3. Articles open in your preferred browser

---

## Window State & Multi-Monitor Support

CyberFeeds remembers window state across sessions and multi-monitor setups:
- Window position, dimensions, and maximized status
- Active monitor: display bounds are preserved when minimizing to the system tray
- Restoring from tray, notifications, or a second-instance launch accurately restores and maximizes the window on its saved target display
- Panel sizes and splitter positions
- Sidebar collapsed state
- Last selected feed and article

State is saved automatically and restored on launch.
