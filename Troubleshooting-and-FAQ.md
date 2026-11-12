## Error messages

The error appears under the card in the panel and the Picture-in-Picture window. The bars keep the previous values, dimmed.

### Codex

| Message | What to do |
| --- | --- |
| Codex CLI not found. Install it or add it to your PATH. | Install the Codex CLI in a standard location, for example with npm or Homebrew. Apps opened from Finder do not see your shell's `PATH`; the folders Limitwick searches are listed in [Installation](Installation#where-limitwick-looks-for-the-clis). |
| Codex is not signed in. Run codex login in Terminal. | Run `codex login`, finish sign-in in the browser, then **Refresh**. |
| Codex request failed. Check login and network, then try Refresh. | Run `codex login status`, check your connection, then **Refresh**. |
| Codex CLI did not respond in time. / Codex CLI stopped responding. | Usually network or sign-in. Check both and **Refresh**. |
| Unexpected response from Codex CLI. Update the CLI and try again. | The CLI's protocol changed or is too old. Update the Codex CLI. |
| No usable limits available for this account. | The account reported no limits that Limitwick can show. |
| Could not start Codex CLI. | Check that the `codex` file is executable and not blocked by macOS. |

### Claude

| Message | What to do |
| --- | --- |
| Claude Code not found. Install it and sign in, then refresh. | Use **Settings → Install Claude Code…**, or install it from [code.claude.com](https://code.claude.com/docs/en/setup). |
| Claude Code is not signed in. Run claude in Terminal and sign in. | Use **Settings → Sign in to Claude…**, or run `claude` and type `/login`. |
| Claude Code did not return usage in time. | Check sign-in and network, then **Refresh**. |
| Claude could not load usage. | Claude's service did not answer, or Claude is temporarily limiting requests to its usage page (this is not your usage limit). Try again later; Limitwick retries with longer pauses. |
| Claude Code could not refresh usage. Try again later. | Claude Code's usage page is rate limited or did not answer, so Claude Code showed usage it loaded earlier. Limitwick keeps the previous values dimmed (or shows Claude Code's earlier values with their age if it has none yet) and retries with longer pauses. |
| Could not read Claude usage. Check /usage in Claude Code and refresh. | Run `/usage` in Claude Code yourself. If it works there, a Claude Code update may have changed the screen Limitwick reads; check for a Limitwick update or [open an issue](https://github.com/Peter-Grishechkin/Limitwick/issues). |
| Could not start Claude Code. | Check the installation and that macOS does not block it. |

## Other problems

| Problem | What to do |
| --- | --- |
| **macOS blocks the app** | Allow it in **System Settings → Privacy & Security**. The app is signed locally and not notarized. |
| **A limit or reset time is missing** | The service did not report it. Reset times appear only when the service provides them. |
| **"Reset passed"** | The reset time is in the past; the next one appears after the next successful refresh. |
| **No activity animation** | Check the status text under the activity checkbox in **Settings**. Install the hooks, trust them in Codex, and start a new session. See [Activity indicator](Activity-Indicator-and-Hooks). |
| **Sessions window shows only old sessions** | Live states need the activity hooks for that service. History alone shows idle tiles. |
| **A Codex tile never shows "waiting for you"** | Codex does not report permission prompts to hooks. Only Claude tiles can wait. |
| **Clicking a tile does nothing** | Codex sessions read from disk have no app to open. For terminal sessions, Limitwick brings the terminal app forward but cannot pick the tab. |
| **Old widgets in the gallery** | Another copy of the app supplies them. Keep one copy in Applications, trash the others, empty the Trash, log out and back in, then add the widget again. |
| **Widget values are behind the panel** | macOS decides when widgets redraw. Keep Limitwick running. |
| **No notifications** | Turn the alert on in **Settings → Notifications** and allow alerts in **Notification Settings…**. Both alerts are off by default. |
| **Alerts about the wrong account** | Limitwick cannot detect an account switch; alerts may refer to the previous account for one period. |

## FAQ

**Does it work on Intel Macs?**
No. Releases are built for Apple Silicon (arm64) only.

**Do I need an API key?**
No. Limitwick uses the sign-in of your Codex CLI and Claude Code.

**Does the Claude desktop app or the Codex app count?**
Limitwick reads limits through the CLI, so it shows the limits of the account the CLI is signed in to. Sign in to the CLI with the same account you use in the apps. The Codex desktop app ships a CLI inside it, which Limitwick can use as a last resort.

**Does Limitwick send my prompts anywhere?**
No. It has no server, and the hooks never pass prompts, responses, commands or tool details. See [Privacy and data](Privacy-and-Data).

**Can I track only Claude?**
Yes: **Settings → AI services → Show limits → Claude**.

**Why is the app not notarized?**
Notarization requires an Apple Developer Program membership. Limitwick is signed locally (ad hoc) instead; updates are still verified with their own EdDSA signature.

**Why does Codex ask me to trust hooks?**
Codex runs a new or changed hook only after you approve it. Limitwick cannot do that for you.

**Is this an official Anthropic or OpenAI app?**
No. Limitwick is an independent open-source project under the MIT License.

**Where do I report a bug?**
In [GitHub Issues](https://github.com/Peter-Grishechkin/Limitwick/issues). Include the app version (**About Limitwick**), your macOS version and the error message. Do not paste tokens or account details.
