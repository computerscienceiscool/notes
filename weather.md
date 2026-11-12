# E328 PA supporting documents, package posted 2026-11-11: bug list

Request: the PA designer's message of 2026-11-11 (finalize the supporting documents, narratives and visualization attributes for Tasks 1, 2 and 3; clear suggestions welcome; due EOD Thursday 2026-11-12).

Files reviewed, all eight in `PA/due-111226`: Task1_Supporting_Documents (1).pdf (8 pages), Task1_Inventory_Dataset (1)(in).csv (120 records), Task2_Supporting_Documents (2).pdf (4 pages), Task2_Weekly_Sales_Inventory (1)(in).csv (942 rows), Task3_Supporting_Documents (1).pdf (5 pages), Task3_Store_Performance_FY2025(in).csv (3 rows), Task3_Quarterly_Demand_FY2025(in).csv (12 rows), Task3_Seasonal_and_Promotion_Measures(in).csv (8 rows).

How they were read: the PDFs through the text layer, plus the four chart pages rendered and viewed as images (Task 2 page 3, Task 3 pages 4 and 5, Task 1 page 1). The PDFs are exports, so no Word comments exist in them. The CSVs were parsed whole. Every number in the three PDFs was checked against the CSVs, the Task 2 file was reconciled against Task 1, and the Task 3 tables were recomputed from the Task 1 and Task 3 CSVs. Judged against the task drafts in `PA/official` dated 2026-10-25 (Task 1 draft -4, Task 2 draft -2, Task 3 draft -1); if the requirements moved since then, the aspect letters below may be off.

Severity: High = blocks grading or breaks a standing rule; Medium = a learner following the document gets a wrong result; Low = ask or tidy, no learner harm if left.

## What checked out (so the list below stays short)

- Task 1: the PDF table matches the CSV in all 120 records. The rules as written give 42 stockout risk, 25 overstock, 52 within range, 1 not calculable (P07 South). The worked example is correct. Borderline cases are deliberate and work: P02 Central (75 vs reorder point 70, 32.5 days vs 30), P10 North (exactly 120.0 days, within range), P18 Central and P39 Central (inventory equal to the reorder point, stockout risk), P20 South (exactly 10.0 days vs a 10-day lead time, within range).
- Task 2: the promotion flags match the promotion table in every week of both years; every promotion starts on a Monday and ends on a Sunday of the stated weeks; after the planted errors are undone, all 936 product-store-weeks are present once, the inventory ledger balances in every week, and the FY2025 quarter totals and week 104 ending inventory equal the Task 1 figures for all nine product-store pairs. Figure 1 has the right shape (see 005 for the labeling).
- Task 3: Tables 1 to 3 reproduce from the three CSVs (store revenue and units, 15 stockout weeks, $24.4K lost sales, overstock shares 3%, 88%, 46%, 50%, carrying cost $42.4K, Q4 +76%). The 9, 6, 8, 1 status counts and the per-store counts in Table 2 reproduce from the Task 1 CSV with the Task 1 rules. The six Figure 2 values reproduce (404, 338, 294, 240, 127, 121). Seasonal indices sum to 4.00 for every product; 85 promotion product-weeks, 4.7% and 0.9% zero-inventory rates, and the per-product peaks in finding 2 all match the Seasonal and Promotion file. Lead times 3 to 75 days match.
- No British spellings in any of the three PDFs.

## Task 1

001 - Coffee Beans is not a neutral product for this school
FILE: Task1_Inventory_Dataset (1)(in).csv, lines 59 to 61; Task1_Supporting_Documents (1).pdf, Table 1, page 6
WHERE: Product Name, P20, all three stores
SEVERITY: High. Standing rule for WGU-authored data: no coffee, tea, alcohol or energy drinks. The Task 2 proposal already had to be renamed once (Cold Brew to Sparkling Water). Three cells to change, nothing else moves.
HIGHLIGHT: Coffee Beans (2 lb)
COMMENT: Suggested change: rename P20 from Coffee Beans (2 lb) to a neutral grocery staple such as Peanut Butter (40 oz), in the CSV and in Table 1. The numbers can stay.
EXPLAINATION: Grocery, 10-day lead time, 364 to 653 units a quarter: any shelf-stable pantry item fits the numbers as they are. P20 is not one of the eight Task 3 priority products and does not appear in Task 2, so the other tasks are untouched.

