# Ramorie Desktop — Releases

This repository is the **public release & auto-update channel** for **Ramorie Desktop** — a local-first, all-in-one macOS app for tasks, decisions, and AI memory. Everything runs on your Mac; nothing leaves your machine.

> This repo contains **only signed release artifacts** (the `.dmg` and its Ed25519 signature). The application source is not published here.

## Install

1. Download `Ramorie.dmg` from the [latest release](../../releases/latest).
2. Open the DMG and drag **Ramorie.app** onto the **Applications** folder.
3. Eject the disk image, then open **Ramorie** from Applications.

### First launch (unsigned build — macOS blocks it once)

Since macOS 15 Sequoia, right-click → Open no longer works for unsigned apps. Instead:

1. Double-click Ramorie once. macOS shows *"Ramorie" was blocked…* → click **Done**.
2. Open **System Settings → Privacy & Security**, scroll to the Security section, and click **Open Anyway** next to the Ramorie message. Confirm.
3. Ramorie opens normally from then on.

Power-user shortcut:

```
xattr -dr com.apple.quarantine /Applications/Ramorie.app
```

## Updates

Ramorie updates itself. Use **Check for Updates** inside the app — it downloads and verifies the next signed release from this repository automatically. Every release asset is signed with a detached **Ed25519** signature that the app verifies before installing.

## Requirements

- Apple Silicon Mac (arm64)
- macOS 14 or later

---

*Türkçe: Bu depo Ramorie Desktop'un genel sürüm ve otomatik güncelleme kanalıdır. Yalnızca imzalı `.dmg` ve imza dosyası bulunur; kaynak kod burada yayınlanmaz. Kurulum için en son sürümden `Ramorie.dmg` indirin, Applications'a sürükleyin ve ilk açılışta Sistem Ayarları → Gizlilik ve Güvenlik → "Yine de Aç" ile açın. Güncellemeler uygulama içindeki "Check for Updates" ile otomatik gelir.*
