# 2026–2027 UK giffgaff SIM Keep-Number, 3DS Voucher Fix, Roaming & Recovery Manual (Flagship Edition)

[![Updated](https://img.shields.io/badge/Updated-2026--12%20%7C%202027%20Flagship-0f766e)](https://getgiffgaff.com/en/?utm_source=dist_github)
[![Zero-Login Tools](https://img.shields.io/badge/Browser%20Tools-12%20Free%20Client--Side%20Utilities-1d4ed8)](https://getgiffgaff.com/en/tools/?utm_source=dist_github)
[![Compare Matrix](https://img.shields.io/badge/SIM%20Matrix-4%20UK%20%2B%206%20HK%2FUS%20Curated%20Lineup-4f46e5)](https://getgiffgaff.com/compare/?utm_source=dist_github)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

**Languages**: **[简体中文 (Chinese Complete Manual)](README.md)** · **English**

**Quick Hubs**: [12 Free Browser Tools (EN)](https://getgiffgaff.com/en/tools/?utm_source=dist_github) · [12 个免费工具 (ZH)](https://getgiffgaff.com/tools/?utm_source=dist_github) · [Verified Open Datasets (`datasets/`)](https://github.com/siuserxiaowei/giffgaff-china-activation-guide/tree/main/datasets) · [English Guide Hub](https://getgiffgaff.com/en/?utm_source=dist_github) · [Sibling Repo: China Activation & Python `.ics` CLI](https://github.com/siuserxiaowei/giffgaff-china-activation-guide)

> **Independent Third-Party Disclaimer**: Maintained by [getgiffgaff.com](https://getgiffgaff.com/), an independent third-party bilingual UK/HK/US SIM guide, free zero-login browser tools hub, and physical SIM / official voucher retail support site. **Not affiliated with, endorsed by, or acting on behalf of giffgaff Ltd., Virgin Media O2, China Telecom Americas (ENC Mobile), or any telecom carrier.** Always check live carrier policies, roaming tariffs, PAC port-out rules, and credit refund terms on [giffgaff.com](https://www.giffgaff.com/) and [help.giffgaff.com](https://help.giffgaff.com/).

---

## Table of Contents

- [1. 5-Month Keep-Number Quickstart & `30p` SMS Chargeable Checklist (Inactivity vs Term 2.9)](#1-5-month-keep-number-quickstart--30p-sms-chargeable-checklist-inactivity-vs-term-29)
- [2. China Mainland PAYG Roaming Tariffs, 30-Second Anti-Drain Setup & Shortcodes](#2-china-mainland-payg-roaming-tariffs-30-second-anti-drain-setup--shortcodes)
- [3. Post-Deactivation Rescue: 30-Day PAC Port-Out & 90-Day Credit Refund Windows](#3-post-deactivation-rescue-30-day-pac-port-out--90-day-credit-refund-windows)
- [4. China Bank Card 3DS2 Decline Voucher Fix & G2 4-Step Ownership Handover](#4-china-bank-card-3ds2-decline-voucher-fix--g2-4-step-ownership-handover)
- [5. Hardware & Security Pitfalls: No Signal, SMS OTP, PIN `5555` / PUK Lock & SIM Swap](#5-hardware--security-pitfalls-no-signal-sms-otp-pin-5555--puk-lock--sim-swap)
- [6. eSIM Provisioning Rules, China iPhone Air eSIM-Only Reality & EU Roaming Cap](#6-esim-provisioning-rules-china-iphone-air-esim-only-reality--eu-roaming-cap)
- [7. Strict Compliance, Privacy & Non-Official Boundaries](#7-strict-compliance-privacy--non-official-boundaries)
- [8. Resource Appendix: 12 Free Browser Tools, 2026–2027 Use-Case Matrix & Cost Reference](#8-resource-appendix-12-free-browser-tools-20262027-use-case-matrix--cost-reference)

---

## 1. 5-Month Keep-Number Quickstart & `30p` SMS Chargeable Checklist (Inactivity vs Term 2.9)

Long-term overseas holders in 2026–2027 **must track two separate carrier mechanisms**:

### 1.1 Six-Calendar-Month Inactivity Rule & `30p` SMS Checklist
Per [giffgaff's official deactivation policy](https://help.giffgaff.com/en/articles/242797-understanding-why-your-number-has-been-deactivated), a SIM must record **at least one qualifying chargeable action every 6 calendar months**, or it will be deactivated:

| Action | Resets 6-Month Timer? | Operational Verification Note |
| :--- | :---: | :--- |
| Send 1 standard cellular SMS (e.g., to `+86` or `+44`) | ✅ **Yes** | **Lowest-cost keep-alive (`30p`/text; 2 texts = `60p`—check live tariff)**; verify actual `£0.30` deduction on your [Usage Statement](https://getgiffgaff.com/en/guides/giffgaff-usage-statement-balance-check/) after 24–48h |
| Make a brief outbound voice call or chargeable session | ✅ **Yes** | Billed at `£1.00/min` in China; keep Data Roaming OFF |
| Redeem a `£10` top-up voucher or buy credit/plan | ✅ **Yes** | Ideal when remaining PAYG credit drops below `£2` |
| Leave phone powered on / receive free OTP texts (`£0`) | ❌ **No** | **#1 Deactivation Trap**: free incoming SMS produces zero billing record |
| Send Wi-Fi iMessage or Android RCS chat messages | ❌ **Do Not Rely** | Does not hit carrier SMS billing unless `30p` credit is deducted; disable RCS/iMessage before sending your keep-alive SMS |

- **5th-Month Safety Buffer**: Right after every keep-alive SMS, export a 5th-calendar-month alert (`~150 days`) via the **[Keep-Number `.ics` Calendar Reminder](https://getgiffgaff.com/en/tools/keep-number-reminder/?utm_source=dist_github)** (or the sibling repo's Python 3 CLI script).

### 1.2 Term 2.9 Extended Overseas Roaming Policy Exposure
- Under [giffgaff Terms & Conditions](https://www.giffgaff.com/boiler-plate/terms) (Section 2.9), giffgaff SIMs are designed primarily for UK residents with periodic travel. Numbers living permanently outside the UK without UK network presence may still face policy reviews or roaming restrictions **even when** 6-month inactivity texts are sent on time.
- **Practical Mitigation**:
  1. Keep Airtime Credit modest (`~£10` range rather than stockpiling large balances).
  2. Configure TOTP Authenticator apps / Passkeys on Day 1 across all banking, developer, and AI accounts.
  3. Run the **[2026 Disconnection Risk & Alternatives Checker](https://getgiffgaff.com/tools/disconnection-risk-check/?utm_source=dist_github)** and read [2026 Overseas Roaming Disconnection & Safer Backup Alternatives](https://getgiffgaff.com/en/guides/giffgaff-overseas-roaming-disconnection-alternatives-2026/).

---

## 2. China Mainland PAYG Roaming Tariffs, 30-Second Anti-Drain Setup & Shortcodes

- **China Mainland PAYG Rates**: Incoming SMS **`£0` (Free)** · Outbound SMS **`£0.30`/text** · Voice calls **`£1.00`/min** · Voicemail **`£1.00`/min** · Mobile data **`£0.20`/MB** (`~£200/GB` scale).
- **30-Second Silent-Drain Shield**:
  1. Turn **Data Roaming OFF** on the giffgaff SIM slot and disable *Allow Cellular Data Switching* / *Wi-Fi Assist* (50 MB wipes out `£10`).
  2. On iPhone, untick your `+44` number in *Settings → Apps → Messages → Send & Receive* and *FaceTime* to prevent silent **`30p`** UK registration SMS charges ([Fix Guide](https://getgiffgaff.com/en/guides/uk-number-imessage-activation-charges/)).
  3. Request **Voicemail deactivation** via a giffgaff Agent so unanswered roaming calls do not forward to voicemail at `£1/min`.
- **Official Shortcodes & Formatting** ([UK `+44` Formatter & Shortcodes Tool](https://getgiffgaff.com/tools/uk-number-formatter/?utm_source=dist_github)):
  - `*100#` — Check PAYG credit balance (if USSD fails on roaming towers, check the giffgaff App / web dashboard).
  - Text `NUMBER` to `43430` — Free reply with your `+44` mobile number and member name.
  - Text `PAC` to `65075` — Request a PAC port-out code (or request online via dashboard).

---

## 3. Post-Deactivation Rescue: 30-Day PAC Port-Out & 90-Day Credit Refund Windows

Once a giffgaff number is deactivated for inactivity, it **cannot be reactivated on giffgaff**, **but two official time-limited rescue windows exist**:

1. **30-Day PAC Port-Out Window**: Eligible holders have **30 days** from deactivation to obtain a 9-digit **PAC (Porting Authorisation Code)** and port their `+44` number to another UK network before permanent recycling ([UK PAC Port-Out Guide](https://getgiffgaff.com/en/guides/giffgaff-pac-code-port-out-uk/)).
2. **90-Day Eligible Credit Refund Window**: Within **90 days** of deactivation, contact an official giffgaff Agent to request a refund of eligible remaining PAYG Airtime Credit (accounts terminated for Terms/fraud violations excluded).

---

## 4. China Bank Card 3DS2 Decline Voucher Fix & G2 4-Step Ownership Handover

### 4.1 Resolving China Bank Card 3DS2 Payment Declines
- Mainland China UnionPay (`62`-prefix) cards are unsupported, and dual-currency Visa/Mastercard cards often fail UK telecom **3-D Secure (3DS2)** verification.
- **Stop retrying after 1–2 declines** to avoid duplicate pending holds or checkout blocks. Switch to **`Redeem a voucher`** on `giffgaff.com/activate` (or `giffgaff.com/buy/redeem`) using an **official 16-digit `£10` giffgaff voucher**, after validating your postcode format in the [UK Postcode Validator](https://getgiffgaff.com/tools/uk-postcode/?utm_source=dist_github) (never use fake address generators).
- Walkthrough: [giffgaff 3DS Payment Failed & Voucher Fix](https://getgiffgaff.com/en/guides/giffgaff-payment-3ds-failed-fix/).

### 4.2 G2 Pre-Activated SIM: 4-Step Day-1 Ownership Handover
When buying a pre-activated SIM (e.g., `¥218` G2 Credit SIM) to save `¥30` over the blank SIM + retail voucher combo, complete exclusive account takeover and substantially reduce seller recovery risk on Day 1:
1. **Change Account Email** at `giffgaff.com/profile/details` to your own permanent personal email.
2. **Reset Account Password** to a unique password stored in your password manager.
3. **Verify Auto-Renew & Auto-Topup = OFF** under *Payment details* with zero saved payment cards.
4. **Apply 30-Second Phone Anti-Drain Settings** and export your 5th-month alert via the [`.ics` Reminder Tool](https://getgiffgaff.com/en/tools/keep-number-reminder/?utm_source=dist_github).

---

## 5. Hardware & Security Pitfalls: No Signal, SMS OTP, PIN `5555` / PUK Lock & SIM Swap

- **No Signal / Missing OTP SMS in China**:
  - Run a **Manual Roam** onto **China Mobile** or **China Unicom** and verify APN settings (`giffgaff.com` / `gg` / `p`) via the [APN Config Generator](https://getgiffgaff.com/tools/apn-config-generator/?utm_source=dist_github).
  - Drop the UK leading `0` (`+44 7xxx`) and check Android overseas SMS spam/quarantine folders ([SMS Verification Troubleshooting](https://getgiffgaff.com/en/guides/giffgaff-sms-verification-troubleshoot/)).
- **Default SIM PIN `5555` & PUK Hardware Brick Hazard**:
  - Default giffgaff SIM PIN is **`5555`**. Three incorrect PIN attempts trigger a PUK prompt—retrieve your official 8-digit PUK at `giffgaff.com/profile/details#puk`. **Never guess PUK codes**: 10 wrong PUK entries permanently brick the SIM chip ([PUK Unlock Guide](https://getgiffgaff.com/en/guides/giffgaff-puk-code-unlock-sim/)).
- **SIM Swap Window (`04:30–21:30` UK Time)**:
  - Damaged SIMs, PUK-bricked chips, or deleted eSIMs can be moved onto an unactivated **G0 Blank SIM (`¥89` CNY ref)** via `Replace my SIM` inside your existing account (`£0` carrier swap fee, open **4:30am–9:30pm UK time**). **Never click "Report Lost or Stolen"** unless truly stolen, as lost/stolen bars block blank G0 SIM Swaps ([SIM Swap Guide](https://getgiffgaff.com/en/guides/giffgaff-sim-swap-lost-sim-replacement/) · [Hacked Account / SIM Bar Triage](https://getgiffgaff.com/en/guides/giffgaff-account-hacked-stolen-sim-bar-triage/)).

---

## 6. eSIM Provisioning Rules, China iPhone Air eSIM-Only Reality & EU Roaming Cap

- **App-Only eSIM Provisioning**: giffgaff issues eSIMs exclusively via the official giffgaff App (no reusable static QR code; see [Deleted eSIM Recovery](https://getgiffgaff.com/en/guides/giffgaff-esim-deleted-reinstall/)). Check device support first in the [eSIM Compatibility Checker](https://getgiffgaff.com/tools/esim-compatibility/?utm_source=dist_github).
- **Mainland China iPhone Air (eSIM-Only) Reality**: Has no physical SIM tray (cannot accept physical SIMs or `ESTKme` / `Xesim` / `5ber` adapters) and follows mainland China eSIM regulatory rules—do not attempt geofence bypasses; use an unlocked physical-SIM spare handset instead ([eSIM-Only iPhone Outside UK](https://getgiffgaff.com/en/guides/esim-only-iphone-activate-giffgaff-outside-uk-2026/)).
- **EU Roaming 5 GB Cap**: Monthly UK plans include up to **5 GB** EU fair-use roaming data per cycle; non-EU border zones like Switzerland incur separate PAYG/roaming charges ([Switzerland Border Charges](https://getgiffgaff.com/en/guides/giffgaff-eu-roaming-switzerland-border-charges/)).

---

## 7. Strict Compliance, Privacy & Non-Official Boundaries

1. **No Unconditional OTP or Platform Approval Guarantee**: Third-party apps, AI services, and financial institutions enforce independent IP, device, and KYC checks; SMS delivery or signup approval is never unconditionally guaranteed.
2. **Zero Virtual SMS Platforms / Zero Address Fabrication**: We never operate shared SMS-receiving pools or VoIP farms, never teach fabricated US E911 or UK billing addresses, and never promote terminal geofence workarounds.
3. **Zero Credential Collection**: `getgiffgaff.com` never logs into customer carrier accounts and never asks for passwords, SMS OTP codes, PAC codes, full unredeemed 16-digit voucher codes, bank card numbers, or ID scans.
4. **Independent Third-Party Entity**: Maintained independently by [getgiffgaff.com](https://getgiffgaff.com/) ([English Hub](https://getgiffgaff.com/en/?utm_source=dist_github) · [Tools](https://getgiffgaff.com/en/tools/?utm_source=dist_github) · [Compare](https://getgiffgaff.com/compare/?utm_source=dist_github)), unaffiliated with giffgaff Ltd. or any carrier.

---

## 8. Resource Appendix: 12 Free Browser Tools, 2026–2027 Use-Case Matrix & Cost Reference

### 8.1 12 Free Zero-Login Browser Tools (Pure Client-Side)

All utilities run locally in your browser with **no login, no tracking of phone numbers/ICCIDs, and bilingual EN/ZH support**:

👉 **Hubs**: [English Tools Hub (`/en/tools/`)](https://getgiffgaff.com/en/tools/?utm_source=dist_github) · [中文工具中心 (`/tools/`)](https://getgiffgaff.com/tools/?utm_source=dist_github)

| # | Tool Name | What It Solves | Canonical Tool URL |
| :---: | :--- | :--- | :--- |
| 1 | **China Phone & Overseas SIM / eSIM Compatibility Checker** | Checks 9 handset sale regions (China/HK/US/Global iPhone & Android) across 6 overseas SIM types, native eSIM limits & physical eSIM writers | [Open Checker](https://getgiffgaff.com/en/tools/china-phone-sim-compatibility/?utm_source=dist_github) |
| 2 | **30-Second Smart Overseas SIM Selector** | Matches UK (`+44`), HK (`+852`), and US (`+1`) options across our 4 UK + 6 HK/US curated lineup to your SIM tray, use case, and budget | [Run Selector](https://getgiffgaff.com/tools/sim-selector/?utm_source=dist_github) |
| 3 | **giffgaff eSIM & Device Compatibility Checker** | Verifies exact handset models & sale regions (including **eSIM-only China-mainland iPhone Air** and US eSIM-only iPhones) before setup | [Check Device](https://getgiffgaff.com/tools/esim-compatibility/?utm_source=dist_github) |
| 4 | **UK Postcode Format Validator & Activation Helper** | Validates BS 7666 UK postcode syntax locally (e.g., `SW1A 1AA`) and explains compliant address entry before SIM activation | [Validate Postcode](https://getgiffgaff.com/tools/uk-postcode/?utm_source=dist_github) |
| 5 | **giffgaff G0 / G2 Cash Cost Calculator** | Compares single-path CNY cash outlay across G2 Pre-Activated (`¥218`), G0 + `£10` Voucher Combo (`¥248`), and G0 Blank (`¥89`) alongside GBP credit | [Compare G0 vs G2](https://getgiffgaff.com/tools/g0-g2-total-cost/?utm_source=dist_github) |
| 6 | **giffgaff China PAYG Roaming Cost Calculator** | Estimates mainland China PAYG credit burn (`30p`/SMS, `20p`/MB data, `£1`/min calls, `£0` incoming SMS) vs 30-day Travel Data Add-ons | [Calculate Costs](https://getgiffgaff.com/tools/china-roaming-cost/?utm_source=dist_github) |
| 7 | **UK Network Coverage & China Roaming Signal Checker** | Checks UK O2 host routing plus OS-specific China Mobile / China Unicom Manual Roam steps and cellular anti-drain checklists | [Check Signal](https://getgiffgaff.com/tools/network-coverage-checker/?utm_source=dist_github) |
| 8 | **giffgaff 2026 Disconnection Risk & Alternatives Checker** | Separates 6-calendar-month inactivity from Term 2.9 extended overseas roaming risk, with 30-day PAC & 90-day refund guidance | [Open Diagnostic](https://getgiffgaff.com/tools/disconnection-risk-check/?utm_source=dist_github) |
| 9 | **giffgaff Keep-Number Calendar Reminder (`.ics`)** | Verifies qualifying chargeable actions and exports a 5th-calendar-month `.ics` reminder for Apple / Google / Outlook calendars | [Generate `.ics`](https://getgiffgaff.com/en/tools/keep-number-reminder/?utm_source=dist_github) |
| 10 | **giffgaff APN Config Generator & Manual Roam Helper** | Generates official Internet APN parameters (`giffgaff.com` / `gg` / `p` / MCC `234` / MNC `10`) and iOS/Android Manual Roam workflows | [Generate APN](https://getgiffgaff.com/tools/apn-config-generator/?utm_source=dist_github) |
| 11 | **UK `+44` Mobile Number Formatter & Shortcodes Reference** | Formats `07xxx`, `+44 7xxx`, and E.164 inputs locally for bank/AI forms, with official shortcodes (`*100#`, `43430`, `43431`, `1626`, `65075`) | [Format `+44`](https://getgiffgaff.com/tools/uk-number-formatter/?utm_source=dist_github) |
| 12 | **Offline ICCID & 32-Digit EID Decoder (Luhn + Mod-97)** | Locally validates 18–20 digit SIM ICCIDs (Luhn + UK/HK/US carrier prefixes) and 32-digit eSIM EIDs (GSMA SGP.22 ISO 7064 Mod-97 + check digits) | [Decode ICCID/EID](https://getgiffgaff.com/en/tools/iccid-eid-decoder/?utm_source=dist_github) |

### 8.2 2026–2027 Physical SIM Real-World Use-Case Quick Reference

| Use Case | Why a Physical UK `+44` SIM Works Well | Key Configuration & Honest Risk Boundary | Reference Guide |
| :--- | :--- | :--- | :--- |
| **AI & Developer Account 2FA**<br>*(OpenAI Codex / ChatGPT, Claude / Claude Code, Gemini / AI Studio, X / Grok Bot, Meta Muse, GitHub)* | Real UK mobile range (O2 UK MVNO, non-VoIP) avoids automated VoIP/disposable-number rejections common with Google Voice, TextNow, and public SMS sites. | **No unconditional OTP/approval guarantee**: platforms evaluate IP reputation, browser fingerprint, and billing region independently. Enable **TOTP Authenticator or Passkeys on Day 1**. | [EN AI Verification Matrix](https://getgiffgaff.com/en/guides/uk-physical-sim-ai-phone-verification-grok-muse-2027/) · [Codex Phone Fix](https://getgiffgaff.com/en/guides/openai-codex-add-phone-verification-fix/) · [Google AI Studio Fix](https://getgiffgaff.com/en/guides/google-ai-studio-free-tier-verification-required/) |
| **Cross-Border Banking & Fintech**<br>*(Wise, Stripe, PayPal, Airwallex, iFast, Revolut)* | Privately owned, non-shared `+44` mobile line on `£0`/month PAYG (`~60p`/year keep-alive) with free incoming SMS in mainland China. | Always drop the UK domestic leading `0` (`07123 456789` → `+44 7123456789`). Never use a single overseas roaming SIM as your sole recovery factor—add Passkeys/app 2FA + a backup SIM. | [Wise / PayPal / Stripe](https://getgiffgaff.com/en/guides/giffgaff-wise-paypal-stripe/) · [Airwallex / Mercury / Revolut](https://getgiffgaff.com/en/guides/airwallex-mercury-revolut-business-physical-sim-2026/) |
| **UK Study Pre-Departure & Return**<br>*(University Forms, Heathrow Landing, Leaving UK PAC Keep-Number)* | Pre-departure students get a live `+44` number before flying; returning graduates can switch off monthly plans onto `£0`/month PAYG (or port via PAC) before leaving the UK. | Keep `Pay As You Go` while in China; only buy UK monthly data plans when landing in the UK, and turn off auto-renew before flying home. | [Keep UK Number Before Leaving UK](https://getgiffgaff.com/en/guides/keep-uk-number-before-leaving-uk-port-to-giffgaff-pac/) · [UK Pre-Departure SIM (ZH)](https://getgiffgaff.com/guides/uk-study-pre-departure-giffgaff-activated-sim/) |
| **China-Mainland iPhone & Android Anti-Drain**<br>*(incl. China iPhone Air eSIM-Only Hardware Limits)* | Unlocked dual-SIM phones roam onto China Mobile / China Unicom automatically for free incoming OTP texts. | Lock down **3 silent balance leaks**: Data Roaming (`20p`/MB), iOS iMessage/FaceTime `+44` SMS registration (`30p`/attempt), and overseas voicemail (`£1`/min). **China-mainland iPhone Air lacks a physical SIM tray** and has regional eSIM restrictions—pair a spare unlocked physical-SIM phone rather than attempting geofence bypasses. | [Stop iMessage 30p Charges](https://getgiffgaff.com/en/guides/uk-number-imessage-activation-charges/) · [eSIM-Only iPhone Outside UK](https://getgiffgaff.com/en/guides/esim-only-iphone-activate-giffgaff-outside-uk-2026/) |

### 8.3 Transparent Cost & 4 UK + 6 HK/US Curated Lineup Pointer

To keep this keep-number manual concise without duplicating merchandise tables: `getgiffgaff.com` maintains a **4 UK + 6 HK/US curated lineup** where all independent third-party CNY retail references (e.g., G2 Pre-Activated `¥218`, G0+`£10` Voucher Combo `¥248`, G0 Blank `¥89`, Official `£10` 16-digit Voucher `¥159` zero shipping, US ENC Physical SIM `¥149`; domestic China courier confirmed separately for physical SIMs) are strictly separated from official carrier GBP/USD tariffs—see the full breakdown in our sibling **[`giffgaff-china-activation-guide` Cost Appendix](https://github.com/siuserxiaowei/giffgaff-china-activation-guide)**, **[English Shop (`/en/shop/`)](https://getgiffgaff.com/en/shop/)**, or **[G0 / G2 Cash Cost Calculator](https://getgiffgaff.com/tools/g0-g2-total-cost/?utm_source=dist_github)**.

### 8.4 Verified Open Datasets (Sibling Repo `datasets/`)

Our 5 independent research datasets (42 regional iPhone eSIM specs, 7 UK SIM brand comparison, 5-destination giffgaff roaming tariffs, UK banking SMS/app triage, and 360-day multi-SIM cost models) are published openly in our sibling repo: 👉 **[`siuserxiaowei/giffgaff-china-activation-guide/tree/main/datasets`](https://github.com/siuserxiaowei/giffgaff-china-activation-guide/tree/main/datasets)**.

## License

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) ([official legal code](https://creativecommons.org/licenses/by/4.0/legalcode)).
