# L2 · Session 04: Term Life Insurance — The Cheapest, Most Important Insurance You'll Ever Buy

**Term insurance is the *only* form of life insurance most people should buy. It is dirt cheap when bought young and healthy, and it is the single financial product that protects every other plan you've made — your kids' education, your spouse's retirement, your home loan, your dependents' day-to-day life — if you don't make it home tonight.**

| Detail | Value |
|---|---|
| Duration | ~2 hours |
| Difficulty | Level 2 — Protection & Tax |
| Prerequisites | L1 complete + L2S1–S3 (you understand regimes, 80D, and the protection priority) |
| Goal | Compute your right Sum Assured using two methods, choose tenure cleanly, eliminate every "investment-linked" insurance product from your stack, and have a path to a pure term policy bought online from a high-CSR insurer. |

> **Caveat:** Insurance product features, claim settlement ratios, and tax provisions evolve. **Verify everything with IRDAI (irdai.gov.in)**, the insurer's policy wording, and **incometax.gov.in** for current 80C and §10(10D) rules.

---

## Section 1: Concepts & Mental Models
*~15 minutes*

### 1.1 What Term Insurance Actually Is

```
You pay a fixed premium each year for a fixed term (e.g. 30 years).
If you die during that term → insurer pays a lump sum (Sum Assured)
to your nominee.
If you survive the term → policy ends. You get nothing back.
That's the whole product.
```

The "you get nothing back" line is what makes term so cheap (and what makes terrible alternatives like endowment and ULIP popular — humans dislike "wasting" premium).

> **Mental shift:** the premium is *not* "money lost." It is the price of converting a 0.1–0.5% annual chance of household catastrophe into ₹0. You don't expect to *use* it. That's the whole point of insurance.

### 1.2 The Single Most Important Sentence in This Session

> **Insurance is for protection. Investing is for growth. Never buy a product that promises both.**

The Indian insurance industry has built a multi-billion-rupee distribution machine on bundled products: ULIP, endowment, money-back, whole-life, "guaranteed return," "child plans," "retirement plans." Every one of them:
- Charges hidden costs (mortality charges, fund management charges, allocation charges, surrender charges).
- Delivers post-cost IRR of 4–7% — worse than PPF, far worse than ELSS / index funds.
- Provides a *life cover* of typically 7–10× the annual premium — completely inadequate.
- Pays the agent a 25–40% first-year commission on *your* premium.

**The right structure:**
- **Pure Term Insurance** for protection.
- **Term Health Insurance** (L2S3) for medical protection.
- **Mutual funds + PPF + EPF + NPS + direct equity** (L3+) for investing.
- **Three separate decisions, three separate products. Never bundled.**

### 1.3 Who Needs Term Insurance — And Who Doesn't

You **need term insurance** if:
- You have **financially dependents** — spouse, children, parents who rely on your income, siblings you support.
- You have **outstanding debt** that would crush dependents (home loan, education loan you're servicing).
- Your loss would force lifestyle / location / education changes for your family.

You **don't need term insurance** if:
- You're **single, no dependents, no debt**, and your savings can fund your own funeral expenses.
- You're **financially independent** (corpus easily covers ongoing family expenses without your income).
- You're **a homemaker without dependents** relying on your earnings.

> Note: even if you don't *need* it now (single, 25), buying a small policy (₹50L–₹1Cr) at this age is cheap (₹6–10k/year) and locks in low premiums + insurability for when life changes (marriage, kids, parents' dependence). Many readers regret waiting.

### 1.4 The Five Term Variants (Don't Get Sold the Wrong One)

```
1. PURE TERM PLAN
   - Pay premium for term; die → SA paid; survive → nothing.
   - The only one you should buy by default.

2. TERM RETURN OF PREMIUM (TROP)
   - Same as pure term, but if you survive, premiums are returned.
   - Premium ~2–3x of pure term.
   - The "saved up" returned premium has 0% real return; you'd
     have done better putting the difference in any decent fund.
   - AVOID.

3. INCREASING TERM
   - SA grows X% / year (often 5–10%) to keep up with inflation.
   - Useful if you want a built-in inflation hedge.
   - Premium higher than pure term; verify if you actually need
     this vs simply buying a higher pure-term SA upfront.

4. DECREASING TERM
   - SA reduces over time, typically tied to a loan balance.
   - Sometimes sold as a "home loan protection" rider.
   - Generally inferior to a pure term policy of the loan size
     that doesn't shrink (you may want the cover beyond the loan).

5. WHOLE LIFE INSURANCE
   - Cover until age 99/100. Premium pays for very-old-age cover
     you almost certainly don't need (kids will be 50+, financially
     stable). Premium far higher.
   - Generally overpriced; use pure term to age 60–70.
```

**Default for 99% of readers: Pure Term Plan, level premium, fixed SA, tenure ending around retirement age (60–65).**

---

## Section 2: Deep Dive — Sizing, Tenure, Insurer Choice, Riders
*~30 minutes*

