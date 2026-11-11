The panel, the Picture-in-Picture window and the desktop widgets all show the same card. It is drawn by one piece of code, so a theme looks the same in all three places.

## Themes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/themes-dark.png">
  <img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/themes-light.png" alt="The four themes: Industrial, Dot Matrix with a low quota in red, Paper and Terminal" width="768">
</picture>

| Theme | Look |
| --- | --- |
| **Industrial** (default) | Large percentages side by side, a scale with ticks and a flat bar under each. |
| **Dot Matrix** | Two panels with dot-matrix digits and a row of dots for each limit. |
| **Paper** | Limits stacked one under the other, serif percentages and thin lines; the card is slightly taller. |
| **Terminal** | A framed text-mode screen with block bars, set in the [VT323](https://fonts.google.com/specimen/VT323) font (SIL Open Font License). VT323 has no Cyrillic, so dates in such languages use the system monospaced font. |

Choose a theme and a **Mode** (**Light**, **Dark** or **Auto**) in **Settings → Appearance**, separately for each service. **Auto** follows the macOS appearance. The menus and windows of Limitwick follow the theme too.

In every theme, red is used only for the low-quota warning: below the **Warn below** threshold the filled part and the digits turn red.

Themes **Classic** and **Capsules** were removed in version 2.2. If one of them was selected, Limitwick switches to Industrial.

## Picture-in-Picture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/widgets-dark.png">
  <img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/widgets-light.png" alt="Two desktop widgets, Dot Matrix and Paper, next to the Picture-in-Picture window" width="880">
</picture>

**Show Picture-in-Picture** in the context menu opens a small window with the panel's cards. It has no title bar: drag it by the card. It shows on every Space and reopens in the same place the next time Limitwick starts if it was open. Errors appear under the card, as in the panel.

## Widgets

Desktop widgets need **macOS 14** or later.

1. Right-click the desktop and choose **Edit Widgets**.
2. Find **Limitwick**.
3. Pick a medium widget. There are 16 variants: 4 themes × Light or Dark × Codex or Claude. Each variant keeps its theme, appearance and service, independent of the panel.

How widget data stays fresh:

- Limitwick writes a small snapshot per service to `~/Library/Application Support/Limitwick/Widget/codex.json` and `claude.json`. The widget only reads these files.
- Limitwick checks which widgets are installed at launch, after wake, on manual refresh and every three minutes. A service with an installed widget keeps refreshing even when it is hidden from the menu bar.
- **Keep Limitwick running.** macOS decides when widgets redraw, so a widget can lag behind the panel.
- After a failed refresh the widget dims and shows the previous data, like the panel.

### Old or duplicate widgets in the gallery

Another copy of the app — a second **Limitwick.app**, a development build, or an old **CodexBar.app** — can supply its own widgets. **Settings** then shows them in an **Other copies** section. Keep one copy in Applications, move the others to the Trash, empty the Trash, log out and back in, then add the widget again.

The universal widget of version 1.x and the 24 variants of 1.13 (six themes) no longer exist; remove them and pick new ones.

### Why files instead of an app group

Earlier versions shared widget data through an app group container. macOS 27 no longer lets a widget with an ad hoc signature read that container without asking, so snapshots moved to the `Widget/` folder above, which the widget reads through a read-only sandbox exception. Limitwick reads the old container once to carry data over.
