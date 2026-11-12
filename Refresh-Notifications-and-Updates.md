## Refresh

| When | What happens |
| --- | --- |
| Every 3 minutes | Limitwick asks each tracked service for its limits. |
| After repeated errors | The interval doubles: 6, 12, then at most 24 minutes. One success brings it back to 3. |
| After the Mac wakes | A new request right away. |
| **Refresh** (⌘R) | A new request right away, at any time. |
| Codex reports a rate-limit change | Limitwick requests a new snapshot. Events from other Codex sessions may not arrive. |

### How limits are read

- **Codex.** Limitwick starts the Codex CLI's local `codex app-server` and calls `account/rateLimits/read`. The CLI talks to OpenAI with your own sign-in. A request times out after 20 seconds.
- **Claude.** Limitwick runs `claude -p /usage --output-format stream-json` and reads the plan limits from its JSON output; Claude Code answers from its own data without a model call, in about two seconds. If that gives no fresh limits, Limitwick falls back to the old way: it starts Claude Code in a hidden terminal, runs `/usage` and reads the numbers from the screen. Claude Code starts with hooks, MCP servers and remote control turned off and no tools allowed, in its own empty folder. A request times out after 20 seconds for JSON and 30 seconds for the screen.

Claude Code has no documented API for usage, so a Claude Code update that changes the `/usage` output can break reading until Limitwick is updated. Reset times it cannot read are shown as **Reset unavailable**. When Claude Code cannot refresh usage and shows values it loaded earlier ("Showing last-known usage"), Limitwick shows them as previous data, not as a fresh update.

## Notifications

Two kinds of alerts, set per service in **Settings → Notifications**. Both are **off** by default.

| Alert | When it comes |
| --- | --- |
| **Low remaining quota** | Once per limit and period, when what is left drops below **Warn below** (20% by default). |
| **Confirmed quota reset** | After a refresh confirms that a new period has started. It can come a few minutes after the actual reset. |

- macOS asks for permission when you turn on the first alert. If alerts were blocked, **Notification Settings…** opens the right page in System Settings.
- Alerts need a successful refresh with a reset date in the future.
- Limitwick keeps small delivery markers so it does not repeat an alert. They hold no percentages or account IDs and are deleted after 30 days.
- Limitwick cannot reliably tell when you switch to another account. After a switch, an alert can be missed or refer to the previous account.

The **Warn below** threshold also colours bars and cards red when notifications are off.

## App updates

Limitwick uses [Sparkle](https://sparkle-project.org) for updates.

- It checks quietly at launch and once a day. There are no pop-ups.
- When an update is found, the context menu shows it with its version. Choose it to read the changes and install. **Check for Updates…** checks right away.
- A red dot on the menu bar icon marks an update to a new **major** version.
- If a check fails, the last known update stays in the menu until a successful check finds none or the app's version changes.
- Every update archive is verified with an EdDSA signature before it is installed.

Exceptions:

- **1.4.2 and older** have no updater. Install the latest release by hand once.
- **1.x → 2.x**: 2.0 changed the bundle ID, so 1.x apps show a notice with a link to the release instead of installing it. See [Installation](Installation#moving-from-1x-to-2x).