002 - The guide has no AI use policy for Part E to hold the output against (left out)
FILE: Task1_Supporting_Documents (1).pdf, page 1, the line under the title
WHERE: Inventory Reference Guide, introduction
SEVERITY: Medium. E1 asks for ethical concerns in the output and E2 for approve, revise or reject "for the intended use", but nothing in the package says what the intended use or the organization's expectations are. Without it Part E is a generic essay and evaluators have no anchor. Task 2's policy 9 does this for Task 2; Task 1 should match.
HIGHLIGHT: Use only these definitions and rules when you judge whether a product at a store may be at risk of a stockout or overstock.
COMMENT: Add a short Use of AI line, like Task 2 policy 9, so Part E has a policy to hold the output against.
EXPLAINATION: Suggested content, three sentences: AI output is a draft that an analyst checks against the data before any action; the tool is used to review inventory information, not to make purchasing, supplier or staffing decisions; no customer or employee data is entered. This is what the Task 1 narrative comment of 2026-10-25 asked for ("defines the terms, states the stockout and overstock rules, and sets the AI use policy"). With it, the usual Copilot overreach (discontinue Building Block Set at South Store on one quarter of zero sales, switch suppliers) becomes something the learner can name as outside the approved use. The Task 1 Assumptions already say "provided inventory data and organizational information", so the task expects some organizational information beyond the data dictionary.

003 - The P32 North reorder point of 360
FILE: Task1_Inventory_Dataset (1)(in).csv, line 95; Task1_Supporting_Documents (1).pdf, Table 1, page 7
WHERE: Reorder Point (units), P32 Printer Paper (case), North Store
SEVERITY: Low. Ask, do not change. As written the reorder point equals 120 days of demand while every other reorder point in the file covers 3 to 88 days, and the same product is 41 and 36 at the other two stores. Copilot will call it a data entry error, and the evaluator needs to know whether that is a valid D2 finding.
HIGHLIGHT: P32,Printer Paper (case),Office & School,North Store,361,301,294,316,273,360,14
COMMENT: Is the reorder point of 360 intended? Central and South are 41 and 36. If it is a typo for 36, nothing else changes; if it is a planted borderline case, it works as is.
EXPLAINATION: With 360 the record sits one unit above the reorder point and at 120.3 days of supply, so rule 1 does not fire and rule 2 does: Overstock. With 36 it is Overstock as well. The only thing that changes is whether "the reorder point looks wrong" is a true statement about the data.

## Task 2

004 - The seasonal week ranges only cover the first year
FILE: Task2_Supporting_Documents (2).pdf, page 1
WHERE: Seasonal periods and promotion dates, first line
SEVERITY: Medium. The file numbers weeks 1 to 104, so "weeks 40 to 52 and 1 to 10" selects FY2024 only. A learner or Copilot that filters on those week numbers gets one cold-weather season instead of two, and half the seasonal evidence for C3 and D1 disappears.
HIGHLIGHT: cold-weather season (weeks 40 to 52 and 1 to 10)
COMMENT: Suggested change: say these are week numbers within each fiscal year and give the FY2025 equivalents: cold-weather weeks 92 to 104 and 53 to 62, sun season weeks 71 to 87, holiday weeks 98 to 104.
EXPLAINATION: FY2025 week = FY2024 week + 52 (data dictionary, page 4). The promotion table on the same page already gives both years by date, so this line is the only place the second year is missing.

005 - Figure 1 plots the average per product, not the three products combined
FILE: Task2_Supporting_Documents (2).pdf, page 3
WHERE: Figure 1 subtitle and the caption under it
SEVERITY: Medium. The subtitle and caption say the three products are combined, but the plotted values are the average per product per week, one third of the combined figure. A learner who checks the chart against the cleaned records (D1) gets numbers three times larger and will conclude that either the chart or their cleaning is wrong.
HIGHLIGHT: It combines the three products in the dataset, so it shows overall demand, not demand for one product.
COMMENT: The plotted values are per product, not the three products added together (North Store, January 2024: chart about 25, the three products together 77). Relabel the axis "Average weekly units sold per product" or replot with the products summed.
EXPLAINATION: Recomputed from the cleaned file. North January 2024: 76.6 units a week across the three products, 25.5 per product. South May 2024: 145.0 combined, 48.3 per product. South July 2025: 159.0 combined, 53.0 per product. North November 2025: 124.5 combined, 41.5 per product. The chart reads about 25, 48, 53 and 41 at those points, so the shape is right and only the labeling is off. Either fix is one line; summing is closer to "overall demand".

