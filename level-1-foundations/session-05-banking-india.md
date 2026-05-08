# L1 · Session 05: Banking India — Accounts, Rails, and the Multi-Account Architecture

**Your bank is not just where money sits. It is the *plumbing* of your entire financial life. A clean architecture (3–4 purposeful accounts, the right rails, hardened security) buys you years of compounding silently. A messy one (one bloated SB account, no rails knowledge, weak KYC hygiene) leaks money and exposes you to fraud.**

| Detail | Value |
|---|---|
| Duration | ~2 hours |
| Difficulty | Level 1 — Foundations |
| Prerequisites | Sessions 01–04 (savings rate, budget, EF, debt awareness) |
| Goal | Design your personal multi-account architecture, understand each Indian payment rail (UPI / IMPS / NEFT / RTGS / NACH), and lock down the security stack so a stolen phone or compromised UPI handle cannot empty your accounts. |

---

## Section 1: Concepts & Mental Models
*~15 minutes*

### 1.1 What a Bank Actually Does for You

Drop all marketing talk. A bank, for *you*, is **three things**:

```
1. STORAGE          — keeps your cash, with DICGC insurance up to ₹5L per
                       depositor per bank.
2. RAILS            — moves money to/from anyone in India in seconds (UPI),
                       hours (NEFT/IMPS), or for large sums (RTGS).
3. CREDENTIAL HUB   — your PAN-linked KYC identity that other financial
                       institutions (MFs, brokers, insurers) trust.
```

Everything else (cards, loans, FDs, demat, investments via the bank app) is a *product layer* sold on top of those three primitives.

### 1.2 The Single Most Important Mental Shift

> **Stop thinking of banking as one account. Start thinking of it as 3–4 accounts, each with one job.**

This is the architectural unlock. A single bloated savings account is where:
- Salary lands
- Rent and EMIs leave from
- Eating-out and shopping debits happen
- The "emergency fund" technically lives
- Investment SIPs are funded
- Family transfers go out

When everything mixes, you have **zero visibility** into what's happening. The same ₹4L sitting there *feels* simultaneously like savings, EF, and spending money. **Money flagged as one thing tends to behave that way.**

### 1.3 The 3-Account Default (and the 4-Account Upgrade)

```
┌──────────────────────────────────────────────────────────────────┐
│  ACCOUNT          ROLE                      AT WHICH BANK        │
├──────────────────────────────────────────────────────────────────┤
│  A. SALARY /      Salary lands here. Auto-   Whichever your      │
│     PRIMARY       debits to other accounts   employer / regular  │
│                   on day 1–2 of month.       transfers use       │
│                                                                  │
│  B. SPENDING /    Daily spend, UPI, cards.    Same OR different  │
│     OPS           Linked to most UPI.         (some prefer       │
│                   "Hot wallet."              different bank)     │
│                                                                  │
│  C. SAVINGS &     EF Tier 1. Sweep FD.       Different bank      │
│     EF (FREEZE    No UPI, no debit card.     (DICGC ₹5L          │
│     ACCOUNT)      "Cold storage."            consideration)      │
│                                                                  │
│  D. (Upgrade)     Investments + family       Often the same as A │
│     INVESTING     transfers, mapped via      (mapped to broker / │
│                   broker / MF folio          AMC platform)       │
└──────────────────────────────────────────────────────────────────┘
```

The friction of moving money from C → B is the *whole point*. It stops impulse spending of EF, makes "wants" use only what's in B, and silently enforces savings rate.

---

## Section 2: Deep Dive — Accounts, Rails, and Security
*~30 minutes*

### 2.1 Types of Bank Accounts in India

> *Confidence: **confirmed** for product categories; specific rates **likely current**, verify on bank websites.*

| Account type | Who it's for | Notable features |
|---|---|---|
| **Savings (SB) — regular** | Default for individuals | 2.5–3.5% interest at large banks; quarterly compounded; minimum balance varies (₹2k–₹10k). |
| **Salary account** | Salaried employees | Same as SB but **zero balance** typically; some include free demat / preferred rates. Often becomes "regular SB" if employer changes — verify. |
| **Current** | Businesses | No interest. Higher transaction limits. Not for individuals usually. |
| **Recurring Deposit (RD)** | Monthly savers | Locks in a fixed ₹/month at a fixed rate (~6.5–7.5%) for 6m–10y. |
| **Fixed Deposit (FD)** | Lump-sum savers | One-time deposit at fixed rate (6.5–7.5%, more at SFBs); penalty for premature break. |
| **Sweep-in / MOD / 2-in-1** | Emergency-fund holders | SB account with auto-sweep above a threshold into FDs; auto-breaks on debit. Best of both worlds. |
| **NRE (Non-Resident External)** | NRIs sending Indian-earning forex back | Tax-free interest; fully repatriable. |
| **NRO (Non-Resident Ordinary)** | NRIs with India-source income (rent, dividends) | Taxable; partial repatriation. |
| **PPF (Public Provident Fund)** | Long-term savers | Held at banks/post offices; 15-year lock-in; sovereign-backed; ~7.1% (2025); §80C. |
| **Sukanya Samriddhi** | Girl child < 10y | ~8.2% (2025); §80C; 21-year maturity. |
| **Senior Citizens' Savings Scheme (SCSS)** | 60+ | ~8.2% (2025); 5-year tenure; quarterly payout. |

