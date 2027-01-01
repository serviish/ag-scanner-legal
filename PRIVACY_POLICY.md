# Privacy Policy — AG Scanner (Photo Resize, Scan & PDF)

**App Name:** AG Scanner (`dev.aashishgahlawat.scanner`)  
**Developer / Data Fiduciary:** Ashish  
**Policy Version:** 2.2  
**Effective Date:** January 1, 2027  
**Last Updated:** January 1, 2027  

> **Beta Release:** Early-access beta provided on a best-effort, 'as-is' basis for testing. It may contain bugs, crashes, or unexpected behavior. Please back up or export important data regularly.

This Privacy Policy explains how **AG Scanner** ("the App") handles information when you use it. AG Scanner is a **local-first** personal document, photo, PDF, signature-image, QR/barcode, and bookmark utility with optional local network sharing, external web links, and a lightweight daily status/policy-version check.

> **Companion Documents:** Please also visit our [Legal & Privacy Hub](https://serviish.github.io/ag-scanner-legal/) and read our [Terms and Conditions](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html) and [Data Deletion Instructions](https://serviish.github.io/ag-scanner-legal/DATA_DELETION.html).

### Play Data Safety Summary (Current Local-First Release)

| Category | Collected by Developer? | Shared with Third Parties / SDKs? | Purpose & Notes |
| :--- | :--- | :--- | :--- |
| **Personal info** (no user accounts; optional Saved People / Form Tracker fields entered locally) | **No**\* | **No**\* | Stored strictly on-device in local storage (or inside user-exported local `.zip` backups) |
| **Photos / Videos / Documents / PDFs** | **No** | **No**\* (unless user initiates *Share to Laptop* or Share Sheet) | Processed locally on-device; exported only to user-chosen folders or user-initiated shares |
| **Audio / Location / Contacts permission** | **No** | **No** | Not requested or accessed (`CAMERA`, `INTERNET`, `ACCESS_NETWORK_STATE`, optional `POST_NOTIFICATIONS`, and `RECEIVE_BOOT_COMPLETED` only) |
| **Device or other IDs / Analytics / Ad ID / Crash Logs** | **No** (by developer) | No ad, analytics, or ML Kit SDKs bundled; OS/Play diagnostics per device settings\* | This release bundles no telemetry SDKs |
| **Network request — Static status file (`app-config.json`)** | **No** (no personal data, files, or device IDs sent) | Standard CDN IP logging by GitHub Pages on HTTPS `GET`\* | Anonymous foreground check (≤1x/24h, encrypted in transit via HTTPS) for signed app status, feature flags, update metadata, and policy/terms versions |
| **System Clipboard (user-initiated Copy / Paste)** | **No** (never logged or sent off-device) | **No** | Local copy/paste actions only when tapped; no background clipboard monitoring (see Section 3) |

*\*Exceptions & third-party scope: (1) Fetching `app-config.json` sends no personal data, files, or device IDs, but GitHub Pages' CDN logs the connecting IP address like any website; (2) optional **Share to Laptop** transfers selected files strictly over your local Wi-Fi/hotspot using plain unencrypted HTTP (see Section 2); (3) voluntary support or grievance emails sent to `serviishofficial@gmail.com` are handled separately (see Section 10); and (4) independent collection/diagnostics by **Android OS**, **Google Play** (e.g., system crash/ANR reports per your device settings), **OEM print services**, **external browsers**, or **Share Sheet apps** are governed by their own policies (see Section 2 & Section 8).*

---

## 1. Independent Utility — No Government, Banking, or UPI/Payment Affiliation
AG Scanner is an independent private utility for resizing photos, editing images, creating collages and passport print sheets, drawing signatures, creating custom handwriting fonts, scanning documents, running on-device OCR, inspecting QR/barcodes and metadata, sealing photos locally, managing PDFs and ZIP archives, tracking personal forms/deadlines, printing, and saving website bookmarks.

- **Not a Government App:** The App is **not** affiliated with, endorsed by, sponsored by, or connected to any government body, examination board, university, court, or official portal. All built-in dimension presets are general convenience templates only.
- **Not a Financial, Banking, UPI, or Payment App:** The App is **not** a financial institution or service, bank, wallet, lender, payment processor, tax/accounting tool, **UPI app**, payment-scanning app, or NPCI-affiliated service. It **does not execute, initiate, process, confirm, or verify money transfers or payee identities**. Form Tracker's numeric *Fee* field, *"Pending Payment"* status, and *"Application Receipt"* category tag are strictly manual personal notes with zero payment processing.
- **No Legal Validity for Seals, Signatures, or Stamps:** *Photo Seal & Verify* uses a local device key for basic file-consistency checks only — it is **not** government notarization, legal evidence, or statutory authentication. *Draw Signature* creates manual signature images only, and *Sign & Stamp PDF* applies visual image/text overlays only — neither creates a legally binding digital/electronic signature (eSign/DSC).
- **Your Responsibility for Third-Party Content:** You are solely responsible for ensuring you have the legal right and consent to scan, edit, redact, sign, seal, store, or share any third-party documents, IDs, or signatures; see our [Terms and Conditions](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html).

---

## 2. Local-First Processing, Third-Party Diagnostics & Future Updates
Core tools—Photo Resizer (with built-in guided camera and optional on-device edge scan & perspective crop), Image Editor (Start Blank canvases, overlays, emojis, filters, blur, unblur, and redact), Collage Maker, Background Remover, Passport Print Sheet (A4), Foldable Card Maker, Document Scanner (batch scan checklists, 2-shot Large Sheet stitching, Auto enhancement, and Auto A4 framing), DocQuadNet-256 corner detection (ONNX Runtime & OpenCV), OCR (Tesseract), QR & Barcode generation/scanning (ZXing), Age Calculator, File Details & Checker (EXIF/GPS & PDF metadata), Photo Seal & Verify, all PDF utilities (including PDF to Book and Book Viewer), ZIP archiving, Draw Signature, Write Page, Custom Handwriting Fonts, Print Preview, Form Tracker, and Saved Links—run locally on your device.

- **Current Local-First Release:** The App has **no user accounts**, **no cloud storage**, **no document uploads**, **no Google ML Kit telemetry**, **no third-party analytics SDKs**, **no crash-reporting SDKs**, and **no advertising SDKs**. Bundled image-loading library **Coil** (which transitively includes OkHttp) is used strictly for local files, byte arrays, and device content URIs — no remote image URLs are fetched.
- **Anonymous Signed App-Status Check (`app-config.json`):** At most once per 24 hours when the App opens with internet access (or when you manually tap *Check again* / *Check App Status & Updates*), the App performs a lightweight anonymous HTTPS `GET` request to a static, cryptographically signed configuration file hosted on GitHub Pages (`https://serviish.github.io/ag-scanner-legal/app-config.json`) solely to check app availability/read-only mode, `disabledFeatures` flags (such as the feature flags listed in [Terms and Conditions Section 9](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html)), latest app version metadata, and current Privacy Policy/Terms version numbers (`policyVersion`, `minRequiredPolicyVersion`, `termsVersion`, and `minRequiredTermsVersion`). **No personal data, documents, accounts, or device identifiers are sent.** As with any standard HTTPS request, GitHub Pages' CDN logs the connecting IP address and basic HTTP request metadata under GitHub's own privacy statement. The App fails open if offline or unreachable and verifies the ECDSA P-256 signature before applying any update.
- **Third-Party Platform & External App Diagnostics:** Even though AG Scanner sends no telemetry to developer servers in this release, your device's operating system (Android), **Google Play** (system crash/ANR diagnostics based on your device's usage & diagnostics settings), OEM Print Services, external web browsers (when you tap a Saved Link or scanned URL), and apps you select in Android's Share Sheet operate independently and may collect diagnostic or technical data under their own privacy policies and terms. Relevant third-party policies are linked below in Section 8 and inside the App's collapsible **Third-Party Policies & Licenses** section (on the consent screen and under *More → About Us*).
- **Saved Links (External Browser):** Bookmarks stay locally on your device. Tapping a Saved Link opens it in your device's default external web browser rather than inside an internal WebView.
- **Share to Laptop (Local Network Only):** Only when you explicitly tap *Start Share* inside *More → Share*, the App runs a temporary, **screen-only** (no background sharing) local HTTP server bound strictly to your active Wi-Fi or hotspot IP address — with a short random session URL token, a **mandatory random 6-digit PIN** with lockout, a **1-connected-host limit** (with a manual *Disconnect Host* button), temporary pause when you leave the Share screen (auto-resuming if you return promptly), automatic stop after a period of inactivity when no transfer is active, and IP-change auto-stop. While sharing is active, the screen stays awake on the Share screen without extra wake-lock permissions. Per-share size caps and separate-download rules for large files apply as shown in the App. Keep the Share screen open while transferring. Transfer uses **unencrypted plain HTTP** on your local network — use it only on a trusted network, keep the link and PIN private, and stop sharing once finished. If you tap *Stop Sharing* or unselect a file after a share has started, the App makes a best-effort attempt to stop active transfers and cut off the connection immediately; however, we cannot guarantee stopping a transfer mid-flight or recalling data already sent, buffered, previewed, or saved by a receiving device or browser. For files shared through Android's Share Sheet, cancellation and handling depend on the receiving app.
- **Future Updates (Ads, Diagnostics & Paid Features):** Future updates may introduce optional in-app purchases (via Google Play Billing), analytics or crash/diagnostic reporting, and/or third-party advertising SDKs, which require internet access and may process technical identifiers (such as Advertising ID, device/app diagnostics, or purchase status). Before any such feature goes live, this Privacy Policy, its version number, and the Google Play Data safety declaration will be updated. Before updating to a release with material changes, please export any local data you wish to keep (via *More → Backup* or in-app export tools) or uninstall the App if you do not agree to the updated Policy.

