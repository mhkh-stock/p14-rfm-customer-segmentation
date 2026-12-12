# P14 — RFM Customer Segmentation: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer shops and online sellers: take one orders file, score every customer on how recently they bought, how often they buy, and how much they spend, then say plainly who to keep, who to win back, and who to stop chasing.

This document explains the whole project in order. It covers the problem, the data, the build, the database, the scoring logic, the outputs, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The shop in this sample, "SastaBazaar, Lahore", is fictional. All 1,598 orders and all 500 customers are SAMPLE data. I generated them with a script in this repo. No real customer, email, or payment is involved. The segmentation method is the real product here. The numbers only prove that the method works.

## 1. Overview

This project turns one orders file into a customer segmentation a shop owner can act on.

The input is one CSV file of orders. Each row is one order, with the customer, the date, the product, and the amount. The project then produces:

- A score for every customer: Recency, Frequency, and Monetary, each on a 1–5 quintile scale, plus one combined RFM score.
- One of 7 segments for every customer: Champions, Loyal Customers, Potential Loyalists, New Customers, At Risk, Hibernating, or Lost.
- An Excel workbook with 4 sheets. The Dashboard and Segments sheets are live formulas over the 500 customer rows, so the owner can see how every KPI is calculated.
- A short findings report with 3 key findings, the segment table, and one action per segment, with the money at stake on every line.
- A machine-readable JSON summary of the same numbers.
- The same segmentation logic written in SQL, so it can be re-run on next quarter's orders without me.

The sample covers January to December 2025 for the fictional general store. It holds 1,598 orders from 500 customers, worth PKR 11,633,750 in total. Recency is measured to a snapshot date of 31 December 2025.

Two design choices run through the whole project.

The first is that every number is recomputed from the data, never typed. The report, the JSON summary, and the workbook formulas all come from the same computed customer table. If the orders file changes, the outputs change with it.

The second is that the scoring is done twice, independently. Python computes the scores one way. SQL recomputes them from the orders table using `NTILE(5)`. The checks script compares the two customer by customer. On this sample they agree on all 500 customers. That agreement is the strongest proof in the project that the scoring logic is what I say it is.

The tools are plain on purpose:

- Python 3.12. The RFM scoring itself uses only the standard library. The one pinned dependency is `openpyxl==3.1.2` for the Excel workbook.
- SQLite for the database, with a star-lite schema described in section 6.
- Excel or Google Sheets as the client's tool. The workbook carries live formulas, not pasted values, apart from two medians explained in section 8.

There is no server, no paid service, and no customer data leaving the machine in this project.

## 2. Business problem

A shop that treats all customers the same spends its marketing money in the wrong places.

It sends discounts to its best customers, who would buy anyway. It stays silent while good customers quietly stop coming. It spends the same effort on someone who bought once a year ago as on someone who buys every month. The owner usually cannot see any of this, because the orders file is just a long list of rows.

The business question behind this project is:

> "Which customers matter most — who buys, who left, and who is worth saving?"

That gave me five requirements for the build:

1. **Every customer scored the same way.** One definition of Recency, Frequency, and Monetary, applied to all 500 customers, with no hand-picked exceptions.
2. **Segments an owner understands.** Seven named groups with a plain meaning each, not a score table the owner has to decode alone.
3. **Money on every line.** Each segment carries its customer count, its revenue, and its share of revenue, so the owner can see where the money actually sits.
4. **One action per segment.** A segmentation with no next step is a chart, not a delivery. Each segment gets a recommended action, in the report and in the workbook.
5. **A way to re-run it.** The SQL stays with the client, so next quarter's orders can be segmented the same way and compared.

## 3. What it delivers

The main deliverable is `outputs/rfm_segmentation_SAMPLE.xlsx`. It is in this repo. It has 4 sheets:

- **Dashboard.** 12 KPI formulas: total orders, customers, total revenue, average order value, one-time buyers, repeat buyers, Champions and their revenue, the At Risk, Hibernating, and Lost revenue, and the money at stake. Below them sit two median values and a segments-at-a-glance table that reads live from the Segments sheet.
- **Customers.** All 500 customers, one row each, with first and last order, recency in days, frequency, monetary spend, average order value, the R, F, and M scores, the combined RFM score, and the segment. The sheet has filters and a frozen header row.
- **Segments.** One row per segment: customers, share of customers, orders, revenue, share of revenue, average spend, average recency, average frequency, and the recommended action. Every number cell is a live formula over the Customers sheet. A TOTAL row closes the table.
- **RFM Scores.** How the scoring works, in the client's language: how many customers hold each R, F, and M score, and the segment map that turned scores into segments.

The second deliverable is `outputs/segment_report.md`, the findings report. It carries the headline numbers, 3 key findings with a "so what" on each, the full segment table, one action per segment, and the limits. Every number in it is interpolated from the computed summary by `src/analyze.py`. None is typed into the report by hand.

