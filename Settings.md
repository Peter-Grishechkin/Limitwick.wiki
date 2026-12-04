Open **Settings…** from the menu bar icon's context menu or press ⌘, while the menu is open.

## Sections

| Section | Setting | Default | Notes |
| --- | --- | --- | --- |
| **AI services** | **Show limits** | Codex | **Codex**, **Claude** or **Both**. |
| | **Install Claude Code…** / **Sign in to Claude…** | | Shown only when Claude is tracked and needs it. Opens Terminal. |
| | **Settings for** | | Shown with **Both**. Picks the service that the sections below apply to. |
| **Appearance** | **Theme** | Industrial | Industrial, Dot Matrix, Paper, Terminal. Per service. |
| | **Mode** | Auto | Auto, Light, Dark. Per service. |
| | **Show … activity in menu bar** | On, once hooks are installed | Installs the [hooks](Activity-Indicator-and-Hooks) if missing. Per service. |
| **Sessions and Office windows** | **Position** | Above all windows | Or **On the desktop**. Applies to both windows. |
| | **Sessions shown** | 16 | 4, 8 or 16 tiles; the [Office](Office-Window) shows as many employees. |
| **Low quota** | **Warn below** | 20% | 1–99%. Below it bars and cards turn red, even with notifications off. Per service. |
| **Notifications** | **Low remaining quota** | Off | Per service. |
| | **Confirmed quota reset** | Off | Per service. |
| | **Notification Settings…** | | Opens the macOS notification settings for Limitwick. |

With **Both**, every setting marked "per service" is kept separately for Codex and Claude.

When another copy of Limitwick (or the old CodexBar) is on this Mac, Settings adds an **Other copies** section with **Show in Finder**. Extra copies can supply old widgets; see [Themes, PiP and widgets](Themes-PiP-and-Widgets#old-or-duplicate-widgets-in-the-gallery).

## Preference keys

Settings are stored in the `local.limitwick.app` defaults domain (`local.limitwick.development` for the development build). You can read or set them from Terminal while the app is quit, for example when an agent sets up a new Mac:

```sh
defaults write local.limitwick.app providers -string both
```

| Key | Values |
| --- | --- |
| `providers` | `codex`, `claude`, `both` |
| `panelTheme.codex`, `panelTheme.claude` | `industrial`, `dots`, `paper`, `terminal` |
| `appearanceMode.codex`, `appearanceMode.claude` | `auto`, `light`, `dark` |
| `activityEnabled.codex`, `activityEnabled.claude` | `true`, `false` |
| `noticeThreshold.codex`, `noticeThreshold.claude` | integer 1–99 |
| `noticeLow.codex`, `noticeLow.claude` | `true`, `false` |
| `noticeReset.codex`, `noticeReset.claude` | `true`, `false` |
| `sessionsOnDesktop` | `true` for **On the desktop** |
| `sessionsLimit` | `4`, `8`, `16` |

These keys are internal and can change between versions. `providers` is the one the README's agent setup uses. Turn notifications on in the Settings window: that is where Limitwick asks macOS for permission to send them.
