# Automatic runs and late rules

By default nothing runs without your click. This page covers the two ways to change that, and what happens to a reminder that is due while your Mac is asleep or the app is closed.

## Shell-command reminders

A reminder can run a shell command instead of a session:

```bash
agent-reminders add --title "Back up the notes folder" --at 03:00 --run "rsync -a ~/Notes/ ~/Backups/Notes/" --auto --json \
  --session-name notes-backup --subject "Setting up the nightly notes backup"
```

- `--run <command>` or `--run-file <path|->`. In the editor, the **Run a command** action.
- The command runs with `/bin/zsh -l -c` (a login shell, so your `.zprofile` applies) in the reminder's folder (`--cwd`, default: where `add` ran), with no terminal. Interactive commands get no input.
- It starts without the agent's session variables.
- At most 8 KB. It is stopped after 10 minutes. Output over 1 MB is cut. The output is kept in `runs/` beside the reminders file for 7 days, and **Show Output** in the pop-up opens it.
- Background jobs (`cmd &`) keep running after the command ends, but their later output is not kept and writing it can stop them. Send it to a file: `cmd > log 2>&1 &`.
- A command with control characters (other than newline and tab) or invisible characters is refused.
- Read a command in the editor, or with `agent-reminders show <id> --plan`, before you run it or allow it to run automatically. It is shell by design.

## Automatic runs

`--auto` (or **Run automatically** in the editor) makes Agent Reminders do the action itself when the reminder is due: resume the session, start it, or run the command. A quiet Capsule says so afterwards: **Ran automatically** for a command, with **Show Output**, or **Automation ran** for a session until its agent marks the reminder (see [For agents](For-agents#mark-a-reminder-that-started-the-session)). Reminders set to run automatically carry an **Automatic** badge everywhere.

It happens only while **Settings › Agents › Allow automatic runs** is on. That switch is off by default, and nothing in the `agent-reminders` command can turn it on. With the switch off, a reminder with `--auto` shows its normal panel instead, and the command warns the agent.

- The session opens without coming to the front, and one already open in Ghostex gets the reminder where it is. **Settings › Sessions › Showing the session › Automatic runs** can show it instead. A custom command opens as its line says.
- A reminder whose action is "just remind" never runs by itself.
- Automatic runs go one at a time. After a long sleep, at most 5 start in one pass; the rest show their panel, with a line saying why.
- A failed run (a non-zero exit, the 10-minute limit or a launch error) is a Hairline card with **Run Again** and **Show Output**.
- Pausing alerts does not stop an automatic run.
- A program running as you, an agent with a shell included, can change any app's preferences, the switch too. Allow automatic runs only on a Mac where you trust what runs.

## Catch-up

A reminder that is due while the Mac sleeps or Agent Reminders is closed fires as soon as the app can: at launch, on wake, or on its 30-second check. It handles each due reminder once, the first time it sees it. Turn on **Open at Login** so the app runs after a restart.

A reminder handled late says how late and which rule applied.

## Late rules

`--if-late <duration> <then>` (repeatable) decides what happens when a reminder is handled at least that late. The rule with the largest duration that fits applies. `<duration>` is like `--in`: `90m`, `3h`, `2d`, `1w`.

| `<then>` | Does |
|---|---|
| `run` | Runs by itself (when automatic runs are on and the reminder is automatic) |
| `remind` | Shows a panel, never runs by itself |
| `expire` | No panel. The reminder goes to **Expired** |
| `prompt=<text>` | A session reminder with this prompt instead |
| `command=<text>` | Runs this command instead |

Example:

```bash
agent-reminders add --title "Check the nightly report" --at 07:00 --resume-self --auto --json \
  --session-name nightly-report --subject "Fixing the nightly report jobs" \
  --prompt "Check last night's report and fix what failed." \
  --if-late 1h remind --if-late 1d "prompt=The window passed; check status and report instead" --if-late 5d expire
```

On time, it resumes by itself. Handled 1 hour or more late, it waits for your click. A day or more late, it resumes by itself (while automatic runs are on) with the other prompt. Five days or more late, it expires quietly.

- `agent-reminders list --state expired` lists expired reminders. They are deleted 30 days after they close.
- `agent-reminders show <id> --plan --json` shows what would run now, with the rule that applies.
- `agent-reminders edit <id> --no-auto`, `--clear-late-rules`, or `--if-late` again to add a rule or replace the one with that duration.
- In the editor, the rules are under **If it runs late**.
- An expired reminder goes to the phone as a low-priority message, if it is set to send: see [Phone notifications](Phone-notifications).

## Repeating reminders

- `--every 12h`, `--every 1d`, `--every 1w` (days and weeks keep the wall-clock time across DST), or a full cron
  schedule: `--cron "0 9 * * 1-5"` (minute hour day-of-month month weekday; `*`, ranges, lists, `*/15`, `jan`, `mon`;
  `@hourly`, `@daily`, `@weekly`, `@monthly`, `@yearly`), in local time.
- Start with `--from <when>` (or `--at`/`--in`); end with `--until <when>` and/or `--times <n>`.
- Each occurrence is its own reminder. Done (by its launch, by you or by the agent) or expired, the next one is set for
  the first slot after its planned time that is still ahead: after a long sleep it runs once, then waits for the next slot.
- One whose run failed, or that nobody clicked, moves on to its next slot by itself.
- **Dismiss** ends the series. `agent-reminders edit <id> --no-repeat` turns it into a one-off.

See also [Troubleshooting](Troubleshooting#an-automatic-run-did-not-run).
