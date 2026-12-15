# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
the project uses [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-15

### Added
- Snooze button (remind again in 1 minute) on the macOS and Windows pop-ups.
- `skip` / `-Skip` to silence only today's warnings, and `unskip` / `-Unskip` to undo it.
- `--days` / `-Days` to warn only on chosen days of the week.
- `--message` / `-Message` to use your own pop-up text.

## [1.1.0] - 2026-12-15

### Added
- macOS: the warning pop-up has a **Shut Down Now** button next to **OK**.
  **OK** is the default, so a timeout or Return never shuts the Mac down.
- Windows: the warning pop-up offers **Yes = hibernate** / **No = dismiss**
  when hibernation is enabled on the PC. Otherwise it keeps the single **OK**
  button.

### Changed
- License changed from AGPL-3.0-only to MIT.

## [1.0.0] - 2026-11-25

### Added
- Pop-up reminders shown a few minutes before each scheduled power
  switch-over, for macOS (Bash, launchd) and Windows (PowerShell, Task
  Scheduler).
- Daily schedule that persists across reboots, sleep and log-outs, with
  status, test, pause, resume and remove commands.
- Double-click menu launchers for both platforms.
- Persian guide alongside the English one.
- README with badges, and a license (AGPL-3.0-only).

[1.2.0]: https://github.com/CtrlAltDevelop/power_cut/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/CtrlAltDevelop/power_cut/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/CtrlAltDevelop/power_cut/releases/tag/v1.0.0