### 2.1 Sum Assured (SA) — Three Sizing Methods

There's no single "right" number. Three methods triangulate it. Use all three; take the **highest** of the three (under-insurance is the bigger error).

#### Method A: Income Multiplier (Quick & Dirty)

```
SA = 10× to 15× your annual gross income
```

- 10× if dependents are few and lifestyle modest.
- 15× if young kids, single income, urban metro, big lifestyle.

> Example: ₹15 LPA gross → SA ₹1.5–2.25 Cr.

This is the most-popular method because it's fast. It's a *floor*, not the answer.

#### Method B: Human Life Value (HLV)

```
SA = (Annual income × remaining working years × Y%) − liabilities

where Y% = portion of income that goes to dependents
          (typically 60–80% — the rest is your own consumption).
```

> Example: 32-year-old, ₹15 LPA gross, plans to retire at 60 (28 working years), 70% of income supports dependents.
>
> SA = 15,00,000 × 28 × 0.7 = **₹2.94 Cr**, minus existing liquid assets.

**Issue with HLV:** ignores investment growth on the SA itself, and assumes flat income — but is the most thorough framework.

#### Method C: Needs-Based (the most accurate, slightly more work)

For each future need that depends on your income, list:

```
1. Outstanding loans to be cleared:        ₹__________
2. 10–15 years of household running cost
   (current monthly need × 12 × 10–15):    ₹__________
3. Children's education + marriage         ₹__________
4. Spouse's retirement corpus              ₹__________
5. Parents' care if dependent              ₹__________
   ─────────────────────────────────────────────────
   Total need                              ₹__________
   minus: current liquid assets            ₹__________
   minus: existing insurance from employer ₹__________
   = Required SA                          ₹__________
```

> Worked example: Karan, 34, ₹18 LPA gross, ₹40L home loan outstanding, wife homemaker, 2 kids (4y, 1y), parents 65+ but financially stable.

| Need | ₹ |
|---|---|
| Home loan payoff | 40,00,000 |
| Household: ₹70k/month × 12 × 12 years | 1,00,80,000 |
| Kids' education + marriage (both): | 60,00,000 |
| Spouse retirement (₹50k/month × 25y, present-value) | 90,00,000 |
| Parents (medical buffer) | 15,00,000 |
| **Total need** | **₹3,05,80,000** |
| Liquid assets / MFs | −20,00,000 |
| Employer term cover | −50,00,000 |
| **Required personal SA** | **~₹2,35,00,000** |

Round up to **₹2.5 Cr**.

Cross-check: Method A (10–15×) → ₹1.8–2.7 Cr. Method B (HLV) → ~₹2.5–3 Cr. They converge. **Pick the highest of the three; the marginal premium is small, the consequence of under-insurance is enormous.**

### 2.2 Tenure — Until When?

```
TENURE = (your retirement age) − (your current age)
```

Default rule: **buy term until age 60–65** — the age at which (a) your dependents are independent, (b) your retirement corpus is funded, and (c) liabilities like home loan are cleared.

| Current age | Recommended tenure | End age |
|---|---|---|
| 25 | 35y | 60 |
| 30 | 30y | 60 |
| 35 | 30y | 65 |
| 40 | 25y | 65 |
| 45 | 20y | 65 |

**Don't go to 75 or 80 unless you have specific late-life dependents.** The premium delta is significant; the marginal protection rarely justifies it.

> **Crucial:** longer tenure ≠ more insurance. If you bought ₹1Cr to age 75 at 30, you'd pay extra premium for 15 years post-retirement when your dependents are likely independent. Buy enough cover for the tenure that needs it.

### 2.3 Premium — What Should You Pay?

> *Confidence: **likely current** for ranges. Always pull live quotes from 3–5 insurers via online platforms.*

Illustrative pure term premiums for ₹1 Cr SA, 30-year tenure, online direct purchase, healthy non-smoker male:

| Age | Annual premium (illustrative) |
|---|---|
| 25 | ₹6,000–₹9,000 |
| 30 | ₹8,000–₹12,000 |
| 35 | ₹10,000–₹16,000 |
| 40 | ₹15,000–₹24,000 |
| 45 | ₹22,000–₹40,000 |
| 50 | ₹35,000–₹65,000 |

Female premiums are typically **15–20% lower** at all ages.

> **Online direct plans are 20–40% cheaper than offline / agent-sold plans.** The "advisor" you pay an extra ₹4–8k/year isn't doing anything you can't do in 30 minutes online.

**Monthly vs annual:** annual payment is cheaper (no convenience charge). Monthly is fine if cash flow is tight.

### 2.4 Insurer Choice — Three Numbers Plus One

> *Confidence: **confirmed** for the metrics; specific values **likely current**, verify on irdai.gov.in or the insurer's site.*

For **term insurance specifically** (not health insurance), the most important metric is:

#### 1. Claim Settlement Ratio (CSR) by Count
Percentage of *number of claims* settled vs received in the year. Public reports CSR by count is usually 95%+ for top insurers.

