<div align="center">

# Sahava

**Shared expenses. Fairly settled.**

A mobile-first group expense management platform for **Android** and **Web** — built for real-world trips, flats, dinners, hotels, events, and shared projects where different people pay and different people benefit.

[![Version](https://img.shields.io/badge/version-2.6.0-10B981?style=flat-square)](https://sahava-expenses.web.app)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Web-0F172A?style=flat-square)](https://sahava-expenses.web.app)
[![OCR](https://img.shields.io/badge/OCR-Tesseract%20%2B%20TrOCR%20Handwriting-34D399?style=flat-square)](#bill-scanning--handwriting-ai)
[![APK](https://img.shields.io/badge/APK-8.5%20MB-059669?style=flat-square)](https://cdn.jsdelivr.net/gh/ShreyashPatil123/sahava-apk@v2.6.0/sahava-latest.apk)

**[Open Live Web App](https://sahava-expenses.web.app)** · **[Download Android APK (v2.6.0)](https://cdn.jsdelivr.net/gh/ShreyashPatil123/sahava-apk@v2.6.0/sahava-latest.apk)** · **[Install Guide](#download--install-android)**

> **Note:** This repository hosts the official Android release APK (`sahava-latest.apk`), app documentation, and screenshots. Source code is maintained separately.

</div>

---

## Mobile-First Experience

Sahava is designed **mobile-first** for fast one-handed use — featuring a floating morphing navigation dock, bottom-sheet forms, native Google Sign-In, installed UPI app integration, and an OS-level numeric keypad override so amount fields always open the phone's pure numpad.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./docs/screenshots/mobile-landing.png" alt="Sahava Mobile Landing" width="240" /><br />
      <sub><b>Welcome &amp; Google Sign-In</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/screenshots/mobile-login.png" alt="Sahava Mobile Login" width="240" /><br />
      <sub><b>Sign In</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/screenshots/mobile-groups.png" alt="Sahava Mobile Groups Home" width="240" /><br />
      <sub><b>Groups &amp; Net Balance</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./docs/screenshots/mobile-group.png" alt="Sahava Mobile Group Dashboard" width="240" /><br />
      <sub><b>Group Dashboard &amp; Morphing Dock</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/screenshots/mobile-add-expense.png" alt="Sahava Mobile Quick Add Expense" width="240" /><br />
      <sub><b>Quick Add Expense (Equal)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/screenshots/mobile-by-use.png" alt="Sahava Mobile By Use Itemized Split" width="240" /><br />
      <sub><b>By Use — Tap People &amp; Items</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <img src="./docs/screenshots/mobile-settle.png" alt="Sahava Mobile Settle Up" width="240" /><br />
      <sub><b>Settle Up — Clear Who Owes Whom &amp; Pay Action</b></sub>
    </td>
  </tr>
</table>

---

## Web & Desktop Experience

On tablets, laptops, and desktops, Sahava expands into a spacious Fresh Emerald & OLED dark/light workspace with a fixed sidebar, group tab bar, insights charts, and fast keyboard workflows.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/screenshots/landing.png" alt="Sahava Web Landing Page" width="100%" /><br />
      <sub><b>Landing Page</b> — One-click Google or Email sign-in</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/screenshots/login.png" alt="Sahava Web Login Page" width="100%" /><br />
      <sub><b>Sign In</b> — Email/password, Google Sign-In &amp; password reset</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/screenshots/groups-home.png" alt="Sahava Web Groups Home" width="100%" /><br />
      <sub><b>Groups Home</b> — Color-coded cards, budget progress &amp; live net balance</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/screenshots/create-group.png" alt="Sahava Web Create Group" width="100%" /><br />
      <sub><b>3-Second Group Creation</b> — Name + vibe chip, optional settings tucked away</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/screenshots/group-overview.png" alt="Sahava Web Group Overview" width="100%" /><br />
      <sub><b>Group Dashboard</b> — Balances, budget bar &amp; category-colored expense feed</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/screenshots/settle-up.png" alt="Sahava Web Settle Up" width="100%" /><br />
      <sub><b>Settle Up</b> — Fewest-payment simplification or by-expense breakdown</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/screenshots/add-expense-simple.png" alt="Sahava Web Quick Add Expense" width="100%" /><br />
      <sub><b>Add Expense (Simple Mode)</b> — Amount-first entry with compact inline drawers</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/screenshots/add-expense-by-use.png" alt="Sahava Web By Use Flow" width="100%" /><br />
      <sub><b>By Use (3-Step Wizard)</b> — Pick a person once, tap every item they had</sub>
    </td>
  </tr>
</table>

---

## How Sahava Works

1. **Create a group in 3 seconds** — Enter a name, pick a type (*Trip, Home, Dinner/Party, Hotel, Event, Shopping, Project, Subs, Other*), and share the instant **invite link or QR code**.
2. **Add friends with or without accounts** — Add guest members by name immediately; when they join later via a claim link, their entire expense history links to their account with **zero duplication**.
3. **Record any real-world expense** — Use simple **Equal** splits, the **3-step By Use** flow for itemized restaurant/shopping bills, **multi-room Hotel stays**, **multiple Cabs/Vehicles**, or **Scan / Upload a bill**.
4. **Track exact, transparent balances** — Every calculation uses currency-aware integer minor units (`paise` / `cents`) with deterministic remainder handling — zero floating-point drift.
5. **Settle up fairly** — Switch between **Fewest payments** and **By expense**, pay via **UPI QR / Copy & Open App**, or record **Cash** payments with recipient **Approve / Decline** confirmation.

---

## Key Features

### 9 Flexible Split Modes & Multiple Payers
| Mode | Best for |
| --- | --- |
| **Equal** | Splitting a cab, ticket, or shared bill evenly among selected members |
| **By Use (Itemized)** | Restaurant & shopping bills with shared dishes, GST, service charge, tip & discounts |
| **Exact** | When everyone already knows their exact amount |
| **Percentage (%)** | Proportional splits totaling exactly 100% |
| **Shares (Weighted)** | Couples or groups taking 2 shares vs 1 share |
| **Quantity (Qty)** | Splitting by bottles, plates, tickets, or kilograms |
| **Nights (Time-based)** | Stays, rentals, or subscriptions shared by duration |
| **Hotel** | Multiple rooms with different rates, occupants, extra beds & nights |
| **Vehicles** | Batch-adding separate cabs/cars with independent payers & passengers |

Any single expense also supports **multiple payers** and **multi-currency** conversion (with separate balance buckets per currency).

### Bill Scanning & Handwriting AI
- **Zero-config, on-device OCR:** Runs privately on your device with no API key setup needed.
- **Printed bills & digital PDFs:** Fast `tesseract.js` reading with contrast preprocessing, plus text extraction for digital PDF invoices (Swiggy, Zomato, Uber, Amazon, IRCTC).
- **Handwritten bills & cash memos:** Automatically upgrades to ink-enhanced **Microsoft TrOCR** handwriting AI with shadow removal, blue/red pen boosting, and line-by-line reading — cached offline after first use.
- **Smart validation & auto-classification:** Rejects non-bill photos/text automatically, handles `CGST+SGST`, `qty × price`, `250/-`, and OCR lookalikes (`3OO` → `300`), and opens straight into **By Use → Step 2** to assign items.

### Settlements & Privacy
- **Clear separation:** **You owe / You're owed** shown first, **Others settling up** cleanly below.
- **Private receipts:** Payment details, references, and failure notes are visible **only** to the payer, payee, and group owner.
- **Cash approvals:** Cash payments stay `pending` until the recipient taps **Approve** or **Decline**.
- **Safe P2P UPI flow:** Scannable UPI QR with exact amount pre-filled and **Copy UPI ID & Open App** with a single-app launch lock *(avoids NPCI risk-policy blocks on unsigned external P2P intent links)*.

### Security & Reliability
- Exact integer minor-unit ledger (`sum(payers) === total === sum(allocations)`, `sum(balances) === 0`).
- Immutable expense edit history and safe soft-removals (past settlements are never erased).
- Role-based access control (`owner`, `admin`, `member`, `viewer`) — members can only edit their own profile & UPI details.
- Verified-email Google Sign-In, 180-day rolling sessions, atomic single-use invite links, and offline sync queue.
- Interactive insights charts, budget alerts (75% / 90% / exceeded), CSV & Excel exports, and printable summaries.

---

## Download & Install (Android)

1. Download **[sahava-latest.apk (v2.6.0 · 8.5 MB)](https://cdn.jsdelivr.net/gh/ShreyashPatil123/sahava-apk@v2.6.0/sahava-latest.apk)** (or directly from [`./sahava-latest.apk`](./sahava-latest.apk)).
2. Open the APK on your Android phone and allow **Install from this source** if prompted.
3. Future updates are completely optional and delivered in-app via **Settings → App updates → Check for updates**.

Or use Sahava immediately in any browser at **[https://sahava-expenses.web.app](https://sahava-expenses.web.app)**.

---

<div align="center">

**Sahava** — *Shared expenses. Fairly settled.*

</div>