---

## 3. Local Storage, Print Copy, Caches, Photo Seal Keys & Backups
- **Automatic OS Backups & Device Transfer Disabled:** `android:allowBackup="false"`, `dataExtractionRules`, and `fullBackupContent` are configured to disable both Android cloud backups and Android 12+ device-to-device cable/wireless transfers of app-private data.
- **No Developer Liability for Data Loss or Corruption:** See our [Terms and Conditions](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html) regarding software bugs, crashes, corruption of original or newly created files, forgotten passwords, and your responsibility to keep independent backups of important originals.
- **App Database (Room SQLite — `agscanner.db`, schema v1 in this release):** Stores structured records locally, including Tracked Forms (title, notes, form link/URL, identifier, applicant name, gender, DOB, fee, dates, status, optional link to an attached Saved File, up to 3 user-defined custom fields [title & value], and plain-text Private Note), Saved Files metadata (category, person name, document number, expiry date, notes), Scanned Docs metadata, Saved People (name, **phone number**, relationship, notes), Custom Tags, Presets, Saved Links & categories, Temporary Media index, Book Viewer saved PDF links (URIs & display metadata — never copies of PDFs), and basic on-device usage & scan-type counts (internal tables and schema versions may evolve across releases).
- **App-Private Files:** Stored internally in app-private folders (including the directories below and similar internal storage folders used by app tools):
  - `managed_files` — imported documents
  - `scanned_docs` — saved scans
  - `scanner_draft` — temporary in-session scan drafts/checklists
  - `temp_media` — Temporary Camera photos (auto-expiring after 1, 3, 7, or 30 days; default 3 days)
  - `saved_sign_assets` — drawn/saved signature assets
  - `custom_fonts` & `handwriting_fonts` — custom font files & projects
  - `ocr_tess` — bundled English OCR language data (`eng.traineddata`)
  - **`last_print`** — stores a **resumable copy of the last printed PDF or image file** (`resume_source.pdf` / `resume_source.img`) so interrupted print jobs can resume. This file is **not** removed by *Clear app temporary files*; it is overwritten by your next print job, cleared from the Print screen, or removed by *Clear storage* / uninstall.
  - *Age Calculator* does not store any dates you enter.
