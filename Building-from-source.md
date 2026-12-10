# Building from source

A plain Swift Package (macOS 14+, Swift 6.0 or later), no Xcode project. The release build is a universal arm64 + x86_64 app. Requires Xcode or the Xcode command line tools. Sparkle (in-app updates) is the one package dependency; SwiftPM fetches it.

```bash
git clone https://github.com/roypadina/AgentReminders.git
cd AgentReminders
swift test                       # core logic tests
./build.sh                       # writes dist/AgentReminders.app
rm -rf /Applications/AgentReminders.app && ditto dist/AgentReminders.app /Applications/AgentReminders.app   # menu-bar icons show only for the /Applications copy
open /Applications/AgentReminders.app
```

## Layout

| Path | What |
|---|---|
| `Sources/AgentRemindersCore` | UI-free, tested logic: the reminder model and its states, the reminders file, time parsing, the `agent-reminders` command, launch planning, agent setup, ntfy, keychain access |
| `Sources/AgentReminders` | The SwiftUI/AppKit menu-bar app: status panel, main window, pop-ups, settings, guide |
| `Tests/AgentRemindersCoreTests` | Tests for the core, with fake sessions and folders only |
| `Tests/AgentRemindersScreenshotTests` | Renders the README screenshots and the guide pages (skipped unless `RENDER_DIR=<dir>` is set) |
| `Assets/icons`, `AppIcon.icon` | SVG sources, generated PNG and `AppIcon.icns`, the macOS 26 Liquid Glass icon |
| `Scripts/package_app.sh` | Builds the `.app` bundle (what `build.sh` runs) |
| `Scripts/make_icons.sh` | Regenerates icons from the SVGs (needs `brew install librsvg`) |

## What `package_app.sh` does

1. `swift build -c release` for Apple Silicon and Intel.
2. Creates `dist/AgentReminders.app` with the binary, the Sparkle framework, `Info.plist` (a menu-bar app, so no Dock icon) and the icons. The macOS 26 icon is compiled when Xcode 26 or later is installed; otherwise macOS 26 shows the classic icon.
3. Signs it, nested helpers first, then the app: `AGENT_REMINDERS_SIGN_IDENTITY` if set, else the maintainer's stable identity if it is in your keychain, else ad hoc.

An ad-hoc signature changes on every build. Set `AGENT_REMINDERS_SIGN_IDENTITY` to your own code-signing certificate (Keychain Access › Certificate Assistant › Create a Certificate, type *Code Signing*) if you want a stable signature between builds.

## Release zip

```bash
RELEASE=1 ./build.sh
```

Strips the binary and its paths, signs the same way and writes `dist/AgentReminders.zip` plus its SHA-256, the asset the Homebrew cask downloads. When the maintainer's Sparkle key is in the keychain it also writes `dist/appcast.xml`; without that key, no appcast is made.

## Trying the command without touching your reminders

Point the command at a scratch file:

```bash
swift build
AGENT_REMINDERS_STORE=$TMPDIR/ar-test.json .build/debug/AgentReminders add --title test --in 1h --session-name test --subject "Trying the CLI" --json
```

The binary is both the app and the `agent-reminders` command: started as `agent-reminders`, or with an argument that is a command, it runs the command; started by macOS without one, it opens the app.

## `swift run`

`swift run AgentReminders` is fine for quick checks, but it is not a bundled app: no bundled icons, and login item behavior differs. Use the packaged app for real testing.

## Contributing

See [Feature requests and contributing](Feature-requests-and-contributing) and [CONTRIBUTING.md](https://github.com/roypadina/AgentReminders/blob/main/CONTRIBUTING.md).
