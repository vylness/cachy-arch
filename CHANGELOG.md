# Changelog

## v1.0.1 — 2026-12-26

- **NVIDIA: the normal boot keeps its driver.** The Fortnite NVIDIA module conflicts with NVIDIA DKMS packages, so pacman could remove `nvidia-open-dkms` and leave the normal kernel without a driver. The script now installs `nvidia-open` / `nvidia-open-lts` along with it, and stops before changing anything if there is no prebuilt driver for your kernel ([#1](https://github.com/vylness/cachy-arch/issues/1)).
- `--check` reports normal kernels without an NVIDIA driver and shows the fix.
- `--uninstall` offers to install the driver for the normal kernel before it removes the Fortnite one.

## v1.0.0 — 2026-12-03

First release.

- One script to set up the CachyOS EAC boot path on plain Arch Linux.
- Works with Limine, rEFInd and GRUB (separate firmware boot entry) and systemd-boot (menu entry).
- Secure Boot from Setup Mode (new sbctl keys) or on top of existing sbctl keys.
- CachyOS repo added at the end of `pacman.conf`; Arch packages keep priority.
- NVIDIA EAC module selection, ESP-not-at-`/boot` support with a pacman sync hook.
- **Fortnite (Cachy Arch)** launcher and desktop shortcut.
- `--check` and `--uninstall` modes.