### 2.2 Types of Banks in India

> *Confidence: **confirmed** for categories. RBI website (rbi.org.in → "Bank-wise" lists) has current scheduled bank lists.*

| Type | Examples | DICGC | Notes |
|---|---|---|---|
| **Public Sector Banks (PSU)** | SBI, PNB, BoB, Canara, Union | ✅ | Largest reach; lower SB rates (2.7–3%). |
| **Private Scheduled Commercial Banks** | HDFC, ICICI, Axis, Kotak, IndusInd | ✅ | Better tech UX; SB rates 3–4%. |
| **Small Finance Banks (SFBs)** | AU, Equitas, Ujjivan, Suryoday, Jana, Capital | ✅ | Higher SB rates (5–7%); newer institutions. |
| **Payments Banks** | Paytm Payments Bank, Airtel, India Post Payments | ✅ on deposits up to ₹2L per customer (regulatory cap, NOT DICGC limit) | **Cannot** lend or issue credit cards. Limited deposit cap. |
| **Co-operative Banks** | Various urban / state co-ops | ✅ | Mixed history; PMC (2019) was a co-op failure. Use with care, ≤ ₹5L. |
| **Regional Rural Banks (RRBs)** | Various (state-specific) | ✅ | Rural focus. |
| **Foreign Banks (India branches)** | HSBC, Standard Chartered, Citi (now sold to Axis), DBS | ✅ for India branches | Often premium minimum balances. |

> **Important nuance:** "Neo-banks" (Jupiter, Fi, Niyo, etc.) are **NOT** banks. They are technology / app layers built on top of an actual licensed Indian bank's account. The **underlying bank** is what's DICGC-insured and regulated. Always know which bank actually holds your money.

### 2.3 The Indian Payment Rails — When to Use What

```
┌──────────────────────────────────────────────────────────────────────┐
│  RAIL    SPEED       LIMIT (TYPICAL)        COST   USE FOR           │
├──────────────────────────────────────────────────────────────────────┤
│  UPI     ~5 seconds  ₹1L/day default        ₹0     Daily P2P, P2M    │
│          24×7        (₹2–5L for some        free   < ₹1L; merchant   │
│                       categories)                  payments          │
│                                                                      │
│  IMPS    ~30 seconds ₹5L/transaction        ₹0–25  When UPI fails;   │
│          24×7                                      A2A transfers     │
│                                                                      │
│  NEFT    Half-hourly ₹0–unlimited           ₹0     Recurring large   │
│          batches 24×7 typically                    transfers; less   │
│                                                    urgent            │
│                                                                      │
│  RTGS    Real-time   Min ₹2L, no max        ₹0     High-value, time- │
│          24×7                               typical sensitive (home  │
│                                             for    purchase, FD      │
│                                             retail moves, business)  │
│                                                                      │
│  NACH    Next day    Set by mandate         ₹0     Auto-debits: SIPs,│
│  / ECS   to T+2                                    EMIs, bills,      │
│                                                    insurance prems   │
│                                                                      │
│  AePS    ~10 seconds ₹10k–50k/day           Small  Cardless cash via │
│          (Aadhaar-                                 fingerprint at    │
│           based)                                   BC outlets        │
└──────────────────────────────────────────────────────────────────────┘
```

> *NEFT, IMPS, RTGS now operate 24×7 per RBI directives (NEFT Dec-2019, RTGS Dec-2020). Confidence: **confirmed**.*

**Pragmatic decision tree:**

```
Need to send money
   │
   ├── To a UPI ID / scan QR / amount ≤ ₹1L  →  UPI
   │
   ├── Recurring (SIP, EMI, premium)         →  NACH / e-mandate
   │
   ├── ₹1–₹5L one-shot, immediate            →  IMPS
   │
   ├── ≥ ₹2L, you have time                  →  NEFT (free)
   │   ≥ ₹2L, time-critical                  →  RTGS
   │
   └── Cash withdrawal in remote area        →  AePS / ATM
```

### 2.4 UPI — What's Actually Happening Underneath

UPI is built and operated by **NPCI** (National Payments Corporation of India). Every UPI ID (`name@bank` like `youraccount@okaxis`) maps to a specific bank account. When you pay:

```
Step 1:  App resolves payee@bank → bank account number (via NPCI directory)
Step 2:  Asks your bank to debit your account
Step 3:  Sends instruction through NPCI to payee's bank
Step 4:  Payee's bank credits the account
Step 5:  Both apps notify both users
```

Total: ~3–5 seconds. **The UPI PIN you enter is not your bank login password** — it's a separate 4–6 digit token bound to your phone-SIM-device-bank tuple. Resetting it requires re-OTP via SMS.

