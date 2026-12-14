---
name: scientific-spreadsheets
description: "For scientific research, use this skill in place of the general-purpose Spreadsheets skill to create, revise and audit XLSX, CSV and TSV files. Covers laboratory records, repeated measurements, group comparisons, mean ± SD summaries, publication tables and journal source data. 科研表格任务使用本技能替代原有的通用 Spreadsheets 技能，适用于实验原始记录、重复测量、组间比较、论文三线表及投稿源数据。"
---

# Scientific Spreadsheets

Follow the user's analysis plan and any supplied journal template. Match the language of the intended audience. Apply the style below to new tables and requested restyling. Preserve layout and formatting in data-only edits.

Use the majority layout in the [published table review](references/journal-tables.md) for new scientific tables. When a target journal is named, follow its explicit requirements. Consult the review for examples of grouping, wrapping and sample counts. Keep publication-specific layout out of source data.

## Establish what one observation represents

- Identify the experimental unit, grouping variables, paired or repeated observations, batches, time points, units and missing-value codes. Inspect keys before joining. Check duplicates and unmatched identifiers in both directions. Never infer identity from adjacent rows alone.
- Retain raw observations, source identifiers, leading zeros, original precision and acquisition order. Distinguish measured, estimated and corrected values. Make exclusions and corrections traceable to the affected records. Do not silently impute values, drop outliers or recode blanks as zero.
- Preserve numeric fields for computation. Keep dates, text identifiers and missing values distinct. Do not insert presentation strings, summary rows or merged headings into a machine-readable data range.
- If the experimental unit or grouping is ambiguous, preserve the raw records and resolve that ambiguity before reporting independent sample counts or pooling replicates.
- For animal studies, identify the level of treatment allocation. If entire cages were assigned to diets, distinguish cages, birds, eggs and images. Report the independent units used by the analysis and describe any sampling within them.

## Summarize the data

Use **mean ± sample standard deviation (SD)** by default for continuous measurements suitably described by a mean. Report the number of valid independent units, *n*, for each group and outcome. Put a shared *n* in the group heading only when it applies to every entry. Define the experimental unit and the meaning of ± in a concise table note.

1. For interchangeable technical replicates, calculate one value per experimental unit within each condition before summarizing across independent units, unless the analysis plan specifies another estimator. Keep paired treatments, time points and biological replicates distinct. In a repeatability table, identify within-unit SD and report the number of readings separately from *n*.
2. Use the same valid numeric observations for the mean, SD and count. Calculate sample SD with denominator *n* − 1. Never substitute SEM or a confidence interval for SD. If the source supplies SEM or a confidence interval, retain the label and avoid inferring an unreported SD.
3. With one valid observation, show the value and *n* = 1, leave SD undefined and explain the missing SD once. With no valid values, show *n* = 0 and a defined missing symbol in the presentation table. Report zero SD only when at least two valid measurements have zero dispersion.
4. For skewed or ordinal data where appropriate, use median (Q1–Q3) and document the quartile convention. For categorical outcomes, use count/denominator (%) and identify the denominator. For model estimates, retain the effect measure, reference level and reported interval. Respect the specified analysis method.
5. Keep full precision through calculations. Display the mean and SD to the same decimal place, taking measurement resolution and uncertainty into account. Use consistent precision for comparable values. Put units once beside the variable. Never invent sample sizes, uncertainty, statistical tests, significance symbols or *P* values.
6. Preserve the reported test, comparison groups, effect estimates, confidence levels and adjustment method. Identify the comparisons represented by each *P* column. Explain supplied superscript letters and whether comparisons run across rows or down columns. Derive no significance labels from means and SDs alone.

### Excel example

See the [worked workbook](examples/replicate-summary.xlsx) for linked individual and group tables with unequal technical repeats and outcome-specific missingness. Use its formulas as examples and adapt the ranges to the actual sample count.

For an already verified range of **one numeric value per independent unit**, use separate numeric cells for downstream calculations. If the source contains errors, resolve or flag them before summarizing. The two-decimal format below is illustrative.

