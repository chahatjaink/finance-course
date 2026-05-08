# L2 · Session 01: The Indian Income Tax System — How It Works, How You File

**Tax is not a punishment for earning. It is the price of citizenship in a country that runs roads, courts, defence, and welfare on what its earners contribute. Your job as a financial citizen: pay every rupee you legally owe, claim every rupee you legally don't, and get the paperwork closed cleanly each year.**

| Detail | Value |
|---|---|
| Duration | ~2 hours |
| Difficulty | Level 2 — Protection & Tax |
| Prerequisites | Level 1 complete (you understand cash flow, savings, EF, debt, banking) |
| Goal | Read your own salary slip and Form 16, choose between Old and New regime with a written justification, and file ITR-1 (or know which ITR you need) without a CA. |

> **Critical disclaimer:** Tax slabs, surcharges, deductions, and rebate thresholds change at every Union Budget (Feb 1 of each year). Every number in this session must be re-verified against your **current Assessment Year** on **incometax.gov.in** before you act on it. Throughout this file, numbers are tagged with the FY they reference; treat them as illustrative *frameworks*, not as your filing inputs.

---

## Section 1: Concepts & Mental Models
*~15 minutes*

### 1.1 The Five Vocabulary Words You Must Get Right

People conflate these constantly. Get them straight once, save yourself years of confusion:

| Term | Means |
|---|---|
| **Financial Year (FY)** | The year you *earn* the income. April 1 → March 31. |
| **Assessment Year (AY)** | The year you *file* the return for that FY. Always FY + 1. |
| **Gross Total Income (GTI)** | Sum across all 5 income heads (salary, house property, business, capital gains, other). Before Chapter VI-A deductions. |
| **Total Income / Taxable Income** | GTI − all eligible deductions. The number tax slabs apply to. |
| **Tax Liability** | Tax on Total Income + surcharge + 4% Health & Education Cess − rebate − TDS already deducted = balance owed (or refund). |

> **Worked example:** Salary FY 2024-25 (April 2024–March 2025) → AY 2025-26 → ITR filed by 31-July-2025 typically. *Verify current due date on incometax.gov.in — it occasionally shifts.*

### 1.2 The Five Heads of Income

Every rupee of income flows into exactly **one** of these:

```
1. Salaries              — pay slip, perks, leave encashment
2. House Property        — rent received (less municipal tax + 30% standard
                            deduction + home-loan interest under §24(b))
3. Profits & Gains of    — freelance, consulting, self-employed, business
   Business / Profession
4. Capital Gains         — sale of equity, MFs, gold, property, ESOPs
                            (LTCG / STCG; rules differ by asset type)
5. Income from Other     — bank/FD interest, dividends, gifts > ₹50k from
   Sources                  non-relatives, lottery winnings
```

This matters because **each head has its own computation rules**, and tax can be computed only after every head is classified correctly. Most salaried readers have heads 1, 2 (rent or imputed self-occupied loss), 4 (any MF/equity sales), and 5 (interest). Heads 3 (business) is for freelancers/founders.

### 1.3 Two Regimes — The Single Most Important Choice You Make Each Year

> *Confidence: **confirmed** that two regimes exist and that the New Regime is the **default** since FY 2023-24. Specific slab numbers below are illustrative for FY 2024-25 / 2025-26 — **verify your current FY on incometax.gov.in.***

```
┌──────────────────────────────────────────────────────────────────┐
│  OLD REGIME                          NEW REGIME (default since   │
│                                       FY 2023-24)                │
├──────────────────────────────────────────────────────────────────┤
│  Higher slab rates                   Lower slab rates            │
│  Most deductions allowed:            Most deductions DISABLED:   │
│   - 80C (₹1.5L)                       - No 80C, no 80D, no HRA   │
│   - 80D, 80E, 80G, 80TTA              - No LTA, no Chapter VI-A  │
│   - HRA, LTA                            (with one big exception, │
│   - §24(b) home loan int (₹2L)          §80CCD(2) employer NPS,  │
│   - Standard deduction ₹50k             which IS still allowed)  │
│                                       Standard deduction ₹75k     │
│                                        (raised in Budget 2024)   │
│                                       §24(b) home loan int       │
│                                        allowed only on let-out   │
│                                        property — not self-occ   │
│                                       Rebate u/s 87A: very       │
│                                        generous (income up to    │
│                                        ₹7L–₹12L tax-free,        │
│                                        threshold revised in      │
│                                        Budget 2025 — verify)     │
└──────────────────────────────────────────────────────────────────┘
```

**The decision rule (single sentence):**

> **If your eligible deductions (80C + 80D + HRA + §24(b) + standard + others) exceed roughly ₹3.75L–₹4.5L per year, Old Regime usually wins. If less, New Regime usually wins.**

