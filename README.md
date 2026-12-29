<div align="center">
  <a href="https://medlyf.in">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/medlyf/.github/main/assets/brand-light.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/medlyf/.github/main/assets/brand.svg" />
      <img alt="Medlyf" src="https://raw.githubusercontent.com/medlyf/.github/main/assets/brand.svg" width="260" />
    </picture>
  </a>

  <p><strong>Official Desktop Downloads &amp; Release Hub for Medlyf.</strong></p>

  <p>
    <a href="https://github.com/medlyf/medlyf/releases"><strong>Download Latest Release</strong></a> ·
    <a href="https://medlyf.in"><strong>Official Website</strong></a> ·
    <a href="mailto:hello@medlyf.in"><strong>Support</strong></a>
  </p>

  <p>
    <img alt="Windows" src="https://img.shields.io/badge/Windows-.exe-051F1F?style=flat-square" />
    <img alt="macOS" src="https://img.shields.io/badge/macOS-.dmg-10B981?style=flat-square" />
    <img alt="Mobile" src="https://img.shields.io/badge/Mobile-Play%20Store%20%26%20App%20Store-051F1F?style=flat-square" />
  </p>
</div>

---

## Downloads

This repository hosts official **desktop installers** for **Medlyf** via [GitHub Releases](https://github.com/medlyf/medlyf/releases).

### Desktop Apps (GitHub Releases)

| Platform | Format | Download |
|---|---|---|
| **Windows** | `.exe` installer | [Latest Releases](https://github.com/medlyf/medlyf/releases) |
| **macOS** | `.dmg` installer | [Latest Releases](https://github.com/medlyf/medlyf/releases) |

> Source code is maintained in private repositories. Only official, versioned release installers are published under GitHub Releases.

### Mobile Apps (Android & iOS)

Android and iOS apps are **not** distributed as APKs/IPAs on GitHub Releases. Official store listings *(coming soon — links go live upon launch)*:

| App | Google Play (Android) | App Store (iOS) |
|---|---|---|
| **Medlyf Partner** | [Play Store](https://play.google.com/store/apps/details?id=com.medlyf.partner) | [App Store](https://apps.apple.com/app/id6851029648) |
| **Medlyf Doctor** | [Play Store](https://play.google.com/store/apps/details?id=com.medlyf.doctor) | [App Store](https://apps.apple.com/app/id6851029953) |
| **Medlyf Patient** | [Play Store](https://play.google.com/store/apps/details?id=com.medlyf.patient) | [App Store](https://apps.apple.com/app/id6851030187) |

- **Website:** [https://medlyf.in](https://medlyf.in)
- **Download Page:** [https://medlyf.in/download](https://medlyf.in/download)

---

## Verifying Downloads

Every release includes a `SHA-256` checksum so you can verify that your installer has not been tampered with.

**macOS / Linux:**
```bash
shasum -a 256 <installer-file>
```

**Windows (PowerShell):**
```powershell
Get-FileHash <installer-file> -Algorithm SHA256
```

Compare the output with the checksum listed in the release notes or `checksums.txt` asset for that version.

---

## About Medlyf

**Medlyf** is a connected healthcare ecosystem built for Indian pharmacies, doctor chambers, diagnostic labs, and patients — featuring GST-compliant pharmacy billing, FEFO batch inventory, scheduled drug registers, chamber queues, digital prescriptions, lab reports, and patient medicine reminders.

- **Website:** [https://medlyf.in](https://medlyf.in)
- **Organization:** [https://github.com/medlyf](https://github.com/medlyf)
- **Contact:** [hello@medlyf.in](mailto:hello@medlyf.in)
- **Security:** See [SECURITY.md](./SECURITY.md)

---

<p align="center"><sub>© Medlyf. All rights reserved.</sub></p>
