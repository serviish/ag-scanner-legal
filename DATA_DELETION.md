# Data Deletion Instructions — AG Scanner (Photo Resize, Scan & PDF)

**App Name:** AG Scanner (`dev.aashishgahlawat.scanner`)  
**Developer / Grievance Officer:** Ashish  
**Applies to:** Current Local-First Release  
**Last Updated:** January 1, 2027

> **No User Accounts or Cloud Databases:** AG Scanner has **no user accounts, no sign-in, no cloud storage, and no developer-managed databases** in this local-first release. Because your files, scans, notes, and settings stay strictly on your device, you can delete them immediately yourself using the steps below.

> **Related Documents:** [Legal & Privacy Hub](https://serviish.github.io/ag-scanner-legal/) · [Privacy Policy (v2.2)](https://serviish.github.io/ag-scanner-legal/PRIVACY_POLICY.html) · [Terms and Conditions (v2.2)](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html)

---

## Quick Summary (Deleted, Kept & Retention Periods)

| Data Type | Where It Is Stored | How It Is Deleted | Retention Period |
| :--- | :--- | :--- | :--- |
| **Individual scans, files, forms, notes, Saved People, presets, signatures, fonts, Saved Links, Book Viewer links** | On your device (app-private database & folders) | Delete individual items inside the App | Kept on your device until you delete it |
| **Cached `app-config.json` status, revision & policy acceptance state** | On your device only (non-personal metadata) | **Clear storage** or **Uninstall** | Kept locally until overwritten or cleared |
| **Temporary cache & expired Temporary Camera photos** | On your device (app cache & `temp_media`) | *More → Device → Clear app temporary files* | Temporary (expired media pruned on cleanup; crash/force-kill leftovers stay until cleared) |
| **Resumable last-printed file (`last_print`)** | On your device (app-private `last_print` folder) | Clear from the Print screen, print another job, or clear app storage / uninstall | Kept until overwritten, cleared, or uninstalled |
| **All app-private data, preferences & Photo Seal key** | On your device (app-private storage & Android Keystore) | **Android Settings → Apps → AG Scanner → Storage → Clear storage**, or uninstall the App | Kept on your device until cleared or uninstalled |
| **Exported files & local `.zip` backups** | User-chosen folders (`Pictures/AGScanner`, `Documents/AGScanner`, `Downloads`, etc.) | Delete manually via your device's **Files** or **Gallery** app | Controlled solely by you |
| **Anonymous `app-config.json` HTTP request logs (IP address)** | GitHub Pages CDN (no personal app data, files, or device IDs sent) | Not stored by developer; cannot be deleted by developer; governed by [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) | Per GitHub's standard CDN log retention |
| **Android OS & Google Play diagnostics** | Managed independently by Android OS / Google Play per device settings | Not stored by developer; cannot be deleted by developer; governed by [Google's Privacy Policy](https://policies.google.com/privacy) | Per Google's retention policies |
| **Support or grievance emails** | Email inbox (`serviishofficial@gmail.com`) | Email `serviishofficial@gmail.com` to request deletion | Retained only as long as needed to resolve your request (or as required by applicable law) |
| **Developer-hosted account / cloud data** | **None** | Not applicable (no accounts or cloud storage) | None |

---

## 1. Delete Specific Items Inside the App
You can remove individual records at any time directly inside AG Scanner:
- Delete saved scans, imported/managed documents, Form Tracker entries (including plain-text Private Notes), Saved People, custom tags, presets, drawn/saved signatures, custom/handwriting fonts, Saved Links, Book Viewer shelf links, or Temporary Camera photos from their respective screens.
- Deleting a Book Viewer shelf link removes only the saved link/metadata inside the App — it does not delete the original PDF stored outside the App.

---

## 2. Clear Temporary Cache & Expired Media
1. Open **AG Scanner**.
2. Go to **More → Device** (*Storage & Device Info*).
3. Tap **Clear app temporary files**.

This removes cached capture/processing/staging files (such as temporary camera captures, editor intermediates, PDF/ZIP working files, share staging files, and print render cache) and prunes expired Temporary Camera photos. If the App crashes or is force-killed mid-operation, temporary working files may remain in private app cache until you run this cleanup or clear app storage. It does **not** delete saved scans, Tracker forms or files, presets, custom fonts, signatures, Saved Links, or the resumable last-printed file.

---

## 3. Clear the Resumable Last-Printed File
To allow interrupted print jobs to resume, AG Scanner stores a copy of the last printed PDF or image in app-private storage (`last_print/resume_source.pdf` or `resume_source.img`). Because it is not part of the app cache, *Clear app temporary files* does not remove it. You can remove it by:
- Clearing the resumable file from the **Print** screen,
- Printing a different file (which overwrites the previous copy), or
- Clearing app storage / uninstalling the App (Step 4).

---

## 4. Delete All App-Private Data (Full Reset or Uninstall)
To permanently erase **all** app-private data from your device (the local Room database `agscanner.db`, imported files in `managed_files`, saved scans in `scanned_docs`, drafts, `temp_media`, saved signatures, custom/handwriting fonts, `last_print`, preferences, local consent records, and cached `app-config.json` status):

- **Option A — Clear Storage (keeps the App installed):**  
  Open **Android Settings → Apps → AG Scanner → Storage → Clear storage** (wording may vary slightly by device/Android version).
- **Option B — Uninstall:**  
  Uninstall **AG Scanner** from your home screen, app drawer, Google Play Store, or **Android Settings → Apps → AG Scanner → Uninstall**.

> **Photo Seal Key Notice:** Clearing app storage or uninstalling AG Scanner permanently destroys the local ECDSA P-256 key stored in Android Keystore for *Photo Seal & Verify*. Previously exported sealed PNG files and their embedded hashes/metadata remain viewable, but original-device fingerprint matching for those PNGs will no longer match after the key is destroyed.

**Automatic OS Backups Disabled:** AG Scanner disables Android cloud backups and Android 12+ device-to-device transfers of app-private data (`android:allowBackup="false"`, `dataExtractionRules`, and `fullBackupContent`), so clearing storage or uninstalling removes app-private data without leaving developer-managed or OS-managed app-data backups behind.

**Withdrawing Consent:** Because this release operates locally without developer servers, clearing app storage or uninstalling the App withdraws consent and stops any further local processing immediately.

---

## 5. Delete Exported Files & Local Backups
Clearing storage or uninstalling the App does **not** remove files you manually exported to shared device storage. Delete them manually using your device's **Files** or **Gallery** app:
- Exported images, PDFs, ZIPs, and sealed PNGs in `Pictures/AGScanner`, `Documents/AGScanner`, `Downloads`, or any custom folder you selected.
- Any local backup `.zip` archives created via **More → Backup** (whether password-encrypted or unencrypted).
- On **Android 7–9**, fallback exports saved to app-private external storage (`Documents/shared_pdf` or `Pictures/AGScanner`) are removed automatically when you clear storage or uninstall the App.

---

## 6. Network Transfers, CDN Logs & Third-Party Scope
- **No developer server deletion needed:** AG Scanner sends no documents, personal data, accounts, or device identifiers to developer servers in this release.
- **Anonymous `app-config.json` check:** When online, the App fetches a static signed config file from GitHub Pages (at most once every 24 hours). GitHub Pages' CDN logs standard HTTP metadata (such as the connecting IP address) independently under the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Because the developer does not receive, store, or have access to these logs, **we cannot delete them on your behalf**.
- **Local Wi-Fi sharing (*Share to Laptop*) & Share Sheet:** Files already downloaded, cached, buffered, or saved on a receiving device, browser, or third-party app selected in Android's Share Sheet must be deleted directly on that device or in that app.
- **Android OS, Google Play & External Services:** Platform diagnostics (such as system crash/ANR reports per your device settings), OEM print services, and external browsers opened via Saved Links or scanned URLs operate independently outside AG Scanner and are governed by their own policies (see the [Google Privacy Policy](https://policies.google.com/privacy)). Because the developer does not receive, store, or have access to these diagnostics, **we cannot delete them on your behalf**.

---

## 7. Delete Support or Grievance Emails
If you voluntarily emailed `serviishofficial@gmail.com` for support, feedback, or a grievance, we retain your email address, message, and any attachments only as long as needed to respond to and resolve your request (or as required by applicable law).

To request deletion of your email correspondence:
1. Send an email to **`serviishofficial@gmail.com`** from the same email address you originally used.
2. Use the subject line: **`Data Deletion Request — AG Scanner`**.
3. Briefly describe the message or email thread you would like deleted. (Please do **not** attach sensitive documents or IDs.)

- **Developer / Grievance Officer:** Ashish
- **Response Timeline:** Acknowledgement within **24 hours**; completion/resolution within **15 days** of receipt.
- **Note:** This request applies only to email correspondence you sent to `serviishofficial@gmail.com`. We cannot access, view, decrypt, or delete local files or password-encrypted backups stored on your device.

---
© 2026-2027 Ashish. All rights reserved.
