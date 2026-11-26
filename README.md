# iCloud MCP for Home Assistant

Give **Claude** access to your **iCloud Drive** – running 24/7 as a Home Assistant app. No Mac, no password stored, no port opened.

Ask Claude things like *“Find my car insurance policy in iCloud and tell me when it renews”* or *“Summarize the PDFs in Documents/Taxes/2025”*. This works in every Claude chat, in the mobile apps and in scheduled tasks.

[![Support this project](https://img.shields.io/badge/Support-this%20project-ffdd00.svg)](https://paypal.me/jetschin)

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FJetschin%2Fha-icloud-mcp)

## Features

- 📂 List, search (name or glob) and inspect files in iCloud Drive
- 📄 Read PDFs, Word (.docx), Excel (.xlsx), text, CSV, JSON, Markdown
- 🖼️ View scanned PDF pages and photos (including HEIC) as images
- 🔐 Sign-in with Apple 2FA on a page in the HA sidebar. The password is never stored, only the trusted session.
- 🔔 Home Assistant notification when Apple asks for a new confirmation (about every 2 months)
- ✍️ Optional write access: create files and folders, move and rename, optionally limited to released folders. Copy files from your network storage straight into iCloud. Overwriting and deleting are never possible, and every write is logged.
- 🛡️ Read-only by default. Reached through Home Assistant's existing HTTPS address via webhook and `x-api-key` header.
- 🌍 Sign-in page and notifications in English or German

## Installation

1. Click the button above, or go to *Settings → Apps → App store → ⋮ → Repositories* and add `https://github.com/Jetschin/ha-icloud-mcp`.
2. Install **iCloud MCP**.
3. Follow the steps in the app's **Documentation** tab. In short: configure, restart HA once, sign in on the “iCloud” page, then add the connector URL in claude.ai.

Requirements: Home Assistant OS or Supervised (aarch64 or amd64), and Home Assistant reachable from the internet via HTTPS (DuckDNS, Nabu Casa, reverse proxy …). If your Apple account uses Advanced Data Protection, *Access iCloud Data on the Web* must be enabled.

## How it works

```
Claude ──HTTPS──▶ Home Assistant webhook (iCloud MCP Bridge) ──▶ iCloud MCP app ──▶ iCloud
                  100-char random ID + x-api-key header          internal token
```

The app speaks the [Model Context Protocol](https://modelcontextprotocol.io). It uses [pyicloud](https://github.com/timlaing/pyicloud) to talk to iCloud.

## Limitations

- Pages/Numbers/Keynote files can't be read. Export them as PDF/Office.
- Uses Apple's unofficial web API: an Apple change may break it until pyicloud is updated.
- Hardware security keys are not supported, only 6-digit codes.

## Deutsch

Diese App gibt **Claude** Zugriff auf dein **iCloud Drive**. Sie läuft rund um die Uhr auf Home Assistant.

- Claude kann lesen. Mit `allow_write: true` kann Claude außerdem Dateien anlegen, verschieben und umbenennen, auf Wunsch nur in freigegebenen Ordnern (`write_folders`) und direkt vom Netzlaufwerk (`import_root`). Löschen und Überschreiben gehen nie.
- Das Apple-Passwort wird nicht gespeichert.
- Die Anmeldung mit 2FA-Code läuft über eine Seite in der HA-Seitenleiste.
- Anmeldeseite und Benachrichtigungen gibt es auch auf Deutsch, über die Option `language: de`.

Die Anleitung steht im Reiter „Dokumentation“ der App.

## Support

If this app saves you time, a small thank-you is very welcome:

[![Support this project](https://img.shields.io/badge/Support-this%20project-ffdd00.svg)](https://paypal.me/jetschin)

Donation link: [paypal.me/jetschin](https://paypal.me/jetschin)

---

Not affiliated with or endorsed by Apple Inc. or Anthropic. iCloud is a trademark of Apple Inc. MIT licensed.