- **Clipboard (User-Initiated Only):** Copy buttons across the App (such as OCR text, PDF text, file details, GPS coordinates, QR content, *Photo Seal* hashes, *Share to Laptop* links, and *Age Calculator* summaries) write to Android's system clipboard only when you tap them. The App never reads your clipboard in the background; it reads it only when you explicitly tap *Paste* (for example, pasting a URL into *Saved Links*). Clipboard contents are never logged or sent off-device by AG Scanner. Note that text copied to the Android system clipboard remains accessible to other apps, keyboards, or OS clipboard-history features until overwritten or cleared.
- **App Cache (Temporary Files):** Temporary camera captures, editor intermediates, PDF processing/security working files, share staging files, pipeline transfers, incoming viewer copies, ZIP preview/output/incoming files, print job render files, and temporary backup, PDF, and image processing staging files (such as `resizer_captures`, `editor-captures`, `pdf_security`, `pdf_watermark`, `pdf_header_footer`, `adv_pdf_tmp`, `share`, `pipeline`, `shared_images`, `zip_preview`, `zip_out`, `incoming_zip`, `incoming_img`, `incoming_pdf_decrypted`, `print_jobs`, and similar working directories) are stored in app cache and can be cleared anytime via *More → Device → Clear app temporary files*. If the App crashes or is force-killed mid-operation, temporary working files may remain in private app cache until manually cleared via *Clear app temporary files* or *Clear storage*.
- **Exported Files:** On Android 10+, files you export are saved to your chosen folder or standard user directories (`Pictures/AGScanner`, `Documents/AGScanner`, or `Downloads`). On Android 7–9 (to avoid requesting broad legacy storage permissions), fallback exports save to app-private external storage (`Documents/shared_pdf` or `Pictures/AGScanner`) and remain shareable via the Share Sheet.
- **Photo Seal & Verify Metadata:** Sealed captures are saved as lossless PNG files only, signed with a local ECDSA P-256 key inside the Android Keystore (never exported), embedding a SHA-256 hash, device-clock timestamp, pixel dimensions, camera facing, flash state, public key, and key fingerprint into PNG metadata (`PhotoSealV1`). This data stays inside the PNG unless you export or share it. **Clearing app storage or uninstalling the App destroys the Android Keystore key, which permanently breaks original-device fingerprint matching for previously sealed PNGs** (while those existing PNG files and their embedded hashes/metadata remain viewable).
- **PDF to Book & Book Viewer Metadata:** Printable book PDFs embed non-personal layout metadata (`AG Scanner` creator tag, page/sheet counts, blank front/end counts, direction, and paper weight) so *Book Viewer* can validate and reopen them offline.
- **Form Tracker Notes (Plain Text Notice):** All Tracker fields — including **Private Note (Hidden on Screen)** — are stored as plain text in app-private storage (screen masking is visual only). **Do not** store bank passwords, PINs, OTPs, or highly sensitive statutory credentials in tracker notes or unencrypted backups.
- **Security Safeguards & Device Risk:** The App relies on Android's app-private sandboxing and platform protections (including Android Keystore for Photo Seal keys), blocks outbound cleartext HTTP traffic via `network_security_config.xml`, blocks screenshots (`FLAG_SECURE`) only while a Form Tracker **Private Note** is revealed on screen, and performs a local-only active-debugger check in release builds (showing a dismissible warning banner if a debugger is actively attached; Developer Options is not checked or blocked, and no data is sent). However, no software or device storage is completely immune to malware, OS vulnerabilities, rooted or compromised devices, or physical theft, and the developer is not liable for unauthorized access resulting from a compromised device.
- **Local Backup & Restore (`.zip`):** Via *More → Backup*, you can export or restore a local `.zip` archive with optional **AES-256 password encryption**.
  - *Included:* Tracker forms (including custom fields, Private Note & fields), Saved Files & managed files (externally linked files are stored as URI references only, not file bytes), Scanned Docs (including saved temporary scans) & files, presets, Saved Links & tabs, scanner preferences (tags, Saved People including phone/notes, scan counts), and app settings (theme, launch mode, retention days, watermark defaults, auto-capture, next-page scan mode, Resizer auto-scan, notifications, Book Viewer flip-sound, expanded home sections, always-show advanced Home options).
  - *Not included:* Standalone Temporary Camera photos, temporary in-session scan checklists/drafts, Book Viewer shelf links, custom/handwriting fonts, saved signatures, last printed file / print resume history, local device usage stats, the Photo Seal Android Keystore device signing key, local consent timestamps/versions and notification prompt state, and cached `app-config.json` status/revision state (which is excluded so restoring an older backup cannot roll back policy or status checks).
  - *Important:* Leaving the password blank saves all included records as **readable plain-text JSON** inside the ZIP. Forgotten backup passwords cannot be recovered — there is **no recovery key or developer backdoor**. Backups and exports are provided on a **best-effort** basis and may occasionally miss files or encounter import/export/encryption errors; always verify your backup and keep separate copies of important individual files outside AG Scanner before deleting originals, updating, resetting, or uninstalling (see [Terms and Conditions](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html), Section 5).

