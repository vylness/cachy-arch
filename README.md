<p align="center">
  <img src="assets/banner.svg" alt="Cachy Arch by vylness — Fortnite on plain Arch Linux" width="100%">
</p>

<p align="center">
  <a href="https://github.com/vylness/cachy-arch/releases/latest"><img src="https://img.shields.io/github/v/release/vylness/cachy-arch?style=for-the-badge&color=1793D1&label=release" alt="Latest release"></a>
  <a href="https://github.com/vylness/cachy-arch/actions/workflows/shellcheck.yml"><img src="https://img.shields.io/github/actions/workflow/status/vylness/cachy-arch/shellcheck.yml?style=for-the-badge&label=ShellCheck" alt="ShellCheck"></a>
  <a href="https://github.com/vylness/cachy-arch/releases"><img src="https://img.shields.io/github/downloads/vylness/cachy-arch/total?style=for-the-badge&color=00B894" alt="Downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/vylness/cachy-arch?style=for-the-badge&color=6C5CE7" alt="License"></a>
  <a href="https://github.com/vylness/cachy-arch/stargazers"><img src="https://img.shields.io/github/stars/vylness/cachy-arch?style=for-the-badge&color=F1C40F" alt="Stars"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white" alt="Arch Linux">
  <img src="https://img.shields.io/badge/Easy_Anti--Cheat-Linux_v2-00E0B0?style=flat-square" alt="EAC Linux v2">
  <img src="https://img.shields.io/badge/Secure_Boot-sbctl-2EA44F?style=flat-square" alt="Secure Boot with sbctl">
  <img src="https://img.shields.io/badge/boot_loaders-Limine_·_rEFInd_·_GRUB_·_systemd--boot-555?style=flat-square" alt="Boot loaders">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
</p>

<h3 align="center">Fortnite on plain Arch Linux — one script, no reinstall.</h3>

<p align="center">
  <a href="#-quick-start">Quick start</a> ·
  <a href="#%EF%B8%8F-how-it-works">How it works</a> ·
  <a href="#-requirements">Requirements</a> ·
  <a href="#-tested-setups">Tested setups</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="README.ru.md">🇷🇺 Русский</a>
</p>

---

Fortnite's Linux beta runs on **Easy Anti-Cheat Linux v2**, which only trusts boot chains signed by supported distributions. A self-signed Arch install gets:

> *This game only recognizes the Secure Boot keys of supported Linux distributions.*

CachyOS ships a kernel and systemd-boot signed with a key Epic accepts. **Cachy Arch** installs *just those* on your existing Arch, sets up Secure Boot, and gives you a one-click shortcut. Your normal Arch stays exactly as it is.

## ✨ Features

<table>
  <tr>
    <td width="33%"><b>🎮 One click to play</b><br>The <i>Fortnite (Cachy Arch)</i> shortcut reboots into the Fortnite boot — and launches the game once you're there.</td>
    <td width="33%"><b>🛡️ Your Arch stays yours</b><br>Normal boot, kernel and boot loader stay the default. Arch repos keep priority over CachyOS.</td>
    <td width="33%"><b>🔐 Secure Boot handled</b><br>Fresh sbctl keys from Setup Mode, or just adds the CachyOS EAC CA to your existing ones.</td>
  </tr>
  <tr>
    <td><b>🧭 Any boot loader</b><br>Limine, rEFInd and GRUB get their own firmware entry; systemd-boot gets a menu entry.</td>
    <td><b>🔍 Checks before it acts</b><br>UEFI, TPM 2.0, IOMMU, systemd version pin, signatures, <code>eac-status</code>. Asks before every important step.</td>
    <td><b>↩️ Clean uninstall</b><br><code>--check</code> shows the state without changing anything; <code>--uninstall</code> removes it all.</td>
  </tr>
</table>

## 🚀 Quick start