The third output is `outputs/segment_summary.json`, the same numbers in machine-readable form: headline KPIs, one record per segment, and the score counts.

The headline result on the sample is this. 46 Champions, 9.2% of customers, bring PKR 3,930,420, which is 33.8% of all revenue. Champions and Loyal Customers together are 180 customers and 66.0% of revenue. At the other end, 200 customers sit in At Risk, Hibernating, or Lost, and the revenue they brought in 2025 is PKR 3,120,990. That is the money at stake figure, and section 11 explains exactly what it does and does not mean.

**Checks.** `src/checks.py` runs up to 86 checks over the data, the database, the workbook, and the report. All 86 pass on the sample when the LibreOffice recalculation step has run first. Without that step, 56 checks run and pass. Section 9 explains the difference honestly.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not send any campaign. It does not contact any customer. It does not predict who will buy next. Section 12 covers these limits in full.

## 4. Data

The data file is `data/raw/orders_SAMPLE.csv`. It is in this repo. It holds 1,598 SAMPLE orders from 500 customers, dated 1 January to 31 December 2025, worth PKR 11,633,750 in total.

I generated the file with `src/generate_data.py`. The script uses seed 20261110. Re-running it reproduces the identical CSV. I confirmed that in a clean copy of the project before writing this document: the regenerated orders file, scores file, JSON summary, and report all matched the repo copies byte for byte.

The generator builds customers in 6 archetypes, so the RFM spread has a realistic shape for the segmentation to find:

| Archetype | Customers | Orders each | Last order |
|---|---:|---:|---|
| Champion | 20 | 10–18 | Within 20 days of 31 Dec 2025 |
| Loyal | 70 | 6–9 | 30–180 days before snapshot |
| Regular | 140 | 2–4 | Within 180 days of snapshot |
| One-time | 140 | 1 | Anywhere in 2025 |
| Lapsed | 70 | 2–3 | 150–364 days before snapshot |
| New | 60 | 1 | Within 15 days of snapshot |

The archetype slots are shuffled before customer IDs are assigned. That matters. Ties in the scoring are split by customer ID, as section 7 explains. If ID order matched archetype order, the tie split would push whole archetypes into one score. Shuffling keeps the split neutral.

I state the generator's shape openly for a reason. The sample is designed with a small frequent core, many one-time buyers, and a lapsed group. The segmentation then finds that shape. On a real client's file, the shape will be whatever their data says, and the same code will report it. The method is the product. The pattern in the sample is illustrative, not evidence about any real shop.

The orders file has 13 columns:

| Column | Meaning |
|---|---|
| `order_id` | Order key, `SB-10001` to `SB-11598`. Unique. |
| `order_date` | Order date, `YYYY-MM-DD`, inside 2025. |
| `customer_id` | Customer key, `SB-C0001` to `SB-C0500`. |
| `customer_name` | Customer's name. |
| `customer_email` | Placeholder `@example.com` address. Never a real email. |
| `product_code` | Product key. 41 distinct codes appear. |
| `product_name` | Product name as written on the order. |
| `category` | One of 6 categories: Grocery, Electronics, Home & Kitchen, Clothing, Stationery, Personal Care. |
| `quantity` | Units in the order, 1 to 10 in the sample. |
| `unit_price` | Price per unit in PKR. |
| `total_amount` | Order total in PKR. Equals quantity × unit price on every row. |
| `payment_method` | One of: Cash on Delivery, Bank Transfer, JazzCash, Easypaisa, Card. |
| `city` | Delivery city: Lahore, Karachi, Islamabad, Rawalpindi, Faisalabad, or Multan. |

A few facts about the sample, recomputed from the file:

- One row is one order, and each order names one product. There are no multi-line orders in this file.
- The 41 products sit in 6 categories. Personal Care has the most orders at 395. Clothing has the fewest at 199.
- Bank Transfer is the most common payment method, 330 of 1,598 orders. The other four methods sit between 301 and 326 orders each.
- Order totals run from PKR 120 to PKR 100,000. The average order is PKR 7,280.
- January 2025 holds 301 orders, far more than any other month, which run from 83 to 156. That spike is a generator artefact, not a sales pattern. When an earlier order would fall before 1 January, the generator pulls it into January. I note it here so nobody reads a January boom into the sample.
- The file order is shuffled on purpose. It is not chronological, so no step in the pipeline may quietly depend on row order for dates. One place does depend on row order for identity fields, and section 12 names it.

The computed customer table is `data/processed/rfm_scores.csv`, also in this repo. It holds 500 rows, one per customer, with 15 columns: customer ID, name, email, city, first and last order dates, recency days, frequency, monetary, average order value, the three scores, the combined RFM score, and the segment. `data/README.md` is the data dictionary for both files and lists the known quirks.

