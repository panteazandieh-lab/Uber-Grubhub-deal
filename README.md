# Uber and Grubhub: 2019 Statements of Operations

Data file: `uber_grubhub_2019.csv`

## Sources
- Uber: `Uber_Technologies_2019_Form_10-K_-_Financial_Statements_Excerpt.pdf`, PDF page 1 (printed page 84)
- Grubhub: `Grubhub_Inc__2019_Form_10-K_-_Financial_Statements_Excerpt.pdf`, PDF page 1 (printed page 58)

## Extraction method
Text was read with **docling-parse**, Docling's PDF parsing library. The full Docling conversion pipeline (layout and table models) was **not** run: it could not be installed (disk space), and its model host was unreachable. Values were matched to rows by position on the page. Arithmetic checks on costs, operating result, pretax result and net result passed for both companies.

## Row mappings
| CSV row | Uber | Grubhub |
|---|---|---|
| Revenue | Revenue | Revenues |
| R&D (Tech) | Cost of revenue + Research and development | Technology (exclusive of amortization) |
| (Loss) income from operations | Loss from operations | (Loss) income from operations |
| Interest expense, net | Interest expense + Other income (expense), net | Interest expense, net |
| (Loss) income before (benefit) provision for income taxes | Income (loss) before income taxes and loss from equity method investments | (Loss) income before (benefit) provision for income taxes |
| Income tax (benefit) expense | Provision for income taxes | Income tax (benefit) expense |
| Net (loss) income attributable to common stockholders | Net income (loss) attributable to Uber Technologies, Inc. | Net (loss) income attributable to common stockholders |

Other rows match by name or appear only in Uber's statement.

## Units and signs
- Uber dollar figures: USD millions, as reported.
- Grubhub dollar figures: reported in USD thousands, divided by 1,000.
- Per-share amounts: USD per share, not converted.
- Share counts: thousands for both, not converted.
- Parentheses are negative. In the tax row, positive is expense and negative is benefit.

## Issues for review
No values were unreadable. The blanks are rows Grubhub does not report.

1. **R&D (Tech) is not like-for-like.** Uber's figure includes cost of revenue (insurance, card processing, hosting, excess driver payments, Freight carrier payments and more; Uber PDF p. 3, printed p. 56). Grubhub has no cost of revenue line; its driver payments and payment processing fees are in Operations and support (Grubhub PDF p. 3, printed p. 60). Do not compare R&D (Tech) or Operations and support across companies without adjustment.
2. **Interest expense, net differs in scope.** Uber's 163 includes all other income (expense), not only interest.
3. **Pretax result:** Uber's is before equity method losses, which are shown separately.

## Source of each figure
Source values are in the units of the original filing.

| CSV row | Uber (`Uber_Technologies_2019_Form_10-K_-_Financial_Statements_Excerpt.pdf`) | Grubhub (`Grubhub_Inc__2019_Form_10-K_-_Financial_Statements_Excerpt.pdf`) |
|---|---|---|
| Revenue | 14,147 (PDF p. 1, printed p. 84) | 1,312,165 (PDF p. 1, printed p. 58) |
| R&D (Tech) | Cost of revenue 7,208 + Research and development 4,836 = 12,044 (PDF p. 1, printed p. 84) | 122,103 (PDF p. 1, printed p. 58) |
| Operations and support | 2,302 (PDF p. 1, printed p. 84) | 645,012 (PDF p. 1, printed p. 58) |
| Sales and marketing | 4,626 (PDF p. 1, printed p. 84) | 359,834 (PDF p. 1, printed p. 58) |
| General and administrative | 3,299 (PDF p. 1, printed p. 84) | 116,709 (PDF p. 1, printed p. 58) |
| Depreciation and amortization | 472 (PDF p. 1, printed p. 84) | 111,762 (PDF p. 1, printed p. 58) |
| Total costs and expenses | 22,743 (PDF p. 1, printed p. 84) | 1,355,420 (PDF p. 1, printed p. 58) |
| (Loss) income from operations | -8,596 (PDF p. 1, printed p. 84) | -43,255 (PDF p. 1, printed p. 58) |
| Interest expense, net | Interest expense (559) + Other income (expense), net 722 = 163 (PDF p. 1, printed p. 84) | -16,880 (PDF p. 1, printed p. 58) |
| (Loss) income before (benefit) provision for income taxes | -8,433 (PDF p. 1, printed p. 84) | -60,135 (PDF p. 1, printed p. 58) |
| Income tax (benefit) expense | 45 (PDF p. 1, printed p. 84) | -41,585 (PDF p. 1, printed p. 58) |
| Loss from equity method investments | -34 (PDF p. 1, printed p. 84) | Not reported; blank |
| Net income (loss) including non-controlling interests | -8,512 (PDF p. 1, printed p. 84) | Not reported; blank |
| Less: net loss attributable to non-controlling interests, net of tax | -6 (PDF p. 1, printed p. 84) | Not reported; blank |
| Net (loss) income attributable to common stockholders | -8,506 (PDF p. 1, printed p. 84) | -18,550 (PDF p. 1, printed p. 58) |
| Basic net (loss) income per share (USD per share) | -6.81 (PDF p. 1, printed p. 84) | -0.20 (PDF p. 1, printed p. 58) |
| Diluted net (loss) income per share (USD per share) | -6.81 (PDF p. 1, printed p. 84) | -0.20 (PDF p. 1, printed p. 58) |
| Basic weighted-average shares (thousands) | 1,248,353 (PDF p. 1, printed p. 84) | 91,868 (PDF p. 1, printed p. 58) |
| Diluted weighted-average shares (thousands) | 1,248,353 (PDF p. 1, printed p. 84) | 91,868 (PDF p. 1, printed p. 58) |

## Prompt
```text
Use Docling to read both attached PDFs, Uber’s 2019 Form 10-K and Grubhub’s 2019 Form 10-K. Extract the 2019 column from each company’s Consolidated Statement of Operations.

Create one merged CSV with three columns: Line item, Uber 2019, and Grubhub 2019. Use the same row names and order for both companies. Report all dollar amounts in USD millions. Keep Uber’s dollar figures as reported and divide Grubhub’s dollar figures by 1,000 to convert them from thousands to millions. Treat amounts in parentheses as negative.

Use these row mappings:

- Cost of revenue + Research and development in Uber = Technology in Grubhub. Use “R&D (Tech)” in the table.
- Loss from operations in Uber = (Loss) income from operations in Grubhub. Use “(Loss) income from operations” in the table.
- Interest expense + Other income (expense), net in Uber = Interest expense, net in Grubhub.
- Income (loss) before income taxes and loss from equity method investments in Uber = (Loss) income before (benefit) provision for income taxes in Grubhub.
- Provision for income taxes in Uber = Income tax (benefit) expense in Grubhub.
- Net income (loss) attributable to Uber Technologies, Inc. = Net (loss) income attributable to common stockholders in Grubhub.
- Revenue in Uber = Revenues in Grubhub. Use “Revenue” in the table.

In the README, record the source PDF and page number for each figure, including each input to a combined figure. If Docling can’t read a value, leave it blank in the CSV and flag the company, row, and source page in the README for manual review.

Save the CSV to my Desktop as uber_grubhub_2019.csv. Add the same CSV and a README.md to my GitHub repository and push both files. Include this prompt and summarize the row mappings, unit conversions, and any issues flagged for review in the README. Return the GitHub repository link.
```
