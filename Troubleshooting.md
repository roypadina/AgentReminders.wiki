# Troubleshooting

## macOS blocks the app on first launch

Agent Reminders is signed with a self-made certificate, not notarized. Open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Agent Reminders, or run `xattr -dr com.apple.quarantine /Applications/AgentReminders.app` once. See [Installation](Installation#first-launch-not-notarized).

## The menu-bar icon is missing

- Open Agent Reminders again from `/Applications`: it brings up its window even without the icon.
- On macOS 27, run the app from `/Applications`, and keep only one copy of it on the Mac. A copy running from a build folder, Downloads or a disk image can run without showing its icon, and so can a second copy that macOS registers for the same app.
- Check **System Settings › Menu Bar**: Agent Reminders may be switched off there, or hidden by a menu-bar manager or the notch. With many menu-bar items, macOS hides the ones that do not fit.

## Resume opens a new window instead of focusing the old one

Only Ghostex can find a session that is still open. With Terminal, iTerm2, Ghostty, cmux or a custom command, Resume opens the session in a new window even if it is open elsewhere. Close the old window. With Ghostex, keep **Settings › Sessions › Reuse the session when it is already running** on.

With Ghostex, Resume on an open session focuses it and sends it the reminder. Before 0.2.1 it started a second copy instead, which stopped with "session is open and active somewhere else": update Agent Reminders.

## "The session's transcript is gone"

Resume needs the session's transcript, which Claude Code keeps under its `projects` folder (`~/.claude`, or `$CLAUDE_CONFIG_DIR`). The transcript is gone when the session was deleted or cleaned up. The panel shows the error and offers **Start New Session** instead, in the same folder, with the same prompt. "The folder is gone" works the same way.

If the session lives under another Claude Code config folder, an `agent-reminders add` run inside it records that folder, so Resume finds it. A resume reminder made in the app uses the config folder your shell sets.

## Ghostty asks for Automation, or "did not answer within 60 seconds"

See [Permissions](Permissions#ghostty). Allow Agent Reminders to control Ghostty in **System Settings › Privacy & Security › Automation**, then click **Try Again**.

## "… is not installed; choose another app in Settings › Sessions"

The terminal you picked is not installed. Pick another in **Settings › Sessions › Open sessions in**.

## A reminder fired late

Agent Reminders alerts only while it is open. A reminder that is due while the Mac sleeps or the app is closed is handled as soon as the app can: at launch, on wake, or on its 30-second check. The pop-up or the Details says how late it was and which [late rule](Automatic-runs-and-late-rules#late-rules) applied. A reminder that a rule expired gets no pop-up and waits under **Expired** in the main window.

Turn on **Settings › General › Open at Login** so the app runs after a restart.

## An automatic run did not run

Check these in order:

1. **Settings › Agents › Allow automatic runs** must be on. It is off by default. Without it, an automatic reminder shows its normal panel.
2. The reminder must be set to run automatically (the **Automatic** badge, or `show <id> --json`), and its action must be a session or a command, not "just remind".
3. A [late rule](Automatic-runs-and-late-rules#late-rules) may have applied: `remind` shows a panel and `expire` closes it. `agent-reminders show <id> --plan` shows what would happen now.
4. Automatic runs go one at a time. After a long sleep at most 5 start; the others show their panel with a line saying why.
5. A failed run comes back as a card with **Run Again** and **Show Output**.

## Phone push does not arrive

- **Settings › Phone:** a topic must be set, and the server needs a full address with `https://`.
- Click **Send Test Notification**. If it fails, check the server, the topic and the access token.
- Subscribe to the same topic in the ntfy app on your phone.
- The reminder itself must be set to send (**Send to phone** in the editor, or `--push on`). New reminders are off.
- Nothing is sent while alerts are paused (**Pause Alerts** in the menu).
- Only a reminder coming due, an automatic run's result and an expiry send. A snooze coming back sends again.

See [Phone notifications](Phone-notifications).

## `agent-reminders` command not found

- Installed with Homebrew: the cask links the command into Homebrew's `bin`. Open a new terminal, and check `brew --prefix` is on your PATH.
- Installed from the zip: the command is the app binary. Use the full path, or link it:

  ```bash
  /Applications/AgentReminders.app/Contents/MacOS/AgentReminders --help
  ln -s /Applications/AgentReminders.app/Contents/MacOS/AgentReminders /usr/local/bin/agent-reminders
  ```

- **Settings › Agents** shows "Not on PATH: use the full path" with a **Copy** button when the command is not found.
- An agent can use the full path too. The guide says so.

## The agent's reminder never showed up

- Run `agent-reminders list --json` and look for it. If it is there, the app is closed or has not noticed yet: it picks changes up within 30 seconds and alerts once it is open.
- If `add` exited with 2, read the message: inside an agent session it needs `--session-name` and `--subject`.
- If it exited with 2, read the message: a time in the past, a missing prompt or a command with control characters is a usage error.
- If it exited with 1 and "refused", you have more than 500 scheduled reminders; close some first.

## A problem with the reminders file

- **"Reminders File Was Unreadable":** the file could not be parsed. Agent Reminders moved it to `reminders.broken.json` beside it and started with an empty list. You can open the broken file and fix it by hand, then merge the reminders back.
- **"Reminders File Problem":** the file is from a newer version of Agent Reminders, could not be read, or a save failed. Nothing was changed and nothing is written over it, so changes are switched off (New Reminder is greyed out). Update the app, or fix or move the file aside. The command line exits with status 1 and the same message.

The file is `~/Library/Application Support/Agent Reminders/reminders.json`.

## Open at Login does nothing

The app has to be in `/Applications`. If macOS asks for approval, click **Allow in Login Items…**, or check **System Settings › General › Login Items & Extensions**.

## VS Code: the prompt is there but nothing happens

VS Code opens the session in the Claude Code extension with the reminder's prompt filled in. It does not send it: press Return in the Claude panel. VS Code opens Claude sessions only, so a Codex reminder shows "VS Code opens Claude sessions only"; pick a terminal in **Settings › Sessions** for Codex. If the link opens the wrong window (VS Code was still starting), click Resume again. A reminder set to run automatically is not run in VS Code: it shows its pop-up, because the prompt would only be filled in.

## cmux: commands from outside cmux are refused

Agent Reminders opens the session's script with cmux the way Finder would (`open -b com.cmuxterm.app <script>`), so cmux's socket access setting (by default only processes inside cmux may use its CLI) does not matter.

## Still stuck

Open a [bug report](https://github.com/roypadina/AgentReminders/issues/new?template=bug_report.yml). Agent Reminders is in beta, so a bug report is welcome. Please use made-up names for private folders and do not paste tokens, prompts or topics.
