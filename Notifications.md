**English** · [Español](Notifications-es)

# Notifications

CyberFeeds features a custom notification window that alerts you to new articles with batching, keyword filtering, snooze, and notification history.

---

## Notification Overview

When new articles are published:
- A custom notification window appears
- All new articles discovered during a polling scan cycle are grouped into a single unified batch
- Articles are prioritized by publication date so the newest content appears at the top
- Scrolling with the mouse wheel automatically pauses the auto-hide timer to protect your reading place
- Click to open the article
- Configure which feeds and keywords trigger alerts

---

## Notification Window

### Appearance
The custom notification window is:
- Transparent and frameless
- Follows the selected dark, grayscale, or light app theme
- Restores its transparent surface after the PC wakes from sleep
- Positioned on any screen corner
- Multi-monitor aware
- Non-intrusive (doesn't steal focus)

### Notification Content
Each notification shows:
- Feed name and icon
- Article title
- Receipt time (when the notification was received)
- Thumbnail (if available)
- Multi-line notification description
- Action buttons

### Action Buttons
| Button | Action |
|---|---|
| **Open** | Open article in viewer |
| **Browser** | Open in external browser |
| **Dismiss** | Close notification |
| **Dismiss all** | Close all notifications |

---

## Notification Settings

### General
| Setting | Description |
|---|---|
| **Enable notifications** | Master toggle |
| **Position** | Screen corner for notifications |
| **Monitor** | Target monitor |
| **Duration** | How long notifications stay visible |
| **Max stack** | Maximum simultaneous notifications |
| **Display mode** | Automatic, detailed, or compact cards |
| **Sound** | Play sound with notifications |
| **Custom sound** | Custom notification sound file |
| **Margins X/Y** | Offset from screen edge |
| **Max width/height** | Notification size limits |

### Behavior
| Setting | Description |
|---|---|
| **Disable on fullscreen** | Suppress during games/videos |
| **Open behavior** | Open in browser or app |
| **Show thumbnails** | Include article thumbnail |
| **Preload images** | Load thumbnails in notification |
| **Close on view in app** | Dismiss all cards when opening an article in CyberFeeds |
| **History limit** | Maximum stored history items, or Unlimited |

---

## Feed Filters

### Muted Feeds
Mute feeds to suppress their notifications:
1. Go to Settings → Notifications
2. Select feeds to mute
3. Muted feeds will not trigger notifications
4. Articles still download normally

Settings displays a dedicated header badge showing the exact number of currently muted feeds without shifting surrounding controls.

### Per-Feed Control
Right-click a feed → **Notification settings**:
- Mute/unmute the feed
- Set custom keywords for the feed

---

## Keyword Filters

### How Keywords Work
Only notify when articles match keywords:
- Add keywords to watch list
- Notifications trigger only for matching articles
- Case-insensitive matching

### Configuration
1. Go to Settings → Notifications → **Keyword Filters**
2. Add keywords (one per line)
3. Optionally specify feeds to monitor

### Examples
```
bitcoin          → Notify for any article mentioning "bitcoin"
AI, machine learning  → Notify for "AI" or "machine learning"
```

---

## Snooze

### Snooze All Notifications
The notification card has a single **Snooze** button: one click pauses every popup for the length configured in Settings.
- The button carries the configured length, for example **Snooze 30m**, and its tooltip reads *Pause notifications for 30m*
- There is no duration menu on the card: the length is chosen once in Settings and reused by every snooze

### Snooze Duration
**Settings → Notifications → Snooze duration** is a single dropdown that sets the length used by the button: 15m, 30m, 1h, 2h, 4h, 8h or 24h. The default is 30m.

| Option | Description |
|---|---|
| **15m / 30m** | Brief pause |
| **1h / 2h** | Meeting or focused work |
| **4h / 8h** | Half a day or a full shift |
| **24h** | A whole day |

### Snooze Status
- Snooze suppresses popups and sound while new entries keep landing in the history and deduplication
- Pressing the button again starts a fresh pause from that moment
- The pause is not shown in the tray menu: it lives in the notification window and in Settings → Notifications, and it ends by itself when the time is up

---

## Notification History

### History Panel
View past notifications:
- Access via the Notification History panel or the Inbox panel
- Shows recent notification entries with feed icons and thumbnails when available
- Search retained history by article title, feed name, or content; press **Ctrl+F** while the panel is open to focus the search field
- **Progressive batch rendering**: Uses `IntersectionObserver` to render items incrementally in batches (50 to 80 cards). This prevents DOM explosion and UI freezing even with 1,000+ stored notifications.
- **Adaptive badges**: The top-bar notification badge automatically adopts your active theme accent color. If stored notifications reach the configured history limit, the badge switches to a red limit warning indicator.
- **Batched event throttling**: Real-time incoming notifications during background feed fetching are throttled with 500ms batching to ensure zero UI lag.
- Clear history option to remove all stored entries

### History Settings
| Setting | Description |
|---|---|
| **Max items** | Maximum notifications to store, default 1000 |
| **Unlimited** | Set the limit to Unlimited to keep all history items |

### Tray History
The tray menu has no notification submenu: there is no **Recent notifications** entry and no **View all notifications** action. The history lives in the history panel and the notification window, while the tray menu is limited to the app window, feeds, settings, help, the suite list and exit.

---

## Fullscreen Detection

### Automatic Suppression
When fullscreen applications are detected:
- Notifications are suppressed
- No popups during gaming or presentations
- Articles queue for later delivery

### Detection Method
CyberFeeds detects fullscreen windows:
- Games in fullscreen mode
- Video players
- Presentation software
- Any application in fullscreen

### Behavior Options
| Option | Description |
|---|---|
| **Suppress all** | No notifications during fullscreen |
| **Suppress sound** | Visual only, no audio |
| **Show silently** | No sound, no animation |

---

## Sound Configuration

### Built-in Sounds
Default notification sound plays when:
- New articles arrive
- (If sound is enabled in settings)

### Custom Sounds
Replace with your own sound file:
1. Go to Settings → Notifications
2. Enable **Sound**
3. Select custom sound file
4. Supported formats: MP3, WAV, OGG

---

## Notification Position

### Available Positions
| Position | Description |
|---|---|
| **Bottom-left** | Default |
| **Top-left** | Top-left corner |
| **Top-center** | Centered along the top edge |
| **Top-right** | Top-right corner |
| **Bottom-center** | Centered above the taskbar |
| **Bottom-right** | Above the taskbar |

### Multi-Monitor
- Select target monitor for notifications
- Notifications appear on the configured monitor
- Independent of main window position