For a real client, I replace the orders CSV with their file in the same 13 columns. The snapshot date, shop name, and a few labels are written into the scripts for the sample, so those change too. Sections 10 and 12 explain this plainly.

## 5. Architecture / pipeline

The pipeline has 7 small scripts. Each one does one job.

```text
src/generate_data.py ──▶ data/raw/orders_SAMPLE.csv
        (seed 20261110)            │
                                   ▼
src/rfm.py ──▶ data/processed/rfm_scores.csv
           └─▶ outputs/segment_summary.json
                                   │
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
src/build_sqlite.py      src/analyze.py      src/build_workbook.py
              │                    │                    │
              ▼                    ▼                    ▼
data/processed/rfm.db    outputs/             outputs/
(local only,             segment_report.md    rfm_segmentation_
 not in repo)                                 SAMPLE.xlsx
                                                        │
                                                        ▼
                                              src/recalc.py (LibreOffice)
                                                        │
                                                        ▼
                                              outputs/.recalc/ copy
                                              (local only, not in repo)

src/checks.py verifies all of it: data, scores, SQL recompute,
database, workbook formulas, report numbers, recalculated values.
```

**Step 1: generate.** `src/generate_data.py` writes the SAMPLE orders file and prints the order count, customer count, total, archetype counts, and date range. It is only needed to reproduce the sample. A real client's file takes its place.

**Step 2: score.** `src/rfm.py` reads the orders, groups them by customer, computes recency, frequency, and monetary for each of the 500 customers, assigns quintile scores, applies the segment map, and writes the scores CSV and the JSON summary. It prints the segment table and the money at stake as a quick sanity check.

**Step 3: load.** `src/build_sqlite.py` deletes any old database, creates the schema from `sql/schema.sql`, and loads the customers, orders, and product master into SQLite. It prints the row counts and total from the database itself.

**Step 4: report.** `src/analyze.py` reads the JSON summary and writes the findings report. Every number in the report text comes from the summary values. The action wording per segment is fixed text in the script, which section 12 states plainly.

**Step 5: workbook.** `src/build_workbook.py` reads the scores CSV and the JSON summary and builds the 4-sheet workbook with openpyxl. Customer rows are values. Dashboard, Segments, and RFM Scores numbers are live formulas over those rows, apart from the two medians.

**Step 6: recalculate.** `src/recalc.py` opens the workbook in LibreOffice, headless, which calculates every formula, and saves the result under `outputs/.recalc/`. This exists because openpyxl writes formulas without cached values. A raw file reader shows blanks where the KPIs are. The recalculated copy lets the checks read the calculated values and compare them with the Python numbers. If LibreOffice is not installed, the script says so plainly and exits with a failure code. It never pretends the step ran.

**Step 7: check.** `src/checks.py` verifies the whole chain and exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the build. The customer table is computed once, in `src/rfm.py`, and everything downstream reads from it or from the summary built beside it. The workbook formulas then recompute the KPIs from the customer rows a second time, inside Excel. The SQL recomputes the scores from the raw orders a third time. Three routes to the same numbers, all compared by the checks.

## 6. Database design

The database is SQLite. The schema is in `sql/schema.sql`. It is a star-lite model: one customer dimension, one order fact, one product dimension.

| Table | Rows in sample | Grain | Key |
|---|---:|---|---|
| `dim_customer` | 500 | One row per customer, with R/F/M, scores, and segment | `customer_id` primary key |
| `fact_orders` | 1,598 | One row per order | `order_id` primary key |
| `dim_product` | 41 | One row per product in the master | `product_code` primary key |

**`dim_customer`** holds the identity fields (name, email, city), first and last order dates, recency days, frequency, monetary, average order value, the three scores, the combined RFM score, and the segment. Each score column carries a check constraint keeping it between 1 and 5. Dates are stored as ISO text, `YYYY-MM-DD`, which sorts and compares correctly as text.

**`fact_orders`** holds the order date, customer, product, quantity, unit price, total amount, payment method, and city. The customer column references `dim_customer`. Quantity and unit price must be positive, and a check constraint enforces total amount = quantity × unit price inside the database itself, not just in the checks script.

**`dim_product`** holds the product code, name, category, and unit price. The 41 products are the same master the generator uses.

Three indexes support the obvious questions: orders by customer, orders by date, and customers by segment.

Two honest notes on the schema. First, `fact_orders.product_code` has no foreign key to `dim_product`. The column is plain text. In the sample every order's product code exists in the master, which I verified, but the schema does not enforce it. Second, the segment column is plain text with no check constraint listing the 7 valid segments. The checks script verifies segment values instead.

The database file itself, `data/processed/rfm.db`, is not in this repo. I checked the repo contents directly. The `.gitignore` excludes database files, and the database is rebuildable from the committed CSVs with one command, `python3 src/build_sqlite.py`. The same applies to the LibreOffice recalculation copy under `outputs/.recalc/`. Both are local verification artefacts. Everything needed to rebuild them is committed.

