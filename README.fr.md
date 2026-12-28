# Linux-Monitor Cleaner

> 🇬🇧 **English**: [Read the English documentation (README.md)](README.md)

Module officiel **Tools-Linux** de nettoyage disque et guide pédagogique de stockage pour **[Linux-Monitor](https://github.com/Tools-Linux/Linux-Monitor-Dashboard)**.

## Fonctionnalités

- **Classement pédagogique clair** : distingue ce qui est **Sûr à nettoyer** (cache APT, paquets orphelins, anciens journaux `systemd`, fichiers `/tmp` anciens, archives de logs `.gz`), ce qui est **À vérifier** (images/build-cache Docker inutilisés) et ce qu'il **Ne faut PAS supprimer** (explication claire de `/usr`, `/var/lib`, `/boot`, `/etc`, `/home`).
- **Nettoyage strictement encadré** : aucune suppression de chemin arbitraire — uniquement des opérations système sûres et auditées (`apt-get clean`, `apt-get autoremove`, `journalctl --vacuum-time=7d`, anciens `/tmp`, archives `.gz`, `docker system prune -f` sans toucher aux volumes).
- **Mesure réelle de l'espace libéré** + journalisation dans le **Journal d'audit** + notification **Discord (Embed)** optionnelle.
- **Installation en 1 clic** depuis l'onglet **Modules** ou l'assistant de premier démarrage (**Setup**) de Linux-Monitor.

## Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) et [SECURITY.md](SECURITY.md).

## Licence

Licence MIT — voir [LICENSE](LICENSE).

Copyright © 2026 **Tools-Linux**.