**Important UPI hygiene:**
- Use a **separate UPI app** for each account. Mixing apps confuses which @handle is on which bank.
- Only the **Spending account (B)** should be UPI-enabled. **Never UPI-enable the EF account (C).**
- Many banks let you set **per-day per-VPA limits**. Lower defaults below the bank's ₹1L (e.g. ₹25k) for day-to-day; raise temporarily if needed.
- **Never share the UPI PIN — ever.** No bank, NPCI, "Customer support," KYC officer, or merchant ever needs your PIN. The PIN is for **your** authorisation of an *outgoing* payment.

### 2.5 KYC and PAN-Aadhaar — The Foundation Layer

> *Confidence: **confirmed** for the rules; specific deadlines and penalties **verify on incometax.gov.in / sebi.gov.in** since these change.*

KYC ("Know Your Customer") is regulator-mandated. Without complete KYC, your bank account, demat account, mutual fund folio, and insurance policies **freeze**.

The Indian KYC stack:

| Document | What it links to | Source of truth |
|---|---|---|
| **PAN** | Income tax + all financial accounts | incometax.gov.in |
| **Aadhaar** | Identity + DBT subsidies + Aadhaar-OTP-based KYC | uidai.gov.in |
| **PAN–Aadhaar link** | Mandatory; unlinked PAN becomes inoperative (verify current penalty / status on incometax.gov.in) | incometax.gov.in |
| **Address proof** | Aadhaar / passport / utility bill / driving licence | – |
| **CKYC** | Centralised KYC registry — once you do KYC at one regulated entity, others can fetch | ckycindia.in |
| **Re-KYC** | Periodic refresh (every few years; risk-based) at each institution | each institution |

**What to keep current:**
1. Mobile number registered with Aadhaar — this is the OTP gateway for everything (UPI, banking, MFs, demat).
2. PAN-Aadhaar linkage status.
3. Email + mobile updated at each bank/MF/broker (update in *one* place is not enough).

### 2.6 Account Aggregator — RBI's Data-Sharing Framework

> *Confidence: **confirmed** for the framework; specific use cases evolving rapidly.*

The **Account Aggregator (AA)** framework, regulated by RBI since 2021, lets you (the customer) authorise sharing of your financial data — across banks, MFs, insurance, NPS, GST — with another regulated entity (a lender, a financial planner, your CA), via a **consent-based, time-limited, purpose-limited** API.

Why it matters:
- **No more PDF dumping**: a lender pulling your last-6-months statement no longer requires you to download and email it. You consent in the AA app; the bank pushes data securely.
- **Consent is explicit and revocable**: you see exactly what data is being shared, with whom, for what purpose, and for how long.
- **Data minimisation**: lender asks only for what they need (e.g. just savings transactions, not full statements).

Active AAs (as of 2025): Finvu, OneMoney, CAMSFinServ, Anumati, NADL, Perfios. You typically don't sign up directly — your lender / planner offers AA-based fetch when you apply.

**Practical implication:** if asked to email PDF statements, ask if AA-based fetch is supported. It's faster, more secure, and verifiable.

### 2.7 Choosing Your Bank Architecture

For most readers, the right bank architecture is:

**Salary/Primary (A):** wherever your salary lands. If it's a PSU, fine; if private, fine. Just avoid moving banks for salary unless there's a real reason.

**Spending/Ops (B):** Either same as A OR a separate small private/SFB account that you actively use for daily UPI. Some prefer same-as-A for simplicity; others prefer a separate "burn" account that limits exposure if compromised. Both valid.

**Savings/EF (C):** **Different bank from A** is preferable for two reasons — (a) DICGC ₹5L cap means diversifying institutions matters once total deposits cross ₹5L, (b) friction of cross-bank transfer creates the exact "should I really spend this?" pause the EF needs.

**Investing (D, optional):** mapped to your broker / MF platform. Often the same as A. Once you have demat with Zerodha/Groww/Angel/Upstox/Coin/Kuvera, all SIPs and stock buys settle from this mapped account.

> **Concrete suggestion (illustrative — verify yourself):**
> - A = HDFC Salary (your existing salary account)
> - B = same HDFC, with a **lowered UPI per-day limit (₹25k)** as the daily-spend buffer
> - C = AU SFB or Equitas (SFB, higher SB rate, no UPI/debit card, sweep-FD enabled) — different bank → DICGC + friction
> - D = same as A, mapped to broker

The names don't matter; the **structure** does.

---

## Section 3: Trade-offs, Failure Modes & Real Patterns
*~30 minutes*

### 3.1 Failure Mode 1: All Money in One SB Account

**Pattern:** ₹6L in a single HDFC savings account at 3%. Salary, EF, "savings," daily UPI, family transfers — all from one place.

**Why it fails:**
- Earning ₹18k/year on what should be earning ₹35–40k (sweep / liquid MF / SFB).
- Total opacity — you can't tell EF from spending money.
- A single compromised UPI PIN or stolen phone empties everything.
- Past ₹5L: amount above is uninsured by DICGC.

