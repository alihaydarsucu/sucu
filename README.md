<p align="center">
    <img src="Readme Files/logo.png" alt="sucu Logo" width="150" height="150"/>
</p>

---

**sucu** is a command-line assistant for new Linux users that simplifies access to essential system information, package management, monitoring tools, and basic tutorials. It runs on Arch Linux, Debian/Ubuntu, Fedora, and openSUSE (the package manager is auto-detected via `/etc/os-release`). It provides a structured and user-friendly interface for navigating common administrative tasks in the terminal.

## 🚀 Features

- 🔧 **System Overview**: View host information using `neofetch`, `uptime`, `df`, and more.
- 📈 **Monitoring Tools**: Access live monitoring interfaces (`btop`/`htop`/`top`, `iotop-c`, `nload`).
- 🌐 **Network Info**: Check IP addresses, connectivity, and interface stats.
- 📦 **Package Management**: Simplified access to `pacman`/`apt`/`dnf`/`zypper`, plus `yay`/`paru` on Arch.
- 🧹 **System Maintenance**: Clean orphan packages, cache, and logs with ease.
- 👤 **User and Group Management**: Add, remove, and modify users interactively.
- 🔐 **Security & Permissions**: Inspect user rights, SSH config, firewalls, and sudoers.
- 📚 **Interactive Tutorials**: Learn basic Linux commands and system structure from inside the CLI — step-by-step lessons run in a guarded sandbox (`~/.config/sucu/lab`) with progress tracking, plus a free playground to experiment safely.
- 🩺 **System Doctor**: Diagnose common issues in a one-shot report or an interactive live dashboard (`q`/`r`/`p`/`+`/`-`/`s`/`?` keys) showing CPU, RAM, swap, disk, updates and network in real time.

## ❓ Why sucu ?

New users often feel overwhelmed when transitioning to a command-line-centric Linux distribution due to its minimalism. `sucu` was created as a lightweight, CLI-based companion that offers clarity, ease of use, and helpful shortcuts to everyday system management tasks — all in one script.

It’s not a full-featured desktop environment tool or a system control center. It’s a purposeful, minimal interface to give users an intuitive entry point into their systems without sacrificing transparency or learning opportunity.

## 📸 Screenshot

Below is a preview of the main menu interface:

<p align="center">
    <img src="Readme Files/sucu_main_menu.png" alt="sucu main menu screenshot" width="1000"/>
</p>

## 🧰 Dependencies

**Required (common to all distros):**

- `bash`
- `sudo`
- `util-linux`
- `procps-ng`
- `systemd`
- `iproute2`
- `iputils`
- `shadow`
- `coreutils`
- `gawk`, `sed`, `grep`

Plus a package manager, detected automatically: `pacman` (Arch), `apt` (Debian/Ubuntu), `dnf` (Fedora), or `zypper` (openSUSE).

**Optional (heavy tools with automatic fallbacks):**

- `neofetch` – nicer system overview display
- `btop` / `htop` – live process/CPU monitoring
- `iotop-c` – disk I/O monitoring
- `nload` – network traffic monitoring
- `yay` / `paru` – AUR helper support (Arch only)

The script falls back gracefully when optional tools are missing (e.g. `btop` → `htop` → `top`).

## 📦 Installation

The package is not published to the AUR (or any other repository) yet, so for now you can build or copy the script directly.

### 🐧 Arch Linux (from source with makepkg)

```bash
git clone https://github.com/alihaydarsucu/sucu.git
cd sucu
makepkg -si
```

> AUR package is planned; this section will be updated once it is published.

### 🐧 Debian / Ubuntu / Fedora / openSUSE (manual)

```bash
git clone https://github.com/alihaydarsucu/sucu.git
cd sucu
chmod +x sucu
sudo cp sucu /usr/bin/sucu
```

### 🧪 Test:

```bash
sucu
```

## 🔧 Usage

Once installed, just run:

```bash
sucu
```

Type `sucu` for main menu, or type `sucu [command]` just like the example in the main menu image above. Add `--lang tr` (or `-t`) to see the Turkish versions. Navigation is done by typing numbers or commands. Run `sucu --help` for the full command and option list.

## 🛡️ License

[MITNC-1.0](LICENSE): MIT-style terms for everyone except Anthropic, PBC and its affiliates. This is a source-available license, not an OSI-approved open source license.

## 🤝 Contributing

Issues, feedback, and pull requests are welcome! Please open an [issue](https://github.com/alihaydarsucu/sucu/issues) or create a [PR](https://github.com/alihaydarsucu/sucu/pulls) on GitHub.
