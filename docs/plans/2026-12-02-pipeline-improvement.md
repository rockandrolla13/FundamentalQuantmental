# Plan: improve the HY Analyst pipeline

Date: 2026-12-02. Status: plan approved for writing; no code changed yet. Rules: `docs/framework.md` R11 to R14, F6.11 to F6.14, G10 to G13, F13.9 to F13.12, F14 and F15. Decision page: `docs/decisions/2026-12-02-pipeline-review.md`. Sources: `research/notes/2026-12-02-pipeline-review-sources.md`.

## 1. The finding in one paragraph

The rulebook is mostly right. The engine does not obey it. The memos are poor for three reasons. First, the arithmetic contradicts itself: a worse macro path raises the return of a cheap bond, and two steps disagree on when cash runs out. Second, the default chance comes from the spread, so the fundamentals cannot disagree with the price. Third, no step reads the documents or writes a judgement, so the catalyst, the claims, the recovery and the invalidation stay "open question". New review stages after the gate cannot fix this. A reviewer that receives wrong numbers by design can only argue about them.

## 2. Evidence from the eight memos of 2026-10-22

| Defect | Where in the code | What the memos show |
| --- | --- | --- |
| D1 Worse path pays more | `scripts/scenarios.py`, `issuer_scenarios`: `target = s_now - (s_now - s_fair_now) * S_m / S` | All 8 memos. Cheap names (CRWV, CCL, NCLH, THC) earn more in a recession. Rich names (HCA, MGM, WYNN) lose more. The sign of the gap sets the stress result. |
| D2 Two liquidity answers | Cases fund maintenance capex only (spec K14). The liquidity step also runs committed capex. Step 15 takes the default branch from the cases. | CRWV: cash runs out in quarter 2 on committed capex, yet the decision shows a 4.0% chance of a loss over six months. |
| D3 PD from the spread | `pd_spread = 1 - exp(-s_fair / (kappa * lgd))`; the engine PD is only a floor | The fundamentals cannot produce a PD below the spread-implied one. The gate compares the price with itself. |
| D4 Fair line on one run | Fair line fitted on the 8 issuers of the run | CRWV is "cheap by 165 bp" against an 8-point line. The convergence term then dominates a +1,289 bp a year return (a six-month gain, annualised). |
| D5 Cases ignore the breaker | `forward.f6_cases` applies one archetype haircut; growth capped at 8% a quarter | CRWV downside growth 8.4% a quarter against base 8.0%. The frame names customer concentration (top customer 36%); no case tests it. |
| D6 Same story weights everywhere | Macro paths shared by all issuers | 86 / 2 / 8 / 4 / 0 for every issuer. Recession at 2%. |
| D7 No reading step | `process.py` `business_text`: the first two sentences of 10-K Item 1 by regex | Marketing text in the frame. 5 to 7 "open question" fields per memo: competition, claims, valuation, recovery, catalyst. |
| D8 Call by weighted average | `combined_view`: user weights over five method groups | Measured size slope 0.08 (standard error 0.05). The combined number ranks but cannot size. 7 of 8 memos "Pass", 1 "Watch". |

The 2012 European single-name work gives a warning from the past: its cheap-rich CDS model saw the three cheapest names widen by a further 5.8 bp over four weeks, and cheap beat rich in only 4 of 12 months (`ConsmerDisc_Spread Model.xlsm`, sheet "Beta Adj Backtest"). A cheap reading against a fair line is not a return by itself.

## 3. The improved flow

The photo of the current design has nine boxes. The new flow has sixteen stages (F14). The changes against the photo:

1. Add stage 0, a universe screen: spread bucket by sector, and the sector sensitivity to macro drivers (2012 spec and `Macro to Micro_Sector Level.xlsm`).
2. Split "Size the claims" into three: can it pay (stage 4), read the documents and the owner (stage 5), size the claims (stage 6).
3. Add a consistency check (stage 9) that blocks the memo before any prose.
4. Freeze the own view (stage 10) with the PD from base rates, a pre-mortem and three dated kill criteria.
5. Add a bond choice (stage 11) across the issuer's own tranches.
6. Rebuild the counterparty review (stage 14): a different model family or a different information set, a checklist and a recompute tool.
7. Let the synthesis change the view for a broken rule or an internal contradiction, not only for a missed fact or a wrong number (F14.8).
8. Close the loop: call record, Brier score, golden set, defect log (F13.9, F13.10, F13.7).

## 4. Steps of improvement

Do the phases in order. Each step ends with a test that would have failed on the old memos. Times assume one agent session with the data already on disk.

### Phase 1. Make the numbers agree (about 2 days)

1. **Write the invariant tests first (F15 I1 to I5).** Add `tests/test_invariants.py` with synthetic issuers. Each test must fail on the current code. Time: 3 hours.
2. **Fix D1.** Make the hedged convergence target independent of the path's index spread: `target = s_now - (s_now - s_fair_now)`, then shrink by the closing share. Rerun I2. Time: 1 hour.
3. **Fix D2.** Run the cases on both spending bases. Carry the shorter runway and its shortfall quarter into step 15 (F6.13). Rerun I3 and I5. Time: 3 hours.
4. **Fix D3.** Build the analyst PD from fundamentals only: base rate by rating and sector, then the runway, refinance and coverage terms. Keep the spread PD as the implied row of F9 (G10). Rerun I4. Time: 4 hours.
5. **Fix D4.** Fit the fair line on the TRACE peer cross-section of the bucket (at least 30 bonds) with the conformal band. Drop the run-level line from G1 (G11). Time: 3 hours.
6. **Add the plausibility flag I7** and stop annualising a six-month gain without the flag. Time: 1 hour.
7. **Rerun the eight memos.** Record the before and after numbers in the decision page. Success: no invariant fails; no recession path beats the soft landing for a long position.