The database earns its place for one reason above the rest: it lets the SQL in `sql/rfm_segments.sql` recompute the whole segmentation from `fact_orders` alone, independently of the Python. That recompute is described next.

## 7. Transformation & analysis logic

This section lists every calculation, so the logic can be checked against the data.

### Recency, Frequency, Monetary

For each customer, from their orders in 2025:

- **Recency** is days from the customer's last order to the snapshot date, 31 December 2025. A customer who bought on the last day scores 0. In the sample recency runs from 0 to 362 days. The median customer last bought 117.5 days before the snapshot. The summary stores this median truncated to 117, which section 12 notes.
- **Frequency** is the number of orders in 2025. It runs from 1 to 18. The median is 2. Exactly 200 customers ordered once, and 300 ordered two or more times.
- **Monetary** is total spend in 2025 in PKR. It runs from PKR 320 to PKR 230,130. The median customer spent PKR 11,455. The mean is PKR 23,268, about double the median, which is the usual shape: a small core of heavy spenders pulls the average up.
- **Average order value** per customer is monetary divided by frequency, rounded to the nearest rupee.

One quirk in the frequency distribution deserves a line. No customer placed exactly 5 orders. The counts run 200 customers at 1 order, 73 at 2, 85 at 3, 52 at 4, then jump to 6 and above. That gap comes from the generator archetypes: regulars stop at 4 orders and the loyal group starts at 6. A real file would not have this hole.

### Quintile scores

Each metric is scored 1 to 5 by rank. Customers are sorted by the metric, split into five equal groups, and scored by group. With 500 customers, each score holds exactly 100 customers, for R, F, and M alike. The checks assert this.

Recency is scored in reverse. The most recent customers score 5, the longest-silent score 1. Frequency and monetary score in the natural direction: more orders and more spend score higher.

The combined RFM score is R×100 + F×10 + M. A customer at the top on all three scores 555. There are 20 such customers in the sample. A customer at the bottom on all three scores 111. There are 11.

The score bands in this sample show what the quintiles mean in real units:

| Score | R: recency days | F: orders | M: spend (PKR) |
|---:|---|---|---|
| 5 | 0–17 | 4–18 | 33,830–230,130 |
| 4 | 19–82 | 3–4 | 15,520–33,690 |
| 3 | 83–142 | 2–3 | 7,580–15,440 |
| 2 | 142–227 | 1 | 2,880–7,560 |
| 1 | 227–362 | 1 | 320–2,880 |

Two things in that table need plain words.

First, F scores 1 and 2 are both made only of one-time buyers. That is because 200 of 500 customers bought once, so the bottom two quintiles are entirely one-order customers. An F score of 2 does not mean the customer bought twice. It means they sit in the second quintile of this file. The same warning applies everywhere: these scores are relative to this file, not absolute thresholds.

Second, ties are split by customer ID. Two customers with the same frequency, or the same recency, can land in different scores. The band edges show this: recency 142 days appears in both R 3 and R 2, and spend of PKR 2,880 appears in both M 2 and M 1. The split is deterministic, so re-runs give identical scores, and the generator shuffles archetypes before assigning IDs so the split does not favour any group. But it is still a split of equals, and section 12 keeps it visible.

### The segment map

The segment comes from the R and F scores only. The M score is computed, stored, and shown, but it does not decide the segment. That is a deliberate choice: recency and frequency say what to do next, and monetary then says how much each segment is worth.

The map covers all 25 R×F combinations with no gaps and no overlaps:

| Segment | Rule (R score, F score) | Customers in sample |
|---|---|---:|
| Champions | R ≥ 4 and F = 5 | 46 |
| Loyal Customers | R ≥ 3 and F ≥ 3, not Champions | 134 |
| Potential Loyalists | R ≥ 4 and F = 2, or R = 4 and F = 1, or R = 3 and F = 1–2 | 89 |
| New Customers | R = 5 and F = 1 | 31 |
| At Risk | R = 1–2 and F ≥ 3 | 120 |
| Hibernating | R = 1–2 and F = 2 | 44 |
| Lost | R = 1–2 and F = 1 | 36 |

Champions are kept selective on purpose. Only the top frequency quintile can be a Champion, and only with recent buying as well. That is why the sample has 46 Champions even though the generator's champion archetype held only 20 customers: frequent loyal customers who bought recently also earn the label. The segment describes behaviour in the file, not the archetype the customer was generated from.

The sample also shows the F-score warning in action. Every Potential Loyalist, New Customer, Hibernating, and Lost customer in this sample placed exactly 1 order. Hibernating customers hold F score 2, but they did not buy twice. They bought once, long ago: their recency runs from 150 to 362 days. The workbook's segment map sheet describes Hibernating as "bought twice, long ago", which is not true of this sample. I name that wording fault in section 12 rather than hide it.

