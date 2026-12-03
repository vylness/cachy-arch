# Changelog

## v1.0.0 — 2026-12-03

First release.

- One script to set up the CachyOS EAC boot path on plain Arch Linux.
- Works with Limine, rEFInd and GRUB (separate firmware boot entry) and systemd-boot (menu entry).
- Secure Boot from Setup Mode (new sbctl keys) or on top of existing sbctl keys.
- CachyOS repo added at the end of `pacman.conf`; Arch packages keep priority.
- NVIDIA EAC module selection, ESP-not-at-`/boot` support with a pacman sync hook.
- **Fortnite (Cachy Arch)** launcher and desktop shortcut.
- `--check` and `--uninstall` modes.
