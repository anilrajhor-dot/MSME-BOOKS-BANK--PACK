# MSME Books & Bank Pack

**v1.34.2** - Beginner journey: slim guide bar so the page stays visible while it speaks, and the page scrolls to the part for each step.
**v1.34.1** - Beginner journey fix: Start now opens the first working page at once instead of staying on the Dashboard.
**v1.34.0** - New Beginner journey in the menu: 20 steps in the right order, spoken in English, Hindi or Punjabi, opening the right page for each step.
**v1.33.0** - Help now asks Do you want to do this now? after an answer. Tap Yes and the app opens that page with its step-by-step guide.

**v1.32.1** - Help updated for Compliance calendar and Return files.

**v1.32.0** - New page: Return files (GSTR-1 JSON, EPFO ECR file, ESIC sheet, phone-calendar reminder file) and a due-today highlight. The GST portal has no official JSON layout, so check every file on the portal before you file. Hindi and Punjabi wording needs a native speaker to check.

**v1.31.0** - Compliance calendar now in Hindi and Punjabi, and prepared from your books (GST, PF, ESI, TDS, advance tax, 43B(h) supplier dues). New button: Fill my answers from my books. New section: Figures from your books, with CSV download. Hindi and Punjabi wording needs a native speaker to check.

**v1.30.0** - New page: Compliance calendar. It shows the GST, TDS, advance tax, income-tax return, provident fund, ESI, MSME (43B(h), MSME-1), company and bank dates that apply to your business, marks what is overdue or due soon, and lets you tick Done. You can add your own licence and renewal dates. The Dashboard shows a summary card.

**v1.25.0** - Actual vs target page (quarterly or half-yearly, seasonal weights, alerts).

**v1.24.4** - menu and header fix, one Loan readiness screen.

**v1.24.3** - fixes from the audit list: see in-app Help > What is new.

**v1.24.2** - Hindi and Punjabi for the newest screens; Projections tab: Download CMA file for Banker Suite and CMA Excel copy (sample/Sample_CMA_File.json).

**v1.24.1** – see in-app Help > What is new.

Free, offline accounting app for small businesses (MSMEs) in **English, हिन्दी and ਪੰਜਾਬੀ**.
Record sales, purchases, receipts and payments; keep stock, fixed assets and GST; get trial balance,
profit and loss, balance sheet, annexures and the bank drawing-power statement. One tap creates a
**Bank Pack** file to send to your banker.

- Works in the phone or computer browser, no sign-up; data stays on your device
- Built-in help, voice, step-by-step lessons and practice data (can be erased and reloaded)
- **v1.3.0 adds Smart Tools:** speak or type an entry in English / Hindi / Punjabi, bill photo capture, GST / TDS / EMI due-date reminders with WhatsApp follow-up to late-paying customers, one-tap backup to Google Drive via the share sheet, and an installable offline app.
- **v1.2.1 adds fixed-asset disposal (sale value, gain/loss voucher).** **v1.2:** cash-flow & funds-flow statements, GST / TDS hub, bank reconciliation, Companies Act + Income-tax depreciation, FIFO / batch / stock ledger, MIS dashboard, schedules, branches & cost centres, maker-checker approval, Smart Query
- Update message appears automatically when a new version is published

**Use:** open the page link, tap the language box at the top, tap "Learn step-by-step".

Developed by Anil Sharma, Former General Manager, Central Bank of India. anilrajhor@gmail.com

## Publishing (GitHub Pages)
1. Upload ALL files (`index.html`, `msme-books-version.json`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository root.
2. Settings -> Pages -> Deploy from branch `main` / root.
3. New release: replace `index.html`, then raise `version` in `msme-books-version.json`.
   Users see a green "Update now" bar.

`sample/Sample_Bank_Pack.json` is a ready example of the file the app creates.

## v1.4.0
New tools added; see the in-app Help > What is new.

## v1.23.0 additions
New tab **Financial Intelligence**: accuracy checks, debtors/creditors ageing as on a date (due-date buckets, bill settlements honoured), drawing power in eight steps (stock-creditor tagging, physical stock, ineligible stock, location), break-even on materials consumed with editable fixed/variable classes, 29 ratios with formula and source figures, owner/banker/investor interpretation, adverse-ratio diagnosis, and benchmarks you enter with their source.
Corrections: ageing now excludes entries after the statement date; drawing power no longer deducts all creditors (only suppliers tagged "for stock purchases"); break-even uses materials consumed, not purchases; cash flow splits drawings from capital and can show tax actually paid.
Existing saved data opens unchanged. New settings are stored in a new `fi` section with safe defaults; untagged suppliers are NOT deducted from stock until you tag them.

## v1.22.0 additions
- **Google Drive auto-backup** (Setup): paste your own Google OAuth Client ID once; add the GitHub Pages address as an authorised JavaScript origin.
- **Barcode scanning**: Stock → Barcodes, and Scan barcode in the multi-item invoice. Camera scanning needs a browser with BarcodeDetector (Android Chrome); otherwise type or use a scanner gun.
- **One-tap import**: Smart Tools → One-tap import. On Android, with the app installed to the Home screen, Share from WhatsApp → MSME Books (uses `share_target` in `manifest.webmanifest` and `sw.js`; keep all files together).

## v1.22.0
- **Complete audit and bank report pack**: Bank Pack / Reports → Open complete pack; one document with cover, contents, all statements, drawing power and GST summary. Print or Save as PDF.

## v1.24.1
GST position (credit and debit notes now flow into the GST summary; reverse charge, blocked ITC, books-versus-portal reconciliation), Financial Intelligence → Projections and Banker Analysis, Backup & Security (encrypted backup, storage warning, Simple / Professional / Banking modes), AI mentor. The AI key is kept for the browser session only. See the in-app Help > What is new.


## 1.25.5
- Loan readiness: tap any ratio to read and hear why it is favourable or unfavourable (English, Hindi, Punjabi).
- Hindi and Punjabi added for most remaining screens. Demo data and names stay in English. Hindi and Punjabi text was written by the developer and should be reviewed.
- Speech uses the phone's own voices; Punjabi voice is missing on some phones.

Developed by Anil Sharma, Former General Manager, Central Bank of India. anilrajhor@gmail.com

## 1.25.5
- Bank statement can be chosen inside the Auto-post card (Smart Tools).
- Projections (1-5 years) has its own menu item and a note on which figures come from past books and which are your estimates.

## 1.25.5
- Loan readiness: explanations speak sentence by sentence and say if the phone has no voice for the language; more tappable tiles.
- Projections up to 10 years.
- Bank Pack page opens with a highlighted explanation box.

## 1.25.5
- Every page opens with a highlighted box saying what the page is for (English, Hindi, Punjabi).