### The SQL recompute

`sql/rfm_segments.sql` is one query in three stages. First it aggregates `fact_orders` per customer: recency from the maximum order date to 31 December 2025 using `julianday`, frequency as the order count, monetary as the sum. Then it scores with `NTILE(5)`: recency ascending then reversed with `6 - NTILE(...)`, frequency and monetary ascending, ties ordered by customer ID to match the Python. Finally a `CASE` expression applies the same segment map.

The checks run this query against the database and compare all 9 returned values per customer — recency, frequency, monetary, three scores, RFM score, and segment — against the Python output. On the sample, all 500 customers match exactly.

### Summary numbers

`src/rfm.py` also builds the summary: total orders, customers, total revenue, average order value (total revenue divided by orders, PKR 7,280), median monetary, median recency, median frequency, one-time and repeat buyer counts, and per segment the customers, share of customers, orders, revenue, share of revenue, average spend, average recency, and average frequency. Shares are rounded to one decimal. In this sample the rounded shares sum to exactly 100.0% for both customers and revenue.

Money at stake is defined as At Risk revenue + Hibernating revenue + Lost revenue: PKR 2,592,980 + PKR 304,830 + PKR 223,180 = PKR 3,120,990, across 200 customers. It is the 2025 revenue those customers brought, now at risk because they have gone quiet. It is not a forecast of future loss, and the report does not present it as one.

## 8. Outputs

The project produces four outputs. Three are in this repo. One is local only.

**`outputs/rfm_segmentation_SAMPLE.xlsx`** — the deliverable, in the repo, 51,532 bytes. Four sheets: Dashboard, Customers, Segments, RFM Scores. I inspected the file directly. The Customers sheet holds 500 data rows under a header, with filters and frozen panes. The Dashboard holds 28 formulas, the Segments sheet 61, and the RFM Scores sheet 18. The two Dashboard medians, median spend PKR 11,455 and median recency 117 days, are stored as values computed in Python, because Excel has no median-with-criteria function. The sheet says so next to each median. Everything else on the Dashboard and Segments sheets calculates live from the customer rows.

One behaviour of the workbook must be stated plainly. openpyxl writes formulas without cached values. Opened in Excel or Google Sheets, the formulas calculate and the KPIs appear. Read by a tool that does not calculate formulas, the KPI cells show blank. That is a property of how the file is built, not missing data, and the README says the same.

**`outputs/segment_report.md`** — the findings report, in the repo. Headline numbers, 3 key findings, the segment table with a TOTAL row, one action per segment, how to reuse it on a real file, and the limits. Section 11 walks through its findings.

**`outputs/segment_summary.json`** — the machine-readable summary, in the repo. Headline KPIs, the Champions record repeated at top level for convenience, money at stake and its customer count, one record per segment, and the R, F, and M score counts.

**`data/processed/rfm_scores.csv`** — the 500-row customer table, in the repo. It is both an output of the scoring and the input to the workbook and database. A client who only wants the customer list with segments can use this file directly.

Two further files exist locally but are not in the repo, by design. `data/processed/rfm.db` is the SQLite database, excluded by `.gitignore` and rebuildable in one command. `outputs/.recalc/rfm_segmentation_SAMPLE.xlsx` is the LibreOffice-recalculated workbook copy used by the checks, also excluded by `.gitignore`. I confirmed both absences against the repo contents before writing this section.

## 9. Data-quality checks

`src/checks.py` holds the checks as code. I ran it two ways before writing this document.

On the project as it sits, with the database and workbook present but no recalculation copy, it reports 56 passed, 0 failed, and prints a plain note that the recalculation checks were skipped. In a clean copy of the project, after running the full pipeline including the LibreOffice recalculation, it reports 86 passed, 0 failed. The clean-copy run also proved the pipeline end to end: regenerate, score, load, report, workbook, recalculate, check.

The 56 always-on checks fall into groups:

**File shape (6 checks).** 1,598 raw rows; the 13 columns exact and in order; no null order or customer IDs; all dates inside 2025; order IDs unique; 500 customers in the scores file.

**Money reconciliation (4 checks).** Total amount equals quantity × unit price on every one of the 1,598 rows; raw revenue equals the summary total; scores revenue equals raw revenue; order count equals the summary order count. The money ties to the rupee across all three files.

**RFM values (9 checks).** All scores inside 1–5; recency inside 0–364; frequency at least 1; monetary above 0; RFM score equals R×100 + F×10 + M on every row; no null score or segment fields; and each of R, F, and M holding exactly 100 customers per score.

