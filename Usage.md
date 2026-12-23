# Usage

Agent Reminders lives in the menu bar and has no Dock icon. Open it from `/Applications` again to bring up its window.

## When a reminder is due

The menu-bar icon shows a dot and a count, and a pop-up appears in the corner of the screen. It stays until you act.

![A due reminder in the Capsule style](https://raw.githubusercontent.com/roypadina/AgentReminders/main/docs/screenshots/alert-resume.png)

- **Resume Session** reopens the same conversation with the prompt the agent wrote. **Start Session** opens a new one in the reminder's folder. A command reminder shows **Run Command**. A plain reminder has no launch button.
- **Snooze** takes your default time with one click; its menu has the others: 10 Minutes, 1 Hour, 3 Hours, Tomorrow at 9:00, and Custom… in the menus.
- **Done** means it happened. **Dismiss** means it will not.
- **Details** opens the reminder in the main window.

The pop-up names the agent, the session and the folder before you click. Nothing starts until you click, unless the reminder is set to run automatically and you allowed that: see [Automatic runs and late rules](Automatic-runs-and-late-rules).

### Pop-up styles

| Style | Looks like |
|---|---|
| **Capsule** | One line. It opens when you point at it, or click its title or chevron |
| **Hairline** | A full card, always open |

A reminder that comes due is a Capsule. One that comes back from a snooze, or is still due after 10 minutes, is a Hairline card. After an automatic run, a quiet Capsule says it ran. Change each in **Settings › Pop-ups**, with **Preview** and **Restore Defaults**.

### When the agent answers

A session a reminder started marks it: **Agent on it** when it has read the prompt, **Done by agent** when it has finished. Each mark shows a small pop-up with the agent's note for 5 seconds (longer while you point at it). A pop-up still open for that reminder turns into it.

### Choose which pop-ups show

**Settings › Pop-ups › Show** turns three pop-ups on or off for all agents: when a reminder comes due, after an automatic run, and when an agent marks it seen or done. Set Claude or Codex apart with **Same**, **On** or **Off**. With the full pop-up off, a due reminder still counts in the menu bar. One that failed, or that did not run by itself, always shows.

### Several at once

Two or more due reminders share one card: "N reminders due", then a row each (the 5 oldest, then "+N more"). A click opens one row in place. Set **Reminders in a group** to **Always expanded** to open them all. The header has **Dismiss All** (it dismisses every reminder, also those under "+N more", and closes any note) and each row has its own ✕ that dismisses that reminder without opening it. A row that came back from a snooze or failed is always open. Pointing at the shared card never opens or moves anything.

## The menu-bar icon

Click it for the **status panel**: what is due, then what comes next.

![The status panel](https://raw.githubusercontent.com/roypadina/AgentReminders/main/docs/screenshots/status-panel.png)

Right-click it for the menu:

- the due reminders, each with its main action, **Snooze**, **Mark as Done**, **Dismiss** and **Show Details**
- **New Reminder…** and **Open Agent Reminders**
- **Pause Alerts**: 1 Hour or Until Tomorrow 9:00, and **Resume**
- **Agent Reminders Guide** and **What's New in Agent Reminders**
- **Settings…**, **Check for Updates…**, **About**, **Support on Ko-fi**, **Quit**

While alerts are paused, no pop-ups and no phone pushes appear. A reminder set to run automatically still runs.

## The main window

**Open Agent Reminders** lists every reminder.

![The main window](https://raw.githubusercontent.com/roypadina/AgentReminders/main/docs/screenshots/main-window.png)

- **Sidebar:** Due, Upcoming, Snoozed, Done, Dismissed, Expired and All.
- **Group By:** none, session, agent or folder.
- **Search** finds title, session name, subject, session id and folder. `session:` and `folder:` narrow the search.
- Each row shows the action, the session's name and the folder's name (the full folder in the tooltip), how it repeats, and **Automation ran**, **Agent on it** or **Agent done** after a launch.
- **Details** has a **From session** section: the name, the subject, the id (copy it) and the folder (show it in Finder).
- The **Reminder** menu and the context menu: Run Now (or the main action when due), Snooze, Mark as Done, Dismiss, Reopen.
- Undo and Redo are in the **Edit** menu.

Shortcuts: ⌘N new reminder, ⌘↩ run now or the main action, ⌘D mark as done, ⌘⌫ dismiss, ⌘, Settings.

## The reminder editor

**New Reminder…** (menu, window toolbar or ⌘N) opens the editor:

- **Title** and **notes**.
- **When:** quick times (1 hour, tomorrow, in 3 days, next week; days are 9:00) or a date and time.
- **Action:** remind only, resume a session, start a new session, or run a command. For a resume, a **Recent…** menu lists your latest Claude Code sessions.
- **Folder** picker and **prompt**.
- A repeat is set with the `agent-reminders` command, not in the editor: see [Repeating reminders](Automatic-runs-and-late-rules#repeating-reminders).
- **Close the session when done**, **Run automatically**, **Send to phone** and **If it runs late** (the late rules).

A past reminder opens read-only with **Duplicate…** and **Reopen**. A scheduled one has **Run Now**.

## States and what is kept

| State | Meaning |
|---|---|
| Upcoming | Scheduled for later |
| Due | The time has come; a pop-up waits for you |
| Snoozed | Back in the Due list at the snooze time |
| Done, Dismissed | You closed it. Deleted 30 days after |
| Expired | A late rule closed it without a pop-up. Deleted 30 days after |

Command output in `runs/` is kept for 7 days. At most 500 reminders can be scheduled at once.

## Settings

| Tab | What is in it |
|---|---|
| **General** | Open at Login, show the count when reminders are due, play a sound, default snooze, the Guide, update checks, About |
| **Pop-ups** | Which pop-ups show (all agents, Claude, Codex), the style for each case, Preview, Restore Defaults, Reminders in a group |
| **Sessions** | Where sessions open (Terminal, iTerm2, Ghostty, Ghostex, cmux, VS Code or Custom command), reuse a running Ghostex session, whether the session comes to the front, your own `claude` and `codex` command, the text added for "Close the session when done" |
| **Agents** | Install or remove the Claude Code skill and the Codex note, Show Agent Guide, Allow automatic runs |
| **Phone** | ntfy server, topic, access token, fallback topic URL, Send Test Notification: see [Phone notifications](Phone-notifications) |

### Sessions tab details

- **Custom command** must contain `{script}`. `{cwd}`, `{title}` and `{prompt_file}` are inserted already shell-quoted. Example: `wezterm start -- {script}`.
- **Claude command** and **Codex command** replace the leading word, for a wrapper or shell function you start the agent with. Empty runs the agent itself.
- **Showing the session**: **Open & Show** brings it to the front, **Open Without Showing** does not, one choice for your clicks (default: show) and one for automatic runs (default: without showing). If Terminal, iTerm2, Ghostty or cmux is already in front, its new window still takes the keyboard. A custom command opens as its line says; VS Code always shows.
- Only Ghostex can find a session that is still open. With the other options, Resume opens the session in a new window even if it is open elsewhere. Close the old one.
- **Close the session when done** ends the session in Ghostex. Elsewhere it is an instruction added to the prompt: the agent stops and says so, and you close the window.
