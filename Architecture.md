Limitwick is a single AppKit app with SwiftUI views and a WidgetKit extension. It is built with plain `swiftc` calls from `build.sh`; there is no Xcode project and no Swift package.

## Data flow

```mermaid
flowchart LR
    subgraph Sources
        codex["codex app-server<br>(JSON-RPC over stdio)"]
        claude["claude -p /usage<br>(JSON; screen as fallback)"]
        hooks["Hook scripts<br>(Python)"]
        history["Session files<br>of Claude and Codex"]
    end
    subgraph App["Limitwick.app"]
        refresh["RefreshCoordinator"]
        activity["ActivityMonitor<br>ClaudeActivityMonitor"]
        store["SessionStore"]
        ui["Menu bar, panel, PiP,<br>Sessions window"]
    end
    snapshots[("Widget/*.json")]
    widget["LimitwickWidget.appex"]
    codex --> refresh
    claude --> refresh
    hooks -- "event files" --> activity
    activity --> store
    history --> store
    refresh --> ui
    refresh --> snapshots --> widget
    activity --> ui
    store --> ui
```

- **Limits.** `RefreshCoordinator` runs one refresh at a time on a timer (3 minutes, doubling to at most 24 after failures; `RefreshSchedule` in `P1Support.swift`). `QuotaClient` starts `codex app-server`, sends `initialize` and `account/rateLimits/read`, and `QuotaListener` keeps a connection open for `account/rateLimits/updated` while Codex is selected or has a widget (`updateListener()` in `Limitwick.swift`). `ClaudeClient` runs `claude -p /usage --output-format stream-json` and reads `usage_report.rate_limits.limits` with `ClaudeUsageJSON`. When that gives no fresh limits (an older Claude Code, an error, or saved data), it starts `claude` in a pseudo-terminal of 160 columns × 200 rows, types `/usage` and parses the screen with `ClaudeScreen` and `ClaudeUsageParser`; only the screen tells whether Claude Code is showing last-known usage.
- **Activity.** Hook scripts write each event as a small JSON file into `~/Library/Caches/Limitwick/Activity/listener-<pid>/` (Codex) or `ClaudeActivity/listener-<pid>/` (Claude), one folder per running Limitwick instance, using a temporary file and an atomic rename. The monitors poll their folder every 0.5 s, read and delete the files, and update the menu bar indicator. Every accepted event also goes to `SessionStore`.
- **Sessions.** `SessionStore` turns events into tiles, saves them to `sessions.json`, and merges history from `SessionHistory` (Claude app session files, Claude Code transcripts, Codex session files). `SessionLook` computes what a tile shows at a given moment; `SessionGrid.swift` only draws it.
- **Widgets.** After each refresh the app writes `WidgetSnapshot` files per service. The widget extension reads them through a read-only sandbox exception and draws the same `QuotaCardView` as the panel.

## Source map

| File | Responsibility |
| --- | --- |
| `Sources/Limitwick.swift` | `AppDelegate`: status item, popover, Sparkle updater, launch and wake handling |
| `Sources/MenuInterface.swift` | Context menu, Picture-in-Picture window, Sessions window and tile clicks |
| `Sources/PanelInterface.swift` | The panel; hosts the SwiftUI card in `NSHostingView` |
| `Sources/SettingsInterface.swift` | Settings window, hook install/remove, removal of 1.x copies |
| `Sources/InterfaceViews.swift` | AppKit views: menu bar bars, provider marks, menu items, update badge |
| `Sources/ThemeInterface.swift` | Applies the theme to menus and windows |
| `Sources/QuotaCard.swift` | The shared card: model, four themes, Canvas drawing for Dot Matrix and Terminal |
| `Sources/Themes.swift` | Theme palettes (light and dark tokens), appearance modes |
| `Sources/QuotaClient.swift` | `CLILocator`, Codex app-server client and listener, quota parsing |
| `Sources/ClaudeClient.swift` | Claude Code `/usage` client and screen parser |
| `Sources/RefreshCoordinator.swift` | Refresh timing and cancellation |
| `Sources/P1Support.swift` | Reset texts, refresh back-off, notice tracking |
| `Sources/NoticeService.swift` | Low-quota and reset notifications |
| `Sources/AppSettings.swift` | Preferences and import of legacy settings |
| `Sources/Activity.swift` | Activity monitors and the menu bar animation (`ActivityDots`) |
| `Sources/MotionClock.swift` | The one clock behind everything that moves; no timer while nothing does |
| `Sources/Sessions.swift` | Session model, store, history reader, outfits, `SessionLook` |
| `Sources/Mascot.swift` | The mascots: a pose drawn as a small pixel picture, hats, glasses, props |
| `Sources/MascotMotion.swift` | Their animations: poses with the time each one holds |
| `Sources/SessionGrid.swift` | Sessions window: grid, tiles, a Core Animation layer per mascot |
| `Sources/Office.swift` | Office window model: floor plan, walkways, places by state, desks, meetings, reports, walks |
| `Sources/OfficePeople.swift` | The employees, helpers and the boss: drawing and animations |
| `Sources/OfficeRoom.swift` | Office rooms and furniture in four tones, one palette (`OfficePalette`) for all of them |
| `Sources/OfficeView.swift` | Office signs, clock and reports; one frame as a list of images |
| `Sources/OfficeWindowView.swift` | Office window: the frame as Core Animation layers, clicks, hover tag, menu, VoiceOver |
| `Widget/LimitwickWidget.swift` | Widget bundle: 16 variants (theme × appearance × service) |
| `Widget/SharedSnapshot.swift` | Snapshot model and file locations, shared by app and widget |
| `Resources/useAnimations/` | Hook and setup scripts; installed hooks are found by this folder name |
| `scripts/` | Icon rendering, README images, appcast and release notes helpers |

## Design rules

- **One card.** The panel, the PiP window and the widget render the same `QuotaCardView`. Do not add a separate implementation for one of them.
- **Red means low quota.** No theme uses red for anything else.
- **Previous data over empty states.** A failed refresh keeps and dims the last values instead of clearing them.
- **Hooks send metadata only.** Tool names are mapped to a fixed list of kinds inside the hook script; prompts, commands and tool input never leave it.
- **Other apps' files are read-only and partial.** History readers open only recent files and read only the fields they need.

## Dependencies

| Dependency | Version | Use | License |
| --- | --- | --- | --- |
| [Sparkle](https://sparkle-project.org) | 2.10.1 | App updates | MIT |
| [VT323](https://fonts.google.com/specimen/VT323) | — | Terminal theme font | SIL OFL 1.1 |

Sparkle is downloaded by `build.sh` and checked against a fixed SHA-256 hash; it is not stored in the repository.

## Identifiers

| | Release | Development |
| --- | --- | --- |
| App bundle ID | `local.limitwick.app` | `local.limitwick.development` |
| Widget bundle ID | `local.limitwick.app.widget` | `local.limitwick.development.widget` |
| App group (read only for migration) | `group.local.limitwick.shared` | `group.local.limitwick.development.shared` |
| Sparkle key (Keychain account) | `limitwick-updates` | — |

Version 2.0 moved all identifiers from the old CodexBar names. On launch, `AppSettings.importLegacy` copies settings from the old domain once, and `removeLegacyCopies` quits, unregisters and trashes 1.x copies after switching their hooks.