**Segments (21 checks).** The segment map is re-derived from each customer's R and F scores, independently in the checks script, and must match the stored segment for all 500 customers. Segment counts sum to 500. All 7 segments are non-empty. Segment revenue sums to the total. Segment orders sum to 1,598. Each segment's count and revenue in the JSON summary match a fresh count from the scores file, 14 checks. One-time buyers match the summary. Money at stake equals At Risk + Hibernating + Lost revenue.

**SQL against Python (1 check).** The SQL recompute matches the Python scores on all 500 customers, value by value, as section 7 describes.

**SQLite integrity (5 checks).** 500 customers, 1,598 orders, database revenue equals the total, no orphan orders pointing at a missing customer, and segment counts in the database match the scores file.

**Workbook structure and formulas (5 checks).** The 4 sheet names exact and in order; 500 customer rows; the 12 Dashboard KPI cells are formulas; the Segments table number cells are formulas; the RFM Scores count cells are formulas.

**Report numbers (5 checks).** The report text states the total revenue, the order count, the customer count, and the money at stake, each formatted as the summary formats it, and names all 7 segments.

The 30 recalculation checks run only when the LibreOffice copy exists. Fourteen compare Dashboard cells B5 to B18 against the Python numbers: orders, customers, revenue, average order value, one-time and repeat buyers, Champions and their revenue, the three money-at-stake components separately, the money-at-stake total, and the two medians. Fourteen compare each segment's customers and revenue on the Segments sheet. Two compare the Segments TOTAL row: 500 customers and PKR 11,633,750. All 30 pass in the clean-copy run. This is the proof that the workbook formulas calculate to the same numbers the Python computed, not merely that formulas are present.

What the checks do not cover, I should state. They pin this sample's shape: 1,598 rows, 500 customers, dates inside 2025, exactly 100 customers per score. On a real client's file they will fail by design until those expected values are updated. They also assume the database and workbook already exist. On a fresh clone the database must be built before the checks can run, because the database is not committed. Section 10 puts the steps in the right order. And the checks verify numbers, not wording: they cannot catch a wrong sentence in the report or the workbook, which is how the Hibernating wording in section 7 survived them.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo, move into its folder, and install the one dependency: `git clone https://github.com/mhkh-stock/p14-rfm-customer-segmentation`, then `cd p14-rfm-customer-segmentation`, then `pip install -r requirements.txt`. That installs openpyxl 3.1.2. The scoring itself needs only Python 3.12 and its standard library.
2. Run the pipeline: `python3 src/rfm.py && python3 src/build_sqlite.py && python3 src/analyze.py && python3 src/build_workbook.py`. This recomputes the scores and summary, builds the database, regenerates the report, and rebuilds the workbook. The database step is not optional before checking: the database is not in the repo, and the checks need it.
3. Recalculate the workbook formulas: `python3 src/recalc.py`. This needs LibreOffice installed. Without it, the script says so and exits with a failure code, and the checks in step 4 run 56 checks instead of 86. Nothing else changes.
4. Run the checks: `python3 src/checks.py`. Expect "86 passed, 0 failed" with step 3 done, or "56 passed, 0 failed" with a plain note about the skipped recalculation checks without it.
5. Open `outputs/rfm_segmentation_SAMPLE.xlsx` in Excel or Google Sheets. The Dashboard shows 1,598 orders, 500 customers, PKR 11,633,750 total revenue, 46 Champions, and PKR 3,120,990 money at stake.

One optional path, outside those five steps: to regenerate the SAMPLE orders file itself, run `python3 src/generate_data.py` before step 2. Seed 20261110 makes the CSV identical to the one in the repo. I verified the full sequence this way in a clean copy, and the regenerated orders, scores, summary, and report matched the repo copies byte for byte.

For a real client, the honest version is more work than swapping one file. Put their orders at `data/raw/orders_SAMPLE.csv` in the same 13 columns. Then update the snapshot date in `src/rfm.py` and `sql/rfm_segments.sql`, the shop name and dates in `src/analyze.py` and `src/build_workbook.py`, the product master in `src/build_sqlite.py` if their products differ, and the expected values in `src/checks.py`. Then re-run steps 2 to 4. The report findings wording also needs reading against the client's numbers, because parts of it are written for this sample's story, as section 12 explains.

## 11. Results

These results describe the SAMPLE data. They show what the segmentation surfaces. They are not claims about any real shop, and the generator was shaped so these patterns could appear, as section 4 states openly.

The full segment table, from the computed summary:

