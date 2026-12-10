# MSME Books & Bank Pack

**v1.22.0** – see in-app Help > What is new.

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

## v1.22.0 additions
- **Google Drive auto-backup** (Setup): paste your own Google OAuth Client ID once; add the GitHub Pages address as an authorised JavaScript origin.
- **Barcode scanning**: Stock → Barcodes, and Scan barcode in the multi-item invoice. Camera scanning needs a browser with BarcodeDetector (Android Chrome); otherwise type or use a scanner gun.
- **One-tap import**: Smart Tools → One-tap import. On Android, with the app installed to the Home screen, Share from WhatsApp → MSME Books (uses `share_target` in `manifest.webmanifest` and `sw.js`; keep all files together).

## v1.22.0
- **Complete audit and bank report pack**: Bank Pack / Reports → Open complete pack; one document with cover, contents, all statements, drawing power and GST summary. Print or Save as PDF.
