# FAQ

## Does it start my agent without a click?

No, not by default. A due reminder shows a pop-up and you click **Resume Session** or **Start Session**. A reminder set to run automatically runs by itself only after you turn on **Settings › Agents › Allow automatic runs**. See [Automatic runs and late rules](Automatic-runs-and-late-rules).

## Which agents does it work with?

Claude Code and Codex. Claude Code can say `--resume-self`; Codex passes its thread id with `--resume <id> --agent codex`. Any other agent can still set plain reminders and command reminders through the command line.

## Does it work when the app is closed?

Setting reminders does: the `agent-reminders` command writes the reminders file directly. Alerting does not: Agent Reminders can alert you only while it is open. A reminder that comes due while it is closed shows when it opens. Turn on **Open at Login** to keep it running.

## Why does Resume open a new window?

Only Ghostex can find a session that is still open. See [Troubleshooting](Troubleshooting#resume-opens-a-new-window-instead-of-focusing-the-old-one).

## Can I use WezTerm, kitty, Warp or another terminal?

Yes, through **Settings › Sessions › Custom command**. It must contain `{script}`, for example `wezterm start -- {script}`. `{cwd}`, `{title}` and `{prompt_file}` are also available, already shell-quoted.

## Can I use my own `claude` wrapper?

Yes. **Settings › Sessions › Claude command** (and **Codex command**) replace the leading word, for a wrapper or shell function. Empty runs the agent itself.

## Where is my data?

`~/Library/Application Support/Agent Reminders/reminders.json` (owner-only), and command output in `runs/` beside it. Preferences are in `~/Library/Preferences/com.padina.agentreminders.plist`. Done, dismissed and expired reminders are deleted 30 days after they close; command output after 7 days. See [Permissions](Permissions#what-agent-reminders-stores).

## Are prompts private?

They are stored as plain text on your Mac, readable by your user account. Do not put secrets in prompts, commands, titles or notes.

## What does the phone get?

The title, the kind of action, the folder's name and how late. Never the prompt or the command. See [Phone notifications](Phone-notifications).

## Does it respect Focus and Do Not Disturb?

No. The pop-ups are Agent Reminders' own windows, and macOS offers no way to detect Focus. Use **Pause Alerts** (right-click the menu-bar icon) for 1 hour or until tomorrow 9:00, turn off **Play a sound** in Settings, or switch Capsule and Hairline styles in **Settings › Pop-ups**.

## What does Done do, compared with Dismiss?

**Done** means it happened. **Dismiss** means it will not. Both close the reminder and delete it after 30 days. **Reopen** brings either back. They are separate lists in the main window.

## Can I undo a change?

Yes. **Edit › Undo** in the main window's menu reverses the last change you made there.

## How far ahead can I set a reminder?

From 1 minute to 366 days with `--in`. `--at` takes a date, a time, or an ISO 8601 time with an offset. At most 500 reminders can be scheduled at once.

## Can an agent turn on automatic runs?

Not with `agent-reminders`. You turn it on in Settings; a process that can run shell commands as you could still change the app's settings. See [For agents](For-agents#what-an-agent-cannot-do).

## Can I go back to an older version?

The reminders file is versioned. A file written by a newer version is left alone by an older one: it shows "Reminders File Problem" and changes stay off until you update. Upgrades are fine. Because this is a beta, the format may still change before 1.0.

## What does the app send over the network?

GitHub for the daily update check, your ntfy server if you set up phone notifications, one anonymous usage report a day (you can turn it off in Settings → General → Usage Data) and the bug reports or feature requests you send from the app. See [Permissions](Permissions#what-agent-reminders-contacts) and the README's Privacy section.

## Does it work on Windows or Linux?

No. It is a macOS app (macOS 14 or later).

## How do I support it?

On [Ko-fi](https://ko-fi.com/roypadina). A star on the repo helps just as much.