The exact crossover shifts with the current slabs. The mechanical answer: **compute tax under both regimes** in your first ITR; pick the lower. Re-evaluate every year because Budget changes can shift the answer.

### 1.4 The Tax Computation Pipeline

Every single salaried Indian's tax bill is computed via this pipeline. Memorise it once:

```
       Gross salary (CTC components that are taxable)
   −   Exemptions (HRA, LTA, etc. — Old regime only)
   −   Standard deduction (₹50k Old / ₹75k New, FY 2024-25)
   =   Income from Salary

   +   Income from House Property (rent or self-occ loss)
   +   Income from Capital Gains
   +   Income from Other Sources (interest, dividends, etc.)
   =   GROSS TOTAL INCOME (GTI)

   −   Chapter VI-A deductions (80C, 80D, 80CCD(1B), etc.)
       [Mostly Old Regime only]
   =   TOTAL INCOME / TAXABLE INCOME

   ×   Slab rates (per chosen regime)
   =   Tax before rebate

   −   §87A Rebate (if eligible)
   =   Tax after rebate

   +   Surcharge (if Total Income > ₹50L)
   +   4% Health & Education Cess
   =   GROSS TAX LIABILITY

   −   TDS already deducted (from Form 26AS)
   −   Advance Tax + Self-Assessment Tax already paid
   =   FINAL TAX PAYABLE / REFUND DUE
```

If your Final = positive → pay before filing. If negative → refund credited to the bank account on your return.

---

## Section 2: Deep Dive — Slabs, Regimes, and the Filing Mechanics
*~30 minutes*

### 2.1 Slab Rates — Both Regimes (FY 2024-25, AY 2025-26)

> *Confidence: **likely current** for FY 2024-25. **Verify on incometax.gov.in** — Budget 2025 (Feb 2025) and subsequent budgets revise these.*

#### Old Regime (FY 2024-25)

| Income slab | Tax rate |
|---|---|
| ₹0 – ₹2,50,000 | Nil |
| ₹2,50,001 – ₹5,00,000 | 5% |
| ₹5,00,001 – ₹10,00,000 | 20% |
| Above ₹10,00,000 | 30% |

- Standard deduction: **₹50,000** for salaried.
- Rebate u/s 87A: tax fully rebated if **Total Income ≤ ₹5,00,000**.
- For senior citizens (60–80): basic exemption ₹3L; super seniors (80+): ₹5L.

#### New Regime (FY 2024-25, default)

| Income slab | Tax rate |
|---|---|
| ₹0 – ₹3,00,000 | Nil |
| ₹3,00,001 – ₹7,00,000 | 5% |
| ₹7,00,001 – ₹10,00,000 | 10% |
| ₹10,00,001 – ₹12,00,000 | 15% |
| ₹12,00,001 – ₹15,00,000 | 20% |
| Above ₹15,00,000 | 30% |

- Standard deduction: **₹75,000** for salaried (raised from ₹50k in Budget 2024).
- Rebate u/s 87A: tax fully rebated if **Total Income ≤ ₹7,00,000**.
- *Effectively, a salaried person earning up to ₹7,75,000 pays zero tax under New Regime FY 2024-25.*

> **Budget 2025 update (FY 2025-26, AY 2026-27):** Slabs and the §87A rebate threshold under the New Regime were revised again — the rebate threshold raised to roughly ₹12L Total Income. *Verify exact slabs and effective tax-free salary on incometax.gov.in for the current FY.*

### 2.2 Surcharge & Cess

After computing tax on slabs:

**Surcharge** (on tax, not on income) — kicks in for high earners:

| Total Income | Surcharge (Old / New regime) |
|---|---|
| Up to ₹50L | 0% |
| ₹50L – ₹1Cr | 10% |
| ₹1Cr – ₹2Cr | 15% |
| ₹2Cr – ₹5Cr | 25% |
| Above ₹5Cr | 37% (Old Regime only); **capped at 25% under New Regime** |

The 25% cap under New Regime is one of the biggest reasons UHNW earners shifted to New from FY 2023-24 onward. *Confidence: **likely current**, verify.*

**Health & Education Cess: 4%** flat, applied on (tax + surcharge). Confidence: **confirmed**.

### 2.3 Choosing the Regime — Crossover Math

Whether Old or New wins for *you* depends on how much in deductions you actually claim. The crossover increases with income.

**Worked example — Aarav, ₹15 LPA salaried, FY 2024-25:**

Aarav has these old-regime-only deductions:

| Deduction | ₹ |
|---|---|
| HRA exemption | 1,80,000 |
| 80C (PPF + ELSS + EPF + insurance prem) | 1,50,000 |
| 80D (health insurance self + parents) | 50,000 |
| §80CCD(1B) (extra NPS) | 50,000 |
| §24(b) home loan interest (self-occ) | 2,00,000 |
| **Total deductions** | **₹6,30,000** |

