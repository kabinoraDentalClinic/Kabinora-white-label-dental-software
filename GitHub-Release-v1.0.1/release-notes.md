# GitHub release — copy/paste

**Tag:** `v1.0.1`
**Release title:** `Kabinora 1.0.1 — offline dental clinic software (demo installer)`
**Asset to upload:** `Kabinora-Setup-1.0.1.exe` (+ `Kabinora-Setup-1.0.1.exe.sha256.txt`)

---

## Kabinora 1.0.1

Offline practice management for **dental, oral surgery and aesthetic practices**, in **English, French and Arabic**.
This installer is a **demo**: install it on any Windows 10 / 11 PC and try every feature with a **30-day trial**.
No account, no Internet connection, no telemetry: everything stays on the PC.

### What's new in 1.0.1
- **Default period:** the month picker (Expenses, Report, My statistics) always opens on the current month
  (it could show January of next year when its value was empty or reset).
- **Years** come from your data (first year with records → current year; next year only when a recurring
  expense or a payment instalment falls in it). No year is hard-coded.
- **Pages left open overnight** switch to the new day (new expense date, periods, cash day).
- **Page header:** the licence banner, the language toggle and the filters no longer overflow on narrow windows.
- **Recurring expenses** banner and note are now translated in English and Arabic.

### Install
1. Download `Kabinora-Setup-1.0.1.exe`.
2. Check its SHA-256 (PowerShell): `Get-FileHash .\Kabinora-Setup-1.0.1.exe` →
   `b734db8c39931cd8f917596d23241dc0e6c10c39de8d6975cf03d104e2a79526`
3. Run it (no administrator rights needed), choose English, French or Arabic, then Finish.

> The installer is not code-signed yet: Windows SmartScreen may show "Windows protected your PC".
> Click **More info → Run anyway** only if the SHA-256 above matches.

### Want the source code?
Kabinora is sold as **source code** (white label, your own licence keys, your own installer):
**{{SELLAPP_URL}}** — Single Clinic licence or Agency licence.

**Requirements:** Windows 10 / 11 x64, about 300 MB of free disk space (plus your data).
