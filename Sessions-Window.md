<img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/sessions.png" alt="The Sessions window animated: mascots step, type, wave, jump with a check, shake on a failed tool call and fall asleep" width="500">

Choose **Show Sessions** in the menu bar icon's context menu. The window shows your Codex and Claude Code sessions of the last 24 hours, one tile each: a small orange figure for Claude, a cloud with a `>_` face for Codex. It was added in version 2.4.

## What a tile shows

- **Name.** Sessions of the Claude desktop app show their title from the app, on up to two lines; the project folder is in the tooltip. Other sessions show the name of the project folder (not its full path).
- **State.** The mascot's pose and the caption under it.
- **Context (Claude only, since 2.9).** The tile frame shows how full the session's context window is: 20 segments light up clockwise from the top-left corner, so each side is a quarter of the window and each corner marks 25 %. Orange while the session works or waits for you, grey once it is done. The tooltip gives the count, such as `context 211k of 1M (21%)`. Current Claude models have a 1M window: a session at 200k tokens lights 4 segments, the top side holds 250k. Codex tiles keep a plain frame: Limitwick does not read Codex token counts yet.
- **Outfit.** Every mascot wears a hat in its session colour: a cap, a top hat, a beanie, a crown or headphones. About two in three also wear sunglasses or a monocle. The outfit comes from the session ID, stays the same after a restart and helps tell apart sessions in the same folder.
- **Agents (Claude only, since 2.10).** An orange figure with a number in the top-left corner counts the subagents at work for the session, including those still running in the background after its turn is done. A `claude` started inside a Claude app session, such as `claude -p`, has no tile of its own and counts here too. The tooltip says the same in words, such as `2 agents running`.

<img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/session-outfits.png" alt="Ten mascots in a cap, a top hat, a beanie, a crown and headphones, some with sunglasses or a monocle" width="872">

### States

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/session-states-dark.png">
  <img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/session-states-light.png" alt="Tile states: working, running a tool, tool failed, waiting for you, turn finished, new result, idle, failed and lost; tool icons" width="912">
</picture>

| State | What the tile does |
| --- | --- |
| **Working** | Claude steps in place; the Codex cursor blinks. |
| **Running a tool** | Claude types; the Codex cursor runs. An icon next to the head shows the kind of tool (see below). |
| **Tool failed** | The mascot shakes and a red `!` shows for a second. |
| **Waiting for you** (Claude only) | Crawling orange stripes, a blinking corner light, a waving figure. The caption gets hungrier: `feed me!`, then `hungry · 3m`, then `starving · 12m`. |
| **Turn finished** | A jump (Codex: three quick blinks) and a check, then the mascot greys out and falls asleep. |
| **New result** | A green corner light: the turn finished since you last opened the session. |
| **Idle** | The mascot sleeps and stands still. |
| **Failed** | The turn ended with an error: a shake, crossed-out eyes (Codex: `>x`), glasses knocked off, a red corner light and the caption `failed 3m ago`. |
| **Interrupted** (Codex) | The mascot falls asleep without the jump, the check and the green light. |
| **Lost** | No events for 30 minutes, or the agent's process is gone: `?` instead of the sleeping `z`. |

**Tool icons:** a pencil for edits, `>_` for shell commands, an eye for reading files, a magnifier for search, a globe for the web, a small figure for a subagent, a list for a plan, a plug for MCP tools, and a generic icon for anything else. Only the *kind* of tool reaches Limitwick, never the tool's name or input.

Codex hooks do not report permission prompts, so only Claude tiles can show **Waiting for you**.

## Using the window

- **Click a tile** to open the session. A Claude app session opens in the Claude app. A session running in a terminal brings that terminal app to the front; Limitwick cannot pick the tab. Codex sessions read from disk have no app to open yet.
- **Green and red lights** turn off when you open the session, send a new prompt in it, or choose **Mark All as Seen** (right-click the window). Switching to a Claude app session in the Claude app after the turn ends also counts: the light goes off within 15 seconds. If you were already in that session when the turn ended, the light still comes on. For terminal sessions Limitwick cannot tell whether you already read the answer.
- **Drag** the window by the space between tiles. It has no title bar.
- **Settings → Sessions and Office windows** sets the position and the number of tiles, for the [Office window](Office-Window) too:
  - **Above all windows** (default) or **On the desktop** — one level above desktop icons, under other windows, and it stays in place during Mission Control;
  - **Sessions shown:** 4, 8 or 16 (default 16).
- **Reduce motion** (System Settings → Accessibility → Display) keeps every tile in one still pose. Tiles also stop animating while other windows cover the whole Sessions window.

## Where the data comes from

| Source | What it gives |
| --- | --- |
| [Activity hooks](Activity-Indicator-and-Hooks) | Live states: working, tool, waiting, finished, failed. Without hooks, tiles show only past sessions. |
| Claude app session files | Earlier Claude app sessions: ID, folder, title, last activity, archived flag; when you last switched to a session in the app, to turn off its light. |
| Claude Code transcripts in `~/.claude/projects` | Earlier terminal sessions of Claude Code: folder and entry point (only the first 64 KB of each file). For every Claude session, the context gauge: token counts and model name of the last reply (only the last 64 KB, or 512 KB after a long tool result). |
| Codex session files in `~/.codex/sessions` | Earlier Codex sessions: the first line (`session_meta`) only. Subagent threads are skipped. |

History is read when the window opens and every five minutes. Files not changed in the last 24 hours are not opened. Prompts and replies are never read. These are internal formats of other apps and can change with their updates.

Tiles are saved in `~/Library/Application Support/Limitwick/sessions.json`, so the window looks the same after a restart. Turns saved before the Mac's last restart load as idle. See [Privacy and data](Privacy-and-Data).

## Limits

- A tile appears only after a prompt or a tool event, not from a lone stop or notification.
- The first folder name of a session is kept, because the working folder changes when the agent runs `cd`.
- Opening a Claude app session uses a `claude://` link that the Claude app accepts but does not document; it may stop working after an app update.
