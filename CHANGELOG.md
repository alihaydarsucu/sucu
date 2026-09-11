# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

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