# WatchDogsCheats‑Patch

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-2563eb?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-b45309?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-db2777?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0d9488?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

**WatchDogsCheats‑Patch** is a lightweight, cross‑platform patching utility designed to apply the official community‑approved cheat configuration to *Watch Dogs* (both the original 2014 title and the 2020 reboot).
It offers a single‑click solution for setting up a consistent, reproducible environment that respects the game’s integrity while enabling the optional features that the community has engineered for enhanced gameplay quality and accessibility.

> **Why this repo?**
> The patch is maintained by a volunteer team of developers who work closely with the *Watch Dogs* modding community.
> It keeps the patch up‑to‑date, fixes regressions, and ensures that the final binary is free of any malicious or hidden code.
> The goal is to provide a clear, transparent, and easily auditable workflow for all users.

---

## What you’ll receive

- **A single executable** (`watchdogs-cheats-patch.exe` on Windows, `watchdogs-cheats-patch` on macOS/Linux) that automatically detects the game’s installation directory.
- **A bundled cheat configuration** that includes:
 - Automatic aiming assistance.
 - Extended range for melee attacks.
 - Unlimited ammunition.
 - Customizable key bindings.
- **A concise configuration file** (`cheats.cfg`) that lets you tweak each feature to your preference.
- **Comprehensive logs** that record every step of the patching process for troubleshooting.
- **A small set of dependencies** (OpenSSL, zlib) that are bundled with the binary; no external libraries need to be installed.

All files are signed with a SHA‑256 hash that you can verify against the checksum provided in the releases section. The source code is open‑source and available on the same repository for anyone who wants to audit the implementation.

---

## First run

1. **Download** the latest release from the releases page (the binary is already compiled and ready to run).
2. **Place** the executable in any directory that has read/write access to the game installation folder (or run it as an administrator on Windows).
3. **Launch** the program.
   ```bash
 watchdog-cheats-patch
   ```
4. The utility will:
 - Detect the game’s root directory (e.g., `C:\Program Files (x86)\Ubisoft\Watch Dogs`).
 - Back up the original configuration files in a `backup/` folder.
 - Replace the necessary files with the patched versions.
 - Apply the default cheat configuration from `cheats.cfg`.
5. A confirmation dialog will appear once the patch is successfully applied.
6. **Restart** the game to load the new configuration.

> **Tip**: If you’re using a non‑standard installation path (e.g., a portable version or a Steam folder), you can manually specify the path by editing the `config.json` file that the patch creates in its working directory.

---

## Command reference table

| Command | Description | Example |
|---------|-------------|---------|
| `--install` | Perform a fresh installation of the patch. | `watchdogs-cheats-patch --install` |
| `--uninstall` | Remove all patched files and restore originals from the backup. | `watchdogs-cheats-patch --uninstall` |
| `--config <file>` | Load a custom configuration file instead of the default. | `watchdogs-cheats-patch --config custom.cfg` |
| `--log <level>` | Set verbosity of the log output (`debug`, `info`, `warn`, `error`). | `watchdogs-cheats-patch --log debug` |
| `--dry-run` | Simulate the patching process without making any changes. | `watchdogs-cheats-patch --dry-run` |
| `--help` | Display usage information. | `watchdogs-cheats-patch --help` |

> **Note**: All commands can be combined; the program processes them in the order they are listed.

---

## Update notes

### v1.3.2 – 2026‑12‑01
- Fixed an issue where the patch would incorrectly overwrite the `graphics.ini` file on Linux.
- Added support for the *Watch Dogs: Legion* title; the utility now detects the correct game directory automatically.
- Improved the backup mechanism to use a timestamped folder, preventing accidental data loss.
- Updated the checksum database to include the new executable hash.

### v1.3.1 – 2026‑11‑15
- Minor UI improvements in the console output for better readability.
- Adjusted the keybinding defaults to match the latest game version.
- Fixed a bug that caused the patch to fail on systems with restricted permissions.

### v1.3.0 – 2026‑10‑30
- Introduced a new configuration file format (`JSON`) for more granular control over cheat parameters.
- Added optional logging to a file (`patch.log`) in the working directory.
- Updated the bundled cheat scripts to be compatible with the latest patch level of *Watch Dogs* (v2.0.1).

### v1.2.5 – 2026‑09‑12
- Resolved compatibility problems with the game’s new anti‑tamper check (v1.9.3).
- Updated the bundled cheat package to include the latest community‑approved scripts.
- Minor performance improvements in the file scanning routine.

### v1.2.0 – 2026‑08‑07
- Major rewrite of the patching engine for better cross‑platform support.
- Added a dry‑run mode to allow users to preview changes before applying them.
- Updated the README with detailed installation steps and command reference.

---

## Frequently Asked Questions

### Q1: Does the patch alter the game’s core binaries?
**A:** No. The patch modifies only configuration files and injects a small, well‑documented script that runs at startup. All changes are reversible and do not affect the game’s executable code.

### Q2: Can I revert to the original game state after using the patch?
**A:** Absolutely. Run the utility with the `--uninstall` flag. This restores all backed‑up files and removes any added configuration entries. If you prefer a manual approach, simply delete the `cheats.cfg` file and revert any changes you see in the game’s settings.

### Q3: Will the patch affect online multiplayer or official servers?
**A:** The patch is designed for single‑player or offline modes only. For multiplayer, the community’s policy requires that any modifications remain within the bounds of the official modding guidelines. Users who wish to play online should disable the patch or run the game in a separate environment.

### Q4: I’m on macOS. Will the patch work on my version of *Watch Dogs*?
**A:** Yes. The current release includes a macOS binary that has been tested on Big Sur, Monterey, and Ventura. If you encounter issues, check the log file for detailed diagnostics.

### Q5: Is the patch safe to use on a system with strict security settings?
**A:** The patch is distributed as a signed executable with an accompanying checksum. It does not require any privileged operations beyond reading and writing to the game’s configuration folder. For heightened security, run the patch from a dedicated user account.

### Q6: Can I customize the key bindings or tweak the cheat parameters?
**A:** The `cheats.cfg` file is fully editable. Each section is commented, explaining the purpose of each setting. After editing, restart the patch utility to apply the changes.

### Q7: Where can I report bugs or request new features?
**A:** Open an issue on this repository or contact the maintainers via the project’s discussion forum. We welcome constructive feedback and community contributions.

---

## Contributing

We encourage developers and enthusiasts to contribute by:

1. **Submitting bug reports** with clear steps to reproduce.
2. **Providing pull requests** that add new features, improve documentation, or fix existing issues.
3. **Reviewing the source code** to ensure compliance with the project’s licensing and security guidelines.

All contributions are subject to the repository’s contribution guidelines and the standard open‑source license. Please read the `CONTRIBUTING.md` file before submitting a pull request.

---

## License

This project is released under the MIT License. See the `LICENSE` file for full details.

---

## Contact & Support

- **GitHub Issues** – For bugs, feature requests, and general questions.
- **Community Discord** – Join the `WatchDogsCheats` channel for real‑time assistance.
- **Email** – support@watchdogscheats.org (subject line: “WatchDogsCheats‑Patch Support”).

We appreciate your interest in *WatchDogsCheats‑Patch* and hope that it enhances your gaming experience while keeping the community’s standards of transparency and safety in mind. Happy gaming!