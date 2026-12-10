# Phone notifications

Agent Reminders can send a reminder to your phone through [ntfy](https://ntfy.sh). It is optional and off until you set it up.

## Set up

1. Install the ntfy app on your phone and subscribe to a topic.
2. In Agent Reminders, open **Settings › Phone** and fill in:
   - **Server:** your own ntfy server, or the public `https://ntfy.sh` (the default).
   - **Topic:** the same topic you subscribed to. Empty means nothing goes to the phone.
   - **Access token** (optional): for a protected server. It is kept in your login keychain.
   - **Fallback topic URL** (optional): a full topic URL, for example `https://ntfy.sh/<topic>`. Agent Reminders posts there, without the token, when your server cannot be reached. It is kept in your login keychain.
3. Click **Send Test Notification**. "Sent. Check your phone." means it worked.

A topic on a public server is readable by anyone who knows its name. Pick a long random one.

## Which reminders go

Only reminders set to send. New reminders are off.

- In the editor: **Send to phone**.
- From an agent: `--push on` on `add` or `edit`; `--push off` turns it off. `show --json` has `push` and `sends_to_phone`.

An agent can turn a reminder's push on or off. It can never set the server, the topic or the token. When the phone is not set up, the command warns the agent.

## When it sends

| Event | Priority |
|---|---|
| A reminder comes due (with how late, if it is) | Default |
| An automatic run worked | Default |
| An automatic run failed | High |
| A late rule expired the reminder | Low |

Nothing goes while alerts are paused. Urgent priority is never used.

## What the phone gets

The title, the kind of action (reminder, resume a session, new session, command), the folder's name (not its path, and not your home folder) and how late. A late rule that applied is named.

Never the prompt, the command, paths, session ids, the session name, the subject or the notes. Keep secrets out of titles.

Each message ends with a short footer: the sender, the event kind and an event id. It carries no host name.

## Own server or public

- **Own server with a token:** the token is sent only to that server.
- **Public `https://ntfy.sh`:** no token needed; the topic name is the only key.
- **Fallback:** if your server times out (15 seconds) or answers with an error, Agent Reminders posts to the fallback topic URL instead.

See [Troubleshooting](Troubleshooting#phone-push-does-not-arrive) if nothing arrives.
