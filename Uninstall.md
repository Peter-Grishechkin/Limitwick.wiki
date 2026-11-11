Removing Limitwick takes four steps. The order matters: the hooks must go first, while the app and its scripts are still in place.

## 1. Remove the hooks

Skip this step if you never turned on the [activity indicator](Activity-Indicator-and-Hooks).

In **Settings**, for each service (with **Both**, switch **Settings for**), click **Remove Codex hooks** and **Remove Claude hooks**. This removes only Limitwick's entries from `~/.codex/hooks.json` and `~/.claude/settings.json`.

Or from Terminal:

```sh
/usr/bin/python3 /Applications/Limitwick.app/Contents/Resources/useAnimations/activity-setup.py remove
/usr/bin/python3 /Applications/Limitwick.app/Contents/Resources/useAnimations/claude-activity-setup.py remove
```

Then **restart every open Codex and Claude Code session**. Running sessions loaded the hooks when they started and keep calling Limitwick's script until they restart.

## 2. Remove the widgets

Right-click the desktop, choose **Edit Widgets** and remove the Limitwick widgets.

## 3. Quit and delete the app

Choose **Quit** in the menu bar icon's context menu, then move `/Applications/Limitwick.app` to the Trash.

## 4. Delete the app's data (optional)

Only after step 1 and after all open sessions were restarted: if a session still has the hooks loaded and the script is gone, the hook fails and Claude Code may block that session's tool calls.

Delete these items in Finder (**Go → Go to Folder…**) or in Terminal:

```sh
rm -rf ~/Library/Application\ Support/Limitwick
rm -rf ~/Library/Caches/Limitwick
defaults delete local.limitwick.app
```

If they exist, you can also delete:

- `~/Library/Caches/local.limitwick.app` and `~/Library/HTTPStorages/local.limitwick.app` — caches that macOS and Sparkle keep per app;
- `~/Library/Application Support/CodexBar` — the hook script copy of version 1.x;
- the development build's data: `defaults delete local.limitwick.development` (its other files are inside the folders above).

Nothing is stored outside your home folder, and nothing needs to be removed on any server.

What each of these files holds is listed in [Privacy and data](Privacy-and-Data#files-limitwick-writes).
