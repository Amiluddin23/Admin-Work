---
name: resit
description: Extract restaurant receipts (resit) from photos or the Drive Resit folder and add them as rows in the expenses Google Sheet. Use when the user types /resit, sends a receipt photo, or asks to record a purchase.
argument-hint: "[optional: Drive file link/ID, or a note such as 'cash' or 'gas']"
---

# /resit: record receipts into the expenses sheet

## Target (change these for 2027)

| Setting | Value |
|---|---|
| Spreadsheet | Expenses Trial Dis 2026 |
| Spreadsheet ID | `1eHalTyfWun6Rig7MEy4ZKtx0eZVxWg1WV6ruZiw3GEU` |
| Data tab | `Rekod Belian` (header on row 4, data from row 5) |
| Lists tab | `Senarai` (column A = categories, column C = payment methods) |
| Drive receipt folder ID | `1iQttaQjIupMy40KqfMzldCO5-NR_8s8a` (Trial Resit Dis 2026 / Resit) |

For 2027, the sheet is "Expenses 2027" (ID `1NAUIWRTBc9cdPyfCQvVfmEcnXDt5RpEdx8n7j4PbQGk`). Swap the IDs above once the trial is approved.

## Steps

1. **Find the receipts.**
   - Use any receipt images attached to the message first.
   - If an argument is a Drive link or ID, read that file.
   - If there is nothing attached, list the Drive receipt folder and take the images/PDFs there.
   - If there is still nothing, ask the user to send a photo, and stop.

2. **Load the current state.**
   - Read `Senarai!A2:A20` (categories) and `Senarai!C2:C20` (payment methods). Use **only** these exact spellings.
   - Read `Rekod Belian!A5:H1000` to find the first empty row (column A blank) and the receipt numbers already recorded (column H).

3. **Extract each receipt.** Read the image carefully and get:
   - **Tarikh**: the purchase date on the receipt.
   - **Pembekal / kedai**: the shop name, plus the branch or town if printed.
   - **Resit**: the receipt / invoice / bill number. If there is none, use `TIADA-<yyyymmdd>-<shop>`.
   - **Items** with their prices, and the **total paid** (after discount, SST and rounding).
   - **Cara bayar**: card or terminal slip → `Kad debit / kredit`; DuitNow / QR / TnG / e-wallet → `QR / e-wallet`; transfer / IBG / FPX → `Online transfer`; "CASH" / change given / no payment line → `Tunai`. If the user's note says otherwise, follow the note.

4. **Pick a category for each item** from the Senarai list.
   - Food ingredients, drinks stock, fruit, vegetables, meat, spices, coffee and milk for cooking → `Bahan mentah`
   - Ice → `Air batu`; LPG gas cylinder → `Gas`; TNB bill → `Elektrik`; water bill → `Air (bil air)`; rent → `Sewa kedai`
   - Containers, plastic bags, polystyrene, cups, straws → `Pembungkusan`
   - Anything else (tissue, cleaning items, snacks for staff, etc.) → `Lain-lain`
   - If a receipt mixes categories, write **one row per category** with the same receipt number, and put the per-category subtotal in Jumlah. Add rounding/discount/SST to the largest row, and note it in Butiran (e.g. "termasuk pembundaran -0.01").
   - The row amounts for a receipt **must add up exactly to the receipt total**. Check this before writing.

5. **Skip duplicates.** If a receipt number is already in column H, don't add it again. Tell the user it was skipped.

6. **Write the rows.** Never write column B: it holds the month formula.
   - Column A: the date as a Sheets serial number (days since 1899-12-30; e.g. 17 Dec 2026 = 46373). The cell is already formatted `d mmm yyyy`.
   - Columns C–H: Kategori, Butiran (short item list with qty/weight, comma-separated), Pembekal / kedai, Cara bayar, Jumlah (plain number, e.g. `68.3`, no "RM"), Resit.
   - Use two `update_values` calls per block: `Rekod Belian!A<r>:A<n>` and `Rekod Belian!C<r>:H<n>`.

7. **Keep the sheet in date order (susun ikut tarikh).** This applies to both the trial sheet and Expenses 2027.
   - After writing, read `Rekod Belian!A5:H1000` again. If any row's date is earlier than the row above it (e.g. a receipt keyed in late), rearrange.
   - Sort all filled rows by date, oldest first. Keep the existing order for rows with the same date, so the rows of a split receipt stay together and a late receipt goes after the others of its date.
   - Rewrite only columns A and C–H from row 5 down, as in step 6 (date as a serial number, amount as a plain number). **Never use the Sheets sort feature and never touch column B**: rewriting values keeps the Bulan formulas correct.
   - The rewritten block must have exactly the same rows as before, just reordered. Check that the row count and the total of column G are unchanged.
   - Do this check every time `/resit` runs, even when no new receipt was added, so that rows the user typed in by hand also get sorted.

8. **Confirm.**
   - Re-read the written rows and `Ringkasan!A4:N13`.
   - Reply with a short table of what was added (date, category, shop, payment, amount, receipt no.) and the new month total.
   - List anything unclear (blurry total, guessed payment method, guessed category), so the user can correct it.
   - If a receipt photo came from chat and isn't in the Drive receipt folder, remind the user to save it there.

## Rules

- Never delete or overwrite existing rows; only fill empty rows.
- If the total or date can't be read with confidence, ask instead of guessing.
- Keep Butiran in the receipt's own wording (Malay/English as printed), shortened.
