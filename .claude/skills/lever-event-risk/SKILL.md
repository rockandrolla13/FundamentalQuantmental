---
name: lever-event-risk
description: "Method for leveraging event risk in US high yield: the Lehman LEVER firm score (2006, 2007), the LEVER x spread corner trade, and the Macro LEVER score. Use when the user asks about buyout or leveraged recap risk, p_LBO, the owner and policy step (flow step 3), the event table, the corner trade at the bond pick (flow step 12), or edits factor F08, methodology Section 8 S5 or 9.1. Not for merger arbitrage on equity (see suria-event-driven-edge)."
---

# LEVER: leveraging event risk

This skill is a map to the method. It does not hold the source text. The Lehman papers are copyrighted vendor research. They stay on the local machine.

**Authority.** `docs/factors/F08-lever-event-risk.md` and `hy/factors/f08_lever_event_risk.py` own the rules. This page copies the core for ease of use. If a copy differs from its source, follow the source and report the difference.

**Sources.** Trinh et al. (2006), "Introducing LEVER: A Framework for Scoring Leveraging Event Risk", Lehman Brothers. Lehman QCR Quarterly 2007-Q1, "Trading Event Risk in Credit Markets using LEVER", pp. 31–41. Page numbers below are PDF pages, as in F08.

**Status.** Built and unit-tested on synthetic data. The event test, the trade test and the macro test of F08 have not run. The trade evidence is US investment grade with zero trading cost.

## The question it answers

Credit risk is ability times willingness. LEVER measures willingness from the outside: how attractive the firm is as a buyout or leveraged recap target. A bondholder without a change-of-control put loses when the event happens.

## Firm score (2007 p. 32)

Seven inputs in three parts. Each input is divided by its cap-weighted peer mean, ranked, then averaged within the part. The firm score is the mean of the three parts, mapped to 0–10. Above 7.5 is high risk.

| Part | Inputs | Direction |
| --- | --- | --- |
| Valuation (sector peers) | Book to market; EV / EBITDA | Cheap scores high |
| Operation | FCF yield; capex growth | High cash, low capex growth scores high |
| Execution | FCF variability over debt; cash over market cap; size | Stable, cash-rich, small scores high |

Exclude financials, and technology before 2001 (2006 p. 9).

## Corner trade (2007 pp. 33–39)

Inside each rating x duration bucket, split bonds into LEVER bottom 20%, middle 60% and top 20%. Split each LEVER group into three spread groups. First letter LEVER, second spread.

- Core book: long LH (low event risk, wide spread), short HL (high event risk, tight spread). It always holds.
- Defensive pair: long LL, short HH, weighted by 0.1 x the Macro LEVER score. It grows as the buyout climate warms.
- Hold 3 months, rebalance monthly.

**Macro LEVER score (2006 pp. 6–7, 11).** A one-year-lagged regression of large LBO counts on GDP growth, rate and curve changes, equity returns and yields, leverage, credit spreads, and private equity raised. The source prints no coefficients. F08 states our fit.

## Evidence (all IG, zero cost)

- LH−HL: 16 bp a month, IR 1.04 over 1990–2006 (2007 p. 37).
- Combined book: 14 bp a month, IR 0.90, hit ratio 59% (p. 40).
- Event power: 63% of 32 LBO targets scored 7.5 or more, against 25% of non-targets (2006 p. 15).

## Where it enters the flow

| Flow step | Use |
| --- | --- |
| 3 Owner and policy | The LEVER score is one input to the buyout row of the event table: probability and leverage change. Cite the score with its date. |
| 4 Read the documents | A change-of-control put at 101 or portability changes the sign of the event for the holder. Record both. |
| 11 Price the view | The implied event probability of a put bond against a non-put bond is a row of the thesis-versus-implied table (F9). |
| 12 Pick the bond | The corner group is a check on the pick: a long in an HH bond needs a stated reason. |

## Gate questions this skill answers

1. What is the firm's LEVER score and its three part scores, at which date?
2. Does the bond have a change-of-control put or a portability clause?
3. Which corner group does the bond sit in, and does the call agree with it?
4. What does the Macro LEVER score say about the buyout climate?

## Limits

1. The evidence is investment grade. In high yield, a 101 put or portability can make a buyout pay the holder.
2. LH−HL is a carry trade and loses in high volatility (2007 p. 37). Test it beyond the spread factor.
3. The 2012 European team planned to use LEVER (spec Step 4A) but left the step empty.
