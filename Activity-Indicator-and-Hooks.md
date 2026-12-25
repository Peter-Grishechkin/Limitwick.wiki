Limitwick can show an animation to the left of a service's bars while Codex or Claude Code is working. The same events drive the live states in the [Sessions window](Sessions-Window).

| Animation | Meaning |
| --- | --- |
| Rings spreading over a field of dots | The service is working on a request. |
| An arrow running to the right | The service is running a tool, such as a shell command. |
| A check drawn dot by dot (briefly) | All detected turns have finished. |

The animation takes space only while it plays. It changes about five times a second, together with the Sessions window, rather than at the display rate: a menu bar icon redrawn 60 times a second kept WindowServer about 10 points busier for as long as a session worked. With **Reduce motion** turned on in macOS it is a still image.

## How it works

Codex and Claude Code can run small scripts, called *hooks*, on events such as "prompt submitted" or "tool started". Limitwick installs a hook that passes a few fields of each event to the running app. Nothing leaves your Mac.

Limitwick adds only its own entries and keeps your other hooks and settings:

| Service | Config file | Events used |
| --- | --- | --- |
| Codex | `$CODEX_HOME/hooks.json` (default `~/.codex/hooks.json`) | `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `Interrupt` |
| Claude Code | `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`) | `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `Stop`, `StopFailure`, `SessionEnd`, `Notification`, `SubagentStart`, `SubagentStop` |

Both setup scripts refuse to touch a config file in an unexpected format instead of overwriting it.

## Turn it on

1. Open **Settings**. With **Show limits → Both**, pick the service in **Settings for**.
2. Turn on **Show Codex activity in menu bar** or **Show Claude activity in menu bar**. If the hooks are missing, this installs them. The buttons **Install … hooks** and **Remove … hooks** do the same by hand.
3. **Codex only:** trust the new hooks in **Codex Settings → Hooks**, or type `/hooks` in the Codex CLI. Codex does not run untrusted hooks.
4. Start a new session. Claude Code reads hooks only when a session starts; to include an open session, type `/exit` and run `claude --continue`.

The text under the checkbox shows whether the hooks are installed and whether events have arrived since Limitwick started. Turning the checkbox off hides the indicator but leaves the hooks installed.

## Install or remove from Terminal

With the app in `/Applications`:

```sh
# Codex
/usr/bin/python3 /Applications/Limitwick.app/Contents/Resources/useAnimations/activity-setup.py install

# Claude Code
/usr/bin/python3 /Applications/Limitwick.app/Contents/Resources/useAnimations/claude-activity-setup.py install
```

Replace `install` with `remove` to take out Limitwick's entries. For a development build, use the path to `build/Limitwick-Development.app` instead.

### Where the hook scripts live

Both hooks call a copy of the helper script in `~/Library/Application Support/Limitwick/useAnimations/`, not the script inside the app. Limitwick refreshes this copy at every launch, so hooks keep working after the app is moved or updated. Older installations that pointed into the app bundle are moved to the copy. The copy is kept after you remove the hooks, because open sessions keep calling it until they restart.

Codex 0.156 stores hook trust as a hash of the hook's declaration in `hooks.json` (event, matcher, command, timeout), not of the script. A refreshed copy with the same command therefore runs without trusting it again; a changed command needs trusting again.

## What the hooks send

Hooks send events only to Limitwick instances running on the same Mac. Each event carries:

- the event type, session and turn IDs, the tool-call ID and the time;
- for the Sessions window: the **name** of the project folder (the last path component, not the full path), the bundle ID of the app that started the session and, for Claude Code, its entry point, process ID and host session ID;
- on `PreToolUse`: the **kind** of tool from a fixed list: `edit`, `shell`, `read`, `search`, `web`, `agent`, `plan`, `mcp` or `other`;
- for Claude Code: the **ID** of the subagent an event comes from and, on `Stop`, the IDs of subagents still running in the background; never their type, task or reply.

Hooks never send prompts, responses, command text, tool names, MCP server names, tool input or tool output. The mapping from tool names to kinds happens inside the hook script.

## Limits

- Only sessions whose hooks actually run while Limitwick is open are covered. Remote, ephemeral and untrusted sessions are not.
- Claude Code sessions that go silent are cleared after 30 minutes. A Codex turn is hidden when its process no longer holds its lock file, for example after a crash.
- Other hooks can continue a turn after `Stop`, so a checkmark can be followed by new activity.
- The Codex integration was tested with Codex CLI 0.156.0. Hook delivery from the Codex desktop app has not been verified separately.
- Codex does not report permission prompts to hooks, so the indicator and the Sessions window cannot show that Codex waits for you.
