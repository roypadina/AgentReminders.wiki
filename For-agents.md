# For agents

Agents talk to Agent Reminders through the `agent-reminders` command, from their own session. This page is the human-facing version of the guide the agents get (`agent-reminders setup guide`).

## Teach your agents

**Settings › Agents** installs a small Claude Code skill and a marked note in Codex's `AGENTS.md`, so both know the command. The same from a terminal:

```bash
agent-reminders setup install --claude     # writes ~/.claude/skills/agent-reminders/SKILL.md ($CLAUDE_CONFIG_DIR is honored)
agent-reminders setup install --codex      # adds a marked block to ~/.codex/AGENTS.md
agent-reminders setup status               # what is installed, and whether the app is running
```

`setup uninstall --claude` and `--codex` remove exactly what `install` added. Install is always your action, never automatic. Then ask your agent: "check this again in three days".

Another agent, or one you do not want to install into? Paste this to it: `agent-reminders setup prompt` prints the line. `agent-reminders setup guide` prints the full guide. **Settings › Agents › Show Agent Guide** shows it in a window.

## The rules the guide gives agents

1. Never set a reminder you did not ask for or agree to. The agent tells you what it set: the id, the time, the action.
2. The prompt must work for a session with no memory of today: what to check, where, and what done looks like.
3. Always pass `--json` and read the result. Relay any `warning`, for example that Agent Reminders is not running.
4. Started by a reminder: `seen <id>` as soon as the prompt is read, `done <id>` when the work is finished, each with a short `--note`.
5. When the work is finished early, close the reminder with `done <id>`; when it is no longer wanted, `dismiss <id>`.
6. Use `--auto` or `--run` only when you asked for an automatic run or a shell command.
7. Use `--push on` only when you want the reminder on your phone. Keep secrets out of titles.
8. Name the session on every `add`.

## Set a reminder

```bash
agent-reminders add --title "Check the deploy soak" --in 3d --resume-self --session-name deploy-soak \
  --subject "Shipping the deploy and watching its soak" --close-when-done --json --prompt-file - <<'EOF'
Check the error rate of the deploy we shipped today and report whether it is safe to remove the old version.
EOF
```

(The heredoc keeps quotes and newlines intact.)

### Name your session

Inside Claude Code or Codex, `add` needs two options, and exits with status 2 and a message naming the missing one without them:

- `--session-name <text>`: the session's human name, at most 80 characters. Use the name you gave it with `/rename`, or its Ghostex session title, else a short kebab-case name for the task.
- `--subject <text>`: one line on what the session is working on, at most 160 characters.

The session id (`$CLAUDE_CODE_SESSION_ID` or `$CODEX_THREAD_ID`, or `--session-id`) and the folder `add` ran in are recorded by themselves for every action, remind-only too. The name, subject, id and folder show in the list, the pop-up and **Details › From session**. They never go to the phone. Keep secrets out of the name and the subject.

### Time

| Option | Examples |
|---|---|
| `--in <duration>` | `90m`, `3h`, `2d`, `1w`, `1d12h` (1 minute to 366 days) |
| `--at <when>` | `"2026-12-24 09:00"`, `2026-12-24` (9:00), `14:30` (the next one), or ISO 8601 with an offset |

