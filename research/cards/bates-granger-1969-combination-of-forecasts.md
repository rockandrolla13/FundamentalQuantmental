# Bates and Granger (1969), "The Combination of Forecasts"

Operational Research Quarterly 20(4), pp. 451–468. DOI 10.1057/jors.1969.103. JSTOR 3008764. Peer-reviewed journal article.

**Full text not opened.** We opened only the abstract page at Taylor & Francis (tandfonline.com, DOI above). JSTOR asks for a login. OpenAlex marks the paper closed. The ResearchGate entry with this title holds a different paper: Winkler and Makridakis (1983). So every statement below that is not from the abstract comes from one of three sources that we opened in full:
- **WM83:** Winkler, R.L. and Makridakis, S. (1983), "The Combination of Forecasts", Journal of the Royal Statistical Society Series A 146(2), pp. 150–157. JSTOR scan, read on ResearchGate. Journal pages.
- **C89:** Clemen, R.T. (1989), "Combining forecasts: a review and annotated bibliography", International Journal of Forecasting 5(4), pp. 559–583. Author copy, Duke University. Journal pages.
- **E11:** Elliott, G. (2011), "Averaging and the Optimal Combination of Forecasts", working paper, UC San Diego, 27 September 2011. Author copy. Printed page numbers. Not peer-reviewed in this version.

## Claim
A combination of two forecasts can have a lower mean square error than either forecast. The weights come from the past errors of each forecast (abstract). Later work agrees that a combination usually beats the single forecasts (C89 p. 559). It disagrees on how to set the weights. Estimated weights that use the error correlation often do worse than weights that ignore it, and worse than a simple average (C89 pp. 561–562, 566; E11 p. 2).

## Method
**Minimum-variance weights (WM83 p. 151; E11 p. 5).** With p unbiased forecasts and error covariance matrix Σ, the combined forecast is a weighted sum with weights that sum to one:

```latex
\hat{x}_t = \sum_{i=1}^{p} w_i\, \hat{x}_t^{(i)}, \qquad w = \frac{\Sigma^{-1}\mathbf{1}}{\mathbf{1}'\Sigma^{-1}\mathbf{1}}, \qquad \text{MSE}_{comb} = \left(\mathbf{1}'\Sigma^{-1}\mathbf{1}\right)^{-1}
```

E11 calls this "the multivariate generalization of Bates and Granger (1969)" (p. 5). Intuition: give more weight to the forecast with the smaller error, and less to a forecast that only repeats the errors of another. Granger and Ramanathan (1984) show that the same weights come from a least squares regression of the outcome on the forecasts, with the coefficients forced to sum to one (E11 p. 5; C89 p. 562).

**Two forecasts with correlated errors (our algebra from the formula above, p = 2).** Forecast 1 has error variance σ₁², forecast 2 has σ₂², and the error correlation is ρ. The weight on forecast 1 is k:

```latex
k^{*} = \frac{\sigma_2^2 - \rho\,\sigma_1\sigma_2}{\sigma_1^2 + \sigma_2^2 - 2\rho\,\sigma_1\sigma_2}, \qquad \sigma_c^2 = \frac{\sigma_1^2\sigma_2^2(1-\rho^2)}{\sigma_1^2 + \sigma_2^2 - 2\rho\,\sigma_1\sigma_2}
```

Intuition: the weight on forecast 1 rises when forecast 2 is noisy, and the overlap ρσ₁σ₂ is removed from both sides. We did not see this two-forecast form in the original paper. We derived it, and it is the formula that `docs/framework.md` F14.12 step 3 attributes to Bates and Granger.

**Why a combination can beat both inputs (our algebra).** The weights k = 1 and k = 0 are inside the set that k* minimises over. So σ_c² ≤ min(σ₁², σ₂²) always holds in population. The inequality is strict unless ρ equals σ₁/σ₂ or σ₂/σ₁. At that point one forecast already holds all the information of the other. When ρ is larger than σ₁/σ₂ (with σ₁ < σ₂), k* is larger than 1 and the weight on forecast 2 is negative. C89 reports that Bates and Granger "argue that negative combining weights are anomalous" (p. 570).

**Weights that adapt from past errors.** The abstract says that past errors of each forecast set the weights, and that the paper compares several ways to derive them. WM83 reports that "Bates and Granger (1969) suggested five procedures for estimating the weights" for two forecasts (p. 151). WM83 takes the five procedures in the form of Newbold and Granger (1974) (p. 152). The scan of the formulas is partly garbled. The two procedures that WM83 describes in words (p. 157) are:
1. **Procedure 1, inverse sum of squared errors over a window of v periods.** Each weight is proportional to the reciprocal of the sum of squared errors of that forecast over the last v periods. It ignores the error correlation.
2. **Procedure 3, smoothed weights.** The weight at t is β times the weight at t − 1, plus (1 − β) times the Procedure 1 weight. The parameter β lies between 0 and 1.

```latex
w_{i,t}^{(1)} = \frac{\left(\sum_{s=t-v}^{t-1} e_s^{(i)2}\right)^{-1}}{\sum_{j=1}^{p}\left(\sum_{s=t-v}^{t-1} e_s^{(j)2}\right)^{-1}}, \qquad w_{i,t}^{(3)} = \beta\, w_{i,t-1}^{(3)} + (1-\beta)\, w_{i,t}^{(1)}
```

Intuition: a forecast that was wrong recently loses weight, and the smoothing keeps the weights stable. Procedure 2 uses the inverse of the estimated covariance matrix over the window. Procedures 4 and 5 discount older errors with a factor γ > 1, so recent errors count more (WM83 p. 152). E11 says that Bates and Granger "suggested ignoring covariances between the forecasts" (p. 3).

