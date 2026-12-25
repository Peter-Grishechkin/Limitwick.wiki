<img src="https://raw.githubusercontent.com/Peter-Grishechkin/Limitwick/main/docs/images/office.png" alt="The Office window animated: employees type at their desks, two wait at the boss's desk with an orange and a red bubble, two meetings with helpers and a +2 badge, two reports in the boss's tray, three sleep in the lounge by the coffee machine" width="532">

**Show Office** in the context menu opens a pixel office seen from above. The sessions of the [Sessions window](Sessions-Window) work there as employees: the same orange Claude figures and `>_` clouds, in the same hats and glasses. Each one walks to the place that fits what its session does, and takes its time on the way.

The windows follow the time of day: dawn, day, dusk and night, with the boss's lamp lit after sunset.

*Since Limitwick 2.11, redrawn in 2.13.*

## Who is where

| The session | The employee |
| --- | --- |
| Works | Sits at the session's own desk, thinks, types or reads, with the tool in a bubble beside the head. Every session keeps its desk; there are 16. |
| Waits for your permission | Stands in front of the boss's desk with an orange `!` bubble, red after five minutes. When three are there, the next ones sit on the bench by the door, then stand in the corridor, and move up as places free. |
| Runs subagents | Goes to the meeting room. Up to three small helpers in the session's hat colour sit with it; more show as `+N`. |
| Finishes a turn while you watch | Jumps with a check at the desk, then takes a report to the tray on the boss's desk: a green sheet, red after a failed turn. Then goes to the lounge. |
| Is done | Rests in the lounge, asleep. The six most recent rest there; the others doze at their desks. A green or red light over the head means a result you have not seen. |

The sheet stays in the tray until you open the session, send a new prompt or choose **Mark All as Seen**. Turns that ended before the window opened are already in the tray.

## Meetings of several sessions

Each session meets with its own helpers. The table has two rows of five chairs, and a group sits in one row: a row holds a group of three and a group of two, or two groups of two. Groups that met first keep their chairs. When the table is full, the next group gathers at the whiteboard in the corridor, and the one after that around the session's own desk, helpers behind the chair. When a meeting ends, the others move up. If a session is called to the boss in the middle of a meeting, its chair waits for it and its helpers keep working.

## Coming and going

New sessions come in through the door on the right. A session that drops out of the list (older than 24 hours, or beyond the number in Settings) walks out of the door. When you open the window, everyone is already at their place: only what happens while you watch is walked.

## Using the window

- **Click** an employee, or one of its helpers, to open the session, as a click on its Sessions tile does.
- **Hover** for the name, the status and, when known, the context and the number of helpers.
- **Right-click** for **Mark All as Seen** and **Hide Office**.
- **Drag** the window by the floor. It has no title bar.
- **Settings → Sessions and Office windows** sets the position (above all windows or on the desktop) and the number of sessions for both windows.
- With **Reduce motion**, or while other windows cover the whole Office window, people go straight to their places without walking. On the desktop the window is often covered, so you may see people simply appear at their new places.

The office uses the same [activity hooks](Activity-Indicator-and-Hooks) as the Sessions window and keeps no data of its own. Codex hooks do not report permission prompts, so only Claude sessions visit the boss.
