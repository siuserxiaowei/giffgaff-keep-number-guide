# 2026–2027 UK giffgaff SIM Keep-Number, 3DS Voucher Fix, Roaming & Recovery Manual (Flagship Edition)

[![Updated](https://img.shields.io/badge/Updated-2026--12%20%7C%202027%20Flagship-0f766e)](https://getgiffgaff.com/en/)
[![Zero-Login Tools](https://img.shields.io/badge/Browser%20Tools-12%20Free%20Client--Side%20Utilities-1d4ed8)](https://getgiffgaff.com/en/tools/)
[![Compare Matrix](https://img.shields.io/badge/SIM%20Matrix-UK%20%2F%20HK%20%2F%20US%20Comparison-4f46e5)](https://getgiffgaff.com/compare/)

**Languages**: **[简体中文 (Chinese Complete Manual)](README.md)** · **English**  
**Quick Hubs**: [12 Free Browser Tools (EN)](https://getgiffgaff.com/en/tools/) · [12 个免费工具 (ZH)](https://getgiffgaff.com/tools/) · [English Guide Hub](https://getgiffgaff.com/en/) · [Sibling Repo: China Activation & Python `.ics` CLI](https://github.com/siuserxiaowei/giffgaff-china-activation-guide)

> **Independent Third-Party Disclaimer**: Maintained by [getgiffgaff.com](https://getgiffgaff.com/), an independent third-party bilingual UK/HK/US SIM guide, free zero-login browser tools hub, and physical SIM / official voucher retail support site. **Not affiliated with, endorsed by, or acting on behalf of giffgaff Ltd., Virgin Media O2, China Telecom Americas (ENC Mobile), or any telecom carrier.** Always check live carrier policies, roaming tariffs, PAC port-out rules, and credit refund terms on [giffgaff.com](https://www.giffgaff.com/) and [help.giffgaff.com](https://help.giffgaff.com/).

> **2026–2027 Flagship Upgrade Highlights**: Upgraded from 7 to **12 free zero-login client-side browser tools** (adding offline ICCID/EID Luhn+Mod-97 decoding, official APN config generation, UK `+44` E.164 formatting & shortcodes, and 9-region handset compatibility checks), added the **2026–2027 Real-World Physical SIM Use-Case Matrix**, **Transparent CNY vs Carrier GBP/USD Cost Table** (including G2 `¥218` 4-step handover SOP), and complete **Term 2.9 vs 6-calendar-month inactivity, 30-day PAC / 90-day refund, default PIN `5555` / PUK lock, and compliance guardrails**.

---

## Table of Contents

- [1. 12 Free Zero-Login Browser Tools (100% Client-Side)](#1-12-free-zero-login-browser-tools-100-client-side)
- [2. 2026–2027 Physical SIM Real-World Use-Case Quick Reference](#2-20262027-physical-sim-real-world-use-case-quick-reference)
- [3. Transparent Cost Comparison (CNY Retail Reference vs Carrier GBP/USD)](#3-transparent-cost-comparison-cny-retail-reference-vs-carrier-gbpusd)
- [4. Two Distinct Disconnection Risks: 6-Calendar-Month Inactivity vs Term 2.9](#4-two-distinct-disconnection-risks-6-calendar-month-inactivity-vs-term-29)
- [5. Post-Deactivation Rescue: 30-Day PAC Port-Out & 90-Day Credit Refund](#5-post-deactivation-rescue-30-day-pac-port-out--90-day-credit-refund)
- [6. China Bank Card 3DS2 Decline Fix & G2 4-Step Ownership Handover](#6-china-bank-card-3ds2-decline-fix--g2-4-step-ownership-handover)
- [7. Roaming Tariffs, 30-Second Anti-Drain Setup & Shortcodes Reference](#7-roaming-tariffs-30-second-anti-drain-setup--shortcodes-reference)
- [8. Hardware & Security Pitfalls: PIN `5555`, PUK Lock, SIM Swap & eSIM Limits](#8-hardware--security-pitfalls-pin-5555-puk-lock-sim-swap--esim-limits)
- [9. Strict Compliance, Privacy & Non-Official Boundaries](#9-strict-compliance-privacy--non-official-boundaries)

---

## 1. 12 Free Zero-Login Browser Tools (100% Client-Side)

All utilities run locally in your browser with **no login, no tracking of phone numbers/ICCIDs, and bilingual EN/ZH support**:  
👉 **Hubs**: [English Tools Hub (`/en/tools/`)](https://getgiffgaff.com/en/tools/) · [中文工具中心 (`/tools/`)](https://getgiffgaff.com/tools/)

| # | Tool Name | What It Solves | Canonical Tool URL |
| :---: | :--- | :--- | :--- |
| 1 | **China Phone & Overseas SIM / eSIM Compatibility Checker** | Checks 9 handset sale regions (China/HK/US/Global iPhone & Android) across 6 overseas SIM types, native eSIM limits & physical eSIM writers | [Open Checker](https://getgiffgaff.com/tools/china-phone-sim-compatibility/) |
| 2 | **30-Second Smart Overseas SIM Selector** | Matches UK (`+44`), HK (`+852`), and US (`+1`) physical SIM SKUs to your handset SIM tray, OTP/fintech use case, and budget | [Run Selector](https://getgiffgaff.com/tools/sim-selector/) |
| 3 | **giffgaff eSIM & Device Compatibility Checker** | Verifies exact handset models & sale regions (including **eSIM-only China-mainland iPhone Air** and US eSIM-only iPhones) before setup | [Check Device](https://getgiffgaff.com/tools/esim-compatibility/) |
| 4 | **UK Postcode Format Validator & Activation Helper** | Validates BS 7666 UK postcode syntax locally (e.g., `SW1A 1AA`) and explains compliant address entry before SIM activation | [Validate Postcode](https://getgiffgaff.com/tools/uk-postcode/) |
| 5 | **giffgaff G0 / G2 Cash Cost Calculator** | Compares single-path CNY cash outlay across G2 Pre-Activated (`¥218`), G0 + `£10` Voucher Combo (`¥248`), and G0 Blank (`¥89`) alongside GBP credit | [Compare G0 vs G2](https://getgiffgaff.com/tools/g0-g2-total-cost/) |
| 6 | **giffgaff China PAYG Roaming Cost Calculator** | Estimates mainland China PAYG credit burn (`30p`/SMS, `20p`/MB data, `£1`/min calls, `£0` incoming SMS) vs 30-day Travel Data Add-ons | [Calculate Costs](https://getgiffgaff.com/tools/china-roaming-cost/) |
| 7 | **UK Network Coverage & China Roaming Signal Checker** | Checks UK O2 host routing plus OS-specific China Mobile / China Unicom Manual Roam steps and cellular anti-drain checklists | [Check Signal](https://getgiffgaff.com/tools/network-coverage-checker/) |
| 8 | **giffgaff 2026 Disconnection Risk & Alternatives Checker** | Separates 6-calendar-month inactivity from Term 2.9 extended overseas roaming risk, with 30-day PAC & 90-day refund guidance | [Open Diagnostic](https://getgiffgaff.com/tools/disconnection-risk-check/) |
| 9 | **giffgaff Keep-Number Calendar Reminder (`.ics`)** | Verifies qualifying chargeable actions and exports a 5th-calendar-month `.ics` reminder for Apple / Google / Outlook calendars | [Generate `.ics`](https://getgiffgaff.com/tools/keep-number-reminder/) |
| 10 | **giffgaff APN Config Generator & Manual Roam Helper** | Generates official Internet APN parameters (`giffgaff.com` / `gg` / `p` / MCC `234` / MNC `10`) and iOS/Android Manual Roam workflows | [Generate APN](https://getgiffgaff.com/tools/apn-config-generator/) |
| 11 | **UK `+44` Mobile Number Formatter & Shortcodes Reference** | Formats `07xxx`, `+44 7xxx`, and E.164 inputs locally for bank/AI forms, with official shortcodes (`*100#`, `43430`, `43431`, `1626`, `65075`) | [Format `+44`](https://getgiffgaff.com/tools/uk-number-formatter/) |
| 12 | **Offline ICCID & 32-Digit EID Decoder (Luhn + Mod-97)** | Locally validates 18–20 digit SIM ICCIDs (Luhn + UK/HK/US carrier prefixes) and 32-digit eSIM EIDs (GSMA SGP.22 ISO 7064 Mod-97) | [Decode ICCID/EID](https://getgiffgaff.com/tools/iccid-eid-decoder/) |

---

## 2. 2026–2027 Physical SIM Real-World Use-Case Quick Reference

| Use Case | Why a Physical UK `+44` SIM Works Well | Key Configuration & Honest Risk Boundary | Reference Guide |
| :--- | :--- | :--- | :--- |
| **AI & Developer Account 2FA**<br>*(OpenAI Codex / ChatGPT, Claude / Claude Code, Gemini / AI Studio, X / Grok Bot, Meta Muse, GitHub)* | Real UK mobile range (O2 UK MVNO, non-VoIP) avoids automated VoIP/disposable-number rejections common with Google Voice, TextNow, and public SMS sites. | **No 100% OTP/approval guarantee**: platforms evaluate IP reputation, browser fingerprint, and billing region independently. Enable **TOTP Authenticator or Passkeys on Day 1**. | [EN AI Verification Matrix](https://getgiffgaff.com/en/guides/uk-physical-sim-ai-phone-verification-grok-muse-2027/) · [Codex Phone Fix](https://getgiffgaff.com/en/guides/openai-codex-add-phone-verification-fix/) · [Google AI Studio Fix](https://getgiffgaff.com/en/guides/google-ai-studio-free-tier-verification-required/) |
| **Cross-Border Banking & Fintech**<br>*(Wise, Stripe, PayPal, Airwallex, iFast, Revolut)* | Privately owned, non-shared `+44` mobile line on `£0`/month PAYG (`~60p`/year keep-alive) with free incoming SMS in mainland China. | Always drop the UK domestic leading `0` (`07123 456789` → `+44 7123456789`). Never use a single overseas roaming SIM as your sole recovery factor—add Passkeys/app 2FA + a backup SIM. | [Wise / PayPal / Stripe](https://getgiffgaff.com/en/guides/giffgaff-wise-paypal-stripe/) · [Airwallex / Mercury / Revolut](https://getgiffgaff.com/en/guides/airwallex-mercury-revolut-business-physical-sim-2026/) |
| **UK Study Pre-Departure & Return**<br>*(University Forms, Heathrow Landing, Leaving UK PAC Keep-Number)* | Pre-departure students get a live `+44` number before flying; returning graduates can switch off monthly plans onto `£0`/month PAYG (or port via PAC) before leaving the UK. | Keep `Pay As You Go` while in China; only buy UK monthly data plans when landing in the UK, and turn off auto-renew before flying home. | [Keep UK Number Before Leaving UK](https://getgiffgaff.com/en/guides/keep-uk-number-before-leaving-uk-port-to-giffgaff-pac/) · [UK Pre-Departure SIM (ZH)](https://getgiffgaff.com/guides/uk-study-pre-departure-giffgaff-activated-sim/) |
| **China-Mainland iPhone & Android Anti-Drain**<br>*(incl. China iPhone Air eSIM-Only Hardware Limits)* | Unlocked dual-SIM phones roam onto China Mobile / China Unicom automatically for free incoming OTP texts. | Lock down **3 silent balance leaks**: Data Roaming (`20p`/MB), iOS iMessage/FaceTime `+44` SMS registration (`30p`/attempt), and overseas voicemail (`£1`/min). **China-mainland iPhone Air lacks a physical SIM tray** and has regional eSIM restrictions—pair a spare unlocked physical-SIM phone rather than attempting geofence bypasses. | [Stop iMessage 30p Charges](https://getgiffgaff.com/en/guides/uk-number-imessage-activation-charges/) · [eSIM-Only iPhone Outside UK](https://getgiffgaff.com/en/guides/esim-only-iphone-activate-giffgaff-outside-uk-2026/) |

---

## 3. Transparent Cost Comparison (CNY Retail Reference vs Carrier GBP/USD)

> **Pricing & Currency Separation**: All **CNY (`¥`)** prices below are independent third-party retail reference prices on [getgiffgaff.com/en/shop/](https://getgiffgaff.com/en/shop/) (confirmed 1-on-1 in writing before payment; domestic China courier fee confirmed separately for physical SIMs; **zero shipping** for digital vouchers). They are **completely separate** from official carrier **GBP (`£`)** or **USD (`$`)** top-ups and plans billed by giffgaff or ENC Mobile.

| SKU / Path | CNY Retail Reference (`getgiffgaff.com`) | Carrier Credit / Official Top-Up Included? | Requires Foreign 3DS Bank Card? | Ideal User Profile | Reference Page |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **G2 Pre-Activated UK giffgaff Credit SIM** | **¥218** *(+ China courier)* | **Yes** — single-SIM non-reused activation with `~£10–£14` verified PAYG credit & activation date confirmed before payment | **No** | Ready-to-use `+44` SIM skipping activation & 3DS blocks (**saves ¥30** vs `¥248` combo; complete 4-step handover on Day 1) | [EN G2 Spec](https://getgiffgaff.com/en/shop/giffgaff-g2/) · [Card-Free Cost Math](https://getgiffgaff.com/en/guides/buy-pre-activated-giffgaff-sim-without-uk-card/) |
| **G0 Blank SIM + `£10` Official Voucher Combo** | **¥248** *(+ China courier)*<br>*(`¥89` SIM + `¥159` Voucher)* | **Yes** — includes 16-digit official `£10` voucher redeemable for `£10` PAYG Airtime Credit | **No** | Buyers without a foreign 3DS card who want fresh, first-hand personal email activation on `giffgaff.com/activate` | [EN Combo Spec](https://getgiffgaff.com/en/shop/giffgaff-g0-voucher-combo/) |
| **G0 Blank Physical UK giffgaff SIM** | **¥89** *(+ China courier)* | **No** — buyer pays mandatory **`£10` minimum** official carrier top-up at activation (`£0` carrier fee if used for SIM Swap) | **Yes** *(unless using a voucher / PayPal)* | Buyers with a working foreign 3DS Visa/Mastercard/PayPal, or existing holders running a **SIM Swap** replacement | [G0 vs G2 Comparison](https://getgiffgaff.com/en/guides/giffgaff-g0-vs-g2-which-to-buy/) · [G0 Spec (ZH)](https://getgiffgaff.com/shop/giffgaff-g0/) |
| **Official `£10` 16-Digit Digital Voucher** | **¥159** *(zero shipping)* | **Yes** — redeems directly into **`£10` PAYG Airtime Credit** at `giffgaff.com/activate` or `giffgaff.com/buy/redeem` | **No** | Resolving China bank card 3DS2 declines during activation or topping up existing PAYG credit | [Voucher Page (ZH)](https://getgiffgaff.com/shop/giffgaff-voucher/) · [3DS Voucher Fix](https://getgiffgaff.com/en/guides/giffgaff-payment-3ds-failed-fix/) |
| **US ENC Mobile Physical SIM (`+1`)** *(iPhone SKU)* | **¥149** *(+ China courier)* | **Separate** — carrier USD plan/top-up billed separately per ENC Mobile official rates | **Carrier rules apply** | Native US `+1` (T-Mobile US MVNO) via Wi-Fi Calling; requires **unlocked Apple iPhone** & genuine compliant US E911 address | [ENC E911 & Wi-Fi Calling](https://getgiffgaff.com/en/guides/enc-mobile-activation-e911-wifi-calling/) · [ENC vs Tello](https://getgiffgaff.com/en/guides/enc-vs-tello-us-sim-comparison/) |

- **Annual Carrier Keep-Number Cost (giffgaff PAYG)**: `£0`/month base fee; sending **1 standard cellular SMS (`30p`) every 5 calendar months** costs **`~£0.60/year`** from your existing GBP Airtime Credit. Run custom scenarios in the [G0 / G2 Cash Cost Calculator](https://getgiffgaff.com/tools/g0-g2-total-cost/).

---

## 4. Two Distinct Disconnection Risks: 6-Calendar-Month Inactivity vs Term 2.9

Long-term overseas holders in 2026–2027 **must distinguish two completely separate carrier mechanisms**:

### 4.1 Six-Calendar-Month Inactivity Deactivation
- **Rule**: Per [giffgaff's official deactivation policy](https://help.giffgaff.com/en/articles/242797-understanding-why-your-number-has-been-deactivated), a SIM must record **at least one qualifying chargeable action every 6 calendar months** (outbound cellular call/SMS, chargeable mobile data connection, or credit/plan purchase).
- **Common Traps**:
  - **Free incoming OTP texts (`£0`) and keeping the phone powered on do NOT reset the 6-month timer.**
  - **Wi-Fi RCS / iMessage texts do NOT count**—ensure you send a real cellular SMS and verify the `£0.30` deduction on your [giffgaff Usage Statement](https://getgiffgaff.com/en/guides/giffgaff-usage-statement-balance-check/).
- **5th-Month Safety Buffer**: Export an automated 5th-month alert right after every keep-alive SMS using the [Keep-Number `.ics` Calendar Reminder](https://getgiffgaff.com/tools/keep-number-reminder/).

### 4.2 Term 2.9 Extended Overseas Roaming Policy Exposure
- Under [giffgaff Terms & Conditions](https://www.giffgaff.com/boiler-plate/terms) (Section 2.9), giffgaff SIMs are designed primarily for UK residents with periodic travel. Numbers living permanently outside the UK without UK network presence may still face policy reviews or roaming disconnections **even when** 6-month inactivity texts are sent on time.
- **Practical Mitigation**:
  1. Keep Airtime Credit modest (`~£10` range rather than stockpiling large balances).
  2. Configure TOTP Authenticator apps / Passkeys on Day 1 across all banking, developer, and AI accounts.
  3. Run the **[2026 Disconnection Risk & Alternatives Checker](https://getgiffgaff.com/tools/disconnection-risk-check/)** and read [2026 Overseas Roaming Disconnection & Safer Backup Alternatives](https://getgiffgaff.com/en/guides/giffgaff-overseas-roaming-disconnection-alternatives-2026/).

---

## 5. Post-Deactivation Rescue: 30-Day PAC Port-Out & 90-Day Credit Refund

Once a giffgaff number is deactivated for inactivity, it **cannot be reactivated on giffgaff**, **but two official time-limited rescue windows exist**:

1. **30-Day PAC Port-Out Window**: Eligible holders have **30 days** from deactivation to obtain a 9-digit **PAC (Porting Authorisation Code)** and port their `+44` number to another UK network before permanent recycling ([UK PAC Port-Out Guide](https://getgiffgaff.com/en/guides/giffgaff-pac-code-port-out-uk/)).
2. **90-Day Eligible Credit Refund Window**: Within **90 days** of deactivation, contact an official giffgaff Agent to request a refund of eligible remaining PAYG Airtime Credit (accounts terminated for Terms/fraud violations excluded).

---

## 6. China Bank Card 3DS2 Decline Fix & G2 4-Step Ownership Handover

### 6.1 Resolving China Bank Card 3DS2 Payment Declines
- Mainland China UnionPay (`62`-prefix) cards are unsupported, and dual-currency Visa/Mastercard cards often fail UK telecom **3-D Secure (3DS2)** verification.
- **Stop retrying after 1–2 declines** to avoid duplicate pending holds or checkout blocks. Switch to **`Redeem a voucher`** on `giffgaff.com/activate` (or `giffgaff.com/buy/redeem`) using an **official 16-digit `£10` giffgaff voucher**, after validating your postcode format in the [UK Postcode Validator](https://getgiffgaff.com/tools/uk-postcode/).
- Walkthrough: [giffgaff 3DS Payment Failed & Voucher Fix](https://getgiffgaff.com/en/guides/giffgaff-payment-3ds-failed-fix/).

### 6.2 G2 Pre-Activated SIM: 4-Step Day-1 Ownership Handover
When buying a pre-activated SIM (e.g., `¥218` G2 Credit SIM) to save `¥30` over the blank SIM + retail voucher combo, lock down exclusive ownership on Day 1:
1. **Change Account Email** at `giffgaff.com/profile/details` to your own permanent personal email.
2. **Reset Account Password** to a unique password stored in your password manager.
3. **Verify Auto-Renew & Auto-Topup = OFF** under *Payment details* with zero saved payment cards.
4. **Apply 30-Second Phone Anti-Drain Settings** and export your 5th-month alert via the [`.ics` Reminder Tool](https://getgiffgaff.com/tools/keep-number-reminder/).

---

## 7. Roaming Tariffs, 30-Second Anti-Drain Setup & Shortcodes Reference

- **China Mainland PAYG Rates**: Incoming SMS **`£0` (Free)** · Outbound SMS **`£0.30`/text** · Voice calls **`£1.00`/min** · Voicemail **`£1.00`/min** · Mobile data **`£0.20`/MB**.
- **30-Second Silent-Drain Shield**:
  1. Turn **Data Roaming OFF** on the giffgaff SIM slot and disable *Allow Cellular Data Switching* / *Wi-Fi Assist*.
  2. On iPhone, untick your `+44` number in *Settings → Apps → Messages → Send & Receive* and *FaceTime* to prevent silent **`30p`** UK registration SMS charges ([Fix Guide](https://getgiffgaff.com/en/guides/uk-number-imessage-activation-charges/)).
  3. Request **Voicemail deactivation** via a giffgaff Agent so unanswered roaming calls do not forward to voicemail at `£1/min`.
- **Official Shortcodes & Formatting** ([UK `+44` Formatter & Shortcodes Tool](https://getgiffgaff.com/tools/uk-number-formatter/)):
  - `*100#` — Check PAYG credit balance (if USSD fails on roaming towers, check the giffgaff App / web dashboard).
  - Text `NUMBER` to `43430` — Free reply with your `+44` mobile number and member name.
  - Text `PAC` to `65075` — Request a PAC port-out code (or request online via dashboard).

---

## 8. Hardware & Security Pitfalls: PIN `5555`, PUK Lock, SIM Swap & eSIM Limits

- **Default SIM PIN `5555` & PUK Hard-Lock Hazard**:
  - Default giffgaff SIM PIN is **`5555`**. Three incorrect PIN attempts trigger a PUK prompt—retrieve your official 8-digit PUK at `giffgaff.com/profile/details#puk`. **Never guess PUK codes**: 10 wrong PUK entries permanently brick the SIM chip ([PUK Unlock Guide](https://getgiffgaff.com/en/guides/giffgaff-puk-code-unlock-sim/)).
- **SIM Swap Window (`04:30–21:30` UK Time)**:
  - Damaged SIMs, PUK-bricked chips, or deleted eSIMs can be moved onto an unactivated **G0 Blank SIM (`¥89`)** via `Replace my SIM` inside your existing account (`£0` carrier swap fee, open **4:30am–9:30pm UK time**). **Never click "Report Lost or Stolen"** unless truly stolen, as lost/stolen bars block blank G0 SIM Swaps ([SIM Swap Guide](https://getgiffgaff.com/en/guides/giffgaff-sim-swap-lost-sim-replacement/) · [Hacked Account / SIM Bar Triage](https://getgiffgaff.com/en/guides/giffgaff-account-hacked-stolen-sim-bar-triage/)).
- **eSIM Reinstall & China iPhone Air Reality**:
  - giffgaff issues eSIMs exclusively via the official giffgaff App (no reusable static QR code; see [Deleted eSIM Recovery](https://getgiffgaff.com/en/guides/giffgaff-esim-deleted-reinstall/)).
  - **Mainland China iPhone Air (eSIM-only)** has no physical SIM tray (cannot accept physical SIMs or `ESTKme` / `Xesim` / `5ber` adapters) and follows mainland China eSIM regulatory rules—do not attempt geofence bypasses; use an unlocked physical-SIM spare handset instead.

---

## 9. Strict Compliance, Privacy & Non-Official Boundaries

1. **No 100% OTP or Platform Approval Guarantee**: Third-party apps, AI services, and financial institutions enforce independent IP, device, and KYC checks; SMS delivery or signup approval is never guaranteed 100%.
2. **Zero Virtual SMS Platforms / Zero Address Fabrication**: We never operate shared SMS-receiving pools or VoIP farms, never teach fabricated US E911 or UK billing addresses, and never promote terminal geofence workarounds.
3. **Zero Credential Collection**: `getgiffgaff.com` never logs into customer carrier accounts and never asks for passwords, SMS OTP codes, PAC codes, full unredeemed 16-digit voucher codes, bank card numbers, or ID scans.
4. **Independent Third-Party Entity**: Maintained independently by [getgiffgaff.com](https://getgiffgaff.com/) ([English Hub](https://getgiffgaff.com/en/) · [Tools](https://getgiffgaff.com/en/tools/) · [Compare](https://getgiffgaff.com/compare/)), unaffiliated with giffgaff Ltd. or any carrier.
