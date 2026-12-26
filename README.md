# eBay & Etsy Year-End Tax CSV Guide: Transaction Reports, Etsy Statements and 1099-K Box 1a

A free, practical guide for eBay and Etsy sellers who need to turn a year of marketplace CSV exports into clean year-end totals: gross sales, refunds, selling fees, shipping/postage labels, collected sales tax and net proceeds. It also explains why the **1099-K Box 1a** amount rarely matches what landed in your bank account.

- **Try the free browser preview (no account required, one CSV at a time):** https://selleryear-free-preview.scramers.chatgpt.site/
- **Free offline fallback:** [Download the standalone HTML](free-preview.html) using GitHub's Raw/download control, then open the saved file in your browser.
- **SellerYear Pro Offline HTML tool ($12 launch price, $19 regular, one-time, instant ZIP download):** eBay + Etsy, multi-file merge, 1099-K Box 1a reconciliation, printable CPA summary and CSV export: https://payhip.com/b/Qwk9e

The `samples/` folder contains **fictional** sample CSVs you can open in a spreadsheet or load into the free tool to follow along.

![SellerYear Pro summarizing two overlapping eBay US Transaction reports](assets/preview-ebay.png)

---

## Contents

1. [How to download your eBay Seller Hub Transaction Report (CSV)](#1-how-to-download-your-ebay-seller-hub-transaction-report-csv)
2. [How to download Etsy Monthly Statement CSVs](#2-how-to-download-etsy-monthly-statement-csvs)
3. [Why 1099-K Box 1a doesn't match your bank payouts](#3-why-1099-k-box-1a-doesnt-match-your-bank-payouts)
4. [eBay Transaction Report CSV quirks](#4-ebay-transaction-report-csv-quirks)
5. [Etsy statement CSV quirks](#5-etsy-statement-csv-quirks)
6. [A simple manual reconciliation checklist](#6-a-simple-manual-reconciliation-checklist)
7. [Sample files in this repo](#7-sample-files-in-this-repo)
8. [Tools](#8-tools)
9. [Disclaimer](#9-disclaimer)

---

## 1. How to download your eBay Seller Hub Transaction Report (CSV)

1. Sign in to eBay and open **Seller Hub**.
2. Go to **Payments → Reports**.
3. Choose **Transaction report** (not the payout report or the orders report).
4. Set the date range. For a tax year use **Jan 1 to Dec 31**. eBay limits how long a single report can cover, so you may need to download two or more files that together cover the year.
5. Create the report and download it as **CSV**.
6. If you downloaded overlapping date ranges, keep all files. Duplicates need to be removed once, not once per file (see [section 4](#4-ebay-transaction-report-csv-quirks)).

**US vs UK formats.** The US report is in USD and has **39 columns**. The UK report is in GBP and has **38 columns**. The two are similar but not identical: for example, the US report uses *Shipping and handling* and *Ship to ...* columns, while the UK report uses *Postage and packaging* and *Post to ...* columns. Dates are also written differently (`Jun 23, 2026` in the US sample, `3 Jun 2026` in the UK sample).

## 2. How to download Etsy Monthly Statement CSVs

1. Sign in to Etsy and open **Shop Manager**.
2. Go to **Finances → Monthly statements** (View all monthly statements).
3. Pick the year and month, then choose **Generate CSV**.
4. When the file is ready, download it. Etsy names files like `etsy_statement_2026_1.csv`.
5. Repeat for each month of the tax year (up to 12 files).

The English Etsy Payments monthly statement uses these columns:

`Date, Type, Title, Info, Currency, Amount, Fees & Taxes, Net` (plus a `Tax Details` column in recent files).

US statements use **MM/DD/YYYY** dates. Some statements use **DD/MM/YYYY**, so check which format yours uses before sorting by date, especially for days 1 to 12 where the two formats look alike.

## 3. Why 1099-K Box 1a doesn't match your bank payouts

Form 1099-K, **Box 1a**, reports the **gross** amount of payment transactions processed for you. Your bank deposits are **net**. The difference is expected, and it is usually explained by some combination of:

| Component | Effect on the gap |
|---|---|
| **Marketplace fees** (final value fees, payment processing, promoted listings, store subscription, insertion/listing fees, regulatory fees) | Deducted before payout, so deposits are smaller than gross. |
| **Refunds, returns, claims and disputes** | Reduce what you keep, but Box 1a is generally **not** reduced by refunds. |
| **Shipping / postage labels** bought through the marketplace | Deducted from your balance, so they lower deposits but not Box 1a. |
| **Collected sales tax** | Marketplace-collected sales tax may be included in the gross Box 1a figure even though it is not your income. |
| **Payout timing** | An order placed near Dec 31 may be paid out in January, and a payout at the start of January may belong to December sales. |
| **Holds, reserves, charges and adjustments** | Can move money between periods or charge your bank account directly (for example a refund cost charged to your bank). |
| **Currency conversion** | For cross-border sales, conversion can shift amounts slightly. |

So a sensible reconciliation is not "Box 1a should equal deposits". It is:

```
Gross sales (orders)
  − Refunds, claims & disputes
  − Selling fees
  − Shipping / postage labels (net of voids)
  ± Charges, holds and adjustments
  = Net proceeds (excluding payouts to your bank)
```

Then compare **Box 1a** with **gross sales**, and with **gross sales + marketplace-collected tax**, to see which components explain the gap.

![1099-K Box 1a reconciliation and reconciliation bridge](assets/preview-1099k.png)

In the fictional sample above, Box 1a is 1,991.48, gross sales are 1,866.22 and gross sales plus eBay-collected tax are 1,991.48, so the entire 125.26 gap is explained by collected tax. Net proceeds after refunds, fees and labels are 1,238.75, which is much lower than Box 1a, and that is normal.

## 4. eBay Transaction Report CSV quirks

These are the things that most often break a spreadsheet formula or a pivot table.

- **Metadata above the column header.** The file starts with a block of notes, not the column names. In the sample files here, the real header row (`Transaction creation date,Type,Order number,...`) is on **line 12** for the US report and on **line 11** for the UK report. The first line is a row of `--` values, often with a UTF-8 BOM. Delete or skip everything above the header before importing, or use a tool that finds the header row automatically.
- **`--` means blank.** Empty cells are written as `--`, not left empty. `--` in a numeric column will turn a number column into text.
- **Multi-item orders.** An order with several items can span several rows. The order-level totals sit on the order row, and item rows carry item details. Adding up every row can double count. Count each order once.
- **Mixed row types.** One report mixes `Order`, `Refund`, `Claim`, `Shipping label` / `Postage label`, `Other fee`, `Charge`, `Hold`, `Adjustment` and `Payout` rows. **Payout** rows are transfers to your bank, not income, so they should not be added to sales.
- **Negative amounts.** Fees, refunds and labels are negative numbers. Keep the sign rather than taking absolute values blindly.
- **Overlapping date-range duplicates.** If two exports overlap (for example Jan–Jun and Apr–Dec), the rows in the overlap appear in both files. Remove a duplicate only when the **whole row** is identical across files. Identical rows **inside one file** can be genuine repeats, such as two identical listing fees on the same day, and should be kept.
- **Columns differ between US and UK.** Don't reuse a US column mapping on a UK file without checking the header.

## 5. Etsy statement CSV quirks

![SellerYear Pro summarizing an Etsy monthly statement](assets/preview-etsy.png)

- Each row has a **Type** such as sale, refund, fee, marketing (for example Etsy Ads), shipping label or deposit.
- **Amount**, **Fees & Taxes** and **Net** are separate columns. A sale row can carry its processing fee in the same row.
- **Deposit** rows are transfers to your bank. Show them for reference, but don't count them as income.
- Fees are spread across many small rows (listing fees, renewal fees, transaction fees, payment processing, ads), so totals are easy to undercount by hand.
- Monthly files can overlap if you generated a statement twice or exported a custom range; apply the same whole-row duplicate rule as for eBay.

## 6. A simple manual reconciliation checklist

1. Download every Transaction report / monthly statement that covers the tax year.
2. Remove the metadata lines above the eBay header row.
3. Combine the files and remove whole-row duplicates that come from overlapping exports.
4. Separate rows by type: orders/sales, refunds, fees, shipping labels, payouts/deposits, other.
5. For eBay multi-item orders, count each order once.
6. Total gross sales, refunds, fees and labels, and compute net proceeds.
7. Keep payouts/deposits separate and compare them with your bank statement.
8. If you received a 1099-K, write down Box 1a and compare it with gross sales and gross sales plus marketplace-collected tax.
9. Build a monthly breakdown, then save the summary and the categorized rows for your records or your accountant.

## 7. Sample files in this repo

All sample data is **fictional**. Names such as "Alex Sample", "Taylor Dummy" and "Robin Example" are placeholders.

| File | What it is |
|---|---|
| [`samples/ebay-us-2026-jan-jun-sample.csv`](samples/ebay-us-2026-jan-jun-sample.csv) | eBay US, 39 columns, Jan–Jun 2026 |
| [`samples/ebay-us-2026-apr-dec-overlap-sample.csv`](samples/ebay-us-2026-apr-dec-overlap-sample.csv) | eBay US, Apr–Dec 2026, overlaps Apr–Jun with the file above |
| [`samples/ebay-uk-2026-sample.csv`](samples/ebay-uk-2026-sample.csv) | eBay UK, 38 columns, GBP |
| [`samples/etsy-us-2026-sample.csv`](samples/etsy-us-2026-sample.csv) | Etsy US monthly statements, full year 2026 |
| [`samples/etsy-us-2026-overlap-jan-jul.csv`](samples/etsy-us-2026-overlap-jan-jul.csv) | Etsy US, Jan–Jul 2026 |
| [`samples/etsy-us-2026-overlap-jul-dec.csv`](samples/etsy-us-2026-overlap-jul-dec.csv) | Etsy US, Jul–Dec 2026, overlaps July with the file above |

Worked multi-file reconciliation example (not a feature of the free single-file preview): the two overlapping eBay US sample files give **81 raw rows, 17 duplicates removed, 64 unique rows, gross sales $1,866.22**.

## 8. Tools

### Free CSV preview
**https://selleryear-free-preview.scramers.chatgpt.site/**
No account is required to use the three fictional built-in examples. The limited preview reads one sanitized English-format CSV locally in your browser at a time (one currency; up to 5 MB). It does not upload the CSV or reproduce the Pro multi-file, reconciliation, or export features. Review unclassified rows against the original statement.

If the online preview is unavailable, [download free-preview.html](free-preview.html) from GitHub and open the saved HTML file locally. The offline fallback contains the same demo and requires no login or hosting.

### SellerYear Pro Offline
**https://payhip.com/b/Qwk9e**
$12 launch price ($19 regular), one-time purchase, instant ZIP download. A single HTML file that you open locally, with no account and no internet connection needed:
- eBay (US 39-column and UK 38-column) and Etsy monthly statements
- Multi-file merge with automatic de-duplication of overlapping exports
- 1099-K Box 1a reconciliation
- Reconciliation bridge from gross sales to net proceeds
- Monthly breakdown
- Printable CPA-ready PDF summary and CSV exports (annual + monthly summary, full categorized ledger)

Support: zgj7334-pnz6h7@mail.grokbot.com, or open an issue in this repository. Please don't send files that contain buyer names or addresses.

## 9. Disclaimer

This guide and these tools organize your exported data for bookkeeping and tax preparation. They are **not tax, legal or accounting advice**. Tax rules differ by country and situation; check the results against your own records and ask a qualified tax professional if unsure. eBay and Etsy are trademarks of their respective owners. SellerYear is not affiliated with or endorsed by eBay or Etsy.

**Keywords:** eBay transaction report CSV, eBay seller tax summary, eBay UK transaction report, Etsy monthly statement CSV, 1099-K Box 1a reconciliation, marketplace seller bookkeeping, year-end CSV totals.
