**English** · [Español](System-Tray-es)

# System Tray

CyberFeeds lives in the notification area and keeps polling while the main window is hidden. The tray icon opens a custom popup menu with the app theme and language, so the most common feed actions are one right-click away.

---

## Tray Icon

| State | Appearance |
|---|---|
| **Idle** | Static CyberFeeds icon. |
| **Refreshing** | Animated pulse across four frames while a feed refresh or a batch operation runs. |

The tooltip shows `CyberFeeds · <show/hide hotkey>` when a global shortcut is configured, and `CyberFeeds · Refreshing feeds...` while a refresh is running. Windows caps tray tooltips at 63 characters, so long text is trimmed.

Icon animation pauses while the menu is open or the cursor is over the icon, and resumes when the refresh continues.

---

## Main Card

| Item | Action |
|---|---|
| **Header** | Logo, name and version. Clicking it opens **About CyberFeeds**. |
| **Status row** | `Visible`, `Minimized` or `Hidden`, with a coloured dot. |
| **Show / Hide CyberFeeds** | Shows or hides the main window. The show/hide hotkey is shown next to it. |
| **Refresh feeds** | Polls every feed immediately. The icon spins while the request is in progress, and the fetch hotkey is shown next to the label. |
| **Pause feeds / Resume feeds** | Turns automatic polling off or back on without opening Settings. |
| **Settings...** | Opens CyberFeeds settings, with the settings hotkey shown next to it. |
| **Help** | Opens the help flyout. |
| **More from CyberGems** | Opens the suite flyout. Hidden when the suite strip is turned off in Settings. |
| **Exit CyberFeeds** | Quits the app, polling included. |

---

## Help

| Item | Action |
|---|---|
| **Online documentation** | Opens the CyberFeeds wiki. |
| **Frequently asked questions** | Opens the wiki FAQ. |
| **Changelog** | Opens the release list. |
| **Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **Report an issue** | Opens the GitHub issues page. |
| **Check for updates...** | Looks for a new release on demand. |
| **About CyberFeeds...** | Opens the About dialog. |

---

## More from CyberGems

A brand header, one row per suite app with its icon and short description, and a **More details online...** entry that opens the apps page on cybergems.org.

---

## Related Settings

- **Minimize to tray** and **Close button prompt**: choose whether closing hides the window, quits, or asks each time. See [Settings](Settings).
- **Start minimized** keeps sign-in launches in the tray.
- **Multi-monitor memory**: the window returns to the display it was using when it was hidden to the tray.

---

## Notes

- The menu is dismissed by clicking outside it or pressing `Esc`; arrow keys move between items.
- Pausing feeds from the tray is temporary state for automatic polling; the configured interval is kept and applies again on resume.
