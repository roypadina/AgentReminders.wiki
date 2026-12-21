# Agent Reminders

**Reminders that bring your agent sessions back.** A small native macOS menu-bar app. Your coding agent leaves a reminder with the `agent-reminders` command; when it is due, one click reopens the same Claude Code or Codex session with the prompt the agent wrote.

> **BETA.** Agent Reminders is in beta. The reminder format and the command line may still change before 1.0. A bug report counts as much as a feature request.

```bash
brew install --cask roypadina/tap/agent-reminders
```

[Website](https://apps.roypadina.synology.me/apps/agent-reminders/) · [Repo](https://github.com/roypadina/AgentReminders) · [Releases](https://github.com/roypadina/AgentReminders/releases)

![Agent Reminders status panel](https://raw.githubusercontent.com/roypadina/AgentReminders/main/docs/screenshots/status-panel.png)

## Pages

- **[Installation](Installation)**: Homebrew, release zip, first launch (not notarized), updates, uninstall.
- **[Usage](Usage)**: the menu-bar icon and panel, pop-ups, the main window, the editor, snooze, done, dismiss, Settings.
- **[For agents](For-agents)**: teach Claude Code and Codex the command, and the full `agent-reminders` command reference.
- **[Automatic runs and late rules](Automatic-runs-and-late-rules)**: `--auto`, shell commands, catch-up after sleep, `--if-late`.
- **[Phone notifications](Phone-notifications)**: ntfy, your own server or the public one, what the phone gets.
- **[Permissions](Permissions)**: none at install, and the one prompt Ghostty can trigger.
- **[Troubleshooting](Troubleshooting)**: icon missing, Resume opens a new window, late or missing reminders, phone, command not found.
- **[FAQ](FAQ)**: what runs without a click, where data lives, Codex, other terminals, limits.
- **[Building from source](Building-from-source)**: SwiftPM, tests, `build.sh`, signing, release zip.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## Quick start

1. Install with the command above and open **Agent Reminders** from `/Applications`. A menu-bar icon appears (no Dock icon). See [first launch](Installation#first-launch-not-notarized) if macOS blocks it.
2. A **Welcome** window explains where the app lives. Turn on **Open at Login** there if you want catch-up after a restart.
3. Open **Settings › Agents** and click **Install** for Claude Code, Codex or both. This teaches the agents the `agent-reminders` command. See [For agents](For-agents).
4. Ask your agent: "check this again in three days". It leaves a reminder. When it is due, a pop-up appears and **Resume Session** brings the same session back.

## What it does

| Feature | What you get |
|---|---|
| Reminders set by the agent | `agent-reminders add` with a time, a prompt and an action: resume this session, start a new one, run a command, or just remind you |
| Who set it | Every reminder carries the session's name, a one-line subject, the session id and the folder |
| Pop-ups that stay | A one-line Capsule when a reminder comes due; a full card when it comes back from a snooze or is still due after 10 minutes. Several at once share one card |
| One click to resume | **Resume Session** reopens the conversation with the prompt; **Start Session** opens a new one in the right folder |
| Your terminal | Terminal, iTerm2, Ghostty, Ghostex, cmux, VS Code (Claude only) or a command of your own |
| Shell commands | A reminder can run a command instead of a session, with its output kept for 7 days |
| Automatic runs | Off by default; turn them on in Settings (agents can't with `agent-reminders`) |
| Catch-up and late rules | A reminder missed while the Mac slept fires when the app can; `--if-late` rules decide what happens |
| Repeats | Every few hours, days or weeks, or a full cron schedule, with a start and an end: [Repeating reminders](Automatic-runs-and-late-rules#repeating-reminders) |
| The agent answers | The started session marks the reminder seen, then done, with a short note you see in a small pop-up |
| Snooze, done, dismiss | In the pop-up, the menu, the main window and the command line |
| Phone pushes | Optional, through ntfy, only for reminders set to send |
| Your own reminders | **New Reminder…** takes a title and a time, and optionally a folder and a prompt |

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary). Agent Reminders contacts GitHub for the daily update check, plus your ntfy server if you set up phone notifications. One anonymous usage report a day, which you can turn off, and the reports you send from the app (see [Permissions](Permissions#what-agent-reminders-contacts)).

## Support

If Agent Reminders brings back a session you would have forgotten, you can support its development on [Ko-fi](https://ko-fi.com/roypadina). It is optional and always appreciated.

Once in a while, Agent Reminders asks too. After you act on a reminder and then glance at the menu-bar panel with nothing due, a small card can show up about 10 seconds later. It only appears after 5 reminders acted on and at least 7 days, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. It never takes keyboard focus, it fades if you step away, and its counts stay on your Mac.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
