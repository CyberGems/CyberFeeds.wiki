**English** · [Español](Settings-es)

# Settings

CyberFeeds provides extensive configuration options organized into dedicated categories in the Settings panel.

---

## Searching Settings

Use the search box at the top of the settings sidebar to find an option by its translated label.

- Cards without matches hide while you type; press Enter or Shift+Enter to cycle through the matches in the current category.
- When the match lives in another category, a shortcut chip appears in the sidebar to jump straight there.
- With a category button focused, the ↑ and ↓ keys move between categories.

---

## Settings Categories

### General
| Setting | Description |
|---|---|
| **Language** | Interface language: English, Spanish, German, French, Italian or Portuguese (Brazil). Every language covers all keys and passes the automated checks |
| **Personalization & Welcome** | Configure **Your name**, leave it empty for greeting-only mode, or use the default user title |
| **Quick setup** | Production shows the quick setup only on first run with an empty library; the preview button is development-only |
| **Show welcoming greetings** | Toggle the dynamic status ticker in the titlebar and welcome screen |
| **Polling interval** | Frequency for checking new articles across feeds (default: 15 minutes) |
| **Startup fetch delay** | Delay before the first fetch: immediately, 5, 10, 15 (default), 30 seconds, 1, 2 or 5 minutes |
| **Poll only when unfocused** | Pauses background fetches while reading to preserve list position |
| **Instant search** | Search articles while typing or require pressing Enter |
| **Floating selection toolbar** | Show Search, Copy, and Translate flyout when selecting article text |
| **Auto-play YouTube videos in CyberFeeds** | Embed and play YouTube videos in the reader automatically; off by default |
| **External links open in** | **System default**, **Custom browser**, one of the detected browsers (Chrome, Edge, Firefox, Brave, Opera, Vivaldi) or **Other (browse…)** |
| **Open articles in tabs** | Toggle opening articles in independent tabs or viewing directly in the reader pane |
| **Article tabs startup** | Restore previous session tabs or start clean (disabled when tab mode is off) |
| **Auto-start with Windows** | Launch at sign-in |
| **Start minimized** | Start in system tray (requires Auto-start) |
| **Minimize to tray** | Minimize window to tray on close |
| **Minimize to tray on close** | Closing hides the window in the tray; on by default. **Reset close prompt** clears the remembered answer so the first-close question appears again |

---

### Appearance
| Setting | Description |
|---|---|
| **Theme** | CyberFeeds (dark), Gray (monochrome), Light |
| **Accent tint** | Accent colour for the dark and light themes; cyan by default, and Gray keeps its neutral palette |
| **Layout** | 3-panel, 2-panel, 1-panel, horizontal-split |
| **Show featured image** | Toggle article thumbnails in the article list |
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
| **Noise & Mute Rules** | Automatically hide or mark as read articles matching specific keywords |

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

Backups, restore and OPML import/export are documented in [Backup](Backup).

| Setting | Description |
|---|---|
| **Maintenance** | Database optimization and automatic cleanup of read articles |
| **Storage & Diagnostics** | Open local data folder and view library storage |
| **Danger Zone** | Reset settings to defaults or delete all feeds |

## Themes

### Available Themes
| Theme | Description |
|---|---|
| **CyberFeeds** | Default high-contrast dark theme |
| **Gray** | Distraction-free monochrome dark theme |
| **Light** | Crisp, warm daylight theme |

### Theme Application
- Themes apply immediately across all panels and dialogs
- Custom CSS variables per theme
- Reader and notification cards follow the selected app theme

### Accent Tints
- Eight accents are available: cyan (default), pink, green, orange, violet, blue, red and mint.
- The chosen tint repaints the dark and the light themes; Gray keeps its neutral palette.
- Every tint is measured at 4.5:1 or better on each surface, so text stays readable.

---

## Data Management

### Backup

Automatic backups, full backup and restore, and OPML import/export are documented in [Backup](Backup).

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
