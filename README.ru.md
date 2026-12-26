<p align="center">
  <img src="assets/banner.svg" alt="Cachy Arch by vylness — Fortnite на обычном Arch Linux" width="100%">
</p>

<p align="center">
  <a href="https://github.com/vylness/cachy-arch/releases/latest"><img src="https://img.shields.io/github/v/release/vylness/cachy-arch?style=for-the-badge&color=1793D1&label=release" alt="Последний релиз"></a>
  <a href="https://github.com/vylness/cachy-arch/actions/workflows/shellcheck.yml"><img src="https://img.shields.io/github/actions/workflow/status/vylness/cachy-arch/shellcheck.yml?style=for-the-badge&label=ShellCheck" alt="ShellCheck"></a>
  <a href="https://github.com/vylness/cachy-arch/releases"><img src="https://img.shields.io/github/downloads/vylness/cachy-arch/total?style=for-the-badge&color=00B894" alt="Загрузки"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/vylness/cachy-arch?style=for-the-badge&color=6C5CE7" alt="Лицензия"></a>
  <a href="https://github.com/vylness/cachy-arch/stargazers"><img src="https://img.shields.io/github/stars/vylness/cachy-arch?style=for-the-badge&color=F1C40F" alt="Звёзды"></a>
</p>

<h3 align="center">Fortnite на обычном Arch Linux — один скрипт, без переустановки.</h3>

<p align="center">
  <a href="#-быстрый-старт">Быстрый старт</a> ·
  <a href="#%EF%B8%8F-как-это-работает">Как это работает</a> ·
  <a href="#-требования">Требования</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="README.md">🇬🇧 English</a>
</p>

---

Бета Fortnite для Linux работает на **Easy Anti-Cheat Linux v2**, а он доверяет только цепочке загрузки, подписанной ключами поддерживаемых дистрибутивов. На Arch с собственными ключами игра пишет:

> *This game only recognizes the Secure Boot keys of supported Linux distributions.*

У CachyOS есть ядро и systemd-boot, подписанные ключом, который принимает Epic. **Cachy Arch** ставит на твой Arch *только их*, настраивает Secure Boot и добавляет ярлык. Обычный Arch остаётся как был.

## ✨ Возможности

<table>
  <tr>
    <td width="33%"><b>🎮 Играть в один клик</b><br>Ярлык <i>Fortnite (Cachy Arch)</i> перезагружает в режим Fortnite, а там запускает игру.</td>
    <td width="33%"><b>🛡️ Твой Arch не трогается</b><br>Обычная загрузка, ядро и загрузчик остаются по умолчанию. Репозитории Arch важнее CachyOS.</td>
    <td width="33%"><b>🔐 Secure Boot настраивается сам</b><br>Новые ключи sbctl из Setup Mode или просто добавление сертификата CachyOS EAC CA к твоим.</td>
  </tr>
  <tr>
    <td><b>🧭 Любой загрузчик</b><br>Limine, rEFInd и GRUB получают отдельный пункт в прошивке, systemd-boot — пункт в меню.</td>
    <td><b>🔍 Сначала проверяет</b><br>UEFI, TPM 2.0, IOMMU, версию systemd, подписи, <code>eac-status</code>. Спрашивает перед каждым важным шагом.</td>
    <td><b>↩️ Чистое удаление</b><br><code>--check</code> показывает состояние, ничего не меняя; <code>--uninstall</code> убирает всё.</td>
  </tr>
</table>

## 🚀 Быстрый старт

```bash
curl -fLO https://github.com/vylness/cachy-arch/releases/latest/download/cachy-arch.sh
bash cachy-arch.sh --check   # по желанию: что уже настроено — ничего не меняет
bash cachy-arch.sh           # установка — спрашивает перед каждым важным шагом
```

Запускай **от обычного пользователя** (не `sudo bash …`), пароль sudo скрипт спросит сам. Потом нажми ярлык **Fortnite (Cachy Arch)** на рабочем столе или в меню.

<details>
<summary><b>Проверить загруженный файл (по желанию)</b></summary>

```bash
curl -fLO https://github.com/vylness/cachy-arch/releases/latest/download/cachy-arch.sh.sha256
sha256sum -c cachy-arch.sh.sha256
```
</details>

## ⚙️ Как это работает

<p align="center">
  <img src="assets/how-it-works.svg" alt="Обычная загрузка: прошивка → твой загрузчик → ядро Arch. Режим Fortnite: прошивка → systemd-boot с подписью CachyOS → linux-cachyos-eac → Fortnite, проверка EAC пройдена." width="100%">