### Phase 2. Make the cases bite (about 2 days)

8. **Map each breaker to a driver (F6.11).** Contract roll-off, top customer loss, price deck, reimbursement change, funding market shut. Add the map to `hy/forward.py` with one test per breaker. Time: 4 hours.
9. **Remove the growth cap from the downside cases** or apply it to the base first, so I1 holds (F6.12). Time: 1 hour.
10. **Add the LME case (F14.3)** for issuers with an LME score of 3 or more. Time: 3 hours.
11. **Add the break-point EBITDA (Kricheff p. 69)** to stage 4. Time: 1 hour.
12. **Add the four named scenarios behind one switch** with the issuer's own trough year as the downside (2012 Conti model, cell B1). Time: 2 hours.

### Phase 3. Read before writing (about 3 days)

13. **Replace `business_text` with a reading step.** The model reads Item 1, Item 1A and Item 7 and writes the five lines of F2 in its own words, with numbers that code supplies. A copied sentence fails a test (R12). Time: 4 hours.
14. **Add stage 5, documents and owner.** Extract covenants, baskets, unrestricted subsidiaries, blockers and sacred rights from the indenture and the credit agreement on EDGAR. Fill the LME score of F7. Time: 1 day.
15. **Fill the claims table and the recovery by tranche (F5, F7).** Time: 4 hours.
16. **Add stage 11, pick the bond.** Compare the issuer's tranches on rank, call terms, liquidity and price. Time: 3 hours.
17. **Ban "open question" in a full memo for more than two judgement fields (I8).** A memo that cannot fill them becomes a screening memo and says so. Time: 1 hour.

### Phase 4. Decide once, then review (about 2 days)

18. **Replace `combined_view` as the call (R14).** Method groups fill rows of the thesis-versus-implied table. The gate of F9 makes the call. Keep the combined number as a rank only. Time: 4 hours.
19. **Freeze the own view (F14.6).** Write the stage 10 record with a hash: PD, recovery, thesis, pre-mortem, three kill criteria. Time: 2 hours.
20. **Add the variant view row (G13)** and the catalyst with a date (G2). Time: 2 hours.
21. **Add stage 13, read the street,** after the frozen view. Store consensus with its dispersion and each house's call. Time: 4 hours.
22. **Add stage 14, the counterparty reviewer,** on a different model family, with the raw documents first, then the draft, a checklist from F13 rubric items 1 to 10, and a recompute tool. Time: 4 hours.
23. **Add stage 15, synthesis by the F14.8 rule.** Every change cites its fact, number, rule or contradiction. Time: 2 hours.

### Phase 5. Measure and learn (ongoing, first pass about 2 days)

24. **Build the golden set (F13.10).** Ten to twenty resolved credits: defaults, LME cases, refinancings, quiet maturities. Freeze `available_at`. Choose decision dates after the model's training cutoff for the language-model stages (F14.11). Time: 1 day.
25. **Store every call (F13.9)** and score the Brier each quarter, by rating and phase.
26. **Run the paired blind test of F13** on the golden set: old pipeline against new. Keep a change only if the rubric rises and no outcome measure falls.
27. **Keep the defect log (F13.7).** Each miss names the rule that would have caught it.

## 5. What we take from the 2012 European single-name work

1. Four named scenarios behind one switch; the downside uses the issuer's own trough year (Conti model).
2. Consensus with an audit trail: the raw broker figures, with minimum, median and maximum.
3. Rating agency triggers stored beside the forecast, with the distance to each trigger.
4. Spread per turn of leverage against peers on trailing and next-year leverage (spec Table 9).
5. The liquidity stress: the two-year EBITDA fall that forces a refinancing, against the worst historic fall (spec Step 4B).
6. Event risk against spread as a double sort: trade only the event risk that the spread does not pay for (Lehman LEVER, 2007, pp. 33 to 40).
7. A beta-adjusted forward test of every cheap-rich signal, with the negative results kept.

What 2012 lacked, and we must not repeat: recovery, covenant headroom and maturity ladders, point-in-time control, model checks (three formula errors, one that understates leverage by about 0.8x), and out-of-sample tests.

## 6. Risks to this plan

1. **The golden set is small.** Ten to twenty credits give a wide error band on a win rate. Treat the first result as a check of direction, not of size.
2. **Document extraction may fail on long credit agreements.** Fall back to the short form of F14.2 and say so in the memo.
3. **A different model family may share blind spots.** Models agree on 60% of their errors (arXiv 2506.07962). The recompute tool is the main defence, not the second opinion.
4. **Fixing D1 to D4 will lower most expected returns.** That is the intended result. Fewer calls that survive the gate beat many calls that the arithmetic made up.

## 7. Next action

Write `tests/test_invariants.py` with I2 first: a synthetic cheap bond on two paths, where the recession path must not pay more than the soft landing. It must fail on today's code.