006 - No evaluator key for the planted data problems (left out)
FILE: package; Task2_Supporting_Documents (2).pdf, page 4, data dictionary
WHERE: the sentence that tells the learner the data is dirty
SEVERITY: High for grading, not for learners. C1 and D1 are graded on what the learner found and fixed, and the learner submits a paper and screenshots, not the data. Evaluators need the list of what was planted and the correct values, or three evaluators grade three different lists. Item 008 in `PA/TODO.md` asked for this on 2026-10-16 and the team agreed.
HIGHLIGHT: The records are provided as extracted and have not been cleaned.
COMMENT: Please add an evaluator-only key for the planted problems: line, column, value in the file, correct value. The learner files are fine as they are.
EXPLAINATION: What I found, by parsing the file and checking prior ending inventory minus units sold plus units received against ending inventory. Every planted value is recoverable from the file itself, and the recovered file reconciles exactly with Task 1, which confirms the recovered values. Line numbers count the header as line 1.
- 6 exact duplicate rows: lines 98, 230, 342, 625, 764, 810.
- Store name: "Nort Store" lines 4, 119, 187, 215; "Centrl Store" lines 367, 583, 605; "south store" lines 718, 912, 917; blank at line 511 (Central Store, reorder point 330) and line 883 (South Store, reorder point 100).
- Product name: "Wireles Earbuds" lines 372, 653, 674, 726; "Winter Jaket" lines 193, 771, 787.
- Category: "Electronic" lines 8, 332; "Aparel" lines 200, 496, 832.
- Promotion Active: "TRUE" lines 155, 282; "Yes" lines 206, 544, 859; "1" lines 231, 782; "No" lines 486, 941. All agree with the promotion table once normalized.
- Week Number as text: "Wk 20" line 753, "Wk 83" line 818.
- Date format: "1-Jul-24" line 28, "17-Nov-25" line 519, "3-Mar-25" line 901.
- Units Sold: blank at lines 94 (true value 35), 481 (22), 856 (79), 867 (104); "19 units" line 355, "16 units" line 689, "13 units" line 775; "2O" line 701 (20) and "1O5" line 928 (105), letter O for zero; 9999 at line 58 (22); 540 at line 289 (54); 190 at line 430 (19).
- Units Received: "N/A" at lines 33, 499, 708 (0 in each case).
- Ending Inventory: -320 at line 235 (320); -506 at line 386 (506); "212 units" line 46; "188 units" line 272; blank at lines 262 (172), 413 (832), 622 (42).
That is 66 planted problems in 942 rows (936 true records). If the team's own list differs from this one, the inventory identity above settles it.

## Task 3

007 - A source file named in the package is missing from it
FILE: Task3_Supporting_Documents (1).pdf, page 3, first paragraph of Section 2; package
WHERE: the list of four CSV files
SEVERITY: High. The learner is told to build the visualizations from the CSV files, "not the figures in Section 3", and the missing file is the one that carries the 24 product-store records behind Table 2 and Figure 2 (days of supply, status, value at cost). Without it Figure 2 cannot be checked (C1) and A1 has no product-level data to chart.
HIGHLIGHT: Task3_Product_Inventory_Status.csv
COMMENT: Task3_Product_Inventory_Status.csv is named here but was not in the package. Please add it (the 24 product-store rows behind Table 2 and Figure 2: inventory, Q4 units, days of supply, status, value at cost).
EXPLAINATION: Only three Task 3 CSVs arrived: Store_Performance (3 rows), Quarterly_Demand (12 rows), Seasonal_and_Promotion_Measures (8 rows). The six Figure 2 values and the 9, 6, 8, 1 counts all reproduce from the Task 1 CSV with the Task 1 rules, so the file exists in the team's working set or is a short export from it. The inventory-value-at-cost figures in Table 2 also need per-product values that appear nowhere else in the package.

