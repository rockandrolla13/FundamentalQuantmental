# Production build plan: the HY analyst flow

Date: 2026-12-02. Use this plan on the production machine with two pictures: the flow figure `docs/writeup/figures/hy_flow_v3.png` (skills and one gate question per box) and the gate table `docs/writeup/figures/hy_gate_questions-1.png` to `-3.png` (all questions per step). The earlier figures `hy_flow_v2.png` and `hy_analyst_flow.png` are kept for history. Step numbers are the box numbers in the figure. The rules sit in `docs/framework.md` F14 (flow) and F15 (checks). This plan does not depend on the code layout of the research machine.

## Rules for the whole build

1. Code computes every number. The model reads documents, writes the judgement fields, and cites the numbers.
2. Each step writes one record (JSON) with `as_of`, `available_at` and its sources. The next steps read records, never prose.
3. Build the checks first. Each step is done only when its test fails before the change and passes after it.
4. Each step ends at a gate. The step record must answer every question in its row of framework F14.14. Store the answers in the record, one field per question.
5. One step per branch. Merge at 3 commits, then run the regression and smoke tests.
6. Vendor data stays out of git.

## Sprint 0. Checks first (1 day)

Build the check harness and run it on today's memos. It must fail on them.

| Check | Done when |
| --- | --- |
| Tie-outs T1 to T12 (F15): tranche sum, EBITDA bridge, LTM, cash change, liquidity roll, case probabilities, waterfall, recovery bounds, fair spread rebuild, `available_at`, number links, street weights | Each check is a function with a synthetic pass case and a synthetic fail case |
| Economic invariants I1 to I8 (F15): case order, path order, one liquidity, PD and cash, loss and return, identities, plausible size, field fill | Each check fails on at least one of today's memos, with the memo and the step named |

## Sprint 1. Fix the engine (2 days)

| Defect | Fix | Done when |
| --- | --- | --- |
| D1 Worse path pays more | The hedged gap to fair value does not scale with the market spread | I2 passes on all memos |
| D2 Two liquidity answers | Run maintenance and committed capex. Carry the shorter runway into every step | I3 and I5 pass |
| D3 PD from the spread | PD from the cases and fundamentals only. Spread PD becomes the implied row | I4 passes. No input of the own PD reads a spread |
| D4 Fair line on one run | Fair spread = kappa x hazard x LGD, or a peer line with at least 30 bonds and a conformal band | Gate G1 no longer reads a run-level line |

Calibrate two numbers here: kappa (spread over expected loss) by rating bucket and cycle phase, and phi (the share of a gap that closes over the horizon) from the backtest. Until phi is calibrated, the convergence term shows as "uncalibrated" and does not size a position.

## Sprint 2. Work order and firewalls (1 day)

| Box | Build | Done when |
| --- | --- | --- |
| 1 Work order | One fact pack per stage under the visibility matrix of F14. The forecast-error record of the last report, numbers only | A test scans every prompt of steps 1 to 10 for prices, spreads, ratings and the equity price, and of steps 1 to 12 for bank research. The scan finds none |
| Vintages | Store `v_blind`, `v_pre`, `v_final` with a hash and a time stamp | A later step cannot edit an earlier vintage |

## Sprint 3. Own analysis, steps 2 to 9 (4 days)

| Box | Output record | Done when |
| --- | --- | --- |
| 2 Frame the business | Five lines in own words, archetype, modifiers, peer set, breakpoints with thresholds | No sentence copied from the filing (string match). Each later step records the archetype it used |
| 3 Owner and policy | Owner type, target leverage, sponsor record, event table with probability and leverage change | Exclusive event probabilities sum to 1 or less. Each cites its evidence |
| 4 Read the documents | Entity map, priority map, baskets in dollars, required lenders, sacred rights, covenant definitions, calls and puts, room for prior-rank debt, LME score | Each field cites a document section, or is an open question with its reason |
| 5 Normalise earnings | Three EBITDA numbers, add-back table, quality flags, free cash flow | T2, T3, T4 pass |
| 6 Size the claims | Claims table of today by entity and class | T1 passes |
| 7 Liquidity and the wall | Effective liquidity on both capex bases, maturities, levers, break-point EBITDA | T5 passes |
| 8 Build the cases | Per case: probability, quarterly paths, own liquidity path, covenant test, default time. Downsides shock the breakpoints of step 2. An LME case when the LME score is 3 or more. PD over the horizon | T6, I1, I4 pass |
| 9 Value the company | Value range, claims at the default date, recovery and LGD by tranche | T7, T8 pass |

## Sprint 4. Price and pick, steps 10 to 12 (3 days)

| Box | Output record | Done when |
| --- | --- | --- |
| 10 Second blind view | A second model family, same fact pack, no main-chain output. K = 5 runs on names near the band. `sigma_view` | The run log shows no read of a main-chain record |
| Price firewall | Prices, spreads, ratings and the equity price appear first in step 11 | The scan of Sprint 2 passes |
| 11 Price the view | Fair spread by tranche, own against implied table, reconcile sentence, gates G1 to G13, call type | T9 passes. G1 uses `sigma_view`. No reconcile sentence means "credit opinion, no call" |
| 12 Pick the bond | Tranche, direction, size, hedge, dated catalyst, horizon, invalidation, `replaces_position` | I2 and I7 pass on the expected return. Every call has a catalyst date and an invalidation |

## Sprint 5. Street, critique, synthesis, steps 13 to 15 (3 days)

| Box | Output record | Done when |
| --- | --- | --- |
| Street firewall | Bank research appears first in step 13 | The scan of Sprint 2 passes |
| 13 Read the street | Items typed fact, number, opinion. Numbers weighted per quantity by F14.12. Opinions in the consensus record only | T12 passes. An opinion item never changes a number. Weight is zero on liquidity, documents, recovery and PD |
| 14 Counterparty critique | Differences between the blind view and the draft, largest first, each typed | Every difference above tolerance has an item |
| 15 Report synthesis | F12 memo, three vintages side by side, change log | Each change has one of the five reasons of F14.8. All F15 checks rerun after a change |

## Sprint 6. Postmortem and the golden set (2 days, then ongoing)

| Box | Build | Done when |
| --- | --- | --- |
| 16 Postmortem | Brier score of cases and calls, forecast errors per line, house scores per quantity, defect log | Scores only reports dated after the model cutoff |
| Golden set | 10 to 20 resolved credits with frozen `available_at`: defaults, LME cases, refinancings, quiet maturities | Every change reruns the set. A change that lowers the rubric or an outcome score is reverted |
| Experiments | E1 price firewall, E2 value of the street, E3 noise calibration, E4 claims at default, E5 rulebook ablation | Each has a script and a stored result |

## Order and time

| Sprint | Boxes | Days |
| --- | --- | --- |
| 0 | Checks | 1 |
| 1 | Engine fixes | 2 |
| 2 | 1, vintages, firewalls | 1 |
| 3 | 2 to 9 | 4 |
| 4 | 10 to 12 | 3 |
| 5 | 13 to 15 | 3 |
| 6 | 16, golden set | 2 |

About 16 working days in total. If time is short, build Sprints 0, 1 and 2 first. They fix the numbers and the anchoring, and every later sprint depends on them.

## First action on the production machine

Write the I2 check: a synthetic cheap bond on two macro paths. The recession path must not pay more than the soft landing. Run it on today's memos. It should fail.