#### 2. Claim Settlement Ratio by Amount
Percentage of *claim amount* paid vs claimed. More telling — a high CSR by count combined with a low CSR by amount suggests they pay small claims fully and dispute large ones.

#### 3. Solvency Ratio
Ability of the insurer to meet liabilities. IRDAI mandates **≥ 1.5**. Higher is better.

#### 4. Years in Business / Claim Repudiation Reasons
Established insurers (LIC, HDFC Life, ICICI Pru, SBI Life, Max Life, Tata AIA, Bajaj Allianz Life, Aditya Birla, PNB MetLife, etc.) are operationally more predictable. Some newer entrants are fine too — check the same metrics.

**Usable starting list (do your own due diligence):**
- LIC's New Tech Term / similar pure term plans.
- HDFC Life Click 2 Protect Super.
- ICICI Pru iProtect Smart.
- Max Life Smart Secure Plus.
- Tata AIA Sampoorna Raksha Supreme.
- Bajaj Allianz Smart Protect Goal.

> *These names change with product refreshes. The point is: pick a top-5 insurer by CSR (count + amount), with solvency ≥ 1.5, online direct purchase. Premium differences across top-5 are usually < 15%; never optimise to the cheapest at the cost of CSR.*

### 2.5 Riders — When to Add, When to Skip

Common riders you can attach to a term policy:

| Rider | What it adds | Value? |
|---|---|---|
| **Accidental Death Benefit (ADB)** | Pays additional SA on accidental death | Cheap; useful if you commute/travel a lot |
| **Critical Illness (CI) rider** | Lump sum on diagnosis of listed CIs | **Generally better as a separate CI policy** for flexibility |
| **Permanent Disability rider** | Income / lump sum on permanent disability | Useful; verify "any-occupation" vs "own-occupation" |
| **Waiver of Premium (WOP)** | Future premiums waived if you're disabled / diagnosed | Cheap and useful |
| **Income Benefit Rider** | Lump sum + monthly income for X years | Adds complexity; can structure SA payout instead |

**Sensible rider stack (most readers):**
- WOP — yes, it's cheap.
- ADB — yes, if commute/travel-heavy.
- CI — separate policy preferred over rider (more cover, more flexibility).

### 2.6 Tax Treatment

> *Confidence: **confirmed** for the framework; specific limits **verify on incometax.gov.in**.*

```
PREMIUM
   - §80C deductible (Old Regime), within ₹1.5L combined cap.
   - Annual premium must NOT exceed 10% of SA for the deduction
     to apply for policies issued on/after 1-Apr-2012. Pure term
     premium is far below this — easily within 10% — so the
     constraint is rarely binding for term.

DEATH BENEFIT
   - §10(10D) — tax-FREE in nominee's hands, regardless of SA.
   - This is one of the cleanest tax-free payouts in Indian tax
     law. (Survival/maturity benefit on certain other plans —
     ULIPs, endowments — has more conditions.)

NEW REGIME
   - 80C is NOT available, so premium is not deductible.
   - 10(10D) death benefit remains tax-free.
   - You should still buy term insurance — protection is the
     point, not the tax saving.
```

### 2.7 Buying Process — Online Direct, the Right Way

```
Step 1: Compute your SA (Methods A + B + C; take highest).
Step 2: Decide tenure (retirement age − current age).
Step 3: List 5 top-CSR insurers from the IRDAI handbook.
Step 4: Use 2–3 aggregator sites (PolicyBazaar, Coverfox,
        InsuranceDekho, Beshak.org) to pull live quotes.
        BUT BUY DIRECTLY ON THE INSURER'S WEBSITE — it's cheapest
        and avoids aggregator commissions.
Step 5: Fill the proposal form with COMPLETE medical disclosure:
        - Pre-existing conditions (diabetes, hypertension, thyroid,
          mental health diagnoses, surgeries — every single one).
        - Family history (cardiac, cancer in immediate family).
        - Smoking, alcohol consumption, even occasional.
        - Current medications.
        - Income (must match Form 16 / ITR; insurer cross-checks).
Step 6: Complete medical tests at the insurer's panel diagnostic
        centre. Show up sober, fasting if asked, well-rested.
Step 7: Once approved, the policy document arrives. READ IT for:
        - Sum assured matches what you applied for.
        - Tenure correct.
        - Nominee name + relationship correct.
        - No exclusions you didn't know about.
        - 15-day free-look period — if anything's wrong,
          you can cancel and get full premium back.
Step 8: Set up auto-debit for annual premium. Save policy doc
        digitally; tell spouse/partner where it is.
```

---

## Section 3: Trade-offs, Failure Modes & Real Patterns
*~30 minutes*

### 3.1 Failure Mode 1: Buying ULIP / Endowment "Because It Combines Insurance and Returns"

**Pattern:** Agent sells a "₹2L/year ULIP, ₹40L cover, 8% guaranteed returns." Reader signs.

