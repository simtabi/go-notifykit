# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **Any helper failure falls back to `osascript` once.** The macOS fallback ran only when macOS refused the notifier
  app (exit 3). A helper that would not launch, crashed, gave up after two minutes (exit 4) or exited with any other
  status showed nothing. Now each of those shows the notification once through `osascript`, while desktop delivery is
  on (never under `go test` or in CI). When both fail, the helper's error and `osascript`'s come back joined, and a
  refusal is still `ErrDenied`. `Result.Backend` names the backend that delivered it, so a fallback reads
  `osascript`. A helper still waiting on the permission prompt at `Timeout` stays `Pending` and does not fall back,
  since it posts once the user answers.

## [0.1.1] - 2026-11-17

### Fixed

- **A ping waits for a slow delivery.** Five seconds covered reading the message, delivering it and answering, so a
  ping to a process whose first macOS send was still building its notifier app (5 to 9 seconds from a launchd agent)
  answered `no answer … i/o timeout` while the notification still showed. Each message still has five seconds; the
  delivery now has up to a minute.

## [0.1.0] - 2026-11-16

The first release. Desktop notifications for Go programs under the program's own name and icon
(a macOS helper app, `notify-send`, a Windows toast), silent under tests and CI, with a
token-guarded local ping socket and a shared `notify` command.

### Changed

- **No third-party notifier is ever used.** On macOS the chain is the app's own
  helper, then `osascript`, which macOS provides. A test fails if any automatic
  fallback names a program the app does not ship or the OS does not provide.

### Removed

- **The `terminal-notifier` backend**, on the owner's decision of 2026-11-08
  ("add no third-party notifier dependency"). It was first taken out of the
  automatic chain and deprecated (#4); it never shipped in a release.
  `NOTIFYKIT_BACKEND=terminal-notifier` is now an unknown-backend error.

### Security

- **The installed helper app is verified, not trusted** (O-03, found in sange's
  security review). Its stamp file is gone: each process signs a fresh copy at
  start and replaces the installed app if any file differs, and every
  notification re-checks the notifier against the bytes signed at start, so a
  notifier swapped in by another process never runs. The helper app, the icon and
  their directories are now user-only (`0700`/`0600`).
- **No notification text can be read as a command-line option** (O-04).
  osascript parses options from its arguments; a title, subtitle or body
  starting with `-` now gets an invisible word joiner in front.

### Added

- **Notifications under the program's own name and icon.** On macOS the first
  `Send` assembles `<AppName> Notifier.app` from an embedded universal notifier,
  signs it ad hoc, registers it with LaunchServices and posts through
  `UNUserNotificationCenter`, so a banner no longer says "Script Editor". It falls
  back to `osascript`. Linux and the BSDs use
  `notify-send` with the app's icon; Windows uses a PowerShell toast.
- **Silent under tests and in CI.** Desktop delivery is off under `go test` and
  when `CI` is set, unless `NOTIFYKIT_DESKTOP=1`. Per-app switches
  (`<PREFIX>_NOTIFY_DESKTOP`, `<PREFIX>_NOTIFY_BACKEND`) and `Config.Disabled`
  sit above the global ones. A `Recorder` backend lets tests assert on what would
  have been shown.
- **One banner per event.** `Group` and `MinInterval` suppress repeats; on macOS
  a newer banner in a group replaces the older one.
- **A secure ping channel.** `Listen` serves a user-only Unix socket in the state
  directory (`0700` directory, `0600` socket and token) and requires a token
  written fresh on every start; `Ping` sends one bounded JSON message to it.
- **A shared `notify` command.** `RunCLI` gives every app `notify send`,
  `notify ping` and `notify doctor`.
- **First run reports `Result.Pending`** while macOS shows its permission
  prompt, rather than an error.
- **Per-notification content with defaults**, merged from sange's helper: a
  title (default: the app name), body, subtitle, an `Icon` image (default: the
  app's icon), a `Group`, and an `Open` click action, the same in the Go API,
  `notify send --title/--message --body/--description --icon --open` and over
  `Listen`.
- **Click-to-open.** The macOS helper is now a small app that receives the click,
  checks the action again and runs this program's own executable (no shell) or
  opens a loopback `http(s)` URL; nothing else.
- **Safe images.** An `Icon` must be an absolute, non-symlink regular file of at
  most 10 MB whose content is PNG, JPEG or GIF; it is copied into the state
  directory first, because macOS moves attached files.
- **"Not allowed" is retried.** The helper app is registered with LaunchServices
  again and the notification retried once before falling back to `osascript`.
- **`Config.BundleID`** keeps an existing helper app's notification permission.
- **Bidirectional overrides and other invisible format characters** are dropped
  from every text field.
