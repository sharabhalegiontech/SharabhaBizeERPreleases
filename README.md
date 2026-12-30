# Sharabha Biz ERP — Automobile Edition

**GST-ready billing, inventory and workshop ERP for two-wheeler / auto spare-parts shops.**
Android APK + installable web app (PWA). Works offline — bills are saved on the device and sync automatically when the internet returns.

> This repository hosts **APK release builds only**. The application source code is private.
> Ye repository sirf **APK releases** ke liye hai. Source code private hai.

---

## Download

| What | Link |
|---|---|
| Latest Android APK | [`SharabhaBizERP-release.apk`](../../releases/latest/download/SharabhaBizERP-release.apk) |
| All releases / version history | [Releases](../../releases) |

The link above **always points to the newest version** — bookmark it, it never changes.

Current version: **1.3.0** · minimum supported: 1.0.0 · Android 5.1+ (minSdk 22, targetSdk 34) · Android 8.0+ recommended with an up-to-date Android System WebView

---

## Install (Android)

1. Download the APK from the link above on your phone.
2. Android will warn about installing from unknown sources → **Settings → Install unknown apps → allow** for your browser / file manager.
3. Open the downloaded file → **Install**.
4. Launch **Sharabha Biz ERP** from the app drawer.

**Updates:** open the app; if a new version is available it shows an update prompt → download and install **over the existing app**. Do not uninstall — your login and settings stay intact (from v1.3.0 onwards all builds are signed with the same key).

**One-time note:** users moving from a build older than 1.3.0 must uninstall once, because those builds used a different signature. After that, updates install over the top.

### iPhone / iPad
No APK needed. Open the app URL in **Safari → Share → Add to Home Screen**. It then runs full screen like an app, with offline support.

### Windows
A desktop build is available separately as a standalone `.exe` (runs locally with its own database).

---

## What the app does

**Billing & GST**
- Fast counter billing (POS) with barcode / SKU / name / part-number search
- GST invoices: CGST/SGST/IGST, composition scheme support, HSN, round-off
- Estimates, delivery, service and kacha bills; old-bill history
- Print (58 mm thermal, A5, A4), PDF save, share

**Inventory**
- Items with brands, categories, HSN, tax rate, selling/purchase price, minimum stock
- Batch-wise stock with MRP and cost, low-stock and reorder lists
- Purchases / GRN, returns, supplier ledger

**Customers & credit (udhaar)**
- Customer master with GSTIN, credit limit, outstanding, ageing
- Receipts, refunds, reminders

**Vehicles & workshop**
- Bike/auto history by number, fitment mapping
- Workshop job cards, service reminders

**Shop operations**
- **Daily shop expenses** (cash-linked): heads, payment modes, monthly totals, CSV/print
- **Staff & attendance**: daily / monthly / per-job wages, PRESENT–HALF–ABSENT grid, advances, payable ledger
- **Today's Position**: cash in, UPI in, cash out, expected cash in hand
- Reports and exports for the owner

**Offline first**
- Full offline billing, expenses and staff entries — saved on the device
- Automatic sync when the internet returns, with a dashboard sync prompt and a sync queue page
- No duplicate bills, no lost bills: every record carries a unique client id

**Users & permissions (admin)**
- Per-user module permissions: **none / view / edit** across 15 modules
- Presets: Operator, Cashier, Manager, Accountant — each fully editable
- Extra controls: hide cost price, hide profit, max discount %, export / print / void rights
- Enforced on the server, not just hidden in the menu

---

## Permissions & privacy

The app requests only what it uses:

| Permission | Why |
|---|---|
| Internet | Sync with your shop's cloud account |
| Camera | Barcode / part-photo scanning — only when you tap the scan button; manual entry always works without it |
| Vibrate | Scan feedback |

Nothing else — no contacts, SMS, location, call logs, storage or advertising identifiers. No third-party marketing or analytics SDK.

- No password is ever stored on the device. Offline unlock uses a one-way verifier (PBKDF2) bound to that phone.
- Crash reports are optional, stripped of personal data (e-mails and phone numbers are rejected by the server) and can be withdrawn at any time from the app settings.
- Shop data belongs to the shop; the app never shares it with other shops.

Privacy policy: see the `/privacy` page inside the app.

---

## Requirements

| | |
|---|---|
| Android | 5.1 and above (minSdk 22); 8.0+ recommended with a current Android System WebView |
| Network | Needed for first login and for syncing; billing works offline afterwards |
| Storage | About 6 MB download, under 20 MB installed |
| Display | Designed for 360–430 px phones and desktop browsers |

---

## Release notes convention

Each release lists:
1. Version and date
2. What is fixed / added (in plain language)
3. Any **one-time action** the shop must take (for example "uninstall once before installing this build")

APK file name is always **`SharabhaBizERP-release.apk`** so the permanent `releases/latest/download/...` link keeps working.

---

## Support

- In-app: **More → Help / Contact**
- E-mail: `[add your support e-mail here]`
- Report a bug with: phone model, Android version, what you tapped, and a screenshot

---

## License

Proprietary software. Copyright © Sharabha Legion Tech. All rights reserved.
The APK is provided for use by licensed shops; redistribution or modification is not permitted.
