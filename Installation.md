## Requirements

| What | Needed for |
| --- | --- |
| Mac with Apple Silicon (arm64) | The app. There is no Intel build. |
| macOS 13 Ventura or later | The app. Desktop widgets need macOS 14. |
| Codex CLI, signed in to your ChatGPT account | Codex limits. Check with `codex login status`. |
| [Claude Code](https://code.claude.com/docs/en/setup), signed in to your Claude subscription | Claude limits. Check with `claude auth status`, or run `claude` once to sign in. |

You only need the tool for the service you want to track.

### Where Limitwick looks for the CLIs

Apps opened from Finder get a shorter `PATH` than Terminal, so Limitwick also searches common install locations:

- `/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin`, `~/.npm-global/bin`, `~/.volta/bin`, `~/.cargo/bin`, `~/.bun/bin`;
- Node version managers: nvm (default version first), fnm, asdf and mise;
- Claude Code: also `~/.claude/local/claude`;
- Codex: as a last resort, the CLI bundled inside the Codex desktop app (`Codex.app` or `ChatGPT.app` with bundle ID `com.openai.codex`) in `/Applications` or `~/Applications`.

If the CLI lives somewhere else, Limitwick reports it as not found. See [Troubleshooting](Troubleshooting-and-FAQ).

## Install

1. Download `Limitwick-<version>-macOS-Apple-Silicon.zip` from the [latest release](https://github.com/Peter-Grishechkin/Limitwick/releases/latest).
2. Unzip it and move **Limitwick.app** to **Applications**.
3. Open it. Limitwick lives in the menu bar and has no Dock icon.
4. Codex is shown by default. To track Claude or both, right-click the menu bar icon, choose **Settings…** and set **Show limits** to **Codex**, **Claude** or **Both**.

### First launch is blocked

The app is signed locally (ad hoc) and not notarized by Apple, so macOS may refuse to open it the first time. Open **System Settings → Privacy & Security**, scroll to the message about Limitwick and allow it, then open the app again.

### Claude Code is missing or signed out

When Claude is tracked, **Settings → AI services** shows **Install Claude Code…** or **Sign in to Claude…** as needed. Both open Terminal with the right command. After signing in, choose **Refresh** in the menu.

### Install with a coding agent

Claude Code or Codex can do the whole setup for you: check requirements, download the release, choose what to track and install the activity hooks. The ready-made prompt and the permission mode to use are in the README, section [Install → Install with an agent](https://github.com/Peter-Grishechkin/Limitwick#install). You still finish sign-in in the browser yourself and, for Codex, trust the new hooks.

## Optional next steps

- Turn on the [activity indicator](Activity-Indicator-and-Hooks): it also feeds live states to the [Sessions window](Sessions-Window).
- Add [desktop widgets](Themes-PiP-and-Widgets#widgets).
- Turn on [low-quota or reset notifications](Refresh-Notifications-and-Updates#notifications). Both are off by default.

## Updating

Limitwick checks for new versions at launch and once a day through [Sparkle](https://sparkle-project.org). When an update is available, the menu shows it with its version; choose it, review the notes and install. You can also choose **Check for Updates…** at any time. Details: [Refresh, notifications and updates](Refresh-Notifications-and-Updates#app-updates).

- **Version 1.4.2 and older** have no updater. Download the latest release and replace the app by hand once.
- **Version 1.x (Codex Bar or Limitwick 1.12–1.13)**: see below.

### Moving from 1.x to 2.x

Version 2.0 changed the app's identifiers (bundle ID `local.limitwick.app` instead of the old CodexBar one), so 2.x installs as a new app. Version 1.x shows an update notice that opens the release page instead of installing.

On its first launch, Limitwick 2.x:

- copies your settings from the old app once;
- switches installed Claude Code and Codex hooks to the new app;
- quits every 1.x copy, including **CodexBar.app**, moves it to the Trash and shows what it removed.

Then:

1. If Codex hooks were switched, trust them again in **Codex Settings → Hooks** or with `/hooks` in the Codex CLI.
2. Remove the old widgets from the desktop and add new ones from the gallery.
3. Allow notifications again when macOS asks.

The old hook script copy in `~/Library/Application Support/CodexBar` is left in place, because sessions that were open during the update still call it. You can delete that folder once all old sessions are closed.