---

## 4. App Permissions & Why Each Is Requested
- **Camera (`CAMERA`):** Used only when you open the Resizer & Compressor guided camera, Document Scanner, Temporary Camera, QR & Barcode live scanner, or Photo Seal capture. No microphone/audio permission is requested.
- **Network (`INTERNET`, `ACCESS_NETWORK_STATE`):** Used to inspect local Wi-Fi/hotspot status, run the user-initiated temporary screen-only local HTTP server (*Share to Laptop*), and perform the periodic anonymous HTTPS `GET` check for the signed `app-config.json` file hosted on GitHub Pages (no personal data, files, or device identifiers sent). Android also requires `INTERNET` to open a local network socket. Location, Wi-Fi state, Nearby Wi-Fi, and `AD_ID` permissions are **not** requested.
- **Notifications (`POST_NOTIFICATIONS`):** Optional (Android 13+); never requested on app startup. Prompted only with an explanation when you save a Tracker entry with Deadline Reminders enabled or turn on File Save Notifications in *More → Settings*. If already granted, it also displays optional local *Share to Laptop* progress or paused status (with a *Stop Sharing* action).
- **Start After Reboot (`RECEIVE_BOOT_COMPLETED`):** Used solely to reschedule active local deadline reminders after a device restart (reminders are also rescheduled after an app update).
- **No Broad Storage Permission:** All imports use Android's System File Picker (Storage Access Framework), granting access only to files you explicitly select.

