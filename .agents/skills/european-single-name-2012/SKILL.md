---
name: european-single-name-2012
description: "The 2012 European single-name fundamental screen: spec v. 080212, the spread x sector grid, the macro-to-micro step, spread per turn of leverage, the liquidity stress, the rating drift screen, the four-scenario issuer models and the beta-adjusted backtest, with the lessons for this repo. Use when the user asks about the 2012 European work, Aravind's fundamental screens, the universe screen (flow step 0), spread per turn of leverage, or the rating drift templates (Section 4.5.1). Not for European sovereign crises (see christodoulakis-european-periphery-debt-crisis)."
---

# European single names, 2012

This skill is a map to the work of a European credit team in February and March 2012. It holds our summary, not the source files. The spec is an internal draft. The sell-side reports and the workbooks are vendor and private material. They stay on the local machine.

**Authority.** `research/cards/european-single-name-spec-2012.md` (the spec), `research/notes/2026-12-02-pipeline-review-sources.md` (the workbooks), `docs/decisions/2026-11-23-market-implied-rating.md` (rating drift). If this page differs from them, follow them.

**Status.** Practitioner material. No step reports a tested result except the spread model backtest, which failed.

## The workflow as built

1. **Spec (8 Feb 2012).** Five steps: data set, ratios, static relative value, dynamic screens, reports. Many cells are placeholders (spec pp. 1–15).
2. **Universe grid.** About 150 CDS names and 160 bonds put in 100 bp spread buckets across seven sectors. Benchmark senior unsecured bonds near 5 years.
3. **Macro to micro.** Sector equity returns correlated with 14 Eurozone macro series, smoothed over 6 months, Jan 2002 to Feb 2012. Raw industrials had the strongest link. Same-period correlations only, with no lead-lag test.
4. **Highlights.** One row per name: sales, EBITDA, capex, FCF, leverage, liquidity, dividends, risks, and three bank recommendations, each split into history and forecast.
5. **Issuer models.** One sheet per benchmark name. A switch picks base, consensus, upside or downside. The downside uses the issuer's own trough year. Rating agency triggers sit in the notes.
6. **Spread model.** A pooled regression of 5-year CDS on sovereign CDS, equity volatility and fundamentals. R² 0.68. The residual is the cheap-rich signal.

## Methods worth keeping

| Method | Statement | Repo home |
| --- | --- | --- |
| Spread per turn of leverage | Predicted spread = own leverage x the sector's average spread per turn, with the name left out. Run on trailing and forward leverage (spec p. 9) | `hy/peers.py`, Section 7.2 |
| Liquidity stress | The two-year EBITDA fall that forces a refinancing, against the worst historic fall (spec p. 12) | F21, flow step 7 |
| Rating drift | Model rating against agency rating, and whether the price already agrees: two trade templates (spec p. 13) | Section 4.5.1 |
| Four scenarios behind one switch | The downside uses the issuer's own trough year | Flow step 8, F6.11 |
| Consensus with an audit trail | Keep each broker number. Report the minimum, median and maximum | Flow step 13, F14.12 |
| Agency triggers beside the forecast | Distance to each upgrade and downgrade threshold | Section 4.5 |
| Beta-adjusted forward test | Spread change less beta x the index move, for every cheap-rich signal | Section 7.5 |

## Lessons

1. **Cheap did not mean convergence.** In the spread model backtest, the three cheapest names widened by a further 5.8 bp over four weeks. Cheap beat rich in only 4 of 12 months. A gap to a fair line is not a return by itself (framework G11, G12).
2. **Models need checks.** Three formula errors got through. One understates leverage by about 0.8x. This is the case for the tie-outs of framework F15.
3. **Missing pieces.** No recovery, no covenant headroom, no maturity ladder, no point-in-time control, no out-of-sample macro test. The flow of framework F14 adds each one.

## Where it enters the flow

| Flow step | Use |
| --- | --- |
| 0 Universe screen | The spread x sector grid and the macro-to-sector sensitivity |
| 7 Liquidity and the wall | The two-year EBITDA fall that forces a refinancing |
| 8 Build the cases | The four-scenario switch with the issuer's own trough |
| 11 Price the view | Spread per turn against peers, and the rating drift rows |
| 13 Read the street | Consensus with its minimum, median and maximum |

## Gate questions this skill answers

1. In which spread bucket and sector does the name sit, and which names are its peers?
2. What spread does the name's leverage predict at the sector's spread per turn, with the name left out?
3. How far must EBITDA fall over two years to force a refinancing, and has it fallen that far before?
4. Does the model rating differ from the agency rating, and does the price already agree with the model?
