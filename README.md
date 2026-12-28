# Linux-Monitor Cleaner

> 🇫🇷 **Français** : [Lire la documentation en français (README.fr.md)](README.fr.md)

Official **Tools-Linux** disk cleanup & storage advisor module for **[Linux-Monitor](https://github.com/Tools-Linux/Linux-Monitor-Dashboard)**.

## Features

- **Clear educational breakdown**: classifies server storage into **Safe to clean** (APT cache, orphaned packages, old `systemd` journal logs, stale `/tmp` files, rotated `.gz` logs), **Check before cleaning** (unused Docker images/build cache), and **Do not delete** (explains why `/usr`, `/var/lib`, `/boot`, `/etc`, and `/home` use space and must not be manually wiped).
- **Safe, whitelisted cleanup**: zero arbitrary path deletion — only strictly vetted Linux maintenance operations (`apt-get clean`, `apt-get autoremove`, `journalctl --vacuum-time=7d`, old `/tmp` files, rotated log archives, `docker system prune -f` without touching volumes).
- **Real space reclaimed**: measures freed disk space before and after cleanup, logs every action in the **Audit Log**, and optionally sends a **Discord Embed** summary.
- **One-click installation** from the **Modules** tab or the **Setup Wizard** of Linux-Monitor.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md).

## License

MIT License — see [LICENSE](LICENSE).

Copyright © 2026 **Tools-Linux**.
