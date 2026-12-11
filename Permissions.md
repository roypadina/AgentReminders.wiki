# Permissions

**Agent Reminders asks macOS for no permission at install.**

| macOS permission | Needed? | Why |
|---|---|---|
| Accessibility | No | It never reads or controls other apps' windows |
| Notifications | No | The pop-ups are Agent Reminders' own windows, not system notifications |
| Full Disk Access | No | It writes only to its own folder |
| Automation | Only for Ghostty | The first session opened in Ghostty makes macOS ask once whether Agent Reminders may control Ghostty |
| Terminal, iTerm2, Ghostex, cmux, VS Code | No | Nothing to allow |
| Keychain | Its own items only | The optional ntfy access token and fallback URL, stored through macOS's `security` tool |
| Login item | Only if you turn it on | **Settings › General › Open at Login**; it never adds itself silently |

Because the pop-ups are not system notifications, they do not appear in System Settings › Notifications and its per-app switches do not affect them. Focus and Do Not Disturb do not silence them either; use **Pause Alerts** in the menu instead.

## Ghostty

With Ghostty as your terminal, the first time a reminder opens a session there, macOS asks whether Agent Reminders may control Ghostty. Allow it. If you missed the prompt, the launch fails after 60 seconds with a message; allow it in **System Settings › Privacy & Security › Automation**, then click **Try Again**. Agent Reminders uses it only to ask Ghostty for a new window running the session.

## What Agent Reminders stores

- **Your reminders:** `~/Library/Application Support/Agent Reminders/reminders.json` (owner-only), with the prompt and script of each launch, and the output of each command, in `runs/` beside it for 7 days. Done, dismissed and expired reminders are deleted 30 days after they close.
- **Preferences:** `~/Library/Preferences/com.padina.agentreminders.plist` (the ntfy server and topic are here).
- **Keychain:** `com.padina.agentreminders.ntfy-token` and `com.padina.agentreminders.ntfy-fallback`, only if you set them.

Prompts and commands are stored as plain text. Do not put secrets in them.

## What Agent Reminders contacts

GitHub, for the daily update check (and the download of an update you accept). Your ntfy server, once you set up phone notifications. A small relay I run on Cloudflare, for one anonymous usage report a day (never reminder text, session names, ids, folders or commands; turn it off in Settings → General → Usage Data) and for the bug reports and feature requests you send from the app. No crash reporting, no accounts. The `agent-reminders` command sends nothing. The report fields are listed in the [README's Privacy section](https://github.com/roypadina/AgentReminders#usage-data-and-reports).

The agent you resume sends what it reads to its own provider (Anthropic, OpenAI), as in any session you start.

## How a launch stays safe

- Nothing starts without your click, except an automatic run you allowed.
- The prompt goes into an owner-only file the launch reads. It never becomes part of a shell line. With VS Code it goes into the Claude Code extension's link instead, percent-encoded to `[A-Za-z0-9-._~%]` inside single quotes. Session ids, folders and titles are checked and quoted.
- Sessions start in a login shell without the parent session's variables and without any permission flags.
- The one shell line an agent writes is a command reminder's own command, which is shell by design.
