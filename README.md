# 🧋 SoC Study Break — Bubble Tea & Snacks Check-In (Events Tech Track)

Live mobile web app built for the Student Life (SL) wing's **COM1 Foyer Study Break (7:00–9:00 PM, 150 cups cap)**.

## 1. Reply to the Wing (< 150 words)
> heyyy sl!! down to build this by thursday 🙌
>
> before i lock it in, 3 quick qns:
> 1. **catering cutoff:** when do u need the headcount for the food/boba order? if it's *before* the night, we'll use the same link for a 5-sec pre-event RSVP now, then use it for Door Check-In at 7pm.
> 2. **door setup:** will 1 welfare helper be checking people in on one tablet/phone, or is everyone scanning a QR code on their own phones?
> 3. **1-cup-per-person rule:** ok to use NUSNET ID (e.g. `E1234567`) to block double-claims?
>
> **building first:** mobile check-in + RSVP page with a live `150 -> 0` cup counter, flavour/sugar split for ur food order, duplicate ID check, and CSV export.
>
> **cutting for now:** auto Telegram DMs (Telegram bots can't DM someone unless they `/start` the bot first, which clogs the 7pm queue—an on-screen live redemption pass with a ticking clock is way faster!).

## 2. Why This Setup & What Would Break
- **Why static HTML + Tailwind + `localStorage` + CSV Export:** Zero server cold-start at 7:00 PM when 200 hungry students queue up at COM1 foyer, works even if `NUS_STU` Wi-Fi drops mid-event, enforces the 150-cup limit (switching to `WAITLIST #151+` once full), blocks duplicate NUSNET IDs, and includes a live ticking clock on the redemption pass so students cannot screenshot a friend's pass.
- **What breaks:** `localStorage` is per-device (ideal when 1 helper holds the check-in iPad/phone at the door). If multiple helpers check students in simultaneously on separate phones, their counters won't sync without a shared backend (which can be upgraded in 15 mins via a single Supabase/Firebase table).

## 3. How I Used AI
- **Tools used:** Gemini Enterprise to scaffold the Tailwind mobile layout, CSV export blob, and 150-cup waitlist state machine.
- **One thing it got wrong that I fixed:** Gemini first tried to paste the entire raw HTML string inside a single `cmd.exe` command, which failed with `The input line is too long` due to Windows' 8,191-character `cmd.exe` limit. We fixed this by compressing the payload / writing the files directly in PowerShell.

