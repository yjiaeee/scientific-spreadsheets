# Layout evidence from published tables

## Selection and counting

This is a purposive sample of ten research papers in five high-impact journals. Two papers per journal balance the sample across titles. We inspected the first main-text table in each publisher-formatted PDF, giving each paper one vote. Links point to the PDF page, including any repository cover sheet. The sample covers experimental measurements, computational benchmarks, genomics, trials and a meta-analysis.

For alignment, compare the positions of column labels and entries of unequal width. A shared starting position indicates left alignment. A shared midpoint indicates centering. Classify the predominant layout of ordinary data columns. Exclude spanning headings, superscripts and indented subcategories. Count a heading as wrapped if a leaf label occupies more than one line, including a group count below the name. A separate group tier alone does not count as wrapping.

| Journal | Table 1 and PDF page | Data headings | Values | Leaf label wraps | Example |
|:---|:---|:---|:---|:---|:---|
| Nature | [UK Biobank whole genomes, p. 4](https://www.nature.com/articles/s41586-025-09272-9.pdf#page=4) | Left | Left | Yes | Long labels wrap at a phrase boundary |
| Nature | [Planetary parameters, p. 2](https://www.nature.com/articles/s41586-025-09840-z.pdf#page=2) | Left | Left | No | Short labels and a dedicated unit column |
| Nature Communications | [Protein fitness prediction, p. 6](https://www.nature.com/articles/s41467-024-51776-x.pdf#page=6) | Left | Left | No | Model names and performance measures on one line |
| Nature Communications | [Treatment groups, p. 3](https://www.nature.com/articles/s41467-025-66165-1.pdf#page=3) | Left | Left | Yes | Group sizes on a second line |
| Nature Medicine | [Embryo selection trial, p. 3](https://www.nature.com/articles/s41591-024-03166-5.pdf#page=3) | Left | Left | No | Group sizes beside short labels |
| Nature Medicine | [Digital consultations, p. 3](https://www.nature.com/articles/s41591-024-03238-6.pdf#page=3) | Left | Left | No | Sample size in the first data row |
| JAMA | [Preterm infant follow-up, p. 4](https://pure.rug.nl/ws/portalfiles/portal/877025245/jama_dargaville_2023_oi_230097_1695054973.28717.pdf#page=4) | Left | Left | Yes | Group sizes below treatment labels |
| JAMA | [Kidney function meta-analysis, p. 5](https://pure.rug.nl/ws/files/883134320/Estimated_Glomerular_Filtration_Rate_Albuminuria_and_Adverse_Outcomes_An_Individual-Participant_Data_Meta-Analysis.pdf#page=5) | Left | Left | Yes | Long cohort heading wraps across lines |
| NEJM | [Heart failure trial, p. 6](https://pure.rug.nl/ws/portalfiles/portal/1160132824/NEJMoa2313917_1_.pdf#page=6) | Centered | Centered | Yes | Group sizes below treatment labels |
| NEJM | [Melanoma trial, p. 6](https://pure.rug.nl/ws/portalfiles/portal/1218459626/NEJMoa2402604.pdf#page=6) | Centered | Centered | Yes | Group sizes below treatment labels |

## Defaults supported by the sample

- All ten tables use left-aligned row labels. Eight use left-aligned data headings and values. Use left alignment throughout unless an explicit template or journal instruction requires another treatment.
- Six tables contain at least one multiline leaf label. Four fit all leaf labels on one line. Allow wrapping where needed and keep short labels on one line.
- Five tables put sample counts in group headings. Four of these place the count below the name. Put a shared count there only when it applies throughout. Use outcome-specific counts when missingness differs.
- In all ten examples the final header row is immediately followed by data or a meaningful section label. Do not insert blank rows for visual separation.

These are observations from this sample. They do not estimate journal-wide frequencies. Use a strict majority of assessable examples for a default. If no majority exists, retain the user's preference. The 12 pt type, three black rules and mean ± SD convention are project choices. Choose the statistical summary according to study design and distribution.