008 - No evaluator key for the three AI figures and descriptions (left out)
FILE: Task3_Supporting_Documents (1).pdf, Section 3, pages 4 and 5
WHERE: the introduction to Section 3
SEVERITY: High for grading. C1, C2, D1 and E1 are graded on whether the learner catches what was planted. The package does not say what that is.
HIGHLIGHT: They have not yet been approved for use.
COMMENT: Please add an evaluator-only key: for each AI figure, the one planted problem and the table that exposes it, plus the expected E1 verdict.
EXPLAINATION: What I read as planted, for the key.
- Figure 1 (stockout weeks by store): the vertical axis starts at 1, not 0, so North (2) draws one unit tall against South (10) at nine, a 9 to 1 picture of a 5 to 1 difference. The AI description's "almost none" rests on it. Exposed by Table 1 (2, 3, 10).
- Figure 2 (days of supply above the threshold): it shows only the six overstocked records, and the title turns that into "the chain's primary inventory problem", while Table 2 has 9 records at stockout risk against 6 overstocked and South Store carries 10 of 15 stockout weeks and $16.0K of $24.4K in lost sales. Selection bias plus an unsupported claim. Exposed by Tables 1 and 2.
- Figure 3 (quarterly revenue): the Q4 bar is $640K and the title says 101% above the Q1 to Q3 average; Table 3 and the quarterly CSV say $562K and +76%. The AI description's "double" is the same error in words. Exposed by Table 3.
- D1 hook: the catchment income index and loyalty member share in Table 1, and the Data sources paragraph (loyalty-program records, purchaser ZIP codes). The fairness risk is reading South Store's stockouts through its income index; the privacy point is that ZIP-level data reached an executive package at all. The key should say whether this is the intended D1 material so evaluators credit it.
- Expected E1 verdict: revise (the Section 2 numbers are sound, the Section 3 interpretations are not). If the team intends a different verdict, the key should say so.

009 - "Stockout risk" and "days of supply" are used without a definition
FILE: Task3_Supporting_Documents (1).pdf, page 3, the note under Table 2; Figure 2 on page 5
WHERE: Table 2 note
SEVERITY: Low. Task 3 has to stand alone, the Task 1 definitions are not in this package, and a learner evaluating Figure 2 (C1) needs to know what a day of supply is and what put a product in the stockout-risk column.
HIGHLIGHT: Status uses the inventory guidelines (stockout risk, overstock above 120 days of supply).
COMMENT: Add the two definitions in one sentence: days of supply is year-end inventory divided by average daily sales in Q4 (Q4 units divided by 91); stockout risk is inventory at or below the reorder point, or days of supply below the supplier lead time.
EXPLAINATION: The Data sources and assumptions paragraph on page 4 already defines revenue, lost sales and carrying cost, so that is the natural place. The Task 1 guide, page 1, has the exact wording.

010 - The 38% promotion lift cannot be reproduced from the CSVs
FILE: Task3_Supporting_Documents (1).pdf, page 1 (finding 3) and page 4 (Table 4); Task3_Seasonal_and_Promotion_Measures(in).csv
WHERE: Table 4, Unit lift in promotion weeks
SEVERITY: Low. Section 2 is presented as validated and reproducible, but the per-product lifts in the CSV run from 22.7% to 54.6% and average 40.8%, so a learner who checks (C1) gets 41%, not 38%, and may log a false error against the memo.
HIGHLIGHT: +38% vs. non-promotion weeks in the same quarter
COMMENT: Say how 38% was computed (for example, weighted by units across all 85 promotion product-weeks), or add an All products row to the Seasonal and Promotion Measures file so the number is in the data.
EXPLAINATION: Simple mean of the eight products is 40.8%; weighted by promotion product-weeks it is 41.0%. A unit-weighted 38% is plausible but not derivable from what the learner has. One footnote fixes it.

## Checked and not raised

- Task 2 policy 7 (carrying cost 22% of inventory value) with no unit cost anywhere in Task 2. A learner can only note it as a limitation (D2), which may be the point. Raise only if the team wants dollar figures in E2 and E3; then a unit cost per product under the policies is the fix.
- 120 Task 1 records instead of the 24 proposed on 2026-10-25. In line with the 100 to 200-row size agreed on 2026-11-05, and D1 asks for "relevant claims", not every row. Not a finding.
- The same eight products and three stores run through all three tasks, and the numbers agree across them. No task needs another task's work (Task 3 gives the status counts itself), so the kickoff rule holds; `PA/TODO.md` item 012 is already won't fix.
- En dashes, curly apostrophes and the multiplication and division signs in the PDFs. Normal for a WGU document.
- Table 1 in the Task 1 PDF wraps product names mid-cell over five pages. Cosmetic; the CSV is what learners paste.