| | Old Regime | New Regime |
|---|---|---|
| Gross salary | 15,00,000 | 15,00,000 |
| Standard deduction | −50,000 | −75,000 |
| HRA + others | −1,80,000 | 0 |
| 80C + 80D + 80CCD(1B) + §24(b) | −4,50,000 | 0 |
| **Total Income** | **8,20,000** | **14,25,000** |
| Tax on slabs | 76,500 | 1,30,000 |
| 87A rebate | 0 | 0 |
| Cess 4% | 3,060 | 5,200 |
| **Total tax** | **₹79,560** | **₹1,35,200** |

**Old Regime saves Aarav ~₹55k for FY 2024-25.** Because his deductions stack to ₹6.3L, he's well past the crossover.

**Worked example — Pooja, ₹9 LPA salaried, no home loan, no big 80C contributions, FY 2024-25:**

Pooja has only ₹50k 80C (mostly EPF) and ₹15k 80D.

| | Old Regime | New Regime |
|---|---|---|
| Gross salary | 9,00,000 | 9,00,000 |
| Standard deduction | −50,000 | −75,000 |
| 80C + 80D | −65,000 | 0 |
| **Total Income** | **7,85,000** | **8,25,000** |
| Tax on slabs | 69,500 | 32,500 |
| 87A rebate | 0 | 0 |
| Cess 4% | 2,780 | 1,300 |
| **Total tax** | **₹72,280** | **₹33,800** |

**New Regime saves Pooja ~₹38k for FY 2024-25.** With minimal deductions, the lower slabs win.

**The rule of thumb again:** total deductions ≳ ₹3.75–4.5L → Old wins. Below that → New wins. Always compute both for your specific situation.

### 2.4 The Three Documents You Cannot File Without

Every salaried filer needs these three by mid-June each year:

#### Form 16 — issued by employer (~by 15 June)

> *Confidence: **confirmed**. Mandatory under §203 if employer deducted any TDS.*

Two parts:
- **Part A**: TDS deducted, deposited, quarter-by-quarter.
- **Part B**: Salary breakup, exemptions, deductions, taxable salary, tax computed.

If you changed jobs mid-year, **collect Form 16 from every employer** for that FY.

#### Form 26AS — your tax credit statement (from incometax.gov.in)

> *Confidence: **confirmed**.*

A consolidated statement showing **all TDS credited to your PAN** — not just from your employer, but also from banks (FD interest TDS), property buyers (TDS u/s 194-IA on sales > ₹50L), tenants (TDS u/s 194-IB on rent > ₹50k/month), and so on.

> **Always reconcile Form 16 vs Form 26AS.** If your employer's TDS isn't visible on 26AS, the deposit didn't happen — you cannot claim it as TDS paid. Chase your employer.

#### AIS / TIS — Annual Information Statement / Taxpayer Information Summary

> *Confidence: **confirmed**.*

Introduced by IT Dept around FY 2020-21, AIS is **broader than 26AS**. It shows:
- All financial transactions reported about you (MF buys/sells, dividends, savings interest, FD interest, foreign remittances, high-value cash deposits, securities transactions, GST receipts, etc.).
- Source-wise data from banks, brokers, AMCs, registrars.

**TIS** is a digestible summary of AIS.

> Use AIS as the *master checklist* of incomes to declare. If something is in AIS but missing from your ITR, the IT Dept already knows — and a notice may follow. If something is wrong in AIS, you can submit feedback within AIS itself; it gets adjusted.

### 2.5 TDS, Advance Tax, Self-Assessment Tax — Three Ways You Pay

> *Confidence: **confirmed**.*

```
TDS (Tax Deducted at Source)
   - Deducted by your employer/bank/buyer at the time of payment.
   - Deposited to Govt against your PAN.
   - Visible on 26AS.

ADVANCE TAX
   - You pay if your tax liability for the year is ≥ ₹10,000 AND TDS doesn't
     cover it.
   - Four instalments (typically 15-Jun, 15-Sep, 15-Dec, 15-Mar): cumulative
     15%, 45%, 75%, 100%.
   - Salaried with all-employer-handled TDS usually don't need this — unless
     you have side income (FD, rent, capital gains, freelance).
   - Interest u/s 234B, 234C if shortfall.

SELF-ASSESSMENT TAX
   - Final balance you pay before filing the ITR (after TDS + Advance).
   - Paid via Challan 280 on incometax.gov.in.
```

**Most salaried readers** never touch Advance Tax — employer TDS covers them. The day you have meaningful FD interest, capital gains, or freelance, **Advance Tax becomes your job**.

### 2.6 Which ITR Form? (Quick Map)

> *Confidence: **confirmed** for the form roster; eligibility nuances **verify on incometax.gov.in**.*