## Data
- **Bates and Granger (abstract):** two sets of forecasts of airline passenger data. The abstract gives no sample period and no count.
- **WM83:** the 1001 series of the M-competition (181 yearly, 203 quarterly, 617 monthly), 10 time-series methods, horizons up to 18 periods, 13,816 forecasts in total (pp. 153–154, Table 1). Windows v = 3, 6, 9, 12. β = 0.5, 0.7, 0.9. γ = 1.0, 1.5, 2.0 (p. 152). Accuracy measure: mean absolute percentage error (MAPE).
- **C89:** a review of more than 200 items, over 2000 journal pages and 11 books (p. 560).
- **E11:** theory plus Monte Carlo experiments and the Survey of Professional Forecasters (pp. 3–4).

## Result
- **Combination beats the inputs (abstract).** The composite "can yield lower mean-square error than either of the original forecasts."
- **Correlation estimates hurt (C89 pp. 561–562).** Newbold and Granger (1974) found that weights with estimated correlations "performed poorly", and that in practice one should ignore correlations. WM83 "reconfirmed" this message (C89 p. 562).
- **WM83 numbers (Tables 2–3, pp. 154–156).** Overall MAPE across all 13,816 forecasts:

| Combination or method | Overall MAPE |
| --- | --- |
| Procedure 3, v = 9, β = 0.7 (best combination) | 17.1 |
| Procedure 1, v = 12 | 17.2 |
| Simple average of the 10 methods | 17.8 |
| Procedure 2 (covariance), v = 3 (worst combination) | 30.0 |
| Single exponential smoothing (best single method) | 16.9 |
| Brown's quadratic smoothing (worst single method) | 38.5 |

- **Combination is a hedge, not a winner on each forecast (WM83 p. 156).** Procedures 1, 3 and 4 beat each single method on more than half of the forecasts. A combination beats all 10 methods at once only about 6 to 9 percent of the time. Even the worst procedure beats 7 of the 10 single methods.
- **Simple average is hard to beat (C89 p. 566).** "In many studies, the average of the individual forecasts has performed best or almost best." In the M-competition, the simple average beat the weighted average (C89 p. 562). E11 states that over a very large number of papers, the average is more robust in practice than the optimal combination (p. 2).
- **Why (E11 pp. 2–3).** The gain from optimal weights is small when the error variances are similar and the error correlations are positive. Estimation error in the weights can then exceed the gain. E11 finds both conditions in the SPF data (p. 4).

**Where the sources disagree.** WM83 says that weights beat the simple average, by 17.1 against 17.8 MAPE. C89 and E11 say that the simple average is hard to beat. Both can be right. WM83's winners ignore the correlation and use only each forecast's own past errors. The weights that lost to the average in the M-competition used the covariance matrix, which is WM83's worst procedure (WM83 p. 157). So the evidence supports inverse-error weights and opposes estimated correlations. The gain of inverse-error weights over the average is small, about 0.6 to 0.7 MAPE points. We decide: start from equal weights, move to inverse-error weights only after a track record exists, and fix the correlation at a set value rather than estimate it.

## Use for F14.12 (what we decide, not what the sources say)
1. The F14.12 step 3 formula is correct algebra. It is the p = 2 case of the minimum-variance weight. The attribution to Bates and Granger rests on WM83, C89 and E11, not on the original text.
2. The clip `0 <= w_o <= 1` matches the view that negative weights are anomalous (C89 p. 570).
3. F14.12.3 fixes `rho_os = 0.3` at cold start. Keep it fixed after cold start too, unless a test shows that an estimated value wins out of sample. Newbold and Granger and WM83 show that estimated correlations hurt (C89 p. 562, WM83 Table 3).
4. When the scored record exists, estimate `sigma_o` and `sigma_s` by Procedure 3: inverse squared errors over a window, smoothed with β near 0.7.

**Falsifiable test.** On the step 16 forecast-error record, for each quantity and horizon, compare four rules out of sample: own only, equal weight 0.5, Procedure 3 weights with fixed ρ, and full minimum-variance weights with estimated ρ. Score by mean squared error of EBITDA at 4 and 8 quarters. Reject the F14.12 formula with estimated ρ if it does not beat equal weight. The sources predict that it will not.

## Limits
- We did not open the 1969 paper. The two-forecast formula, the five procedures and their exact form are from secondary sources and our algebra. The original may state assumptions (for example unbiased forecasts, or a beta distribution for the estimated weight, C89 p. 570) that we cannot check.
- The WM83 formulas came from a JSTOR scan with garbled text. Procedures 1 and 3 above follow the plain-words summary on p. 157. We do not quote the exact forms of Procedures 2, 4 and 5.
- WM83 and the M-competition combine time-series methods on macro, industry and firm series, not analyst forecasts of issuer EBITDA. The errors of an own analyst and the street share the same filings, so ρ may be higher than in those samples.
- E11 is a working paper. We did not open the published version.
- MAPE in WM83 and MSE in the formula are different losses. The ranking of weight rules can change with the loss.

**Related.** Clemen (1989), opened in full (C89 above). Main finding: combination improves accuracy, and "simple combination methods often work reasonably well relative to more complex combinations" (abstract, p. 559).

## Section touched
`docs/framework.md` F14.12 (street weighting): step 3 formula, the clip on `w_o`, and F14.12.3 cold start. Also F13.9 and step 16, which supply the error record that sets the weights. No decision page yet. The test above, run on the step 16 record, should produce one.
