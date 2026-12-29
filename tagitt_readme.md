# Tagitt — QR Code Badge & Credential Generator

**Tagitt** is a lightweight, zero-build, single-file web application for designing and exporting print-ready QR code event passes, conference badges, and employee ID cards. Built with a sleek dark glassmorphic studio interface, it offers live previews, high-DPI QR rendering, and instant 3× PNG export right in the browser.

---

## Features

### 1. Attendee & Organization Details
- **Profile Photo & Organization Logo**: Upload custom images locally with instant preview and automatic initials fallback when no photo is provided.
- **Role / Pass Presets**: Quick-select tags (`VIP`, `SPEAKER`, `STAFF`, `ATTENDEE`, `EXHIBITOR`, `VISITOR`) or enter a custom label.
- **Contact Sync**: Name, job title, organization, email, phone, and website automatically populate the **vCard 3.0** QR payload.

### 2. Flexible QR Code Engine
- **Three Payload Modes**:
  - **vCard 3.0** — Scannable digital contact card synced with the Details tab.
  - **URL** — Link to a profile, portfolio, or event check-in page.
  - **Custom Text / JSON** — Encode arbitrary strings or structured check-in payloads.
- **High-DPI Canvas Rendering**: Powered by `qrcode-generator` with auto-versioning, a 2-module quiet zone, and strict CSS containment so dense payloads never overflow.
- **Full QR Customization**: Choose Error Correction Levels (`L`, `M`, `Q`, `H`), customize foreground/background colors, inspect the live payload with character count, and copy it with one click.

### 3. Templates & Visual Styling
- **4 Distinct Templates**:
  - **Modern Minimal** — Clean white layout with a crisp top accent bar.
  - **Conference Bold** — Full-bleed accent header and high-contrast footer band.
  - **Corporate Split** — Structured accent rail with a dedicated Badge ID bar.
  - **Executive Dark** — Sleek dark slate card with glowing accent highlights.
- **2 Orientations**: Switch seamlessly between **Portrait** (`340×540`) and **Landscape** (`540×340`).
- **Custom Branding**: Accent color presets + custom color picker, plus visibility toggles for the **Lanyard Punch Hole**, **Badge ID**, and **Role / Pass Label**.

### 4. Export & Print Ready
- **3× High-Resolution PNG Export**: Download crisp badges named `tagitt-badge-[name].png` via `html2canvas`.
- **Clean Print Styles**: Dedicated `@media print` rules hide all workspace UI and center the badge at its true aspect ratio.
- **Interactive Preview Stage**: Live zoom controls (`65%`–`125%`) and instant reset to sample defaults.

---

## Quick Start

Tagitt requires **no build step, no backend, and no dependencies to install**.

1. Clone or download the repository.
2. Open `qr-badge-generator.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Customize your badge details, QR payload, and style.
4. Click **Download 3x PNG** or **Print Badge**.

> **Note:** All processing—including image uploads, QR generation, and PNG rendering—happens 100% client-side in your browser. No data is sent to any server.

---

## Tech Stack

- **HTML5 & Vanilla JavaScript** — Self-contained single-file architecture
- **Tailwind CSS** (CDN) — Utility-first styling and dark glassmorphic UI
- **[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)** — Auto-versioning QR matrix generation rendered to `<canvas>`
- **[html2canvas](https://html2canvas.hertzen.com/)** — 3× high-resolution client-side PNG export
- **Google Fonts** — *Inter*, *Plus Jakarta Sans*, and *JetBrains Mono*

---

## Project Structure

```text
.
├── qr-badge-generator.html   # Complete self-contained Tagitt web application
└── README.md                 # Project documentation
```

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Built by <strong>verm0x</strong></p>