---

## 5. Data Retention, Deletion & User Controls
Because all user data stays on your device in this local-first release, you directly control access, correction, export, and deletion:
- Edit or delete individual records, scans, files, forms, signatures, fonts, presets, or links directly inside the App.
- Clear temporary capture/processing cache and expired Temporary Camera media via *More → Device → Clear app temporary files*.
- Clear the resumable last-printed file from the Print screen (or overwrite it by printing another job).
- Erase **all** app-private data (database, imported files, last print copy, Android Keystore key, preferences, and local records) anytime via **Android Settings → Apps → AG Scanner → Storage → Clear storage**, or by uninstalling the App. Note: destroying the Keystore key breaks original-device fingerprint matching for previously sealed PNGs (existing PNG files and embedded hashes/metadata remain viewable).
- **Withdrawing Consent:** Because this release operates locally without developer servers, you may withdraw consent at any time by clearing app storage or uninstalling the App, which stops further processing and erases app-private data on your device (previously exported files remain under your control).
- Delete manually exported files in `Pictures/AGScanner`, `Documents/AGScanner`, `Downloads`, or other chosen folders using your device's Files or Gallery app.

For full step-by-step details (including local backups, third-party scope, and support email deletion), see our **[Data Deletion Instructions](https://serviish.github.io/ag-scanner-legal/DATA_DELETION.html)**.

---

## 6. India Data Protection (DPDP Act, 2023) & International Privacy (GDPR / CCPA-CPRA)
India's Digital Personal Data Protection Act, 2023 is being brought into force in phases under commencement notification **G.S.R. 843(E)**, published **13 November 2025** ([official Gazette PDF](https://egazette.gov.in/WriteReadData/2025/267647.pdf)):
- **Phase 1 (13 November 2025):** Definitions and establishment of the Data Protection Board of India (in force as of January 1, 2027).
- **Phase 2 (13 November 2026):** Consent Manager provisions (in force as of January 1, 2027).
- **Phase 3 (13 May 2027):** Substantive Data Fiduciary obligations, user rights, breach notices, children's data protections, and penalties (commencing 18 months after publication, as scheduled as of January 1, 2027).

In this local-first release, user-created records remain stored locally on your device rather than on developer servers (apart from the anonymous `app-config.json` status check described in Section 2). The same local-first, no-developer-collection standard applies to users outside India — including in the European Economic Area (EEA), the United Kingdom (UK GDPR), and the United States (such as CCPA/CPRA) — unless a future feature or release is explicitly geo-restricted:
- **No Data Sales or Ad Sharing:** We do **not** receive, store, or process your personal data on developer infrastructure, and we do **not** sell or share personal information for cross-context behavioral advertising (including under the California Consumer Privacy Act / CPRA).
- **Cross-Border Transfers:** Your primary data remains on your device. Cross-border transmission occurs only via the anonymous HTTPS `GET` check for `app-config.json` (standard HTTP metadata and connecting IP processed by GitHub Pages' CDN under GitHub's privacy statement), or when you explicitly initiate external actions such as tapping a Saved Link/scanned URL or sharing files via Android's Share Sheet.
- **Your Privacy Rights:** Because no developer-held copies of your app data exist, you directly exercise rights of access, rectification, portability/export (`.zip` backup and individual file exports), and erasure on your own device. For privacy inquiries or assistance, contact `serviishofficial@gmail.com`.

This Policy will be updated as applicable legal provisions commence or if online services (such as advertising, diagnostics, analytics, or billing) are introduced.

---

## 7. Children's Privacy & 18+ Audience
AG Scanner is intended solely for **users aged 18 and above** and is **not directed at children or individuals under 18**. Under India's Digital Personal Data Protection Act, 2023, a "child" means an individual who has not completed **18 years of age**. If you are under 18, do not install or use AG Scanner. If we ever learn that personal data of an individual under 18 has been collected through future online features without verifiable parental consent, we will promptly delete it.

---

## 8. Third-Party Policies & Open-Source Notices
By using AG Scanner, you acknowledge and agree to review applicable third-party policies for platform services and external apps you choose to use:
- [Google Privacy Policy (Android / Google Play)](https://policies.google.com/privacy)
- [Google Terms of Service](https://policies.google.com/terms)
- [Google Play Terms of Service](https://play.google.com/about/play-terms/)
- [Android SDK License Agreement](https://developer.android.com/studio/terms.html)
- [GitHub General Privacy Statement (GitHub Pages hosting for legal pages & `app-config.json`)](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

AG Scanner incorporates permissively licensed open-source libraries and models (Apache 2.0, Apache 2.0 with LLVM Exception for Android NDK `libc++_shared.so`, MIT, BSD 2-Clause, BSD 3-Clause, IJG, libpng, zlib, libtiff, SIL OFL 1.1 for the bundled Liberation Sans font via PDFBox Android, and Bouncy Castle; ONNX Runtime/OpenCV precompiled native binaries include MPL-2.0 Eigen notices, and OkHttp includes Public Suffix List data under MPL-2.0). Full attributions and bundled license texts are readable offline on the consent screen's collapsible **Third-Party Policies & Licenses** section and inside *More → About Us → Third-Party Policies & Licenses*.

- **Broken or Changed Third-Party Links:** External policy, terms, and documentation links above are operated by independent third parties and may move, change, redirect, become broken, or be removed without notice. We do not control or guarantee the continuous availability of external URLs; if you encounter a broken link, please let us know at `serviishofficial@gmail.com` so we can update it when reasonably practicable. Bundled open-source license texts remain available offline inside the App.
- **Deprecated, Unsupported, or Revoked Third-Party Components:** Third-party open-source libraries, models, SDKs, and platform services are maintained outside our control and may become deprecated, archived, unmaintained, incompatible, insecure, or have their rights or licenses revoked. If required for legal, licensing, security, compliance, or technical reasons, we may replace, restrict, disable affected features, switch the App to read-only mode, or suspend/stop the App as described in Sections 9 and 10 of our [Terms and Conditions](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html).

---

## 9. Policy Updates & Versioning
This Policy is **Version 2.2** (a minor wording and disclosure-completeness update; matching major version `2` tracked by the App; `minRequiredPolicyVersion` is set to `2.2` so users review and acknowledge the latest version). Your accepted version and timestamp are saved locally on your device.

- **Minor Updates (e.g., typo fixes, clarifications, formatting):** We update `policyVersion` in `app-config.json` and the `Last Updated` date; your continued use of AG Scanner after posting constitutes acceptance of non-material edits.
- **Material Changes (e.g., adding advertising, crash/diagnostic reporting, analytics, paid features, or new data collection):** Before any material change takes effect, we update this Policy, raise `minRequiredPolicyVersion` in the signed `app-config.json`, and update the Google Play Data safety declaration. When online, you will be required to review and provide **affirmative re-acceptance** in the App (with or without a new App release) before creating or editing new files; existing local files remain viewable and exportable (*More → Backup*) until you accept. Before updating to a release with material changes, please export any local data you wish to keep (via *More → Backup* or in-app export tools) or uninstall the App if you do not agree to the updated Policy.
- **Offline Delivery & Periodic Review:** While we make reasonable efforts to surface policy update prompts in-app via `app-config.json`, delivery may be delayed or unavailable if your device is offline, network access is blocked, or due to temporary technical issues. Please periodically review the latest Privacy Policy and Terms at [https://serviish.github.io/ag-scanner-legal/](https://serviish.github.io/ag-scanner-legal/).

---

## 10. Grievance Officer, SLA, Support Email & Governing Law
For support, privacy inquiries, copyright notices, or grievances (including under India's DPDP Act, 2023 / IT Rules, 2021):
- **Grievance Officer / Developer:** Ashish
- **Email:** `serviishofficial@gmail.com`
- **Support Email Data Handling:** If you email `serviishofficial@gmail.com` for support or grievances, we use your email address, message, and any attachments solely to respond to and resolve your request, and delete them once no longer needed (or as required by applicable law).
- **Physical Address:** AG Scanner is published by an individual developer without a public physical office. All official correspondence and privacy/grievance requests are handled electronically via email. (Where required by platform rules, Google Play may separately display developer verification details on the store listing.)
- **Response Timeline:** We acknowledge grievances **within 24 hours** and resolve them **within 15 days** of receipt.
- **Governing Law & Severability:** This Policy and any disputes arising from it are governed by the laws of **India**, subject to the exclusive jurisdiction of the competent courts in **Sonipat, Haryana, India** (see our [Terms and Conditions](https://serviish.github.io/ag-scanner-legal/TERMS_AND_CONDITIONS.html)). If any provision of this Policy is found invalid or unenforceable, the remaining provisions remain in full effect.

These contact details are also listed on the official Google Play Store listing and inside *More → About Us*.

---
© 2026-2027 Ashish. All rights reserved.
