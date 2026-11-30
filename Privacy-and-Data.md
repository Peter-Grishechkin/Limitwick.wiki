## In short

- Limitwick has no server and no account of its own. It does not ask for passwords and stores no credentials.
- Codex CLI and Claude Code talk to OpenAI and Anthropic with your own sign-in. Limitwick only reads what they report about your limits.
- The only network request Limitwick makes itself is the update check to GitHub.
- Hooks never forward prompts, responses, commands, tool names, MCP server names, tool input or tool output.

```mermaid
flowchart LR
    openai(["OpenAI"]) <-. "your sign-in" .-> codex["Codex CLI<br>codex app-server"]
    anthropic(["Anthropic"]) <-. "your sign-in" .-> claude["Claude Code<br>/usage as JSON"]
    codex -- "limits" --> app{{"Limitwick"}}
    claude -- "limits" --> app
    hooks["Activity hooks"] -- "events, no prompts" --> app
    app --> menu["Menu bar and panel"]
    app --> pip["PiP and widgets"]
    app --> sessions["Sessions window"]
    app -. "update checks" .-> github(["GitHub"])
```

## What Limitwick reads

| Source | What is read |
| --- | --- |
| `codex app-server` | Rate limits: percentages, window lengths, reset times. |
| Claude Code `/usage` | Plan limits from its JSON output, or from the usage screen as a fallback: percentages and reset times. |
| Hook events | Event type, session, turn, tool-call and subagent IDs, time, project folder name, launching app's bundle ID, kind of tool. Details: [Activity indicator and hooks](Activity-Indicator-and-Hooks#what-the-hooks-send). |
| Claude app session files | Session ID, CLI session ID, folder, title, last activity, last focus, archived flag. |
| Claude Code transcripts (`~/.claude/projects`) | Folder and entry point, from the first 64 KB of files changed in the last 24 hours. Token counts and model name of the last reply, from the last 64 KB (512 KB after a long tool result), for the context gauge of the Sessions window. |
| Codex session files (`~/.codex/sessions`) | The first line (`session_meta`) of files changed in the last 24 hours. |

Prompts and replies in those files are never read.

## Files Limitwick writes

All paths are in your home folder.

| Path | What it holds |
| --- | --- |
| `Library/Preferences/local.limitwick.app.plist` | [Settings](Settings), the position of windows, notification delivery markers, the last known update. |
| `Library/Application Support/Limitwick/Widget/codex.json`, `claude.json` | Widget snapshots: limit values, reset times, refresh status. No credentials or account IDs. |
| `Library/Application Support/Limitwick/sessions.json` | Sessions window tiles: session IDs, folder names, Claude app titles, states, how the last turn ended, times, context token counts and window sizes. |
| `Library/Application Support/Limitwick/useAnimations/` | The copy of the hook scripts that installed hooks call. |
| `Library/Application Support/Limitwick/ClaudeProbe/` | An empty working folder for the hidden Claude Code that reads `/usage`. |
| `Library/Application Support/Limitwick/claude-setup.command` | A one-line Terminal script written when you click **Install Claude Code…** or **Sign in to Claude…**. |
| `Library/Caches/Limitwick/Activity/`, `ClaudeActivity/` | Short-lived event files from hooks, removed as they are read. |
| `.codex/hooks.json` | Limitwick's Codex hook entries, if you installed them. |
| `.claude/settings.json` | Limitwick's Claude Code hook entries, if you installed them. |

The development build uses `local.limitwick.development`, `Widget-Development/` and `sessions-development.json`, so it does not mix with the installed app.

macOS and Sparkle may also keep their usual per-app data, for example `Library/Caches/local.limitwick.app` and `Library/HTTPStorages/local.limitwick.app`.

To remove all of it, see [Uninstall](Uninstall).