| Form | Use when |
|---|---|
| **ITR-1 (Sahaj)** | Resident salaried with Total Income ≤ ₹50L; one house property; other-source income (interest, dividends); **no capital gains, no business income**. |
| **ITR-2** | Salaried with capital gains, multiple house properties, foreign income/assets, or income > ₹50L. *Most readers with mutual fund redemptions land here.* |
| **ITR-3** | Has business or profession income (incl. freelance, consulting). |
| **ITR-4 (Sugam)** | Presumptive taxation u/s 44AD/44ADA/44AE for small business / professionals (turnover ≤ ₹2Cr / professional receipts ≤ ₹50L — verify limits). |
| **ITR-5 / 6 / 7** | Firms / Companies / Trusts. Not for individuals. |

**Ground reality:** if you've sold even ₹1 of mutual fund or stock in the FY, you can't use ITR-1 — you need ITR-2. If you freelanced, ITR-3 or ITR-4.

### 2.7 The Filing Calendar

> *Confidence: **likely current**. Due dates occasionally extended. Verify on incometax.gov.in before each filing season.*

| Date | Event |
|---|---|
| 15 Jun (Year N+1) | Q4 TDS certificates / Form 16 issued |
| 15 Jun, 15 Sep, 15 Dec, 15 Mar (during Year N) | Advance tax instalments |
| **31 Jul (Year N+1)** | **ITR due** for individuals not subject to audit |
| 31 Oct (Year N+1) | ITR due for those subject to audit |
| 31 Dec (Year N+1) | Belated / revised return deadline (with late fee + interest) |
| 31 Mar (after AY end + 2y) | Updated return (ITR-U) — with stiff additional tax (25–50% extra) |

**Late fee under §234F (verify current):** ₹1,000 if Total Income ≤ ₹5L; ₹5,000 otherwise. Interest u/s 234A on unpaid tax.

---

## Section 3: Trade-offs, Failure Modes & Real Patterns
*~30 minutes*

### 3.1 Failure Mode 1: Picking the Regime Once and Forgetting

**Pattern:** Reader picked New Regime in 2023 because "everyone said so," then ignores re-evaluating.

**Why it fails:** Life events — buying a home (§24(b) up to ₹2L), getting married (HRA shifts, joint property), having a child (school fees → 80C), parents' health insurance (80D up to ₹50k for senior parents), starting NPS (₹50k §80CCD(1B)) — can shift a New Regime winner to Old Regime in a single year.

**Fix:** Every year before filing, **compute both regimes side-by-side** in a 5-row spreadsheet. Pick the lower. Switching is easy for salaried; it's just a checkbox in ITR.

> Note: salaried/non-business income filers can switch *every year*. **Business income filers** must use **Form 10-IEA** to opt out of New Regime, and switching has stricter rules (limited switches across lifetime). Verify on incometax.gov.in.

### 3.2 Failure Mode 2: "I Made March 31 Investments" Panic

**Pattern:** Buys a ULIP, endowment, or rushed PPF lump-sum in late March to "save tax."

**Why it fails:** Two reasons.
1. **Old Regime only.** If you're on New Regime, that 80C investment saves you **zero tax**. Many panickers don't even realise that.
2. **Bad product selection** under time pressure → ₹1.5L locked in 5%-yielding products for 5–15 years.

**Fix:** If you've decided Old Regime, build the 80C stack **across the year**, prioritising EPF (already happening) → ELSS SIP (₹12,500/month → ₹1.5L) or PPF (₹12,500/month auto-debit). Done by January, not March panic.

### 3.3 Failure Mode 3: Form 16 ≠ Final Tax

**Pattern:** Reader treats Form 16 as gospel — "my employer says I owe ₹0, so I owe ₹0."