```bash
curl -fLO https://github.com/vylness/cachy-arch/releases/latest/download/cachy-arch.sh
bash cachy-arch.sh --check   # optional: what's already in place — changes nothing
bash cachy-arch.sh           # install — asks before every important step
```

Run it as your **normal user** (not `sudo bash …`) — it asks for sudo itself. Then click **Fortnite (Cachy Arch)** on the desktop or in the app menu.

<details>
<summary><b>Verify the download (optional)</b></summary>

```bash
curl -fLO https://github.com/vylness/cachy-arch/releases/latest/download/cachy-arch.sh.sha256
sha256sum -c cachy-arch.sh.sha256
```
</details>

<details>
<summary><b>What a finished install looks like</b></summary>

```text
==> Checks
  [ OK ] /boot/vmlinuz-linux-cachyos-eac: signed by CachyOS EAC CA only
  [ OK ] /boot/EFI/cachyos-eac/systemd-bootx64.efi: signed by CachyOS EAC CA only

# in the Fortnite boot:
$ sudo eac-status
[ OK ] Secure Boot is enabled
[ OK ] TPM 2.0 found
[ OK ] CachyOS EAC CA is enrolled
[ OK ] lockdown=integrity
[ OK ] Module signatures are enforced
[ OK ] kexec is disabled
[ OK ] IOMMU is enabled
[ OK ] Boot was verified by CachyOS EAC CA
```
</details>

## ⚙️ How it works

<p align="center">
  <img src="assets/how-it-works.svg" alt="Normal boot: firmware → your boot loader → Arch kernel. Fortnite boot: firmware → CachyOS-signed systemd-boot → linux-cachyos-eac → Fortnite with EAC passing." width="100%">
</p>

EAC checks **every** link of the boot chain. If your own boot loader (signed with *your* key) starts the EAC kernel, EAC rejects it — so the Fortnite boot is started straight from the firmware. With systemd-boot as the main loader, it's swapped for the CachyOS-signed build and gets a menu entry instead.

<details>
<summary><b>Step by step</b></summary>

1. Checks UEFI, TPM 2.0, IOMMU, your boot loader and GPU.
2. Adds `[cachyos]` **at the end** of `/etc/pacman.conf` — Arch packages keep priority; only the EAC packages come from CachyOS.
3. Installs `linux-cachyos-eac`, `systemd-boot-cachyos-signed`, `cachyos-eac-signing-key`, `cachyos-settings` (for `eac-status`), sbctl tools, and on NVIDIA the EAC module plus a prebuilt driver for your normal kernel.
4. Secure Boot — Setup Mode: creates sbctl keys, signs your unsigned boot files, enrolls your keys + Microsoft + CachyOS EAC CA. Existing sbctl keys: appends the CachyOS EAC CA to db.
5. Adds the *Cachy Arch (Fortnite)* boot option (firmware entry, or systemd-boot menu entry).
6. If your ESP isn't `/boot`, copies the kernel to the ESP and installs a pacman hook to keep it updated.
7. Installs the launcher `/usr/local/bin/cachy-arch-fortnite` and the **Fortnite (Cachy Arch)** shortcut.
8. Verifies signatures and runs `eac-status`.
</details>

## 📋 Requirements