| Segment | Customers | Share | Orders | Revenue (PKR) | Share of revenue | Avg spend (PKR) | Avg recency (days) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Champions | 46 | 9.2% | 447 | 3,930,420 | 33.8% | 85,444 | 32 |
| Loyal Customers | 134 | 26.8% | 542 | 3,752,230 | 32.3% | 28,002 | 84 |
| Potential Loyalists | 89 | 17.8% | 89 | 651,600 | 5.6% | 7,321 | 50 |
| New Customers | 31 | 6.2% | 31 | 178,510 | 1.5% | 5,758 | 7 |
| At Risk | 120 | 24.0% | 409 | 2,592,980 | 22.3% | 21,608 | 214 |
| Hibernating | 44 | 8.8% | 44 | 304,830 | 2.6% | 6,928 | 270 |
| Lost | 36 | 7.2% | 36 | 223,180 | 1.9% | 6,199 | 263 |
| **TOTAL** | **500** | **100%** | **1,598** | **11,633,750** | **100%** | — | — |

**A small core carries the shop.** 46 Champions are 9.2% of customers and 33.8% of revenue. They average 9.72 orders and PKR 85,444 spend in the year, about 7.5 times the median customer's PKR 11,455. Losing even 10 Champions costs roughly PKR 854,439 a year at their current pace. Add the 134 Loyal Customers and together they are 180 customers, 36.0% of the base, holding 66.0% of revenue. Retention of this core is the first job, before any new-customer spend. The action for Champions is early access, a loyalty perk, and a referral ask, not discounts they do not need.

**The At Risk group is the best money on the table.** 120 customers used to buy 3.41 times a year on average. Their average recency is now 214 days. They spent PKR 2,592,980 in 2025, 22.3% of revenue, at an average of PKR 21,608 each. These are not strangers. They know the shop and bought repeatedly before going quiet. If even one in five returns at their old pace, that is roughly PKR 518,596 a year recovered. A personal win-back offer to this group, this month, is the highest-return action in the report.

**Four in ten customers buy once and disappear.** 200 of 500 customers placed a single order. Together they brought PKR 1,358,120, and then nothing. The leak is at the second order, not the first. The cheapest growth lever is a second-order incentive inside 30 days, aimed first at the 89 Potential Loyalists, who bought once recently enough to still remember the shop, and the 31 New Customers, whose single order was within the last 15 days at most, average recency 7 days.

**The quiet tail is worth one try, not a budget.** Hibernating and Lost together are 80 customers and PKR 528,010 of past revenue, average recency 270 and 263 days. One gentle re-activation attempt for Hibernating, one last offer for Lost, then stop. The money is better spent keeping the At Risk group from joining them.

**The delivery held up.** All 86 checks pass with the recalculation step, 56 without it. The SQL recompute agrees with the Python on all 500 customers. A clean rebuild reproduces the orders, scores, summary, and report byte for byte, and the workbook formulas calculate to the Python numbers in LibreOffice.

If this were a real client's segmentation, my reading would be: protect the 46 Champions first, run the At Risk win-back this month, put a second-order incentive in front of every new customer inside 30 days, and spend almost nothing on the Lost group. The next question would be whether the win-back actually brings people back, which this file cannot answer. Only the next quarter's orders can, and the SQL is ready to segment them the same way.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** SastaBazaar is fictional. The 500 customers are generated in archetypes, seed 20261110, with a frequent core, one-time buyers, and a lapsed group built in. The findings show the method working. They are not evidence about any real shop. The January order spike and the missing 5-order customers are generator artefacts, named in sections 4 and 7.
- **Quintiles are relative, not absolute.** A score of 5 means top 20% of this file. The same behaviour on a different file can score differently. Compare segments within one run, not scores across files or across quarters without care.
- **F score is not an order count.** Because 40.0% of customers bought once, F scores 1 and 2 are both one-time buyers in this sample. Every Hibernating customer bought once, not twice. The workbook's segment map sheet says "bought twice, long ago" for Hibernating, and that wording is wrong for this data. The rule itself, R 1–2 and F score 2, is applied correctly. Only the plain-English description misleads.
- **Ties are split by customer ID.** Customers with identical recency, frequency, or spend can receive different scores. The split is deterministic and neutral in this sample because archetypes were shuffled before IDs were assigned. On a real file, ID order is whatever the client's system produced, and the tie split inherits it.
- **The M score does not decide the segment.** Segments come from R and F only. A high spender who bought once, recently, is a New Customer or Potential Loyalist, not a Champion. That is the standard playbook, but the owner should know monetary value enters through the segment revenue columns, not through the classification.
- **RFM describes the past. It does not predict the future.** At Risk customers may return on their own. Champions may leave. Money at stake is past revenue from quiet customers, not a forecast of loss. The actions are the standard playbook for each segment.
- **Sample constants live in the scripts.** The snapshot date 31 December 2025 is written into `src/rfm.py` and `sql/rfm_segments.sql`. The shop name, period labels, and report date are written into `src/analyze.py` and `src/build_workbook.py`. The 41-product master is written into both `src/generate_data.py` and `src/build_sqlite.py`, and the two copies must be kept in step by hand. A real order updates all of these.
- **Some report wording is written for this sample's story.** The findings interpolate computed numbers, but sentences such as "four in ten customers buy once" are fixed text. On a client's file with a different one-time share, that sentence would be wrong while its numbers stayed right. The wording must be read against the client's data before delivery.
- **Customer identity comes from the first row met, not the first order.** `src/rfm.py` takes name, email, and city from the first row it encounters for each customer in the shuffled file. In this sample a customer's identity is identical on every row, which I verified, so the result is correct. On a real file where a customer changed city or email, the stored value would be an arbitrary one of theirs. The data dictionary calls these the first order's values, which the code does not guarantee.
- **Median recency is truncated.** The true median is 117.5 days. The summary and workbook store 117, because the code converts the median to an integer. The median spend, PKR 11,455, is exact. A half day changes no decision, but the stored figure is a truncation, not the median.
- **Checks pin the sample.** Expected values such as 1,598 rows, 500 customers, 2025 dates, and 100 customers per score are written into `src/checks.py`. They must be updated before the checks mean anything on client data. The checks also need the database built first, and the full 86 need LibreOffice for the recalculation step.
- **No real contact data.** Every email is an `@example.com` placeholder. A real win-back campaign needs the client's own consented contact list. This project segments customers. It does not message them.
- **One product per order.** The sample file carries one product line per order, with quantity doing the work of a bigger basket. A real file with multi-line orders needs those lines grouped to one row per order, or frequency will count lines instead of orders.
- **Workbook formulas need a calculating reader.** Opened in Excel or Google Sheets, every KPI calculates. Read by a tool that does not calculate formulas, the KPI cells show blank, because openpyxl writes no cached values. The two medians are values and always show.

