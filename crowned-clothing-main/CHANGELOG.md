# Changelog

## 1.2.0
**Bills**
- GST is still entered as one rate (e.g. 5%), but it now **prints and displays as CGST + SGST** — 5% shows as
  CGST 2.5% + SGST 2.5%, 18% as 9% + 9%. Applies to the 58 mm and 80 mm receipts, the A4 invoice, the
  on-screen bill and saved bills. The two halves always add up exactly to the GST amount (odd paise are handled).
- New Bill shows a hint under the GST rate: "Prints as CGST 2.5% + SGST 2.5%".
- Bills CSV export gains CGST and SGST columns; the P&L report shows CGST and SGST collected under "GST collected".
- Bills saved before this version print the new way automatically (nothing to migrate).

**Versions**
- All dependencies moved to the latest releases (React 18 → 19, Vite 5 → 8, Express 4 → 5, lucide-react 0.383 → 1.93,
  bcryptjs 2 → 3, concurrently 8 → 10, plus patch/minor updates). Tailwind stays on 3.4.19 (see VERSIONS.md).
- Exact versions are pinned and `engines` requires Node 20.19+. Install with `npm ci`.
- Added VERSIONS.md (what to install on servers) and this changelog.

## 1.1.0
- Barcode price tags: print tags (shop name, item, size/colour, price, scannable Code 128 barcode) from any inventory row.
- Items saved without a barcode get a unique 12-digit one automatically, including items created from Purchases.

## 1.0.x
- Billing with A4 / 58 mm / 80 mm printing, bargain pricing, barcode scanning, customers, inventory, purchases with GST,
  supplier payments, expenses, P&L, roles (Admin / Biller / Inventory), audit log, backup/import, SQLite database.
