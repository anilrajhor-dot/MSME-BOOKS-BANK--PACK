# MSME Books v1.24.3 - audit list, item by item

Your list described an older build (v1.18.0, cut off inside apPost). The current file is not cut off and loads with no script errors, so I checked each item against it.

| Item | Result |
|---|---|
| Truncated apPost / unclosed document | Not present in this build. |
| ALL_TABS lost tabs in Simple mode | Already fixed in v1.24.0. |
| Health score advice text | Fixed: it now points to Send reminders. |
| Today's receipts | Fixed: adds the voucher lines. |
| Cash flow with asset sales | Already fixed in v1.24.1 (proceeds under investing, gain or loss taken out of operations). |
| Income-tax depreciation vs disposal | Checked, no change. For a sold asset of 1000 at 15% with sale 400: depreciation 90 plus loss on sale 510 = 600 = 1000 - 400. Nothing is counted twice. |
| Multi-item purchases and unit conversion | Fixed: each row has a unit box when the item has a conversion; stock moves use base units (2 Box x 12 = 24 at rate 100; invoice value unchanged). |
| Supplier ageing with debit notes | Already handled by the live ageing (bill-wise settlements reduce the bill they were made against; the rest shows as Unreconciled). Tested: 500 allocated to P2 gives P1 1000, P2 1500. |
| One parser for Quick entry and voice | Done. "sold 20 bags to <customer> for 12000" gives amount 12000, qty 20; Hindi "2 lakh" gives 200000. |
| Bills photo to Bill photos tab | Done: Make voucher then Post attaches the photo to the new voucher. |
| Storage full | Done: a red warning appears if the browser refuses the save. |

Not done: merging the stacked version patches into one file (a rewrite with high risk), and the photo goes to the next single voucher you post after Make voucher, even if you changed the form.
Tested by running: parser cases, receipts total, unit conversion, quota error, photo attach, ageing; 186-figure engine comparison 0 mismatches; projections, GST, security and CMA checks pass. Not tested: real phones, real camera photos.
