# Street weighting: how bank research counts against our own view

Date: 2026-12-02. Status: rule written as framework F14.12. No code changed. Flow: `docs/writeup/hy_analyst_flow.tex` (change C16, figure `docs/writeup/figures/hy_analyst_flow.png`).

## Context
The first flow diagram reads bank research "each house by its record", so the street is a weighted input. The design note of 2 December says "a view never changes the report". The question: how much should bank research move our view?

## Where the two designs disagree, in plain words
The diagram says bank research holds information, so it should count. The design note says bank research anchors the analyst and carries the price, so it should not count. Both are partly right. A bank's *forecast numbers* hold information that we lack: management access, channel checks and many analysts. A bank's *opinion* already contains the price, so blending it would let the price pass the price firewall by a side door. We decide to weight numbers and never weight opinions.

## Options
1. **Weight each house's whole view by its hit rate.** This is simple. But it blends opinions, which already contain the price, and it treats all quantities alike.
2. **Never let the street change the view.** This keeps the view independent. But it throws away the information in near-term forecasts.
3. **Type each item. Weight numbers per quantity by record, herd and overlap. Never weight opinions.** This option needs more parts.

## Choice
Option 3. Reasons:
1. The combination of two forecasts with correlated errors has a known minimum-variance weight (Bates and Granger 1969). The weight falls when the street copies itself and when it copies us.
2. Banks have an edge on near-term revenue and EBITDA. They do little of the work on liquidity, documents and recovery, so their weight there is zero.
3. Opinions keep a use: they say what the market believes. That is the market-belief row of gate G13.
4. Banks that arranged the issuer's debt give biased recommendations (Michaely and Womack 1999). We double their error variance.

## Our choices, with no source
1. Street numbers count up to 8 quarters ahead.
2. The cold start: total street weight capped at 0.5, `rho_hh = 0.5`, `rho_os = 0.3`, and 8 scored forecasts before a house gets its own bias and variance.
3. A three-year look-back for debt arranging.

## Tests that settle it
1. **Wiring.** Tests check that the weights lie in [0, 1], that the herd discount lowers the street weight as `rho_hh` rises, that the weight is zero on the excluded quantities, and that an opinion item never changes a number (tie-out T12).
2. **Value of the street.** Test E2 of the design note: the predictive power of `v_final` against `v_pre`, with a paired bootstrap. If the street does not add predictive power, street numbers stop moving the view (F14.9).
3. **Weights.** After 12 months of scored forecasts, compare the blended EBITDA error with the own error and with the consensus error, by horizon.

## Limits
1. The house records start empty. Until then the cold-start values decide.
2. The formula assumes that errors are roughly normal and stable. A house that changes its analyst breaks its record.
