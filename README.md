<div align="center">

# 🧋 SoC Study Break Check-In
### Mobile RSVP, NUSNET ID Verification & 150-Cup Waitlist Pass for NUS SoC Events Tech

**Zero-backend, offline-resilient mobile web app built for the NUS School of Computing Student Life wing's COM1 Foyer Study Break.**

<p>
  <a href="https://arjun-singhal08.github.io/soc-boba-checkin/">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80_Live_Demo-0D1117?style=for-the-badge&labelColor=1F6FEB&color=58A6FF" alt="Live Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/GitHub_Pages-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Pages" />
</p>

> 🌐 **Live Mobile Web App:** **[https://arjun-singhal08.github.io/soc-boba-checkin/](https://arjun-singhal08.github.io/soc-boba-checkin/)**

</div>

---

## 💡 What This Project Does (In Plain English)

> When 200+ students rush COM1 Foyer at 7:00 PM for free bubble tea and snacks, spreadsheets freeze and venue Wi-Fi drops.
>
> **SoC Study Break Check-In** is an instant-load mobile check-in and RSVP app that verifies each student's **NUSNET ID (`E1234567`)** to stop double-claims, tracks a live **`150 → 0` cup counter** (automatically switching to **`WAITLIST #151+`** once full), issues an **anti-screenshot live digital redemption pass with a ticking clock**, and exports clean CSV headcounts for catering orders.

---

## 🗺️ Door Check-In Flow

```mermaid
flowchart LR
    S["📱 Student Arrives / RSVPs"] --> ID["🪪 Enter NUSNET ID<br/>+ Flavour & Sugar Choice"]
    ID --> DUP{"Already Claimed?"}
    DUP -->|"Yes"| BLK["🚫 Duplicate Blocked"]
    DUP -->|"No"| CAP{"Cups Left > 0?"}
    CAP -->|"Yes (1–150)"| PASS["🎟️ Live Redemption Pass<br/>Ticking Anti-Screenshot Clock"]
    CAP -->|"Full (151+)"| WL["⏳ Auto-Assigned<br/>WAITLIST #151+"]
    PASS & WL --> CSV["📥 1-Click CSV Export<br/>for Catering & Welfare Team"]
```

---

## ✨ Highlights & Engineering Trade-Offs

- **⚡ Zero Cold-Start & Wi-Fi Resilient:** Pure static `HTML5` + `Tailwind CSS` + `localStorage` loads instantly at 7:00 PM even if `NUS_STU` Wi-Fi flickers mid-queue.
- **🔒 Fair 1-Cup-Per-Student Enforcement:** Validates NUSNET IDs against duplicates and renders a live ticking clock on the redemption pass so screenshots can't be reused.
- **📊 Catering-Ready Export:** Tracks flavour/sugar splits and exports attendance + waitlist logs to CSV in one tap.
- **🔌 Easy Multi-Device Upgrade Path:** Built intentionally for a single door-tablet/phone setup (`localStorage`); if multiple helpers check students in simultaneously on separate devices, the state layer swaps cleanly to a single shared Supabase/Firebase table.

---

<div align="center">
  <sub>Built by <a href="https://github.com/arjun-singhal08">Arjun Singhal</a> · NUS School of Computing Events Tech Track</sub>
</div>