**Reality:**
- Cover is ₹40L (10× premium) — wholly inadequate (real need ~₹1.5–2.5 Cr).
- "8% guaranteed" is mostly bonus + sum assured spread over 20 years; effective IRR after charges is 4.5–6%.
- Mortality charges, fund management charges, premium allocation charges, policy admin charges — combined 3–6% of premium in early years.
- 5-year lock-in with surrender penalties.
- Agent commission: 25–40% of first-year premium.

**Fix:**
1. **Surrender or paid-up** the existing policy — usually you get back 30–60% of premiums paid; it stings.
2. Use the freed cash flow for **pure term** + **mutual funds** separately. Same total outflow, dramatically better outcomes.
3. Run the math: would I rather have ₹2L/year × 20 years × 6% IRR = ₹78L corpus + ₹40L life cover, OR ₹15k term premium + ₹1.85L/year MFs × 20 years × 11% = **₹1.46 Cr corpus + ₹2 Cr life cover**? The math is brutal — and that's why these products are so heavily commissioned.

### 3.2 Failure Mode 2: Buying Through an Agent / Offline

**Pattern:** Buys term insurance through a relative who's a LIC agent; pays 30% more than online direct.

**Why it fails:**
- Same insurer's online pure-term plan is 20–40% cheaper.
- The "advisor" doesn't know your circumstances better than you do — they pitch the policy that pays them best.
- Many "term" plans pitched offline are actually money-back / TROP / endowment dressed up.

**Fix:** Buy online direct from the insurer's website. Use aggregators only for quotes, then go direct.

### 3.3 Failure Mode 3: Under-Insurance (Buying ₹50L Cover for ₹15 LPA Income)

**Pattern:** Reader earning ₹15 LPA with 2 kids buys ₹50L term cover "because the premium is cheap."

**Why it fails:** ₹50L generates ~₹2.5L/year if invested at 5% — replaces 2 months of household running. Inadequate for 15+ years of dependent care.

**Fix:** Use the three sizing methods (A + B + C). Take the highest. Premium for ₹2 Cr at age 32 is ~₹15–25k/year — the "cheap ₹50L" saved you ₹10k while leaving a ₹1.5 Cr gap.

### 3.4 Failure Mode 4: Non-Disclosure on Proposal (Repeat from Health, Worth Repeating)

**Pattern:** Reader is a smoker. Doesn't disclose. Premium quoted at non-smoker rates. 7 years later, dies of lung cancer. Insurer investigates → finds tobacco history → claim repudiated.

**Why it fails:** §45 of the Insurance Act limits insurer's right to repudiate **after 3 years** to cases of fraud / non-disclosure of material facts. Smoking is material. Claim is denied; family gets nothing.

**Fix:** **Disclose every single thing** — smoker, drinker, BMI, conditions, family history, medications, mental health. Worst case: 30–50% premium loading. Best case: standard rates after medical tests confirm. Either is infinitely better than rejection.

### 3.5 Failure Mode 5: Choosing on Premium Alone (Ignoring CSR)

**Pattern:** Picks the cheapest insurer's term plan (₹500/year less than the next cheapest). Insurer has CSR by amount of 78%.

**Fix:** ₹500/year × 30 years = ₹15,000 saved. The risk: a ₹1.5 Cr claim that pays only 78% = **₹33L lost**. The premium delta isn't worth the risk delta. Never optimise on premium alone for an insurance product whose payout matters most when you're not around to fight.

### 3.6 Failure Mode 6: Forgetting to Update Nominees

**Pattern:** Buys policy at 25, names father as nominee. Marries at 29 — doesn't update. Dies at 34. Nomination is still father; spouse has to navigate succession claims.

**Fix:** Update nominee on **every policy** at major life events:
- Marriage / divorce.
- Birth of child.
- Parent passing.
- Buying a home (might want spouse as primary, parents as contingent).

Most insurers allow online nominee updates in their portal; takes 5 minutes.

### 3.7 Failure Mode 7: Letting the Policy Lapse

**Pattern:** Switches bank account. Forgets to update auto-debit on insurer's portal. Premium fails. 30-day grace period passes. Policy lapses.

**Fix:**
- Set auto-debit; *also* set a calendar reminder 7 days before annual due date as a sanity check.
- Use a stable bank account — same one auto-debits SIPs and other essentials.
- Keep email + mobile updated with the insurer; lapse warnings come via these.

### 3.8 Failure Mode 8: "I Don't Need It, I'm Single"

**Pattern:** 25-year-old single, no dependents, skips term insurance.

**Why it's mostly OK** but worth thinking about:
- If genuinely no dependents, no debt, no anticipated near-term changes, you don't strictly need cover.
- BUT: buying ₹50L term at 25 (premium ~₹4–6k/year) locks in **insurability** while you're young + healthy. If you develop diabetes at 32, premiums roughly double or worse. If you have a heart event at 38, you may be uninsurable.
- The premium is the cost of an option on future low-rate, large-cover insurance.

