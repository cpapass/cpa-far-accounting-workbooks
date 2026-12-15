# CPA FAR Accounting Workbooks (Open Source)

Worked, exam-accurate **Financial Accounting & Reporting (FAR)** schedules and reconciliation cheat sheets for Uniform CPA Exam candidates — aligned to **FASB ASC** and **GASB 34** standards.

Maintained by [CPAPass](https://www.cpapass.ai) ([FAR Section Hub](https://www.cpapass.ai/sections/far) · [Free FAR Practice Questions](https://www.cpapass.ai/free-practice/far)).

> **Free Printable Desk Reference (No Sign-Up):** Download the 4-page [CPA FAR Formula & Accounting Rules Cheat Sheet (PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-far-formula-sheet.pdf) directly from CPAPass — includes ASC 842 leases, effective-interest bonds, ASC 606, EPS, cash flows, NFP/GASB rules, and official AICPA Blueprint weights.

---

## 1. ASC 842 Lessee Lease Amortization Schedule (Finance vs. Operating)

**Illustrative Example**: 4-year non-cancelable equipment lease, `$10,000` annual payments at year-end (ordinary annuity), `6%` incremental borrowing rate, no residual guarantee or purchase option.
- **PV Factor** (n=4, i=6%): `3.465106`
- **Initial Lease Liability & ROU Asset**: `$34,651.06`

| Year | Beginning Liability | Cash Payment | Interest (6%) | Liability Reduction | Ending Liability |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | $34,651.06 | $10,000.00 | $2,079.06 | $7,920.94 | $26,730.12 |
| 2 | $26,730.12 | $10,000.00 | $1,603.81 | $8,396.19 | $18,333.93 |
| 3 | $18,333.93 | $10,000.00 | $1,100.04 | $8,899.96 | $9,433.97 |
| 4 | $9,433.97 | $10,000.00 | $566.03 | $9,433.97 | $0.00 |

### Exam Comparison: Finance Lease vs. Operating Lease (Year 1)
- **Finance Lease**: Recognizes **Interest Expense** (`$2,079.06`) + straight-line **ROU Amortization Expense** (`$34,651.06 / 4 = $8,662.77`) = **`$10,741.83`** total front-loaded Year 1 expense.
- **Operating Lease**: Recognizes a **single straight-line Lease Expense** of **`$10,000.00`** per year; the ROU asset reduction is the plug (`$10,000.00 - $2,079.06 = $7,920.94`), matching the liability reduction when there are no prepayments or initial direct costs.

---

## 2. Effective-Interest Bond Discount Amortization Schedule (ASC 835)

**Illustrative Example**: `$100,000` face value, `6%` stated annual coupon (`$6,000` paid at year-end), `8%` market yield, 3-year term.
- **Issue Price**: PV of principal (`$79,383.22`) + PV of coupons (`$15,462.58`) = **`$94,845.80`**
- **Initial Unamortized Discount**: **`$5,154.20`**

| Year | Beginning Carrying Value | Interest Expense (8%) | Cash Interest (6%) | Discount Amortized | Ending Carrying Value |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | $94,845.80 | $7,587.66 | $6,000.00 | $1,587.66 | $96,433.46 |
| 2 | $96,433.46 | $7,714.68 | $6,000.00 | $1,714.68 | $98,148.14 |
| 3 | $98,148.14 | $7,851.86 | $6,000.00 | $1,851.86 | $100,000.00 |

### FAR Exam Traps
1. **Interest Expense** = `Beginning Carrying Value × Effective (Market) Rate` — never face value × stated rate.
2. **Bond Issue Costs** (under ASC 835-30) reduce the carrying value of the debt directly (just like a discount) and increase the effective yield — they are **not** capitalized as a separate deferred charge asset.
3. **Semiannual bonds**: Always halve both rates (`stated / 2`, `yield / 2`) and double the number of periods (`years × 2`).

---

## 3. Statement of Cash Flows — Indirect Method Operating Reconciliation (ASC 230)

Start with **Net Income** and adjust:

| Line Item | Direction | Why |
| --- | --- | --- |
| Depreciation & Amortization | **Add (+)** | Non-cash expense |
| Bond Discount Amortization (Issuer) | **Add (+)** | Interest expense exceeded cash paid |
| Bond Premium Amortization (Issuer) | **Subtract (-)** | Cash paid exceeded interest expense |
| Loss on Sale of PP&E | **Add (+)** | Non-operating loss (full cash proceeds go in Investing) |
| Gain on Sale of PP&E | **Subtract (-)** | Non-operating gain (avoid double counting with Investing) |
| Increase in Operating Current Asset (A/R, Inventory, Prepaid) | **Subtract (-)** | Cash tied up in working capital |
| Decrease in Operating Current Asset | **Add (+)** | Cash freed from working capital |
| Increase in Operating Current Liability (A/P, Accrued Exp.) | **Add (+)** | Expense recognized without cash outflow yet |
| Decrease in Operating Current Liability | **Subtract (-)** | Cash paid down liability |

---

## 4. Governmental Fund to Government-Wide Reconciliation (GASB 34)

Converting **Modified Accrual (Current Financial Resources)** Governmental Funds to **Full Accrual (Economic Resources)** Government-Wide Statements:

| Reconciliation Adjustment | Net Position Impact | Change in Net Position Impact |
| --- | --- | --- |
| Capital assets purchased (net of accumulated depreciation) | **Add (+)** | Add capital outlays; subtract depreciation expense |
| Long-term debt issued (bonds, leases, compensated absences) | **Subtract (-)** | Subtract debt proceeds (OFS); add principal repayments |
| Accrued interest payable on long-term debt | **Subtract (-)** | Adjust for change in accrued interest |
| Unavailable revenues (deferred inflows under 60-day rule) | **Add (+)** | Adjust for change in unavailable revenue |
| Internal Service Fund (predominantly serving governmental funds) | **Add (+)** | Include ISF net income / assets & liabilities |

---

## More Free CPA Exam Resources

- [CPAPass Free FAR Practice Questions](https://www.cpapass.ai/free-practice/far)
- [Full CPA Practice Question Bank (20,000+ MCQs, 900+ TBS)](https://www.cpapass.ai/cpa-practice-questions)
- [2027 CPA Exam Schedule & Blackout Dates](https://www.cpapass.ai/cpa-exam-schedule)
- [CPAPass Remote MCP Server for Claude / Cursor / ChatGPT](https://www.cpapass.ai/mcp)

## License

MIT License — see [LICENSE](./LICENSE).

---

## Free Printable CPA Cheat Sheets (All 6 Sections, No Sign-Up)

- **FAR (Core):** [CPA FAR Formula & Accounting Rules Cheat Sheet (4-Page PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-far-formula-sheet.pdf)
- **AUD (Core):** [CPA AUD Standards, Risk & Audit Reports Quick Reference (4-Page PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-aud-quick-reference.pdf)
- **REG (Core):** [CPA REG Tax Rules, Basis & Business Law Quick Reference (4-Page PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-reg-tax-quick-reference.pdf)
- **BAR (Discipline):** [CPA BAR Financial Analysis & Cost Accounting Formula Sheet (4-Page PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-bar-formula-sheet.pdf)
- **ISC (Discipline):** [CPA ISC SOC Reports, COSO & IT Controls Quick Reference (4-Page PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-isc-quick-reference.pdf)
- **TCP (Discipline):** [CPA TCP Tax Planning, Basis & Entity Quick Reference (4-Page PDF)](https://www.cpapass.ai/downloads/reference-sheets/cpa-tcp-tax-planning-sheet.pdf)