To repeat it, add `--every 1d` or `--cron "0 9 * * 1-5"`: see [Repeating reminders](Automatic-runs-and-late-rules#repeating-reminders).

A time in the past is refused. Nothing else is guessed: no natural language.

### Action

| Option | Does |
|---|---|
| `--resume-self` | Resume this Claude Code session (`$CLAUDE_CODE_SESSION_ID`) |
| `--resume <session-id> --agent codex` | Resume a Codex thread (or a Claude session by id) |
| `--new-session [--agent claude\|codex] --cwd <dir>` | Start a fresh session in that folder |
| `--run <command>` or `--run-file <path\|->` | Run a shell command: see [Automatic runs and late rules](Automatic-runs-and-late-rules) |
| none | Just remind you |

A resume or a new session needs a prompt: `--prompt <text>` or `--prompt-file <path|->` (`-` reads stdin; at most 32 KB).

## Mark a reminder that started the session

The prompt of a session a reminder resumed or started carries the reminder's id and asks for two marks:

```bash
agent-reminders seen <id> --note "on it: checking the error rate first" --json
agent-reminders done <id> --note "error rate normal, old version removed" --json
```

Each mark shows you a small pop-up with the note (at most 160 characters) for 5 seconds, and the reminder keeps it. Until the first one, an automatic run says **Automation ran**. `seen` also works on a reminder that is due: its pop-up closes and it stays scheduled until `done` or `dismiss`.

## Full reference

```
agent-reminders add --title <text> (--in <duration> | --at <when> | --from <when> | --every <n>h|d|w | --cron <expr>)
    [--resume-self | --resume <session-id> | --new-session | --run <command> | --run-file <path|->]
    [--prompt <text> | --prompt-file <path|->]
    [--agent claude|codex] [--cwd <dir>] [--close-when-done] [--auto]
    [--if-late <duration> <then>]...
    [--every <n>h|d|w | --cron "<minute hour day month weekday>"] [--until <when>] [--times <n>]
    [--push on|off] [--notes <text>] [--by <text>] [--json]
    [--session-name <text>] [--subject <text>] [--session-id <id>]
agent-reminders list [--state due|upcoming|snoozed|done|dismissed|expired|active|all]
    [--session <id>|self] [--agent claude|codex] [--cwd <dir>] [--json]
agent-reminders show <id> [--plan] [--json]
agent-reminders edit <id> [add options but --by, --session-id]
    [--remind-only] [--no-close-when-done] [--no-auto] [--clear-late-rules] [--no-repeat] [--json]
agent-reminders snooze <id> (--in <duration> | --at <when>) [--json]
agent-reminders seen <id> [--note <text>] [--by <text>] [--json]
agent-reminders done <id> [--note <text>] [--by <text>] [--json]
agent-reminders dismiss <id> [--by <text>] [--json]      # alias: cancel
agent-reminders reopen <id> [--json]
agent-reminders rm <id> [--json]
agent-reminders setup guide | prompt | status [--json] | install (--claude | --codex) | uninstall (--claude | --codex)
agent-reminders --help | --version
```

| Command | Notes |
|---|---|
| `add` | Prints the new reminder's 8-character id. With `--json`, the reminder plus any `warning` |
| `list` | Default `--state active`. `--session self` lists what this session left for itself |
| `show` | `--plan` shows exactly what a click or an automatic run would do now, and the late rule that applies. It starts nothing |
| `edit` | Only a scheduled reminder. Changes any `add` option, the name and the subject included. A new time clears the snooze |
| `snooze` | Only a due reminder |
| `seen` | An agent has it: after a launch, or on a due reminder. `--note` is shown to you |
| `done`, `dismiss` | Close it. `--by` records who did. `done` after a launch records that the agent finished; it takes `--note` too |
| `reopen` | Schedules a done or dismissed reminder again. A past time makes it due at once |
| `rm` | Deletes the reminder |

- An `<id>` is the 8-character id `add` printed, or a unique prefix of at least 4 characters.
- `--by` defaults to `$CLAUDE_CODE_SESSION_ID`, else `cli`.
- `--notes <text>` is a short note for you.
- Limits: title 120 characters, notes 2,000, prompt 32 KB, command 8 KB.
- Exit status: 0 ok, 1 not found, ambiguous id, refused or the store unreadable, 2 usage error.
- `AGENT_REMINDERS_STORE=<file>` points the command at another reminders file. Handy for trying it out without touching your real reminders.
- The command only reads and writes the reminders file. It does not start or signal the app, and it has no `run` command. It works while the app is closed: the app picks changes up at once and alerts once it is open. A `warning` in the result says when the app is not running.

## What an agent cannot do

An agent can set `--auto` and `--push on`. With `agent-reminders` it cannot turn on **Allow automatic runs** or set the ntfy server, topic or token: only you can, in Settings. An agent that can run any shell command as you could still change the app's settings.

An agent that can run any shell command as you can do more than the `agent-reminders` command allows: it can run commands itself, change Agent Reminders' preferences file or read the ntfy token with `/usr/bin/security`. macOS does not separate programs running as the same user. Allow automatic runs only on a Mac where you trust what runs.

## Command not found

If `agent-reminders --help` fails, the command is not on the agent's PATH. Use the app binary:

```bash
/Applications/AgentReminders.app/Contents/MacOS/AgentReminders --help
```

See [Troubleshooting](Troubleshooting#agent-reminders-command-not-found).
