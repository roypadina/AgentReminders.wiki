# Installation

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary). Agent Reminders is in beta (0.1.0).

## Homebrew (recommended)

```bash
brew install --cask roypadina/tap/agent-reminders
```

The cask also links the `agent-reminders` command into Homebrew's `bin`, so your agents can run it.

## Release zip

Download `AgentReminders.zip` from the [latest release](https://github.com/roypadina/AgentReminders/releases/latest), unzip it and move `AgentReminders.app` to `/Applications`. The `agent-reminders` command is then the app binary: `/Applications/AgentReminders.app/Contents/MacOS/AgentReminders`. To get the short name, link it yourself:

```bash
ln -s /Applications/AgentReminders.app/Contents/MacOS/AgentReminders /usr/local/bin/agent-reminders
```

## First launch (not notarized)

Agent Reminders is signed with a self-made certificate, not notarized, so macOS may block the first launch. Either:

- open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Agent Reminders, or
- clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine /Applications/AgentReminders.app
```

A **Welcome** window then explains where Agent Reminders lives, offers **Set Up Agents…** and offers **Open at Login**. Agent Reminders never adds itself to Login Items silently. You can change it later in **Settings › General**. The Welcome window opens once; **About Agent Reminders…** and the **Agent Reminders Guide** in the menu are always there.

Agent Reminders is a menu-bar app with no Dock icon. Opening it again from `/Applications` shows its window.

## Launch at login

Recommended: Agent Reminders can alert you only while it is open, and it catches up on missed reminders when it starts. Turn on **Open at Login** in **Settings › General**. The app has to be in `/Applications`: elsewhere the setting says "Move Agent Reminders to Applications to open it at login." If macOS asks for approval, click **Allow in Login Items…**.

## Updates

Agent Reminders checks for a new version once a day (Sparkle) and asks before installing it. **Check for Updates…** in the menu checks now, and **Settings › General › Check for updates automatically** turns the daily check off. An update installed this way needs no `xattr` step. Homebrew works too:

```bash
brew upgrade --cask agent-reminders
```

Your reminders and settings are kept. The update check contacts GitHub; see [Permissions](Permissions#what-agent-reminders-contacts).

## Uninstall

1. Remove the agent setup, once per agent: **Settings › Agents › Remove**, or from a terminal:

   ```bash
   agent-reminders setup uninstall --claude
   agent-reminders setup uninstall --codex
   ```

   `--claude` and `--codex` are separate calls. Each removes exactly what `install` added.
2. Quit Agent Reminders.
3. Homebrew: `brew uninstall --cask agent-reminders` (add `--zap` to also remove what the cask lists as its data). Otherwise delete `/Applications/AgentReminders.app`.
4. Delete its data if the cask did not:
   - `~/Library/Application Support/Agent Reminders` (note the space): your reminders, and `runs/` with command output.
   - `~/Library/Preferences/com.padina.agentreminders.plist`
   - the symlink `/usr/local/bin/agent-reminders`, if you made one.
5. If you set up phone notifications with an access token, delete the keychain items:

   ```bash
   security delete-generic-password -s com.padina.agentreminders.ntfy-token
   security delete-generic-password -s com.padina.agentreminders.ntfy-fallback
   ```

   An error "could not be found" means that item was never created.
6. If you turned on Open at Login, it is removed with the app; check **System Settings › General › Login Items & Extensions**.
