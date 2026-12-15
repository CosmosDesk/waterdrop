# Water Drop

**A private, local-network companion for Android and desktop.**
Share files, sync clipboard content, cast your screen, and connect your phone to a browser—without uploading data to a cloud server.

**Status:** Beta · **Platform:** Android · **Web access:** Local port `8787`

[![Download Water Drop Beta](https://img.shields.io/badge/Download-Water%20Drop%20Beta-b7264f?style=for-the-badge&logo=android)](https://github.com/amansharma526/waterdrop/releases/latest)

> **Beta notice:** Water Drop is under active development. Feature behavior and browser/device compatibility may vary.

---

## Download

1. Open the [latest release](https://github.com/amansharma526/waterdrop/releases/latest).
2. Download `waterdrop.apk`.
3. Enable installation from trusted unknown sources if Android asks.
4. Open Water Drop and follow the on-device setup.

The repository also provides `web-info.txt` for the current beta setup.

## Why Water Drop

| Feature | What it does |
| --- | --- |
| File and folder sharing | Transfer content between connected Android and desktop devices over the local network |
| Clipboard sync | Send text to the paired browser and keep recent clipboard history |
| Webcam and screen cast | Use the phone as a wireless webcam or enlarge and cast its screen |
| Calls and messages | Browse contacts and interact with call, message, and notification data |
| Notification sync | View Android notifications and their app icons in the dashboard |
| Cosmos UI | Switch between high-contrast Cosmos Black/White and AMOLED themes |

## Local-first connection

Water Drop is designed to work across devices on the same network:

1. Enable your phone hotspot or connect the phone and computer to the same Wi-Fi.
2. Open Water Drop and scan the QR code.
3. Open the displayed local address on port `8787`.
4. Keep both devices on the network while using the app.

## Privacy

Water Drop uses local network communication. It is not presented as a cloud file-sync service.

Before granting Android permissions, review the app's purpose and device-specific permission prompts. Features such as notifications, calls, messages, screen casting, and webcam access require the appropriate Android permissions.

## Known limitations

This beta may encounter:

- Android permission differences across device manufacturers
- Notification or background-process restrictions
- Browser and WebRTC compatibility issues
- Local-network discovery problems caused by hotspot, VPN, firewall, or router settings
- Device-specific call, message, webcam, or screen-casting behavior

## Closed source

Water Drop is proprietary software. This repository provides public beta releases and documentation; source code is not included and remains private.

Do not redistribute modified APKs or claim proprietary code or branding as your own.

## Feedback

Found a bug or have a feature request? Join the community:

- **Telegram:** [t.me/cosmosdesk](https://t.me/cosmosdesk)
- **Instagram:** [@cosmosdesk](https://www.instagram.com/cosmosdesk)
