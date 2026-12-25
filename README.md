<p align="center">
  <img src="Assets/sgss-notepad-icon.png" alt="SGSS Notepad Icon" width="128" height="128" />
</p>

<h1 align="center">SGSS Notepad (Android)</h1>

<p align="center">
  A free, open-source, privacy-focused Markdown note-taking and to-do application for Android with encrypted notebooks, biometrics, attachments, voice notes, and offline-first storage.
</p>

<p align="center">
  <a href="https://github.com/Walusimbi-Leon/SGSS-Notepad-Android/releases/latest"><strong>Download Latest APK</strong></a> ·
  <a href="https://github.com/Walusimbi-Leon/SGSS-Notepad-Windows"><strong>SGSS Notepad for Windows</strong></a> ·
  <a href="https://donate-to-sgss.pages.dev/"><strong>Donate / Support SGSS</strong></a> ·
  <a href="https://discord.gg/sRdgEJmDwp"><strong>Discord Community</strong></a>
</p>

---

## Overview

**SGSS Notepad** is an offline-first Android notebook app designed to capture notes, to-dos, images, audio memos, and Markdown documents anywhere. Your notes stay stored locally on your device, can be locked with biometric authentication, and can optionally be end-to-end encrypted (E2EE) across your devices.

- **Package ID:** `org.sgss.notepad`
- **Minimum Android Version:** Android 7.0 (API 24)
- **Target Android Version:** Android 16 (API 36)
- **License:** GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)

---

## Features

### Writing & Markdown Support
- **Rich Markdown Editor:** Write notes with checklists, headings, tables, code blocks, links, math formulas (KaTeX), and instant rendered preview.
- **Formatting Toolbar:** Fast one-tap toolbar controls for bold, italic, lists, headings, code, links, attachments, and checkboxes.
- **Voice Notes & Camera Attachments:** Record audio memos, capture photos directly with your camera, or attach files and PDFs from device storage.
- **Share to Notepad:** Send text, links, images, and files directly from other Android apps into a new note.

### Organization & Search
- **Nested Notebooks & Sub-notebooks:** Keep personal, study, and work notes cleanly structured.
- **Tags & Quick Sorting:** Filter by tags, notebooks, or to-do status, and sort by updated date, created date, or title.
- **Fast Full-Text Search:** Search across note titles, bodies, and tags even with thousands of notes offline.
- **To-Do Lists & Reminders:** Track tasks with checkboxes, due dates, and alarm notifications.

### Security, Encryption & Sync
- **Offline-First SQLite Vault:** No mandatory account, no ads, and no tracking.
- **Biometric App Lock:** Protect access to your notes using fingerprint or face unlock.
- **End-to-End Encryption (E2EE):** Encrypt notes and attachments client-side before syncing.
- **Flexible Synchronization:** Sync across devices via Nextcloud, WebDAV, Dropbox, OneDrive, S3-compatible storage, or local filesystem storage.
- **Automatic Conflict Protection & Note History:** Safeguards edits made across multiple devices offline.

### Customization & Polish
- **Light, Dark & High-Contrast Themes:** Designed for comfortable day and night writing.
- **Multi-Language Support:** Translated into dozens of languages worldwide.
- **Adaptive & Material You Icons:** Includes custom circular, adaptive, and monochrome themed launcher icons.
- **Open-Source Plugins Support:** Optional mobile plugin support for extended functionality.

---

## Download & Installation

1. Visit the [Releases page](https://github.com/Walusimbi-Leon/SGSS-Notepad-Android/releases/latest).
2. Download the latest signed **`SGSS-Notepad-Version-*.apk`** file.
3. Open the APK on your Android device and allow installation from your browser or file manager if prompted.

---

## Building from Source

### Prerequisites
- **JDK 20**
- **Node.js** `>= 22.19` (Node 24 recommended)
- **Yarn** `4.17.0` (via Corepack)
- **Android SDK** (Platform 36, Build-Tools 36.0.0, NDK 27.1.12297006)
- `libsecret-1-dev` on Linux

### Build Steps

```bash
git clone https://github.com/Walusimbi-Leon/SGSS-Notepad-Android.git
cd SGSS-Notepad-Android
corepack enable
SKIP_ONENOTE_CONVERTER_BUILD=1 yarn install --no-immutable
cd packages/app-mobile/android
./gradlew assembleRelease --no-daemon
```

### Automated Releases

This repository includes a single manual GitHub Actions workflow (`.github/workflows/build-release-apk.yml`) that builds, signs, verifies (including 16 KB page alignment), and publishes the release APK to GitHub Releases. You can optionally configure these repository secrets for persistent signing keys across updates:

- `SIGNING_KEYSTORE_BASE64`
- `SIGNING_STORE_PASSWORD`
- `SIGNING_KEY_ALIAS`
- `SIGNING_KEY_PASSWORD`

If those secrets are not configured, the workflow generates a fresh RSA-2048 signing keystore automatically.

---

## Connect & Support SGSS

If you enjoy **SGSS Notepad**, please consider supporting development and connecting with the community:

- **Donate / Support Developer:** https://donate-to-sgss.pages.dev/
- **Amazon Author Page:** https://www.amazon.com/author/walusimbileon
- **GitHub:** https://www.github.com/Walusimbi-Leon
- **LinkedIn:** https://www.linkedin.com/in/walusimbileon
- **SGSS on LinkedIn:** https://www.linkedin.com/company/sgss-org
- **Join the community on Discord:** https://discord.gg/sRdgEJmDwp
- **Email:** walusimbileon2@gmail.com

---

## License

**SGSS Notepad** is free and open-source software licensed under the **GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)**. See the [LICENSE](LICENSE) file for full terms.