| Cell | Quantity | Excel formula |
|---|---|---|
| D2 | Valid *n* | `=COUNT(B2:B11)` |
| E2 | Mean | `=IF(D2>0,AVERAGE(B2:B11),"")` |
| F2 | Sample SD | `=IF(D2>1,STDEV.S(B2:B11),"")` |
| G2 | Display only | `=IF(D2=0,"—",IF(D2=1,TEXT(E2,"0.00"),TEXT(E2,"0.00")&" ± "&TEXT(F2,"0.00")))` |

Reference numeric cells in later formulas. Change the range, precision and formula syntax to suit the workbook and spreadsheet engine. Preserve a supplied missing-value convention.

## Format for the intended use

- **Laboratory records and exports.** Use one header row, unique field names and a contiguous, filterable range. Use visual wrapping only. Keep field names free of embedded line breaks in new schemas. Preserve existing source schemas. CSV and TSV carry data only.
- **Manuscript tables.** Use a short descriptive title if needed. Keep comparable groups adjacent. Use concise variable names with units, such as Egg mass (g). Place essential definitions, abbreviations and statistical notes below the bottom rule. Use existing manuscript numbering.
- **Journal source data.** Follow the target journal's instructions. For Nature Communications source data in Excel, provide a sheet for each relevant figure or table. Match panel labels to the manuscript and retain observations underlying each summary. Avoid adding unrelated sheets.
- **Typography.** Use 12 pt SimSun (宋体) for Chinese and 12 pt Times New Roman for Latin text, numerals and units, including headings and notes. Use bold column headings and regular body text. Respect scientific notation, subscripts, superscripts and species names.
- **Three-line tables.** Use black type on white, no fill. Draw medium horizontal rules above the headings and below the final data row, and a thin rule below the headings. Hide gridlines. Avoid vertical borders, internal body lines, banding, decorative tabs and automatic theme fills. Preserve meaningful flags with text or restrained bold emphasis.
- **Alignment.** Default to a common left edge for captions, headings, labels, numbers, statistical expressions and notes. Set cell alignment directly and retain numeric types. Use one level of indentation for subcategories. Preserve numeric precision independently of alignment.
- **Headings.** Keep short labels and their units together. Wrap long labels at a phrase boundary. If a group has one valid sample size across all outcomes and counts belong in the heading, put the count on the next line below the group name. When counts vary, show *n* for each outcome. Use two header rows only for genuine groups of related columns. Keep all leaf columns identifiable. Limit merged headings to the presentation area.
- **Spacing.** Put the first observation immediately below the last header row. Place notes directly below the bottom rule. Avoid spacer rows inside a table. Repeat the complete header on subsequent print pages. Check column widths, wrapped lines and filter buttons at normal zoom. Preserve freeze panes and validation. Add graphics, covers and dashboards only on request.

## Verify before delivery

Reconcile source and output counts, units, exclusions and group identifiers. Independently recompute at least one group from its source values. Check unequal replicate counts, missingness, singletons and zero variance where present. Confirm that formulas reference numeric values and recalculate without errors. Check ranges after sorting or inserting rows.

For local Excel workbooks, follow the user's required validation environment. On Windows, prefer Microsoft Excel through COM. Reopen the saved file and inspect numerical precision, font availability, clipping, filters, formulas and print fit. State any unverified rendering or calculation checks. Preserve authorship and provenance. Remove unnecessary generator metadata and temporary files.

## Evidence and scope

- [Ten published tables from five journals](references/journal-tables.md) for layout decisions.
- [Nature Communications submission guidelines](https://www.nature.com/ncomms/submit/how-to-submit) for manuscript tables and source data.
- [Altman and Bland, Standard deviations and standard errors, BMJ (2005)](https://www.bmj.com/content/331/7521/903.full) for SD and SEM.

The 12 pt type and three horizontal rules are house preferences. Left alignment follows the majority of the reviewed tables.
