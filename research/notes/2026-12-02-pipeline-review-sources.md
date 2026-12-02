# Sources for the pipeline review of 2026-12-02

Each line gives the source, what it says, and the rule that uses it. Book pages are PDF pages. Whitman's printed page is the PDF page minus 28.

## Books
| Source | What it says | Used in |
| --- | --- | --- |
| Kricheff, Pragmatist's Guide (2012), pp. 28, 138–142 | Start from the goal and the cycle. Debt table and cash flow before EBITDA. Compare securities, not companies. Review quarterly and on large moves. | F14 order, F14.10 |
| Kricheff p. 69 | Break-point case: the EBITDA fall at which FCF turns negative | Stage 4 |
| Kricheff pp. 116–117 | A private equity owner makes a transaction likely | Stage 2, F14.2 |
| Kricheff p. 143 | Warns against the lemming effect and against deciding by ratio sorts | R14 |
| Gatto (2023) p. 285 | Base case as a coin toss; a concentrated company needs a lose-the-customer case | F6.11 |
| Gatto p. 311 | A likely downside becomes the base | F6.6 |
| Gatto pp. 369, 401–402, 412–413 | Recommendation first; one tranche chosen against the others | Stage 11 |
| Gatto p. 424 | A liquidity crisis is the first cause of filings | F14.1 |
| Gatto pp. 498–513 | LME cases (drop-down, uptier); documents matter | F14.3, stage 5 |
| Gatto p. 529 | Successful investing needs a contrarian view | G13 |
| Whitman and Diz (2009) pp. 71–72, 161 | Assume the default, then value each claim. Ability to pay debts as they fall due comes first | F14.1 |
| Whitman pp. 162, 179 | Macro forecasts are unreliable; contractual rights decide | F14.2, F14.4 |

## Web
| Source | What it says | Used in |
| --- | --- | --- |
| Marks, "Dare to Be Great II" (Oaktree, 2014) | Above-average results need a different view | G13 |
| Oaktree, "Getting through the matrix" | Credit quality screen before price | Stage 0, R14 |
| Wellington (2026), "The impact of LMEs" | LMEs are more than half of HY defaults | F14.3 |
| Cleary Gottlieb, LME blockers guide | Ten blocker types; majority lenders can waive what is not a sacred right | Stage 5 |
| Klein (HBR 2007), pre-mortem | Assume the plan failed; list the reasons | F13.12 |
| Chen et al., Program of Thoughts, arXiv 2211.12588 | Code computes; about 12% better than chain of thought on financial QA | F14 |
| Zhao et al., FinanceMath, arXiv 2311.09797 | Best model 60.9% against about 92% for experts | F14 |
| Islam et al., FinanceBench, arXiv 2311.11944 | Low accuracy without the right pages | Stage 2, stage 5 |
| Drinkall et al., arXiv 2407.17624; arXiv 2511.16375 | Tree models beat LLMs on ratings and bankruptcy; LLM probabilities unreliable | G10 |
| Huang et al., arXiv 2310.01798 | Self-correction without outside feedback does not help | F14.7 |
| Stechly et al., arXiv 2402.08115 | Self-critique fails; a sound outside verifier helps | F14.7 |
| Panickssery et al., arXiv 2404.13076 | Judges favour their own text | F13.11 |
| Kim et al., arXiv 2506.07962 | Models agree on many of their errors | Plan risk 3 |
| arXiv 2310.13548 | Models change correct answers when challenged | F14.8 |
| Lopez-Lira et al., arXiv 2504.14765 | LLMs recall pre-cutoff data; instructions do not stop it | F14.11 |
| Lorenz et al., PNAS 2011 | Social influence cuts crowd diversity without cutting error | F14.5 |
| Halawi et al., arXiv 2402.18563 | Retrieval helps; a blend with the crowd beats the crowd | F14.9 |
| Mellers et al. (Good Judgment) | Base-rate training improves calibration | Stage 10 |
| Fluri et al., arXiv 2306.09983 | Consistency checks find errors with no answer key | F15 |
| Metamorphic testing of credit models (Edinburgh CRC, 2024) | Monotone relations catch model faults that AUC misses | F15 I1, I2 |

## Withdrawn, do not cite
- Kim, Muhn and Nikolaev (2024), "Financial Statement Analysis with Large Language Models", arXiv 2407.17866. A co-author found inconsistencies in a replication.

## 2012 European single-name files (local, vendor and personal data, not in git)
- Spec draft v. 080212: card `research/cards/european-single-name-spec-2012.md`.
- `ConsmerDisc_Spread Model.xlsm`, sheet "Beta Adj Backtest": the cheap names widened by a further 5.8 bp over four weeks. Cheap beat rich in 4 of 12 months.
- Conti, Lafarge and Veolia models: a scenario switch in cell B1, agency triggers in the notes, and no recovery.
- Lehman LEVER (2006, 2007): an LBO-risk score against OAS as a double sort.