**Fix:** Split into A (salary), B (spend), C (EF/savings) within 1 month. Move excess > ₹5L per institution. Disable UPI on C.

### 3.2 Failure Mode 2: UPI on Every Account

**Pattern:** Every account has UPI enabled. ₹1L default daily limit on each. Total exposure to a single phone/PIN compromise: several lakhs.

**Fix:** UPI **only on the Spending account (B)**. Set per-day per-VPA limit *below* the bank's default — ₹15k–25k is plenty for daily spending; raise temporarily if you genuinely need to send more. This is one of the highest-leverage 5-minute tweaks in the entire course.

### 3.3 Failure Mode 3: KYC Lapses

**Pattern:** Mobile number changed 2 years ago. Updated on Aadhaar app but not on bank, broker, or MF folios. One day OTPs stop arriving; everything is locked.

**Why it fails:** Each financial institution stores its own copy of your contact info. Aadhaar updates do not propagate to your bank/MF.

**Fix:** When you change phone, email, or address, run a **one-day KYC update sweep** — list every financial institution and update each one. Add to calendar with annual recurrence: "**Verify mobile + email at all financial accounts.**"

### 3.4 Failure Mode 4: Falling for Phishing / OTP Fraud

**Pattern variants:**
- "Your KYC has expired. Click here to update." (fake link)
- "You won a refund of ₹X. Tap on the link to receive in your account." → asks for UPI PIN to "receive."
- "I'll send ₹500 by mistake to your number. Please send back." → mule scam.
- WhatsApp screenshot of a fake transfer; you "refund" real money.
- Customer-support spoof on Google search; "agent" asks you to install AnyDesk / TeamViewer for "help."