**Fix:** A small policy (₹50L–₹1 Cr) bought early is cheap insurance against future insurability. Re-evaluate at marriage / first child for upgrades.

---

## Section 4: Practice / Worked Examples
*~30 minutes*

### Exercise 1: Compute Your Required SA (15 min)

**Method A — Income Multiplier:**
```
Annual gross income:     ₹__________
Multiplier (10–15×):     ____×
SA-A:                    ₹__________
```

**Method B — Human Life Value:**
```
Years to retirement:     ____ (target retirement age 60–65 minus current age)
Annual income:           ₹__________
Dependent share (60–80%): ____%
Existing liquid assets:  ₹__________  (subtract)
SA-B = (Income × Years × Dep%) − assets
SA-B:                    ₹__________
```

**Method C — Needs-Based:**
```
Outstanding loans:                    ₹__________
Household running for 10–15 yrs:      ₹__________  (current monthly × 12 × 10–15)
Kids' education + marriage:           ₹__________
Spouse's retirement corpus:           ₹__________
Parents care buffer:                  ₹__________
Sum needs                             ₹__________
Less: liquid assets                   ₹__________
Less: existing employer cover         ₹__________
SA-C:                                 ₹__________
```

**Final required SA = MAX(SA-A, SA-B, SA-C), rounded up to nearest ₹50L.**

```
My SA: ₹__________
```

### Exercise 2: Decide Tenure (5 min)

```
Current age:                 ____
Target retirement age:       ____ (typically 60–65)
Tenure:                      ____ years
Policy end age:              ____
```

