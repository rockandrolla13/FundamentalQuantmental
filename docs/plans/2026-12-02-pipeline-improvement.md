# Plan: improve the HY Analyst pipeline

Date: 2026-12-02. Status: plan approved for writing; no code changed yet. Rules: `docs/framework.md` R11 to R14, F6.11 to F6.14, G10 to G13, F13.9 to F13.12, F14 and F15. Decision pages: `docs/decisions/2026-12-02-pipeline-review.md`, `docs/decisions/2026-12-02-street-weighting.md`. Target flow: `docs/writeup/hy_analyst_flow.tex`; current figure `docs/writeup/figures/hy_flow_v3.png` with skills and gate questions (framework F14.14, table `docs/writeup/figures/hy_gate_questions-*.png`). Sources: `research/notes/2026-12-02-pipeline-review-sources.md`.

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

The target flow is the design note `docs/writeup/hy_analyst_flow.tex`, with sixteen changes (C1 to C16) and the order of framework F14. The changes against the first diagram:

1. Frame the business runs first. The archetype sets the rules for every later step.
2. New steps: owner and policy (willingness to pay), read the documents, pick the bond, postmortem.
3. Liquidity splits from the claims. Each case owns its liquidity path, and the cases give the PD.
4. Value uses the claims at the default date: the revolver drawn and prior-rank debt added.
5. A price firewall hides prices, spreads, agency ratings and the equity price until step 11.
6. A second blind agent from another model family runs in parallel and gives the noise of the view.
7. The street is typed: facts, numbers and opinions. Numbers are weighted against ours by record, herd and overlap. Opinions never enter the view (F14.12, change C16).
8. Code checks: tie-outs T1 to T12 for the arithmetic, invariants I1 to I8 for the direction (F15).
9. Add stage 0, a universe screen: spread bucket by sector and sector sensitivity to macro drivers. This comes from the 2012 work and is not in the design note.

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

### Phase 4. Decide once, then review (about 3 days)

18. **Replace `combined_view` as the call (R14).** Method groups fill rows of the thesis-versus-implied table. The gate of F9 makes the call. Keep the combined number as a rank only. Time: 4 hours.
19. **Build the two firewalls and the vintages (F14.5, F14.6).** Add the visibility matrix to the work order, a scan of every prompt for excluded fields, and the hashed vintages `v_blind`, `v_pre`, `v_final`. Time: 4 hours.
20. **Add the variant view row (G13)** and the catalyst with a date (G2). Time: 2 hours.
21. **Add step 13, read the street (F14.12).** Type each item. Store consensus with its dispersion and each house's call. Weight street numbers per quantity with the bias, herd and overlap corrections. Hold opinions out of the view. Add tie-out T12. Time: 1 day.
22. **Add the second blind agent (step 10) and the critique (step 14)** on a different model family, with K runs for `sigma_view`, a checklist from the F13 rubric and a recompute tool. Time: 1 day.
23. **Add step 15, synthesis by the F14.8 rule.** Five reasons for a change, one log line each. Rerun F15 after every change. Time: 2 hours.

### Phase 5. Measure and learn (ongoing, first pass about 2 days)

24. **Build the golden set (F13.10).** Ten to twenty resolved credits: defaults, LME cases, refinancings, quiet maturities. Freeze `available_at`. Choose decision dates after the model's training cutoff for the language-model stages (F14.11). Time: 1 day.
25. **Store every call (F13.9)** and score the Brier each quarter, by rating and phase.
26. **Run the paired blind test of F13** on the golden set: old pipeline against new. Keep a change only if the rubric rises and no outcome measure falls. Run the design note's experiments E1 (price firewall) and E2 (value of the street) on dates after the model cutoff.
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
