# MSME Books & Bank Pack v1.24.2 — what changed, formulas, tests, limits
Developed by Anil Sharma, Former General Manager, Central Bank of India (anilrajhor@gmail.com)

## 1. What is new in 1.24.0 (on top of 1.23.0)
- **GST position** (Financial Intelligence → GST position). Credit and debit notes were posted to the ledgers but ignored by the GST summary, so output tax was overstated after a credit note (summary 7,56,000 against ledger 7,38,000 in the test). Now corrected. Adds reverse charge, blocked ITC, ITC reversal, opening credit, month-wise carry-forward and cash payable, and a books-versus-portal comparison using figures you type from GSTR-1 / GSTR-3B.
- **Projections** (1 to 5 years): base, optimistic and pessimistic cases, sensitivity, CSV download.
- **Banker Analysis view**: 14 sections on one printable page, with no eligibility or sanction decision.
- **Backup & Security**: AES-256-GCM encrypted backup and restore, storage warning at 70% and 90%, a save-failure warning, Simple / Professional / Banking modes.
- **AI mentor**: calculated facts shown separately from AI observation; only totals and ratios are sent, never names.
- **AI key** is held in the browser session only and removed from permanent storage.
- **Fix**: the "Big text" and "Simple mode" buttons used to hide screens such as Financial Intelligence until the page was reloaded. Fixed.

## 1a. Added in 1.24.2 (pending items completed)
- Financial Intelligence pages (checks, ageing, drawing power, ratios, GST position, projections, Banker Analysis) are appended to the one-tap report pack as an annexure.
- Projections download as an Excel-readable .xls file (an HTML table; Excel may show a format warning on opening, choose Yes).
- Cash flow: where a fixed-asset disposal voucher is posted, sale proceeds appear under investing activities and the profit or loss on sale is taken out of operations. Tested on the demo books: cash flow difference 0, balance sheet difference 0, funds flow difference 0. The check now flags assets with a sale value but no posted disposal voucher.
- The MIS Benchmark note now states plainly that the values are unsourced rules of thumb.

## 2. Corrections to earlier notes
- The 1.23.0 note said there was no credit/debit note document. This was wrong: the app has one (Smart Tools). The real defect was the GST summary ignoring it, now fixed.

## 3. Formulas (additions)
- Base year = actual books; annualised by 365 ÷ period days when the books cover less than a year.
- Sales(t) = Sales(t−1) × (1 + growth). Gross profit = Sales × gross margin. Operating expenses grow by the stated rate.
- Depreciation = rate × (opening net block + capex ÷ 2). Debtors = Sales × debtor days ÷ 365; stock and creditors = cost of sales × days ÷ 365.
- Interest = opening existing term loans × rate + opening new loan × rate + opening cash credit × rate (opening balances, so no circular calculation).
- New loan repayment = loan ÷ (tenor − moratorium) a year after the moratorium. Existing term-loan repayment = the amount you enter (default: instalments due this year from Bank DP).
- Tax = max(0, PBT) × tax rate. Cash credit is the balancing item: CC = max(0, assets + minimum cash − other liabilities); any surplus goes to cash.
- Cash flow is worked out separately (PAT + depreciation − Δdebtors − Δstock + Δcreditors − capex + loans drawn − repaid + ΔCC − drawings) and must agree with balance-sheet cash.
- Projected DSCR = (PAT + depreciation + interest) ÷ (interest + term-loan repayments). Break-even = (opex + depreciation + interest) ÷ gross margin.
- GST month: liability = output tax (net of credit notes) + reverse charge; ITC = input tax (net of debit notes) − blocked − reversed + reverse-charge ITC; credit used = min(liability, ITC + brought-forward credit); cash = liability − credit used; carry-forward = max(0, ITC + brought-forward − liability).
- Tandon Method II line in Banker Analysis = 75% × (current assets − current liabilities other than bank borrowings). It is a reference only.

## 4. Tests actually run
- Independent Python recomputation against the app (from 1.23.0, rerun): 186 comparisons, 0 mismatches.
- Projections: 3 test books × 3 scenarios × 5 years = 45 comparisons of sales, PAT and DSCR against an independent Python model, 0 mismatches; balance sheet difference 0 and cash-flow reconciliation 0 in every year; no NaN / undefined on screen.
- GST: 7 months with a credit note, a debit note, reverse charge, blocked ITC, ITC reversal and opening credit; liability, ITC, credit used, cash payable and carry-forward matched an independent calculation (0 mismatches); summary output tax and input tax equal the ledger balances.
- Security (18 checks): tabs preserved after Big text and mode changes; encrypted backup round trip identical; wrong passphrase refused; no readable text in the encrypted file; restore through the screen; plain restore redirects an encrypted file; AI key absent from permanent storage; storage banner at 76%.
- AI mentor tested with a **stubbed** network call: the answer is shown and labelled, no ledger names or key are in the request. **The real Anthropic service was not called** (no internet from the test machine), so the live reply and any API error text are untested.
- Full regression suite (35 scripts) and the calculation, navigation and sweep audits: pass, except test_banker (Banker app tour overlay timeout), which failed before this work and is unrelated.
- Not tested: real phones, printing to a physical printer, very large data sets.

## 5. Known limitations
- Encryption protects backup files only. Data kept in the browser is stored readable; the PIN lock hides the screen and is not encryption. Anyone with access to the device and browser profile can read it. A lost backup passphrase cannot be recovered.
- Projections are estimates from your assumptions, not forecasts; interest is on opening balances; a single tax rate; no deferred tax; the cash credit limit is not applied as a cap (it is flagged when exceeded).
- GST set-off is simplified (tax heads combined); the legal order of IGST / CGST / SGST utilisation is not modelled. The app is not connected to the GST portal; portal figures are typed in. Adjustments are memo entries and do not post ledger vouchers.
- Bill settlement records carry no date, so ageing as on a date before a receipt was posted shows that settlement as "unreconciled".
- Fixed-asset sale proceeds appear in the cash flow only after the disposal voucher is posted (Assets → Post disposal voucher(s)).
- Previous-year figures are not held; enter them in Settings for growth ratios. Industry benchmarks are not supplied; enter your own with a source.
- The MIS dashboard still shows its older rule-of-thumb reference values; they are labelled as unsourced and are not industry averages.
- The Excel download is a table file, not a workbook with formulas. Hindi and Punjabi cover fixed screen text and common sentences; business and party names, the JSON preview and some fragments stay in English. The CMA file carries your actual year and projections; the Banker Suite computes its own statements and the drivers taken from the file are approximations to review.
- The AI mentor needs internet and your own key; its output is an observation, not a calculation, and can be wrong.

## v1.24.2 additions
- CMA file (MSMEPACK-2 plus a `cma` block): year 0 actual and projected years; operating statement, balance sheet, current ratio, TOL/TNW, working capital gap, Tandon Method I and II MPBF, cash credit, DSCR. Refused if the balance sheet differs by more than 0.5 or there are no sales.
- Banker Suite 3.2.1 asks before replacing drivers with the file's suggestions.
- Tested by running: file build and balance check, import through the Banker import function, no NaN in Banker tabs, 186-figure engine comparison, GST, projections, security checks, help coverage.
- Not tested: real phones, printers, live AI call, file-picker import in the Banker screen, Hindi/Punjabi on sentences containing ledger or party names.
