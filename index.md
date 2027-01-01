# AG Scanner — Legal & Privacy Hub

Welcome to the official legal documentation page for **AG Scanner** (Photo Resize, Scan & PDF; Android package `dev.aashishgahlawat.scanner`), developed and published by **Ashish**.

> **Beta Release:** Early-access beta provided on a best-effort, 'as-is' basis for testing. It may contain bugs, crashes, or unexpected behavior. Please back up or export important data regularly.

---

## About AG Scanner

**AG Scanner** is an independent, local-first Android utility for **personal, household, or educational, non-commercial** document, photo, PDF, signature-image, QR/barcode, and bookmark tasks for users aged **18 and above**.

- **No accounts, ads, or developer servers:** Your files, scans, and notes stay on your device. This local-first release has no cloud storage, document uploads, analytics, crash-reporting SDKs, or ad SDKs.
- **Not a government, financial, UPI, or legal-signature app:** AG Scanner is not affiliated with any government agency, exam board, bank, UPI/payment provider, or tax authority, and *Photo Seal*, *Draw Signature*, *Sign & Stamp PDF*, and *PDF Lock* carry **no legal validity**.
- **Network & optional local sharing:** When online, the App makes an anonymous check (at most once every 24 hours) to the signed static `app-config.json` below for app status, updates, and policy versions (GitHub Pages' CDN logs the connecting IP like any website). Optional screen-only *Share to Laptop* transfers selected files strictly over your local Wi-Fi/hotspot using plain unencrypted HTTP.

---

## Documents

- **[Privacy Policy (v2.2)](https://serviish.github.io/ag-scanner-legal/PRIVACY_POLICY.html)** — How AG Scanner handles local data, permissions, caches, Photo Seal keys, backups, the anonymous `app-config.json` check, Play Data Safety summary, DPDP Act 2023 & global scope, retention, and support inquiries.
- **[Terms and Conditions (v2.2)](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html)** — Eligibility (18+ only), independent utility disclaimers, license terms, lawful-order/no-recovery notes, remote status/read-only terms, export compliance, acceptable use, warranties, liability limitations, governing law, and grievance contact.
- **[Data Deletion Instructions](https://serviish.github.io/ag-scanner-legal/DATA_DELETION.html)** — Step-by-step guide to deleting records, caches, the last-printed file, exported files, all app-private data, or voluntary support emails (no user accounts or cloud databases).
- **[Release Notes](https://serviish.github.io/ag-scanner-legal/RELEASES.html)** — App version history and release notes for AG Scanner.

---

## At a Glance

| Field | Details |
| --- | --- |
| **Application Name** | AG Scanner (Photo Resize, Scan & PDF) |
| **Android Package ID** | `dev.aashishgahlawat.scanner` |
| **Developer / Data Fiduciary / Grievance Officer** | Ashish |
| **Policy & Terms Version** | 2.2 (Effective & Last Updated January 1, 2027) |
| **Audience** | Strictly **18+ only** |
| **Developer Backend / Ads** | No user accounts, cloud storage, or ads in this local-first release (anonymous ≤1x/24h signed `app-config.json` check on GitHub Pages; optional screen-only local plain-HTTP *Share to Laptop*) |
| **Signed Status File** | [`app-config.json`](https://serviish.github.io/ag-scanner-legal/app-config.json) (ECDSA P-256 signed static config) |
| **Grievance / Support Email** | `serviishofficial@gmail.com` |
| **Grievance SLA** | Acknowledgement within **24 hours**; resolution within **15 days** |
| **Governing Law & Venue** | Laws of **India** — competent courts in **Sonipat, Haryana, India** |

---

## Play Data Safety Summary (Current Local-First Release)

| Question | AG Scanner |
| :--- | :--- |
| **Data Collected** | **None by the App*** — no accounts, document uploads, analytics, or telemetry SDKs bundled. |
| **Data Shared** | **None by the App*** — no user data sold or shared with third parties by the App. |
| **Encrypted in Transit** | **Yes (HTTPS)** for the anonymous `app-config.json` check.* |

*\*Exceptions & third-party scope: (1) Fetching `app-config.json` sends no personal data, files, or device IDs, but GitHub Pages' CDN logs the connecting IP address like any website; (2) optional **Share to Laptop** transfers selected files strictly over your local Wi-Fi/hotspot using plain unencrypted HTTP; (3) voluntary support or grievance emails sent to `serviishofficial@gmail.com` are handled solely to respond to and resolve your request (or as required by applicable law); and (4) independent handling/diagnostics by **Android OS**, **Google Play** (system crash/ANR reports per your device settings), **OEM print services**, **external browsers**, or **Share Sheet apps** are outside the App and governed by their own policies.*

---

## Data Deletion

AG Scanner has **no developer-managed user accounts or cloud databases**:
- **Records & cache:** Delete items in the App, clear temporary files and expired Temporary Camera media via *More → Device → Clear app temporary files*, and clear the resumable last-printed file from the Print screen.
- **All app-private data:** Clear app storage in **Android Settings → Apps → AG Scanner → Storage → Clear storage**, or uninstall AG Scanner. Note: clearing storage or uninstalling destroys the local Android Keystore key used for *Photo Seal*, which breaks original-device fingerprint matching for previously sealed PNGs (existing PNG files and embedded hashes remain viewable).
- **Exported files:** Remove manually exported files in `Pictures/AGScanner`, `Documents/AGScanner`, `Downloads`, or other chosen folders via your device's Files or Gallery app.

For full step-by-step instructions (including local backups, third-party scope, and support email deletion), see **[Data Deletion Instructions](https://serviish.github.io/ag-scanner-legal/DATA_DELETION.html)**.

---
© 2026-2027 Ashish. All rights reserved.
