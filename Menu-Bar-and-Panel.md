<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/menubar-dark.png">
  <img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/menubar-light.png" alt="Menu bar indicator: Codex, low quota, Codex and Claude together, and previous data" width="876">
</picture>

## The bars

Each tracked service is a pair of horizontal bars:

- **top bar:** the five-hour limit;
- **bottom bar:** the weekly limit.

The filled part is the share that is **left**. With **Show limits → Both**, Codex and Claude each get their own pair with a small logo.

| What you see | Meaning |
| --- | --- |
| A bar turns red | Less is left than the **Warn below** threshold (20% by default). Red means only this. |
| Both bars are dimmed | The last refresh failed. The bars keep the previous values until a refresh succeeds. |
| An animation to the left of the bars | The service is working or running a tool. See [Activity indicator](Activity-Indicator-and-Hooks). |
| A small red dot on the icon | An update to a new major version is available. |

## The panel

**Click** the icon to open the panel. It shows one card per tracked service, the same card as in the Picture-in-Picture window and the widgets, in the theme you chose for that service.

Each card shows:

- the percentage left in the five-hour and weekly limits;
- the time to each reset, for example `RST 3d 4h`, and under it the local reset time;
- a footer with the service and the age of the data, for example `Codex · Updated 2 min ago`.

### Reset times

The time remaining is shown as `3d 4h`, `2h 15m` or `45m`. The local reset time under it depends on how far away the reset is:

| Reset | Shown as |
| --- | --- |
| Today | Only the time, e.g. `4:30 PM` |
| Within the next six days | Weekday and time, e.g. `Mon 4:30 PM` |
| Later | Date and time, e.g. `Nov 8, 10:15 AM`; the year only if it differs from the current one |

Times follow your macOS language and 12- or 24-hour setting.

- **Reset passed** — the reset time is in the past. The next reset time appears after the next successful refresh.
- **Reset unavailable** — the service did not report a reset time, or Limitwick could not read it.

### When a refresh fails

The card dims, the footer changes to `Codex · Previous data · Updated 12 min ago`, and the error message appears under the card. The previous values stay visible so you still have a rough idea of what is left. Common errors and fixes are in [Troubleshooting](Troubleshooting-and-FAQ).

## The context menu

**Right-click** the icon for the menu:

| Item | Shortcut | What it does |
| --- | --- | --- |
| **Refresh** | ⌘R | Requests fresh limits now. |
| **Show Picture-in-Picture** / **Hide Picture-in-Picture** | | Opens or closes the [floating window](Themes-PiP-and-Widgets#picture-in-picture). |
| **Show Sessions** / **Hide Sessions** | | Opens or closes the [Sessions window](Sessions-Window). |
| **Show Office** / **Hide Office** | | Opens or closes the [Office window](Office-Window). |
| **Settings…** | ⌘, | Opens [Settings](Settings). |
| **About Limitwick** | | Version, links to GitHub and to the author's Telegram channel (in Russian). |
| **Check for Updates…** | | Checks for a new version now. When one is found, the menu names it. |
| **Quit** | ⌘Q | Quits the app. Widgets stop getting fresh data. |