</p>

EAC проверяет **каждое** звено цепочки загрузки. Если ядро EAC запустит твой загрузчик (подписанный *твоим* ключом), EAC откажет. Поэтому режим Fortnite запускается прямо из прошивки. Если основной загрузчик — systemd-boot, он заменяется версией с подписью CachyOS, и в его меню появляется пункт Fortnite.

## 📋 Требования

| Что | Нужно |
|---|---|
| **Система** | Arch Linux или дистрибутив на его основе, x86_64, загрузка UEFI (не CachyOS — там `sudo eac-setup`) |
| **Прошивка** | включены **TPM 2.0** (fTPM / PTT) и **IOMMU** (AMD-Vi / VT-d) |
| **Secure Boot** | в режиме **Setup Mode** (ключи стёрты) или уже включён с ключами **[sbctl](https://github.com/Foxboron/sbctl)**. Заводские ключи? Скрипт подскажет, как их стереть. |
| **NVIDIA** | RTX / GTX 16xx или новее и ядро `linux` или `linux-lts`. Драйверы DKMS (нужны для `linux-zen`, `linux-hardened` и GTX 9xx / 10xx) нельзя поставить вместе с модулем для Fortnite. |
| **Важно** | BitLocker или LUKS с разблокировкой через TPM: держи ключ восстановления под рукой — новые ключи Secure Boot меняют измерения TPM. |

## 🧪 Проверенные конфигурации

| Конфигурация | Статус |
|---|---|
| Limine + UKI от mkinitcpio · ESP в `/boot` · ключи sbctl · встроенная графика AMD Ryzen | ✅ Fortnite работает |
| Setup Mode (новые ключи) | 🟡 не проверено |
| rEFInd / GRUB | 🟡 не проверено |
| systemd-boot как основной загрузчик | 🟡 не проверено |
| ESP в `/efi` или `/boot/efi` | 🟡 не проверено |
| NVIDIA | 🟡 v1.0.0 могла сломать обычную загрузку ([#1](https://github.com/vylness/cachy-arch/issues/1)); исправление в v1.0.1 на реальном железе не проверено |

**Попробовал?** [Расскажи о своей системе](https://github.com/vylness/cachy-arch/issues/new/choose) — получилось или нет — и приложи вывод `bash cachy-arch.sh --check`.

## ❓ FAQ

<details>
<summary><b>Можно добавить режим Fortnite в меню Limine / GRUB / rEFInd?</b></summary>

Нет. Он загрузится, но твой загрузчик попадёт в цепочку загрузки, и EAC откажет. Пользуйся ярлыком или выбери *Cachy Arch (Fortnite)* в меню загрузки прошивки (F12 / F8 / F11 / Esc).
</details>

<details>
<summary><b><code>eac-status</code> пишет «IOMMU is bypassed by the AMD GPU»</b></summary>

Так ядро по умолчанию делает для видеокарт AMD. На проверенной машине Fortnite с этим предупреждением работает.
</details>

<details>
<summary><b><code>pacman -Syu</code> ругается на <code>systemd-boot-cachyos-signed</code> и <code>systemd</code></b></summary>

Пакет привязан к точной версии systemd. Если Arch обновил systemd раньше CachyOS, подожди день-два. Принудительно не ставь.
</details>

<details>
<summary><b>NVIDIA: после установки в обычном Arch сломана графика или низкое разрешение</b></summary>

При установке v1.0.0 pacman мог удалить `nvidia-open-dkms`, и обычное ядро оставалось без драйвера. Поставь готовый драйвер и перезагрузись: `sudo pacman -Syu nvidia-open` для ядра `linux`, `sudo pacman -Syu nvidia-open-lts` для `linux-lts`. В v1.0.1 команда `bash cachy-arch.sh --check` покажет, если драйвера нет.
</details>

<details>
<summary><b>Как удалить?</b></summary>

`bash cachy-arch.sh --uninstall`. Твои ключи Secure Boot и сертификат в db останутся (это безопасно); чтобы убрать их, сбрось ключи в настройках прошивки.
</details>

---

<p align="center">
  Сделал <b>vylness</b> · <a href="LICENSE">Лицензия MIT</a><br>
  <sub>Неофициальный проект. Не связан с CachyOS, Arch Linux и Epic Games. Fortnite и Easy Anti-Cheat — товарные знаки Epic Games, Inc.</sub>
</p>