| What | You need |
|---|---|
| **System** | Arch Linux or an Arch-based distro, x86_64, UEFI boot (not CachyOS — there use `sudo eac-setup`) |
| **Firmware** | **TPM 2.0** (fTPM / PTT) and **IOMMU** (AMD-Vi / VT-d) enabled |
| **Secure Boot** | in **Setup Mode** (keys cleared), or already enabled with **[sbctl](https://github.com/Foxboron/sbctl)** keys. Factory keys? The script tells you how to clear them. |
| **NVIDIA** | RTX / GTX 16xx or newer with the `linux` or `linux-lts` kernel. DKMS drivers (needed for `linux-zen`, `linux-hardened` and GTX 9xx / 10xx) can't be installed next to the Fortnite module. |
| **Heads-up** | BitLocker or TPM-unlocked LUKS: keep the recovery key at hand — new Secure Boot keys change TPM measurements. |

## 🧪 Tested setups

| Setup | Status |
|---|---|
| Limine + mkinitcpio UKI · ESP at `/boot` · sbctl keys · AMD Ryzen iGPU | ✅ Fortnite works |
| Setup Mode (fresh keys) | 🟡 untested |
| rEFInd / GRUB | 🟡 untested |
| systemd-boot as main loader | 🟡 untested |
| ESP at `/efi` or `/boot/efi` | 🟡 untested |
| NVIDIA | 🟡 v1.0.0 could break the normal boot ([#1](https://github.com/vylness/cachy-arch/issues/1)); the v1.0.1 fix is untested on real hardware |

**Tried it?** [Report your setup](https://github.com/vylness/cachy-arch/issues/new/choose) — working or not — with the output of `bash cachy-arch.sh --check`.

## ❓ FAQ

<details>
<summary><b>Can I add the Fortnite boot to my Limine / GRUB / rEFInd menu?</b></summary>

No. It boots, but your own loader (signed with your key) lands in the measured boot chain and EAC rejects it. Use the shortcut, or pick *Cachy Arch (Fortnite)* in the firmware boot menu (F12 / F8 / F11 / Esc). GRUB and rEFInd may auto-detect `linux-cachyos-eac` — don't use that entry for Fortnite.
</details>

<details>
<summary><b><code>eac-status</code> warns "IOMMU is bypassed by the AMD GPU"</b></summary>

That's the kernel default for AMD GPUs. Fortnite works with this warning on the tested machine.
</details>

<details>
<summary><b><code>pacman -Syu</code> complains about <code>systemd-boot-cachyos-signed</code> and <code>systemd</code></b></summary>

The package depends on the exact systemd version. When Arch updates systemd before CachyOS rebuilds it, wait a day or two. Don't force it.
</details>

<details>
<summary><b>VirtualBox / other DKMS modules don't work in the Fortnite boot</b></summary>

Expected — the Fortnite boot enforces module signatures. Use your normal boot for those.
</details>

<details>
<summary><b>NVIDIA: normal Arch has broken graphics or a low resolution after installing</b></summary>

v1.0.0 could let pacman remove `nvidia-open-dkms`, which left the normal kernel without a driver. Install the prebuilt one and reboot: `sudo pacman -Syu nvidia-open` for the `linux` kernel, `sudo pacman -Syu nvidia-open-lts` for `linux-lts`. With v1.0.1, `bash cachy-arch.sh --check` tells you if the driver is missing.
</details>

<details>
<summary><b>Can I sign the EAC kernel with sbctl?</b></summary>

**Never.** The EAC kernel and the CachyOS systemd-boot must carry only the CachyOS signature. The script checks and fixes this.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>

`bash cachy-arch.sh --uninstall`. Your Secure Boot keys and the CA in db stay (harmless); reset keys in the firmware setup to remove them.
</details>

## 🙏 Credits

- [**CachyOS**](https://cachyos.org) — the EAC kernel, signed systemd-boot and the [EAC guide](https://wiki.cachyos.org/configuration/easy_anti_cheat/) this builds on.
- [**sbctl**](https://github.com/Foxboron/sbctl) — Secure Boot key management.

## ⭐ Star history

<a href="https://star-history.com/#vylness/cachy-arch&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=vylness/cachy-arch&type=Date&theme=dark">
    <img alt="Star history" src="https://api.star-history.com/svg?repos=vylness/cachy-arch&type=Date" width="600">
  </picture>
</a>

---

<p align="center">
  Made by <b>vylness</b> · <a href="LICENSE">MIT License</a><br>
  <sub>Unofficial. Not affiliated with CachyOS, Arch Linux or Epic Games. Fortnite and Easy Anti-Cheat are trademarks of Epic Games, Inc.</sub>
</p>
