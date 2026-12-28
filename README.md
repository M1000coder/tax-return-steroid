# 🧾 Tax Return Steroid

**Documents, deductions and deadlines for a calmer tax return.**

Built for anyone preparing a tax return without stress: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Documents checklist** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Tax Return Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Taxable income: Gross income = 32000, Deductions = 2500, Allowance = 1000 → **28,500.00 taxable**
- Estimated tax: Taxable income = 28500, Average rate (%) = 14, Credits = 300 → **3,690.00 tax due**
- Refund estimate: Tax withheld = 4500, Tax due = 3690 → **810.00 refund**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/tax-return-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Documents checklist board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Taxable income** (taxable)
- **Estimated tax** (tax due)
- **Refund estimate** (refund)
- **Monthly tax set-aside** (per month)
- **Deduction total** (total)
- **Document completeness** (%)
- **Days to deadline** (days)
- **Freelance tax reserve** (reserve)
- **Rental net income** (net)
- **Capital gain** (gain)
- **Childcare credit estimate** (credit)
- **Filing time estimate** (minutes)

## Honest limits

- Educational helper only, not tax advice and not an official filing service. Rules, forms and deadlines differ by country and year: verify on your official tax portal before submitting, and keep your documents.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
