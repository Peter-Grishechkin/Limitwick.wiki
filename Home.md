<p align="center">
  <img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/icon.png" width="96" alt="Limitwick app icon">
</p>

**Limitwick** is a small macOS menu bar app. It shows how much of your Codex and Claude Code usage is left in the five-hour and weekly limits, and what your coding agents are doing right now.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/hero-dark.png">
  <img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/hero-light.png" alt="Limitwick in the menu bar: Codex and Claude bars, the panel with both limit cards, and the Sessions window with pixel mascots" width="1040">
</picture>

The [README](https://github.com/Peter-Grishechkin/Limitwick#readme) is the short tour. This wiki goes into more detail: setup, every window, where the app keeps its files, how to remove it, and how the code is organised.

## For users

| Page | What it covers |
| --- | --- |
| [Installation](https://github.com/Peter-Grishechkin/Limitwick/wiki/Installation) | Requirements, first launch, choosing Codex or Claude, updating, moving from 1.x |
| [Menu bar and panel](https://github.com/Peter-Grishechkin/Limitwick/wiki/Menu-Bar-and-Panel) | The bars, the panel card, reset times, the context menu |
| [Sessions window](https://github.com/Peter-Grishechkin/Limitwick/wiki/Sessions-Window) | Pixel mascots for your sessions of the last 24 hours |
| [Office window](https://github.com/Peter-Grishechkin/Limitwick/wiki/Office-Window) | The same sessions as employees walking around a pixel office |
| [Activity indicator and hooks](https://github.com/Peter-Grishechkin/Limitwick/wiki/Activity-Indicator-and-Hooks) | The animation next to the bars, installing and trusting hooks |
| [Themes, PiP and widgets](https://github.com/Peter-Grishechkin/Limitwick/wiki/Themes-PiP-and-Widgets) | Four themes, the Picture-in-Picture window, 16 desktop widgets |
| [Settings](https://github.com/Peter-Grishechkin/Limitwick/wiki/Settings) | Every setting, its default, and the matching preference key |
| [Refresh, notifications and updates](https://github.com/Peter-Grishechkin/Limitwick/wiki/Refresh-Notifications-and-Updates) | How often data refreshes, when alerts come, how updates install |
| [Privacy and data](https://github.com/Peter-Grishechkin/Limitwick/wiki/Privacy-and-Data) | What the app reads, what it sends, which files it writes |
| [Uninstall](https://github.com/Peter-Grishechkin/Limitwick/wiki/Uninstall) | Removing the app, its hooks and its files |
| [Troubleshooting and FAQ](https://github.com/Peter-Grishechkin/Limitwick/wiki/Troubleshooting-and-FAQ) | Common problems and short answers |

## For developers

| Page | What it covers |
| --- | --- |
| [Building and contributing](https://github.com/Peter-Grishechkin/Limitwick/wiki/Building-and-Contributing) | Build, test, development vs. release builds, pull requests |
| [Architecture](https://github.com/Peter-Grishechkin/Limitwick/wiki/Architecture) | Source map, data flow, dependencies |
| [Releasing](https://github.com/Peter-Grishechkin/Limitwick/wiki/Releasing) | Version numbers, release archive, Sparkle appcast |
| [Release history](https://github.com/Peter-Grishechkin/Limitwick/wiki/Release-History) | What each minor version added |

## At a glance

- **Requires:** a Mac with Apple Silicon, macOS 13 or later (widgets: macOS 14), and the Codex CLI and/or Claude Code, signed in.
- **Download:** [latest release](https://github.com/Peter-Grishechkin/Limitwick/releases/latest), a ZIP named `Limitwick-<version>-macOS-Apple-Silicon.zip`.
- **No account of its own:** Limitwick uses the sign-in of your Codex CLI and Claude Code and has no server.
- **License:** [MIT](https://github.com/Peter-Grishechkin/Limitwick/blob/main/LICENSE). Limitwick is an independent project, not affiliated with Anthropic or OpenAI.