If your kids are very young, consider extending tenure 3–5 years past your retirement (so cover lasts until they're financially independent).

### Exercise 3: Insurer Comparison (15 min)

Use 2–3 aggregators (PolicyBazaar, Coverfox, Beshak) to pull quotes for:

```
SA: ₹____________  Tenure: ____ years  Annual premium frequency
```

Build this table:

| Insurer | Plan name | CSR by count | CSR by amount | Solvency ratio | Annual premium ₹ | Online direct? |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

Pick the insurer with:
- **CSR by count ≥ 95%** AND **CSR by amount ≥ 85%**.
- **Solvency ≥ 1.5**.
- Online direct purchase available.
- Premium within ~15% of the cheapest among above.

### Exercise 4: Audit Existing Insurance (15 min)

List **every** life insurance policy (your own + employer's group cover):

| Policy | Type (term / ULIP / endowment / money-back / employer group) | SA ₹ | Annual premium ₹ | Active till age | Action |
|---|---|---|---|---|---|

For each non-term policy:
- Compute years of premium remaining and surrender value today.
- Compare: **continue premium** vs **surrender + redirect to term + MFs**.
- For policies > 5 years old, often "paid-up" status is the right exit (no future premium, reduced SA preserved).
- For policies < 3 years old, surrender value is usually low; a hard but cleaner exit.

### Exercise 5: Family Briefing (5 min)

Write a single-page note titled **"If something happens to me — financial info"**. Include:

```
Term insurance:
   Insurer: ___________  Policy no.: ___________
   SA: ₹__________  Tenure: ____  End: ____
   Customer care number: ___________
   Online portal username: ___________ (NOT password — passwords in your password manager)
   Document location: ___________

Health insurance, banks, MF folios, EPF UAN, NPS PRAN:
   [Same fields per item; brief.]

Nominee details on file.

Person to call first: ___________ (CA / lawyer / trusted friend who knows the financial structure)
```

Save as PDF. Tell your spouse / parent / trusted person where it is. Update annually.

---

## ⚡ 15-Minute Review

### Core ideas

- **Term insurance is the only life insurance most people need.** Premium = cost of converting catastrophic risk to ₹0.
- **Never buy bundled insurance + investment products** (ULIP, endowment, money-back, "guaranteed return" plans) — they fail at both.
- **Sum Assured = MAX(10–15× income, HLV, needs-based)** — pick the highest of the three sizing methods.
- **Tenure ends near retirement (60–65)** when dependents are independent and corpus is in place.
- **Buy online direct** from a top-CSR insurer; offline / agents add 20–40% premium with no value.
- **Disclose everything** on the proposal — non-disclosure is the #1 reason for claim rejection.
- Buying young (20s/30s) locks in low premiums + insurability for life.

### India-specific anchors

- **§80C** — premium deductible (Old Regime), within ₹1.5L cap.
- **§10(10D)** — death benefit tax-free in nominee's hands.
- **§45 of Insurance Act** — claims after 3 policy years cannot be repudiated except for fraud / material non-disclosure.
- **CSR (count + amount) and Solvency Ratio** — primary insurer-quality metrics; check IRDAI handbooks.
- **15-day free-look period** — return premium fully if you want to cancel after seeing the policy doc.

### Failure modes to avoid

1. ULIP / endowment / money-back / "guaranteed" plans bundled with insurance.
2. Buying through agent / offline (20–40% extra premium).
3. Under-insurance via 10× rule alone, ignoring needs.
4. Non-disclosure on proposal — kills the claim later.
5. Choosing insurer on premium alone, ignoring CSR.
6. Forgetting to update nominee at life events.
7. Lapsed policy from missed auto-debit.
8. Skipping term entirely as a young single — at least lock in insurability.

### Action items from this session

- [ ] Required SA computed via three methods; final figure documented.
- [ ] Tenure decided (retirement age − current age).
- [ ] Insurer shortlist built using CSR + solvency criteria.
- [ ] Existing non-term policies audited; surrender / paid-up decisions made.
- [ ] If no term policy exists: online application started this week.
- [ ] Nominee details verified on all policies.
- [ ] Family briefing note (one page) written and shared.
- [ ] Auto-debit set on annual premium.

---

## Progressive Quiz

**Q1.** What's the *one* form of life insurance most people should buy, and why?

<details><summary>Answer</summary>

**Pure term insurance.** It is the only life insurance product where you pay purely for protection — no bundling with investment, no surrender value, no maturity benefit. This makes it dramatically cheaper than every alternative and lets you cover a far larger sum assured with the same premium. Crucially, it is large enough to actually replace your income and clear your liabilities for your dependents.
</details>

**Q2.** What's wrong with ULIP / endowment / money-back life insurance plans?

<details><summary>Answer</summary>

Three big problems:
1. **Inadequate cover**: typically 7–10× annual premium → e.g. ₹40L cover for ₹4L/year premium, vastly under what dependents would need.
2. **Mediocre returns**: post all charges (mortality, fund management, allocation, admin), real IRR is 4–6.5% — worse than PPF, far worse than ELSS / index funds.
3. **High lock-in + high commissions**: 5+ years lock-in with surrender penalties; 25–40% first-year commission to the agent comes from your premium.

The fix: pure term for protection, mutual funds (or PPF / NPS / EPF) for investing, treated as separate decisions.
</details>

**Q3.** State the three SA sizing methods and which one wins by default.

<details><summary>Answer</summary>

1. **Income multiplier** — 10–15× annual gross income. Quick floor.
2. **Human Life Value (HLV)** — annual income × remaining working years × dependent-income share, minus liabilities.
3. **Needs-based** — sum of all future financial needs (loans, household, education, retirement, parents) minus existing assets and existing cover.

**Pick the MAXIMUM of the three** as your required SA. Under-insurance is the bigger error — premium delta to cover the gap is small; consequence of under-cover is family-altering.
</details>

**Q4.** Compute the required SA for: 30-year-old, ₹12 LPA gross income, married, one kid age 2, ₹25L home loan, no other liquid assets, employer cover ₹40L.

<details><summary>Answer</summary>

**Method A** (10–15×): 12L × 12 = ₹1.44 Cr to ₹1.8 Cr.

**Method B (HLV)** (30 working years remaining, 70% dependent share):
12,00,000 × 30 × 0.7 = ₹2.52 Cr (minus negligible assets) ≈ ₹2.5 Cr.

**Method C (needs-based)**:
- Home loan payoff: ₹25L
- Household for 12 years (₹50k/month × 12 × 12): ₹72L
- Kid's education + marriage: ₹40L
- Spouse retirement (₹40k/month × 25y, present-value rough): ₹50L
- Total needs: ₹1.87 Cr
- Less: ₹40L employer cover
- Required: ~₹1.47 Cr

**Final SA = MAX of the three = ~₹2.5 Cr**, round up to **₹2.5 Cr**.

Premium for ₹2.5 Cr at age 30 from a top insurer online ≈ ₹18–25k/year. Easily justified.
</details>

**Q5.** Why is online direct purchase 20–40% cheaper than offline / agent purchase?

<details><summary>Answer</summary>

Two reasons:
1. **No agent commission.** Indian insurance agents earn 25–40% of first-year premium plus trail commissions. Removing this slice is captured directly as a premium discount on online plans.
2. **Lower distribution cost.** Online direct = no branch overhead, no relationship-manager touch.

Insurers maintain online plans as legitimate cheaper variants of the same product. Use aggregators to compare, then buy directly on the chosen insurer's own website (aggregator commissions add a small markup too).
</details>

**Q6.** What are the four metrics to check before choosing an insurer for term cover?

<details><summary>Answer</summary>

1. **Claim Settlement Ratio by count** ≥ 95%.
2. **Claim Settlement Ratio by amount** ≥ 85%.
3. **Solvency Ratio** ≥ 1.5 (IRDAI minimum).
4. **Years in business / track record / repudiation reasons** — pick established insurers with clean repudiation histories.

Source these from IRDAI's annual handbook (irdai.gov.in) or the insurer's own published numbers. Premium differences across the top 5–6 insurers are usually within 15%; never optimise to the cheapest if it sacrifices CSR.
</details>

**Q7.** A 35-year-old reader has had a ULIP for 6 years (₹1.5L/year premium, ₹15L cover, current fund value ₹6L). Should they continue, surrender, or paid-up?

<details><summary>Answer</summary>

Run the math:

- **Continue**: ₹1.5L × 14 more years (assume 20-year policy) = ₹21L premium more, on a fund growing at ~5–6% post-charges. Maturity value rough: ₹35–45L. Plus ₹15L life cover (inadequate at 35).

- **Surrender today**: Get ₹6L back (likely close to fund value after 5+ year lock-in expired). Lose policy. Redirect ₹1.5L/year to: ₹15k pure term ₹2 Cr cover + ₹1.35L into ELSS/index funds. Over 14 years at 11% → ₹40–45L corpus, plus ₹2 Cr life cover.

- **Paid-up**: Stop paying, retain a reduced SA. The ₹6L stays invested at the policy's effective return. Redirect the freed ₹1.5L/year to term + MFs. Often the cleanest exit when surrender penalties remain.

**Verdict:** for most readers past the 5-year lock-in, **surrender or paid-up + redirect** is dramatically better than continuing. The marginal mathematics has been clear for years; the inertia of "I've already paid 6 years, may as well finish" is the trap.
</details>

**Q8.** Steelman why a 26-year-old single professional with no dependents *should* buy a small term policy now.

<details><summary>Answer</summary>

Three reasons:

1. **Insurability is not guaranteed forever.** Premiums are priced on age + health at *purchase*. If you develop Type-2 diabetes at 32, hypertension at 35, or have a cardiac event at 40, your premium for the same cover roughly doubles or more — and for some conditions, you may be declined entirely. Buying healthy at 26 locks in standard rates for 30+ years.

2. **Life changes faster than you can re-underwrite.** Marriage, kids, home purchase, parents becoming dependent — each of these can land within 18–36 months of "I'm single, I don't need this." A small policy bought today is the cheapest possible bridge.

3. **The premium is genuinely small.** ₹50L–₹1 Cr term at 26 from a top insurer is ~₹4–8k/year. Compared to the cost of having to buy at 35 with a new condition (₹15–25k/year), the present-value of the early decision is positive.

**Counter-argument:** if savings are tight and EF Tier 1 is incomplete, allocate to EF first. Term can wait 6–12 months. But not 5 years.
</details>

**Q9.** Why is non-disclosure on the proposal form so dangerous, and what's the protection in §45 of the Insurance Act?

<details><summary>Answer</summary>

**Non-disclosure** of any material fact (pre-existing conditions, smoking, family history, occupation hazards, income) gives the insurer grounds to **repudiate the claim** even after years.

**§45 of the Insurance Act, 1938 (as amended):**
- Within the first **3 years** from policy commencement: insurer can repudiate for any reason, including innocent non-disclosure or misstatement.
- **After 3 years**: claim cannot be repudiated *except* for fraud / proven material misrepresentation. The 3-year window is meant to balance protection against contestability, but **fraud-based repudiation** can still happen years later.

**Protection in §45 is limited.** The "3-year rule" doesn't help if the insurer can prove that critical information was deliberately withheld and was material to the underwriting decision. Smoking status, pre-existing diabetes, earlier surgeries — all material.

**Fix:** disclose everything truthfully. Worst case: 30–50% premium loading or specific exclusions. Best case: standard cover. Either is better than the family being told "claim repudiated due to material non-disclosure" at the worst possible moment.
</details>

**Q10.** Design the full life-insurance setup for: 32-year-old male IT professional in Mumbai, ₹20 LPA, married (spouse working ₹8 LPA), 1 kid age 1, ₹50L home loan outstanding, ₹15L MFs, employer term cover ₹50L. Specify SA, tenure, insurer criteria, premium estimate, action steps.

<details><summary>Answer</summary>

**Step 1: Compute SA.**

- Method A: 10–15× ₹20L = ₹2–3 Cr.
- Method B (HLV, 28 working years, 75% dep share): 20L × 28 × 0.75 = ₹4.2 Cr (minus assets ~₹15L) ≈ ₹4 Cr.
- Method C (needs-based):
   - Home loan: ₹50L
   - Household for 12y (₹1L/month × 12 × 12): ₹1.44 Cr
   - Kid's education + marriage: ₹60L
   - Spouse's retirement supplement: ₹50L
   - Parents care buffer: ₹15L
   - Total needs: ₹3.19 Cr
   - Less: ₹15L MFs + ₹50L employer cover = ₹65L
   - Required: **₹2.54 Cr**

**SA = MAX(2.5, 4, 2.54) Cr ≈ round to ₹3 Cr** (split potentially across two policies).

**Step 2: Tenure.**

Retirement target 60. Tenure = 28 years. Policy end at age 60.

**Step 3: Insurer criteria.**

CSR count ≥ 95%, CSR amount ≥ 85%, Solvency ≥ 1.5. Online direct.

**Step 4: Premium estimate (illustrative).**

Pure term, ₹3 Cr SA, 28y tenure, age 32 healthy non-smoker male, online direct: ~₹22–32k/year.

**Step 5: Optional — split SA across two insurers.**

For very large SA (₹2.5 Cr+), some readers split across two insurers (e.g. ₹1.5 Cr + ₹1.5 Cr) for diversification of insurer risk and easier claim processing for the family. Marginal premium delta is small; not strictly necessary.

**Step 6: Riders.**
- WOP: yes.
- ADB (₹50L): yes (Mumbai commute risk).
- CI: separate ₹25L policy preferred over rider.

**Step 7: Tax (Old Regime).**
- Premium ₹22–32k counts under §80C (within ₹1.5L cap, after EPF + home-loan principal usage).
- Death benefit fully tax-free under §10(10D) for nominee.

**Step 8: Action steps this week.**
1. Pull quotes from PolicyBazaar / Beshak for ₹3 Cr / 28y / age 32.
2. Apply online direct on the chosen insurer's website. Disclose everything.
3. Schedule medical tests at insurer's diagnostic panel.
4. Set up auto-debit on annual premium.
5. Add spouse as primary nominee, kid as contingent (or vice versa as suits estate plan; refresh after L2S5).
6. Save policy doc digitally; brief spouse.
7. Re-evaluate at age 35 if SA still adequate (income growth may demand top-up).

Total life-insurance "footprint": ₹3 Cr personal + ₹50L employer = ₹3.5 Cr cover for a household whose actual need spans ₹2.5–4 Cr. Premium ~₹25–35k/year for ~30 years of guaranteed ₹0 financial impact on family — the highest-leverage protection move in the playbook.
</details>

### Score yourself

| Score | Status |
|---|---|
| 8–10 / 10 | ✅ Move to Session 05 (nominations & estate basics — closes the protection layer). |
| 5–7 / 10 | ⚠️ Re-read Section 2.1 (SA sizing), 2.4 (insurer criteria), 3.1 (ULIP failure mode). |
| < 5 / 10 | ❌ Re-read whole session. *Actually do* Exercise 1 (SA computation) and Exercise 4 (audit existing). |

---

## Feynman Self-Check Rubric

### ELI12 Explanation

> "Term insurance is a deal: you pay a small fixed amount each year for, say, 30 years. If you die during those 30 years, the insurance company pays your family a big amount of money — enough to replace your salary, pay off your home loan, fund your kids' education, and keep your spouse from going broke. If you survive (which is what we're hoping for), the policy ends and you get nothing back. *That* 'nothing back' is exactly why it's so cheap: ₹15–25 thousand a year can buy you ₹2 crore of cover at age 30. Other 'life insurance' products (ULIP, endowment, money-back) are sold a lot more — they bundle protection with investment — but they fail at both: they give you small cover and bad returns. The right structure is to buy *pure term insurance* for protection, separately invest in mutual funds or PPF, and never buy any product that promises both. Buy young and online directly; tell the insurer everything about your health truthfully; pick a company with a high claim-settlement record. The amount of cover you need = whichever is biggest of (10–15× your income), (years left to retirement × yearly dependent income), and (sum of all future needs minus what you already have)."

### Now You Explain It Back

Without looking at this file, write 8 sentences answering: **"How much term insurance do I need, where should I buy it from, and why should I avoid ULIPs?"**

### Self-Grading Rubric

You should hit at least **6 of 8** without looking:

- [ ] You stated the SA should be the **MAX of three sizing methods** (income-multiplier, HLV, needs-based).
- [ ] You said tenure should end near **retirement (60–65)**, not 75–80.
- [ ] You named **online direct** as the cheapest channel.
- [ ] You named **CSR (count + amount)** and/or **Solvency Ratio** as insurer-quality metrics.
- [ ] You explained why ULIP / endowment / money-back are inferior (small cover, bad returns, high commission).
- [ ] You mentioned **disclose everything** on the proposal form.
- [ ] You did NOT recommend Term Return of Premium as a default.
- [ ] You did NOT recommend buying offline through an agent.

### Common Wrong Spots

- **"Term insurance is a waste because you get nothing back."** — That's the *feature*. It's why cover is large for the same premium.
- **"My LIC agent uncle will get me the best plan."** — Agent commissions = 20–40% premium markup. Online direct, same insurer, much cheaper.
- **"₹50L is enough."** — At ₹15+ LPA income with dependents, ₹50L is 2× annual income — wholly inadequate. Use the three sizing methods.
- **"I'll buy when I'm 40 and have more money."** — Premiums roughly double; insurability risk rises. Buy by 30s.
- **"Term Return of Premium is better — at least I get something back."** — TROP premium is 2–3× pure term; the 'returned' premium has 0% real return. Pure term + investing the difference outperforms massively.
- **"I have employer cover ₹50L; I'm fine."** — Ends on job exit; doesn't follow you to retirement; small SA.

### Mastery confirmed when…

You can size a friend's term insurance need (using all three methods), pick an insurer based on CSR and solvency, advise them between online direct and offline, and dismantle the ULIP pitch they're being given by an agent — all in 20 minutes of conversation.

---

**Next →** `session-05-nominations-and-estate-basics.md`