**Universal red flags:**
- Urgency + an OTP / PIN / "click this link."
- A "credit" requires you to enter *your* PIN. (Credits never need your PIN — you only enter PIN to *send*.)
- Anyone asking you to install screen-sharing software.
- Customer-support numbers found via Google search (not the bank's official site/app).

**Fix (the three rules):**
1. **Bank/NPCI/RBI never call asking for OTP, PIN, CVV.** Hang up. Always.
2. **Verify "support" numbers from the official app** (settings → contact). Never search Google.
3. **Use the SIM as the trust anchor**: SIM-binding is what makes UPI safe. Never share OTPs. Never enable call-forwarding for unknown reasons (a known scam is to make you enable forwarding so OTPs go elsewhere).

If money has already left: report to the **National Cybercrime Helpline 1930** + cybercrime.gov.in within 24 hours; the chance of reversal is real but drops fast with delay.

### 3.5 Failure Mode 5: Confusing Neobank App with Underlying Bank

**Pattern:** Keeps ₹4L in a Jupiter/Fi/Niyo account, assumes the neobank brand is the regulated entity.

**Why it fails:** The neobank is *not* the bank. The underlying bank (Federal, RBL, DCB, etc.) is who actually holds your money and provides DICGC cover. If the neobank's app shuts down (it has happened), recovery is via the underlying bank, with friction. Some neobanks have changed underlying banks with little warning.

**Fix:** Check the underlying bank for any neobank you use. For larger balances (> ₹2–3L) prefer the bank directly, even if the neobank app is prettier.

### 3.6 Failure Mode 6: Salary Account Becoming "Regular SB" After Job Change

**Pattern:** Switches employer → old salary account silently converts to regular SB with minimum-balance requirement → falls below threshold → ₹500–1,000/month penalty for several months.

**Fix:** When changing jobs, either (a) close the old salary account once any pending TDS/refunds are resolved, or (b) keep it but maintain MAB (monthly average balance) requirement, or (c) request the bank to convert it to a true zero-balance product (some banks offer a "zero balance after 3 months of inactivity" path; verify).

### 3.7 Failure Mode 7: Ignoring Nominations

**Pattern:** No nominee assigned on bank, FD, MF, demat, EPF, PPF accounts. On unfortunate death, family faces 6–18 months of court / succession claim friction to access funds.

**Fix:** Add a nominee at every financial institution. **It is free, takes 5 minutes per account, can be done online or via a single form.** Nominees can be different per account (e.g. spouse on bank, kids on MFs). Update on marriage, divorce, birth of children, parent passing.

(Deeper estate-planning treatment is in L2S5.)

---

## Section 4: Practice / Worked Examples
*~30 minutes*

### Exercise 1: Map Your Current Architecture (15 min)

List **every** account you currently hold:

| # | Bank | Type (SB / Salary / FD / RD / Current) | UPI on? | Approx balance ₹ | Purpose right now |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| ... | | | | | |

Now annotate:
- Which holds your **EF** (or where it would go).
- Which receives your **salary**.
- Which has your **highest UPI exposure**.
- Which is at **risk of MAB / inactivity penalty**.

### Exercise 2: Design Your Target Architecture (15 min)

Draw the target — be specific:

```
A. SALARY        — Bank: ____________  Account no.: ____________
                   Role: receives salary; auto-debits 1st of month.
                   Auto-debits set up:
                     ₹___ to C (EF)
                     ₹___ to broker (SIP)
                     ₹___ to D / D-substitute
                     Remaining: stays in A → B for ops/spend

B. SPENDING/OPS  — Bank: ____________
                   UPI per-day limit: ₹________  (set ≤ ₹25k unless reason)
                   Debit card: ✅ (set lower limit, ₹________)
                   Auto-debits: utilities, EMIs

C. SAVINGS/EF    — Bank: ____________  (different from A if possible)
                   Sweep FD: ✅ / ❌  Threshold: ₹________
                   UPI: ❌ DISABLED   Debit card: ❌ DISABLED
                   Used only via netbanking transfer to A or B

D. INVESTING     — Mapped to: ____________ (broker / MF platform)
                   Source account: same as A (for SIP debits)
```

If your current setup differs substantially, write a **migration plan**:

```
Step 1 (this week): Open SFB savings account for C.
Step 2 (within 2 weeks): Disable UPI on the future-C account.
Step 3 (before next salary date): Set up auto-debit from A to C.
Step 4 (next monthend): Lower UPI limit on B to ₹25k.
Step 5 (within 1 month): Verify nominees on all accounts.
```

### Exercise 3: Security Hardening Checklist (15 min)

Run this checklist *today*:

- [ ] **PAN linked to Aadhaar** (verify on incometax.gov.in).
- [ ] **Mobile + email up to date** at each bank, MF folio, broker, EPFO UAN.
- [ ] **Nominee added** at every bank account, FD, RD, MF folio, demat, PPF, EPF.
- [ ] **UPI per-day limit** set at ≤ ₹25k on Spending account.
- [ ] **UPI / debit card disabled** on EF / Savings account.
- [ ] **Auto-debit set to "Total Amount Due"** on every credit card.
- [ ] **Two-factor auth** on netbanking and UPI app where available.
- [ ] **Saved official customer-care numbers** in your contacts (from the bank app, NOT Google search).
- [ ] **National Cybercrime helpline 1930 saved** in contacts.
- [ ] **Annual CIBIL pull date scheduled** (calendar recurrence; use free RBI-mandated annual report).
- [ ] **At-least-one bank's mobile app uses biometric unlock**, not just SIM-based OTP.

### Exercise 4: The "Three-Day Lockout" Stress Test (10 min)

Imagine your phone is lost or your primary SIM is compromised for 72 hours. Walk through these questions in writing:

1. **Can rent / EMIs still go through?** They should — they're NACH / standing instructions, not phone-dependent.
2. **Can I still pay for groceries?** Card on a different device or cash from a backup ATM card?
3. **Can I block UPI fast?** Identify the bank's UPI helpline / "block UPI" pathway *before* the emergency.
4. **Do I have a second device** that can receive bank SMS / emails for verification?
5. **Do I have backup access to my email** (the email tied to all financial accounts)?

If you flunk any of these, fix it now. The exercise is 10 minutes; fraud recovery without it is days to weeks.

---

## ⚡ 15-Minute Review

### Core ideas

- A bank gives you **3 things**: storage (DICGC ₹5L), rails (UPI/IMPS/NEFT/RTGS/NACH), credential hub (PAN-linked KYC).
- **Default 3-account architecture:** A = Salary, B = Spending (UPI here), C = Savings/EF (no UPI, ideally different bank). Optional D = Investing-mapped account.
- **Each rail has a sweet spot:** UPI ≤ ₹1L instant; IMPS ≤ ₹5L instant; NEFT free for any size, batched; RTGS ≥ ₹2L time-critical; NACH for recurring.
- **UPI PIN authorises only outgoing payments — never share, never enter to "receive."**
- **Neobanks are not banks.** Always identify the underlying bank.

### India-specific anchors

- **DICGC** insures up to ₹5L per depositor per bank (savings + current + FD + RD combined).
- **Payments banks** are capped at ₹2L per customer deposit (regulatory cap, not DICGC).
- **NEFT, IMPS, RTGS** all 24×7 since 2019–2020 RBI directives.
- **Account Aggregator (AA)** framework lets you authorise consent-based, time-bound data sharing — use AA-fetch over PDF statement emails when offered.
- **National Cybercrime Helpline: 1930** + cybercrime.gov.in for fraud recovery within hours.
- **PAN–Aadhaar linkage is mandatory**; status verifiable on incometax.gov.in.

### Failure modes to avoid

1. All money in one SB account.
2. UPI on every account.
3. KYC lapses after phone/email change.
4. Phishing / OTP / "screen-share" frauds.
5. Confusing neobank app with underlying bank.
6. Old salary account converting to MAB-charged SB.
7. Missing nominees on accounts.

### Action items from this session

- [ ] Current accounts mapped; target architecture drawn.
- [ ] Security hardening checklist done end-to-end.
- [ ] EF moved to separate-bank "freeze" account with UPI disabled.
- [ ] UPI per-day limit on Spending account ≤ ₹25k.
- [ ] Nominees added at every account.
- [ ] PAN-Aadhaar link verified.
- [ ] Cybercrime 1930 helpline saved in contacts.

---

## Progressive Quiz

> 10 questions, escalating difficulty.

**Q1.** What are the three things a bank actually does for you?

<details><summary>Answer</summary>

1. **Storage** — holds your cash, with DICGC insurance up to ₹5L per depositor per bank.
2. **Rails** — moves money fast (UPI/IMPS) or in bulk (NEFT/RTGS) or recurring (NACH).
3. **Credential hub** — PAN-linked KYC identity that other regulated entities (MFs, brokers, insurers) trust.

Everything else (cards, loans, FDs, demat) is a product layer on top of these three.
</details>

**Q2.** What's the difference between UPI, IMPS, NEFT, and RTGS?

<details><summary>Answer</summary>

| Rail | Speed | Limit | Cost | Use |
|---|---|---|---|---|
| UPI | ~5 sec, 24×7 | ₹1L/day default | Free | Daily P2P, P2M ≤ ₹1L |
| IMPS | ~30 sec, 24×7 | ₹5L/transaction | Free–₹25 | When UPI fails or > ₹1L |
| NEFT | half-hourly batches, 24×7 | unlimited | Free | Recurring / large / less urgent |
| RTGS | real-time, 24×7 | ≥ ₹2L | Free for retail | High-value time-critical |
</details>

**Q3.** What does DICGC insure, and what's its limit?

<details><summary>Answer</summary>

DICGC (Deposit Insurance and Credit Guarantee Corporation, an RBI subsidiary) insures bank deposits in India — savings + current + FD + RD combined — up to **₹5 lakh per depositor per bank**, covering principal + interest. Applies to scheduled commercial banks, small finance banks, payments banks, regional rural banks, and most co-operative banks.
</details>

**Q4.** Why should the Emergency Fund account *not* have UPI enabled?

<details><summary>Answer</summary>

Two reasons:

1. **Friction is the feature.** The EF should be slightly hard to spend. UPI makes any account 1-tap-spendable, which is the opposite of what you want.

2. **Reduced fraud exposure.** A compromised phone or stolen UPI PIN cannot empty an account that has UPI disabled. Even a successful phishing attack can drain only the Spending account (B), not the EF (C).

Movement from C → B should require a deliberate netbanking transfer — typically 30 seconds, but with 30 seconds of conscious thought.
</details>

**Q5.** Anjali wants to send her brother ₹3,50,000 today as part of his property down-payment. Which rail is best, and why?

<details><summary>Answer</summary>

**IMPS or RTGS.** UPI default cap (₹1L/day) blocks this; NEFT works but is half-hourly batched. IMPS works for amounts up to ₹5L, instant, 24×7, free or near-free at most banks. RTGS also works (min ₹2L, instant) and is preferred by some banks for amounts ≥ ₹2L because there's no per-transaction cap.

**Practical:** IMPS first; if her bank has a lower IMPS cap on her relationship tier, fall back to RTGS.
</details>

**Q6.** Walk through the architecture for someone with ₹15L in total bank deposits. What do they need to do about DICGC?

<details><summary>Answer</summary>

DICGC caps insurance at **₹5L per depositor per bank** (across savings + current + FD + RD combined). With ₹15L total:

- **Concentrated in one bank** = only ₹5L insured, ₹10L exposed to bank failure.
- **Split across three banks** = full ₹15L insured.

Practical structure:
- Bank A (Salary + Spending): ≤ ₹5L total deposits.
- Bank B (Savings/EF): ≤ ₹5L total deposits.
- Bank C (excess / additional FD ladder): ≤ ₹5L.

OR keep ₹10L excess in a SEBI-regulated **liquid mutual fund** — different risk profile (credit-default risk on debt papers, very low for liquid funds), not bank-deposit risk.

Joint accounts with the *order of names different* are *separately* insured; an additional optimisation if useful.
</details>

**Q7.** What's the difference between a Payments Bank, a Small Finance Bank, and a Neobank?

<details><summary>Answer</summary>

- **Payments Bank** (e.g. Paytm Payments Bank, Airtel Payments Bank): RBI-licensed bank that **cannot** lend or issue credit cards. Deposit cap **₹2L per customer** (regulatory). DICGC-insured. Provides payments rails, debit cards, savings up to the cap.

- **Small Finance Bank (SFB)** (e.g. AU, Equitas, Ujjivan): RBI-licensed full bank that *can* lend, issue cards, accept any-size deposit. Often offers **higher SB rates (5–7%)** than larger private banks. DICGC-insured.

- **Neobank** (e.g. Jupiter, Fi, Niyo): **Not** a bank. A technology / app layer that partners with a real underlying licensed bank. The underlying bank is what's regulated and DICGC-insured. The neobank app provides UX, analytics, and adjacent products. **Always identify the underlying bank.**
</details>

**Q8.** A friend gets a WhatsApp message: "Hi, I sent ₹500 to your UPI by mistake; here's the screenshot — please refund." Walk through the threat model and the right response.

<details><summary>Answer</summary>

**Threat model:** The screenshot is fake (or unrelated to your account). The sender hopes you check your account hastily, see what looks like a credit (or just trust the screenshot), and "refund" ₹500 to them — which is an *outgoing* UPI debit from your account that requires *your* UPI PIN. Your real account never received anything. You've sent free money to a fraud.

**Right response:**

1. **Verify, don't trust.** Open your bank app or netbanking *directly* (not through the WhatsApp link). Check actual recent credits.
2. If no credit exists → **do not refund.** No real money came in. Block the contact.
3. If a real credit *did* arrive (rare, but possible mistake), **ask the sender to file a UPI dispute via their bank** — the right reversal mechanism is bank-to-bank UPI dispute, not your manual refund. This protects both parties.
4. If refunding voluntarily, *only* via the same UPI ID that sent the money (not a different one the scammer provides).

**General rule:** *Any refund / receive process that requires you to enter your UPI PIN is a scam.* PIN authorises *outgoing* payments only.
</details>

**Q9.** Steelman the design choice of having **two banks** (Salary at A, EF at C) rather than splitting accounts within one bank.

<details><summary>Answer</summary>

Three reasons two banks beats one bank with two accounts:

1. **DICGC diversification.** Two banks → up to ₹10L insured (₹5L × 2). One bank with two accounts → still ₹5L total. As your total deposits grow past ₹5L, this matters more.

2. **Operational redundancy.** If Bank A's app/website/UPI is down (it happens — multiple-day outages have hit major Indian banks), you still have access to your money via Bank C. A genuinely useful redundancy in a country where some banks have had multi-week service degradations.

3. **Friction is the feature.** Inter-bank transfer takes ~10–30 seconds (IMPS) — short enough that it doesn't break daily life, long enough to interrupt impulse-EF-tap. Intra-bank instant transfers don't create the same psychological pause.

Counter-arguments (when one bank with two accounts is fine):
- Total deposits well under ₹5L.
- Strong personal discipline; the friction isn't needed.
- High value placed on app / UX consistency.

**For most readers in the 25–40 age band: two banks once total balance crosses ₹5L is the right default.**
</details>

**Q10.** Design the full banking architecture and security setup for a 33-year-old salaried professional in Bengaluru: ₹1.6L net salary, ₹6L EF target, ₹4L existing FD, two credit cards, monthly SIPs ₹35k. They currently have everything in one HDFC SB account.

<details><summary>Answer</summary>

**Step 1 — Architectural redesign (target state):**

```
A. SALARY (HDFC, existing)
   - Receives salary 1st of month.
   - MAB: maintained per salary product terms.
   - Auto-debits set on day 2:
     ₹35,000  →  Broker (Coin/Kuvera) for SIPs
     ₹50,000  →  C (EF builder OR EF top-up if already full)
     Remaining ~₹75,000 stays in A → moves to B as needed.
   - UPI: enabled, but per-day limit set ₹25,000 (lowered from default ₹1L).
   - Debit card: limit set ₹50,000/day.

B. SPENDING (same HDFC, OR a separate small SB at another private/SFB)
   - Optional layer; many readers can skip and just use A directly with the lowered UPI limit.
   - If used: refilled weekly/biweekly from A.

C. SAVINGS / EF — AU SFB (or Equitas, Ujjivan, etc.) — DIFFERENT bank
   - SB account with sweep-FD, threshold ₹50,000.
   - UPI: DISABLED.
   - Debit card: DISABLED or set to ₹0/day limit.
   - Operations: only via netbanking transfer to A.
   - Holds ₹6L EF target.
   - DICGC ₹5L cap → since EF is ₹6L, split: ₹4.5L at AU SFB + ₹1.5L in liquid MF.

EXISTING ₹4L FD
   - If at HDFC: total HDFC deposits = (salary balances + ₹4L FD). If > ₹5L on average,
     consider moving FD to a different bank (or to SFB FD at higher rate, e.g. 7.25%) for
     DICGC + better yield.

D. INVESTING (mapped to A)
   - Demat + MF: Coin (Zerodha) or Kuvera direct plans.
   - SIP debits flow A → broker on the 5th–10th.
```

**Step 2 — Security hardening (do this in one sitting):**

1. UPI per-day limit on A lowered to ₹25k.
2. Debit card limit on A set to ₹50k/day.
3. UPI + debit card disabled on C.
4. Two-factor auth on netbanking and UPI app (where supported).
5. Nominee added on every account: A, C, FD, both demat folios, MFs, EPF UAN portal.
6. PAN-Aadhaar link verified on incometax.gov.in.
7. Mobile + email updated at A, C, EPFO UAN, PPF (if any), broker, AMC folios.
8. Auto-debit on both credit cards = "Total Amount Due."
9. National Cybercrime helpline 1930 saved in contacts; bank's official customer-care number saved (from the bank app, not Google).
10. Annual calendar block: "CIBIL pull + KYC verify" once a year.

**Step 3 — Migration order (3–4 week timeline):**

- **Week 1**: Open AU SFB / Equitas savings account online (Aadhaar + PAN, OTP-based KYC). Activate netbanking. **Disable** UPI and debit card.
- **Week 2**: Move ₹4.5L from HDFC FD/SB to AU SFB (use IMPS or NEFT). Set up sweep-FD at threshold ₹50k.
- **Week 3**: Open liquid MF folio at Coin/Kuvera (direct plans). Move ₹1.5L of EF excess into a low-credit-risk liquid fund.
- **Week 4**: Set up auto-debits from HDFC (A) — ₹35k SIP, ₹X EF top-up if EF still building. Update nominees everywhere. Run security checklist end-to-end.

**End state:**
- Total DICGC coverage: ₹5L at HDFC + ₹5L at AU SFB = ₹10L insured.
- Plus ₹1.5L in liquid MF (different risk class).
- EF protected by 1-bank-removed friction.
- UPI exposure capped at ₹25k/day on A.
- All recurring obligations (rent, EMIs, SIPs) automated and visible.
- Annual review on calendar.

This setup takes ~6 hours of total work spread over a month, and pays for itself in (a) lower bank-failure risk, (b) higher EF yield (~6.5% vs 3% = ₹20k+/year on ₹6L), (c) dramatically lower fraud blast-radius.
</details>

### Score yourself

| Score | Status |
|---|---|
| 8–10 / 10 | ✅ Foundations complete. You are ready for **Level 2 — Protection & Tax**. Check in with the user / yourself before starting. |
| 5–7 / 10 | ⚠️ Re-read Sections 2.3 (rails), 2.7 (architecture), 3.2 (UPI hygiene) and 3.4 (phishing). |
| < 5 / 10 | ❌ Re-read whole session. *Actually do* Exercises 2 + 3 — the architecture and security checklist are the deliverables. |

---

## Feynman Self-Check Rubric

### ELI12 Explanation

> "Your bank is three things: a safe to keep your money, a set of pipes to send it to other people, and an ID card that proves who you are to other money places. Most people pour everything into one safe, which is messy and risky — if the safe key gets stolen, everything's gone. The smart move is to split your money into 2–3 safes, each with one job: salary lands in safe A, you spend from safe B with a small daily limit, and your emergency money sits in safe C at a different bank with no easy-spend feature. The pipes have different speeds — UPI for tiny everyday payments, IMPS or RTGS for big amounts, NEFT for not-urgent transfers, and special slow pipes (NACH) for the bills and SIPs that repeat every month. The single most important rule: your UPI PIN unlocks money *going out*, never money *coming in* — so anyone who tells you to enter your PIN to *receive* something is lying."

### Now You Explain It Back

Without looking at this file, write a 7-sentence answer to: **"How would you set up your banking so that a stolen phone or compromised UPI PIN cannot empty your savings? What accounts would you have, and which payment rails would you use for what?"**

### Self-Grading Rubric

You should hit at least **6 of 8** without looking:

- [ ] You proposed **multiple accounts with distinct roles** (salary / spend / EF, minimum).
- [ ] You said the EF account should have **UPI / debit card disabled** (or strongly restricted).
- [ ] You suggested **lowering UPI per-day limit** below the bank's default.
- [ ] You named at least one *different* bank for the EF (DICGC + friction).
- [ ] You correctly mapped at least three rails (UPI / IMPS or NEFT / RTGS / NACH) to use cases.
- [ ] You mentioned **DICGC ₹5L per depositor per bank**.
- [ ] You stated UPI PIN authorises **outgoing payments only** (never share to receive).
- [ ] You did NOT recommend keeping all money in one savings account.

### Common Wrong Spots

- **"Just use one bank, it's simpler."** — Once total deposits cross ₹5L, the unsplit balance becomes uninsured exposure. Two banks is the right default for an adult earner.
- **"The neobank is my bank."** — No. The neobank is an app; the underlying licensed bank holds your money and provides DICGC cover. Identify it.
- **"NEFT is slow / outdated."** — NEFT is now 24×7 and free, well suited for ≥ ₹2L non-urgent transfers. Still very useful.
- **"UPI is unsafe; I'll avoid it."** — UPI itself is well-designed; the failures are user-side (PIN sharing, phishing). The fix is hygiene + lowered limits, not avoidance.
- **"My UPI PIN protects credits."** — No. UPI PIN authorises *outgoing* payments. Anyone asking you to enter it to "receive" is committing fraud.
- **"Salary account never has minimum balance."** — True only while it's classified as a salary account at that employer. After job change, many auto-convert to regular SB. Verify post-switch.

### Mastery confirmed when…

You can draw your own banking architecture from memory (which bank holds which role, which has UPI, which has nominees set, what the daily UPI limit is on each), and you can run a friend through Exercise 4's three-day-lockout stress test in 10 minutes — answering each question concretely from their own accounts.

---

**Next →** Level 2: `level-2-protection-and-tax/session-01-indian-tax-system.md`