None of these limits break the core promise. The owner gets every customer scored the same way, seven segments with money and an action on each, and SQL to re-run it next quarter. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

Every file below marked as in the repo is on GitHub. I checked the repo contents directly before writing this list. Two files are local only, by design: the SQLite database and the LibreOffice recalculation copy. Both are excluded by `.gitignore`, and both rebuild from committed files.

```text
p14-rfm-customer-segmentation/
├── README.md                  Project summary, verified numbers,
│                              and how to run
├── DOCUMENTATION.md           This document
├── PACKAGE-NOTE.md            Service tiers and what is not included
├── LICENSE                    Licence file
├── requirements.txt           openpyxl 3.1.2, pinned
├── .gitignore                 Python, database, and recalc-copy rules
├── data/
│   ├── README.md              Data dictionary and known quirks
│   ├── raw/
│   │   └── orders_SAMPLE.csv  1,598 SAMPLE orders, 500 customers,
│   │                          Jan–Dec 2025
│   └── processed/
│       ├── rfm_scores.csv     500 customers with R/F/M, scores,
│       │                      and segment
│       └── rfm.db             SQLite database. LOCAL ONLY,
│                              not in repo, rebuildable
├── outputs/
│   ├── rfm_segmentation_SAMPLE.xlsx
│   │                          The deliverable: Dashboard +
│   │                          Customers + Segments + RFM Scores
│   ├── segment_report.md      Findings report, 3 key findings,
│   │                          segment table, actions
│   ├── segment_summary.json   Machine-readable KPIs and segments
│   └── .recalc/               LibreOffice-recalculated workbook
│                              copy. LOCAL ONLY, not in repo
├── sql/
│   ├── schema.sql             Star-lite schema: dim_customer,
│   │                          fact_orders, dim_product
│   └── rfm_segments.sql       RFM logic in SQL, NTILE quintiles
│                              and the segment map
└── src/
    ├── generate_data.py       Writes the SAMPLE orders file,
    │                          seed 20261110
    ├── rfm.py                 Computes R/F/M, quintile scores,
    │                          segments, and the JSON summary
    ├── build_sqlite.py        Loads customers, orders, and the
    │                          product master into SQLite
    ├── analyze.py             Writes the findings report from
    │                          the computed summary
    ├── build_workbook.py      Builds the 4-sheet workbook with
    │                          live formulas
    ├── recalc.py              Recalculates workbook formulas
    │                          with LibreOffice, headless
    └── checks.py              56 checks, 86 with the recalc copy
```

How the files connect, in one line each:

- `generate_data.py` writes the orders CSV. Nothing else writes raw data.
- `rfm.py` reads the orders and writes the scores CSV and JSON summary. It is the only file that computes scores in Python.
- `build_sqlite.py` reads both CSVs and the schema, and writes the local database.
- `rfm_segments.sql` recomputes the scores from the database, independently of `rfm.py`.
- `analyze.py` reads the JSON summary and writes the report.
- `build_workbook.py` reads the scores CSV and JSON summary and writes the workbook.
- `recalc.py` reads the workbook and writes the local recalculated copy.
- `checks.py` reads everything and writes nothing. It is the proof the rest agree.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. One orders file in, every customer scored and segmented, the money and the next action on every segment, and the same logic in SQL for next quarter.