**Why it fails:** Employer only knows about salary income. They don't know about your:
- FD interest (banks deduct 10% TDS only above ₹40k threshold; you may owe more if you're in 30% slab)
- Mutual fund/stock capital gains
- Rental income from a second property
- Freelance/consulting on the side
- Dividends (TDS on dividends is 10% above ₹5k; you may owe slab-rate balance)

**Fix:** Form 16 is the *salary head* picture only. Always combine with Form 26AS + AIS for the full picture, then add unreported items (capital gains, side income).

### 3.4 Failure Mode 4: Ignoring AIS Mismatches

**Pattern:** AIS shows ₹62,000 of FD interest from Bank A. Reader reports only ₹55,000 (forgot a small FD). Files. Three months later: tax notice u/s 143(1) reconciliation.

**Fix:** Pre-fill ITR from AIS where possible. If AIS data looks wrong, file feedback in AIS itself (option in the portal — adjustments propagate within 1–2 weeks). Then file ITR matching AIS or with explicit notes.

### 3.5 Failure Mode 5: Treating Standard Deduction as a "Bonus"

**Pattern:** Reader thinks ₹50k (Old) / ₹75k (New) standard deduction is something they "claim" — and forgets it; or thinks it stacks with 80C.

**Truth:** It is **automatically applied** by the ITR portal once "Salaried" is selected. It is **separate from** Chapter VI-A (80C, 80D, etc.) and **available in both regimes**. *No action needed beyond filing as salaried.*

### 3.6 Failure Mode 6: Missing the 31-July Deadline

**Pattern:** Files a belated return in August. Misses late fee. Misses one specific consequence.

**Why it stings beyond the late fee:**
- **Cannot carry forward losses** (capital losses, business losses) — biggest hidden cost. A ₹2L STCL you wanted to carry forward to offset future gains is gone if return is belated.
- **Interest u/s 234A** at 1% per month on tax due.
- **Refunds delayed**.

**Fix:** File on time even with imperfect data. You can revise the return until 31 December.

### 3.7 Failure Mode 7: Not Verifying the ITR

**Pattern:** Files ITR. Doesn't e-verify within 30 days.

**Why it fails:** **An unverified ITR is treated as not filed.** All consequences of non-filing apply.

**Fix:** E-verify immediately after filing — Aadhaar OTP / netbanking / DSC. Takes 60 seconds. Don't close the laptop until you see "Successfully verified."

---

## Section 4: Practice / Worked Examples
*~30 minutes*

### Exercise 1: Read Your Own Salary Slip / Form 16 (20 min)

Take a recent salary slip and a recent Form 16. Mark each line item as one of:

| Bucket | Examples |
|---|---|
| **Fully taxable** | Basic salary, special allowance, performance bonus, leave encashment (during service), arrears |
| **Partially exempt** (Old regime) | HRA (least of 3 formulas), LTA (twice in 4-year block), uniform allowance, transport allowance for differently-abled |
| **Tax-deductible (you contribute)** | EPF (12% of basic — counts toward 80C), VPF |
| **Employer perks (taxable)** | Subsidised meals beyond ₹50/meal, company car, accommodation, ESOP exercise |
| **Reimbursements (tax-free if on actuals)** | Mobile, internet, books-and-periodicals, fuel reimbursement (with caps and proofs) |

Compute, for your last full FY:

```
Gross taxable salary (sum of taxables)         = ₹__________
− HRA exemption (Old regime, if applicable)    = ₹__________
− Standard deduction (₹50k Old / ₹75k New)     = ₹__________
= Income from Salary                            ₹__________
```

### Exercise 2: Compute Both Regimes (15 min)

Build this comparison for your own number:

| Step | Old Regime | New Regime |
|---|---|---|
| Gross salary | | |
| Less: Standard deduction | −₹50,000 | −₹75,000 |
| Less: HRA / LTA | | 0 |
| Less: Other exemptions | | 0 |
| Income from Salary | | |
| Plus: Other heads | | |
| Gross Total Income | | |
| Less: 80C, 80D, 80CCD(1B), §24(b), 80E, 80G, 80TTA | | 0 (mostly) |
| Plus: §80CCD(2) (employer NPS) | | (still allowed) |
| **Total Income** | | |
| Tax on slabs | | |
| Less: 87A rebate | | |
| Plus: Surcharge (if applicable) | | |
| Plus: 4% Cess | | |
| **Tax payable** | | |

The lower number wins. Note your decision and the **₹** difference.

### Exercise 3: Reconcile Form 16 ↔ Form 26AS ↔ AIS (15 min)

Pull all three for your last FY:

- Form 16 from your employer.
- Form 26AS from incometax.gov.in (login → e-file → Income Tax Returns → View Form 26AS).
- AIS / TIS from incometax.gov.in (login → AIS).

For each, list:
- Total TDS reported.
- Salary income reported.
- Other incomes reported (interest, dividends, capital gains).

If any **mismatch ≥ ₹500** → investigate.
- Form 16 shows TDS ₹X, 26AS shows ₹Y, X > Y → employer didn't deposit; chase HR.
- AIS shows ₹A of FD interest you forgot → add it to ITR.
- AIS shows a transaction that isn't yours (rare, mistaken PAN match) → file AIS feedback.

### Exercise 4: ITR Form Decision (5 min)

Answer:

```
1. Did I have only salary + bank interest + dividends ≤ ₹50L Total Income, single house property, no capital gains?
   YES → ITR-1. NO → continue.

2. Did I sell mutual funds / stocks / property / gold during FY?
   YES → ITR-2 (or ITR-3 if also business income).

3. Did I freelance / consult / run a business?
   YES → ITR-3 (regular books) or ITR-4 (presumptive 44ADA, professionals).

4. Am I a partner in a firm or director with foreign holdings?
   ITR-2 minimum, possibly ITR-3.
```

Write down the form name. If unsure, **default to ITR-2** for safety (always allowed where ITR-1 is allowed, never disallowed when needed).

### Exercise 5: Calendar Block (2 min)

Add three recurring annual blocks:
- **15 June**: "Pull Form 26AS + AIS; reconcile with Form 16."
- **15 July**: "File ITR (target: at least 2 weeks before 31 July deadline)."
- **15 February**: "Watch Union Budget; note any regime/slab/deduction changes."

---

## ⚡ 15-Minute Review

### Core ideas

- **FY = earning year, AY = filing year.** AY = FY + 1.
- **Five income heads:** Salaries, House Property, Business/Profession, Capital Gains, Other Sources.
- **Two regimes** since FY 2020-21; **New is the default since FY 2023-24**.
- **Old Regime wins** when total deductions ≳ ₹3.75–4.5L; **New Regime wins** below that.
- **Standard deduction:** ₹50k (Old) / ₹75k (New) for FY 2024-25 — automatic, not a "claim."
- **Three documents you need:** Form 16 (employer), Form 26AS (TDS credit), AIS (consolidated transactions).
- **Tax pipeline:** GTI → minus deductions → Total Income → slab tax → minus 87A → plus surcharge → plus 4% cess → minus TDS/Advance → final.
- **31 July ITR deadline.** Belated by 31 Dec with late fee. Always e-verify within 30 days.

### India-specific anchors

- **Cess:** 4% Health & Education on (tax + surcharge). Confirmed.
- **§87A rebate:** ₹5L Total Income (Old) / ₹7L (New, FY 2024-25) — Budget 2025 raised New to ~₹12L; verify.
- **Surcharge cap of 25% under New Regime** for incomes > ₹5Cr (vs 37% under Old).
- **Filing portal:** incometax.gov.in. E-verification via Aadhaar OTP, netbanking, or DSC.
- **Late-fee §234F:** ₹1,000 (Total Income ≤ ₹5L) or ₹5,000.
- **Lost benefit if belated:** carry-forward of losses.

### Failure modes to avoid

1. Picking regime once and forgetting to re-evaluate.
2. March-end panic-buying tax-saving products.
3. Treating Form 16 as the full tax picture (it ignores other-source income).
4. Ignoring AIS mismatches.
5. Missing 31 July → losing carry-forward.
6. Forgetting to e-verify the filed ITR.
7. Filing ITR-1 when you had capital gains (should be ITR-2).

### Action items from this session

- [ ] Both regimes computed for last FY; decision and ₹ delta written down.
- [ ] Form 16 ↔ Form 26AS ↔ AIS reconciled; mismatches noted.
- [ ] Correct ITR form identified.
- [ ] Calendar blocks for Jun-15 (reconcile), Jul-15 (file), Feb-15 (Budget review) set.
- [ ] If on Old Regime: 80C stack planned for next FY (no March panic).

---

## Progressive Quiz

**Q1.** What's the difference between FY and AY? Give an example with dates.

<details><summary>Answer</summary>

**FY (Financial Year)** is when you earn the income — 1 April to 31 March. **AY (Assessment Year)** is the year you file the return for that FY — always FY + 1.

Example: Income earned 1-Apr-2024 to 31-Mar-2025 = **FY 2024-25**. Filed in **AY 2025-26**, with ITR due typically 31-July-2025.
</details>

**Q2.** Name the five heads of income.

<details><summary>Answer</summary>

1. Salaries
2. Income from House Property
3. Profits & Gains of Business or Profession
4. Capital Gains
5. Income from Other Sources
</details>

**Q3.** State the standard deduction under each regime for FY 2024-25, and whether 80C is allowed under the New Regime.

<details><summary>Answer</summary>

- Old Regime standard deduction: **₹50,000**.
- New Regime standard deduction: **₹75,000** (raised in Budget 2024).
- **80C is NOT allowed under New Regime.** Most Chapter VI-A deductions are disabled there. The notable exception is **§80CCD(2)** (employer NPS contribution), which IS still available in New Regime.
</details>

**Q4.** Aarti has gross salary ₹10,00,000 (FY 2024-25). She has 80C ₹1,50,000, 80D ₹25,000, no HRA. Should she choose Old or New Regime? Show working.

<details><summary>Answer</summary>

| | Old | New |
|---|---|---|
| Gross | 10,00,000 | 10,00,000 |
| Std deduction | −50,000 | −75,000 |
| 80C + 80D | −1,75,000 | 0 |
| Total Income | 7,75,000 | 9,25,000 |
| Tax on slabs | 67,500 | 42,500 |
| 87A rebate | 0 | 0 |
| Cess 4% | 2,700 | 1,700 |
| **Tax** | **₹70,200** | **₹44,200** |

**New Regime saves ~₹26,000.** Her deductions (₹1.75L) are well below the ~₹3.75–4.5L crossover. New wins.
</details>

**Q5.** What is Form 26AS, and what's the one most important thing to check when you pull it?

<details><summary>Answer</summary>

Form 26AS is the **consolidated tax credit statement** for your PAN — every TDS/TCS deposit made to the government against your PAN by employers, banks (FD interest TDS), property buyers, tenants, etc. Available on incometax.gov.in.

**Most important check:** **TDS reported in your employer's Form 16 must equal TDS appearing on Form 26AS.** If Form 16 says ₹X was deducted but 26AS shows ₹Y < X, the deposit didn't reach the government — chase your employer immediately. You cannot claim TDS that isn't on 26AS.
</details>

**Q6.** How is AIS different from Form 26AS?

<details><summary>Answer</summary>

- **Form 26AS** = TDS / TCS / advance-tax / refund records. Tax-credit focused.
- **AIS (Annual Information Statement)** = much broader. All financial transactions reported to the IT Dept about you — savings interest, FD interest, dividends, mutual fund buys/sells, securities transactions, foreign remittances, GST receipts, high-value cash deposits, property buys/sells, etc.

**Use AIS as your master checklist of incomes to report.** 26AS alone can miss things AIS captures. If something is in AIS that you forgot in your ITR, expect a §143(1) notice.
</details>

**Q7.** Why does it matter to file ITR by 31 July rather than belated by 31 December (apart from the late fee)?

<details><summary>Answer</summary>

The biggest hidden cost: **carry-forward of losses is denied** for belated returns.

Specifically, if you had **capital losses** (short-term or long-term) in the FY, you can carry forward unabsorbed losses for up to 8 AYs to set off against future capital gains *only* if the return is filed on time. Belated filing forfeits that carry-forward. For someone with a ₹2L STCL in a bad year, this is potentially ₹40,000+ of future tax saved — gone.

Also: interest u/s 234A at 1%/month on unpaid tax, late fee u/s 234F (₹1k or ₹5k), delayed refund, less time to revise the return.
</details>

**Q8.** Compare a salaried earner with ₹14L gross who has (a) home loan with ₹1.95L interest, ₹1.5L 80C via PPF+ELSS+EPF, ₹40k 80D, ₹50k §80CCD(1B), ₹2.4L HRA exemption — vs (b) the same earner without any of those deductions. Which regime for each? Compute approximate deltas (FY 2024-25).

<details><summary>Answer</summary>

**(a) — heavy deductions earner:**

Total deductions = std (₹50k) + HRA (₹2.4L) + 80C (₹1.5L) + 80D (₹40k) + §80CCD(1B) (₹50k) + §24(b) (₹1.95L) = **₹7.25L**.

Old Regime: Total Income = 14,00,000 − 7,25,000 = 6,75,000 → tax = 47,500 + cess = ₹49,400.
New Regime: Total Income = 14,00,000 − 75,000 = 13,25,000 → tax = 1,07,500 + cess = ₹1,11,800.

**Old Regime saves ~₹62,400.**

**(b) — no deductions earner:**

Old Regime: Total Income = 14,00,000 − 50,000 = 13,50,000 → tax = 2,17,500 + cess = ₹2,26,200.
New Regime: Total Income = 14,00,000 − 75,000 = 13,25,000 → tax = 1,07,500 + cess = ₹1,11,800.

**New Regime saves ~₹1,14,400.**

**Conclusion:** Same gross income, regime choice depends *entirely* on deduction stack. Always compute both.
</details>

**Q9.** A friend says: "I'll just give my CA all my docs in mid-July; they'll figure it out." Steelman why doing the regime computation yourself in May matters.

<details><summary>Answer</summary>

Three reasons:

1. **The regime decision affects last FY's tax-saving investments retrospectively.** If you're locked into ₹1.5L of fresh PPF/ELSS made in March, switching to New Regime makes those zero-benefit. If you'd computed earlier, you'd have either skipped the investments (under New) or planned them deliberately (under Old).

2. **Crossover is an income/lifestyle question, not a paperwork question.** A CA, in July, is optimising one filing in isolation — they cannot change last FY's facts. *You* should be making decisions across the year (HRA structuring, NPS contribution timing, home loan prepayment timing, capital gains harvesting) that impact regime choice. Owning the regime decision puts those levers in your hands.

3. **CAs make errors too.** Many default clients into the New Regime because it's the default in the portal — without fully evaluating Old. With your own spreadsheet, you can ask the CA to *justify* the choice, not just rubber-stamp it.

The CA is excellent for execution and edge cases. The strategic regime + investment decision is yours.
</details>

**Q10.** Design an annual tax workflow — from April 1 to March 31 — for a salaried individual with capital gains, FD interest, and a home loan. Include calendar-anchored actions.

<details><summary>Answer</summary>

```
APRIL (start of FY)
  - Re-evaluate Old vs New Regime based on planned deductions and life
    events (home loan? HRA? new dependents?).
  - Decide and inform employer (so monthly TDS reflects the regime).
  - Set up SIPs that align with the regime — e.g. ELSS auto-debit
    ₹12,500/mo if Old.

JUNE
  - Pull Form 16 (Q4 of previous FY) by 15 Jun.
  - Pull Form 26AS + AIS for previous FY.
  - Reconcile.

15 JULY
  - File ITR for previous FY (target 2 weeks before 31 Jul).
  - E-verify immediately.

JULY–MARCH (current FY)
  - Track FD interest accrued (slab tax due even though TDS only > ₹40k).
  - Track capital gains realised; consider harvesting strategies.
  - Pay Advance Tax instalments if non-employer income > ₹10k tax due:
      15-Jun: 15%, 15-Sep: 45%, 15-Dec: 75%, 15-Mar: 100% cumulative.

JANUARY
  - Confirm 80C / 80D / NPS contributions on track for the year (if Old).
  - Top up before March if needed — but no panic ULIPs.

FEBRUARY (Budget month)
  - Watch Union Budget 1 Feb. Note any slab/deduction/rebate changes.
  - Re-plan if regime-relevant changes hit.

MARCH 31
  - Last day of FY. Final 80C top-up (if Old). Last day to harvest
    capital losses.
  - Self-assessment tax payment if shortfall (or wait until July with
    interest).
```

Five recurring calendar blocks; everything else is automated SIPs + bank instructions. An hour a year of strategic thinking; the system runs itself.
</details>

### Score yourself

| Score | Status |
|---|---|
| 8–10 / 10 | ✅ Move to Session 02 (deductions). |
| 5–7 / 10 | ⚠️ Re-read Section 2.1 (slabs), Section 2.4 (Form 16/26AS/AIS), Section 3.1–3.4 (failure modes 1–4). |
| < 5 / 10 | ❌ Re-read whole session. *Actually do* Exercise 2 and Exercise 3 — the regime computation and 26AS reconciliation are the core skills. |

---

## Feynman Self-Check Rubric

### ELI12 Explanation

> "Income tax is the slice of your earnings that goes to the government to pay for things like roads, hospitals, and the army. Your earnings are added up across five categories — salary, rent received, business, sales of stuff (stocks, gold, property), and other (interest, dividends). From that total you subtract certain things the government allows you to subtract (insurance premiums, retirement contributions, home loan interest, etc.) — but only if you pick the *Old* tax menu. There's also a *New* tax menu with lower rates but almost no subtractions. You have to compute your tax under both menus and pick the cheaper one. Once a year, by the end of July, you tell the government online what you earned, what you subtracted, and what tax you've already paid through the year — and either pay the difference or get a refund. There are three documents that show how much was already paid for you: one from your employer (Form 16), one summary of all tax deposited against your ID (Form 26AS), and one master list of every transaction the government already knows about you (AIS). The single most important thing: file by July 31 and *e-verify* within 30 days, or it's as if you never filed."

### Now You Explain It Back

Without looking at this file, write 8 sentences answering: **"Walk me through how a salaried Indian's tax is computed and filed each year. What's the regime decision? Which documents do they need? When do they file?"**

### Self-Grading Rubric

You should hit at least **6 of 8** without looking:

- [ ] You distinguished FY (earning) from AY (filing).
- [ ] You named at least 3 of the 5 heads of income.
- [ ] You explained Old vs New regime as **lower deductions allowed in New, lower slabs in New**.
- [ ] You stated the standard deduction (₹50k Old / ₹75k New, FY 2024-25) is automatic and applies in both regimes.
- [ ] You named **Form 16 + Form 26AS + AIS** as the three documents.
- [ ] You said **31 July** as the typical individual filing due date.
- [ ] You mentioned **e-verification** as required for the ITR to count.
- [ ] You did NOT claim 80C is available in New Regime.

### Common Wrong Spots

- **"New Regime is always better."** — False. Depends on deduction stack. Compute both.
- **"Form 16 is everything I need."** — False. It covers salary head only. AIS captures the rest.
- **"I missed July 31 — I'll just file in October, it's fine."** — Late fee + interest + lost carry-forward of capital losses. Not fine.
- **"Standard deduction is part of 80C."** — False. Different bucket; auto-applied by portal.
- **"I e-filed, so I'm done."** — Not until you e-verify. Unverified return = unfiled.
- **"My CA handles it; I don't need to know."** — Strategic regime choice and investment timing must be owned by *you* across the year, not by your CA in July.

### Mastery confirmed when…

You can compute your own tax under both regimes from your salary slip in 15 minutes, articulate which regime wins and by how much in ₹, and walk into any tax conversation knowing the difference between Form 16, Form 26AS, and AIS.

---

**Next →** `session-02-deductions-80c-80d.md`
