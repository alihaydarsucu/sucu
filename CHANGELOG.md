# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased] - 2026-09-12

### Added
- `sistem-bilgisi` no longer depends on neofetch/fastfetch; it now shows a
  local, fully localized table (hostname, kernel, CPU model, architecture,
  logged-in user) followed by system status, resource usage, temperature and
  internet connectivity.
- `disk-bilgisi` previews package-cache size before cleaning and shows a
  localized usage summary (total, root, fullest partition) with color-coded
  percentages.
- `güvenlik-kontrol` prints a short localized "what will be checked" summary
  (pending updates, open ports, SSH root login, firewall) before the full scan.
- `güncelleme-kontrol` shows the count of pending package updates (localized)
  before the update check completes.
- `sistem-temizle` estimates and confirms the amount of package-cache space
  that would be reclaimed before clearing.

### Fixed
- Tutorial lessons no longer print the expected command up front; it is shown
  only as a hint on blank input or after a wrong attempt.
- `Esc` and `q` now respond immediately at the `sucu-lab>` prompt (shared raw
  line reader with backspace support) and `Esc` no longer marks the topic as
  complete when the lesson is abandoned.
- Remaining Turkish-only UI strings (lesson headers, step counters, live
  dashboard gauges and status lines) are now translated in English mode.
- `doctor` is back to a one-shot static report by default; the live dashboard
  runs only with `doctor --live` (or `-l`) and falls back to the static report
  when no terminal is available.
- The live doctor title now shows the `SUCU` branding and a widely-supported
  stethoscope glyph (`⚕`) instead of an emoji that many terminals fail to
  render.

## [0.5.0] - 2026-09-12

### Added
- Menu help: every main-menu item now shows a short description; a `help`
  option (16 / `h` / `help` / `yardim`) prints descriptions, the command list
  and a quick-start block; `sucu help` works directly from the shell.
- Unified keyboard grammar: `Enter`/`Esc`/`q`/`Ctrl+D`/`?` across the menu
  gate, submenus and interactive flows; `?` shows the shortcut list, submenus
  print a footer hint line, and `q` quits without discarding the output.
- Confirmation prompts (safe default is no) before `update`, `clean 2/3` and
  `restore`; `Esc` cancels interactive `read_safe` inputs and pkg retry loops.
- Tutorial rework (A+B): a real sandbox under `~/.config/sucu/lab` with a
  command guard (blocks system/admin commands, dangerous `rm` and fork-bomb
  patterns), step-by-step guided lessons with self-checking and per-topic
  progress tracking, plus a free playground (`0` / `d`) to experiment inside
  the sandbox; non-interactive runs keep the previous static topic view.
- `doctor --live`: an interactive TTY-gated live dashboard (CPU/RAM/swap/disk
  gauges, load, pending updates, failed services, process count, top
  processes and live network throughput) with `q`/`r`/`p`/`+/-`/`s`/`?` keys;
  non-TTY runs still print the one-shot health report.

### Fixed
- Pressing a key after a menu command no longer clears its output and drops
  the user back at the main menu; output is kept until the user chooses to
  leave.
- `.SRCINFO` `pkgver` line kept aligned with the AUR metadata format.

## [0.4.0] - 2026-09-11

### Added
- Multi-distro support: package manager auto-detected via `/etc/os-release`
  (`pacman`, `apt`, `dnf`, `zypper`) with per-distro commands for update,
  install, remove, search, clean and diagnostics.
- Turkish command aliases now switch the interface language to Turkish
  automatically (explicit `--lang en`/`-tr` still overrides).
- `backup` / `restore` commands: snapshot the installed package list plus
  SUCU configuration; restore re-installs packages (with confirmation).
- `update-check` command and optional auto-update notification at startup
  (7-day cache, checks GitHub latest release).
- `doctor` now also checks: load average vs core count, swap usage, disk
  inode usage and uptime (reboot recommendation after 30 days).
- Logging: level filtering (`SUCU_LOG_LEVEL=debug|info|silent`) and
  automatic rotation at 512 KB (`.1`/`.2`).

### Fixed
- Input sanitization: empty input, control characters and shell
  metacharacters are rejected in interactive prompts (`sanitize_input`,
  `strict_name`); `--` separators used before user/package arguments.
- User creation now prompts for a password instead of leaving the new
  account locked.
- SSH root-login check respects `sshd_config.d` include files.
- Firewall check covers ufw, firewalld, nftables and iptables.
- Passwordless-sudo check also scans `/etc/sudoers.d/`.
- RAM reporting: memory was divided by 1024 and labeled GB (actually MB);
  now correctly divided by 1048576.
- Memory/disk/CPU values read safely (no unquoted expansion).
- Removed dead code (`loading_animation`, unused icons/strings).
- ShellCheck-clean (all findings fixed or justified with directives).

## [0.3.0]
- Added `cmd_system_doctor` (disk, RAM, failed services, update count).
- Added numbered submenus for monitoring, cleaning, user and service
  management, package management and the tutorial.

## [0.2.0]
- Added interactive tutorials for Linux beginners.
- Added network info, disk info and security checks.

## [0.1.0]
- Initial release: single Bash script with main menu, system info,
  package management and a Turkish/English interface.